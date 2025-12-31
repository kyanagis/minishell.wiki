# shell

## Sources
- src/main.c
- src/main_utils.c
- src/shell_init.c
- src/prompt.c
- include/minishell.h
- include/main_utils.h
- src/signals.c
- include/sig.h
- src/utils/free/free_table.c
- src/utils/env_utils.c

## 目次
- [1. 概要](#1-概要)
- [2. 責務 / 非責務](#2-責務--非責務)
- [3. 入出力とデータ構造](#3-入出力とデータ構造)
- [4. Public API（宣言元付き）](#4-public-api宣言元付き)
- [5. 主要フロー](#5-主要フロー)
- [6. 境界条件・エラー](#6-境界条件・エラー)
- [7. リソース管理](#7-リソース管理)
- [8. テスト観点](#8-テスト観点)
- [9. 未確認事項](#9-未確認事項)

## 1. 概要
- シェル層は環境変数の複製とプロンプト生成を行い、1 行ずつ読み取って lexer → parser → expander → executor に渡す統括役。
- `t_shell` が `$?`(`last_status`), `envp`, `env_list`, `prompt`, `should_exit` を保持し、グローバル `g_sig` と連携して割り込みを検知。
- 入力は readline で取得し、空行や `Ctrl-C` で潰された行をスキップしつつ履歴への追加はトークンが 1 個以上ある場合のみ行う。
- 各行ごとに `t_free_table` を初期化し、生成物（トークン列/パイプライン）を `ft_release` で回収する。

## 2. 責務 / 非責務
- 責務: 環境配列の複製と初期化、プロンプト更新、行入力/履歴追加、トークン化→構文解析→展開→実行の呼び出し順制御、`$?` の更新。
- 非責務: トークン分割規則（lexer）、構文チェックや線形モデル生成（parser）、環境展開の詳細（expander）、fork/exec/リダイレクトの実装（executor）、各 builtin の仕様（実装はあるがドキュメント対象外）。

## 3. 入出力とデータ構造
- 入力: readline からの文字列。EOF では `NULL` が返る。
- 中間: `t_lexout`（トークン列とクォートマスク）、`t_pipeline`（線形パイプライン。コマンド配列とリダイレクトリスト）。これらは `t_free_table` に記録。
- 出力: 実行後の終了ステータスが `t_shell.last_status` に入り、プロンプト構築や `$?` 展開に利用される。
- 主なデータ構造とフィールド:
  - `t_shell`（`include/minishell.h`）: `last_status`（直近終了コード）、`envp`（execve 用配列）、`prompt`（readline プロンプト文字列）、`env_list`（リスト形式環境。executor 初回で作成）、`should_exit`（exit 要求フラグ）。
  - `t_free_table`（`include/free_table.h`）: `tokens`（`t_lexout*`）、`pipeline`（`t_pipeline*`）、`has_tokens/has_pipeline`（解放要否フラグ）。行処理開始時に初期化し、`ft_set_*` で登録後 `ft_release` で一括解放。
  - グローバル `g_sig`（`include/sig.h`）: `SIGINT` を受けたかを保持。`should_skip_line` が 130 を設定する根拠に使う。
  - `t_lexout/t_pipeline` は lexer/parser が生成し、`ft_release` で破棄される（詳細は各専用ページ）。
- コード抜粋:
```c
// include/minishell.h
typedef struct s_shell
{
    int     last_status;
    char    **envp;
    char    *prompt;
    t_env   *env_list;
    bool    should_exit;
}   t_shell;

// include/free_table.h
typedef struct s_free_table
{
    t_pipeline  *pipeline;
    t_lexout    *tokens;
    bool        has_pipeline;
    bool        has_tokens;
}   t_free_table;
```

## 4. Public API（宣言元付き）
- `void shell_init(t_shell *sh, char **envp);` (`include/minishell.h`)
- `void update_prompt(t_shell *sh);` (`include/minishell.h`)
- `void shell_destroy(t_shell *sh);` (`include/minishell.h`)
- `void parse_and_execute(t_shell *sh, t_free_table *table, t_lexout *tokens);` (`include/main_utils.h`)
- `bool is_eof(char *line);` (`include/main_utils.h`)
- `bool should_skip_line(t_shell *sh, char *line);` (`include/main_utils.h`)

## 5. 主要フロー
- 起動: `main` で `shell_init` が `envp` を複製し、失敗時は `last_status=1` と `should_exit=true` で即終了。成功時に `update_prompt`。
- ループ準備: `run_shell` 冒頭で `init_signals` を呼び、`SIGINT` ハンドラを readline 用に設定し `SIGQUIT` を無視。
- ループ本体:
  - `update_prompt` → `readline(sh->prompt)` で入力。
  - `is_eof` が `NULL` を検知すると "exit" を出力しループ終了。
  - `should_skip_line` が `g_sig==SIGINT` の場合 `last_status=130` にし `g_sig=0` のうえ行を破棄。空行も破棄。
  - `process_line` で `init_free_table` → `tokenize`。失敗なら `last_status=1`。トークンが 1 個以上なら `add_history` → `parse_and_execute`。
  - `parse_and_execute`: `parse_tokens`（構文エラーで `last_status=258`）→ `expand_pipeline` → `execute_commands`。途中失敗かつ `last_status==0` の場合 `last_status=1`。
  - `ft_release` がトークンとパイプラインを破棄。
  - `should_exit` が立っていればループ脱出。
- 終了: `free_env_list`（環境リスト）→ `shell_destroy`（envp/prompt）で後始末。戻り値は最終 `last_status`。
- フロー図（主要呼び出しと所有権遷移）:
```mermaid
sequenceDiagram
    participant M as main
    participant S as shell_init/run_shell
    participant R as readline
    participant L as lexer
    participant P as parser
    participant E as expander
    participant X as executor
    M->>S: shell_init(envp)\nupdate_prompt
    loop REPL
        S->>R: readline(prompt)
        R-->>S: line or NULL
        S-->>S: is_eof/should_skip_line\n(update last_status?)
        S->>L: tokenize(line)\n(ft_set_tokens)
        L-->>S: t_lexout*
        S->>P: parse_tokens(tokens)\n(ft_set_pipeline)
        P-->>S: t_pipeline*
        S->>E: expand_pipeline(tokens,pipeline)
        E-->>S: expanded pipeline
        S->>X: execute_commands(pipeline)
        X-->>S: status -> last_status
        S-->>S: ft_release(table)
    end
```

## 6. 境界条件・エラー
- 環境複製失敗: `shell_init` が `should_exit=true` とし、`main` でそのまま終了ステータスを返す。
- `tokenize` 失敗や `ft_xmalloc` 例外は `process_line` で `last_status=1` に設定。
- 構文エラー: `parse_tokens` 内の `syntax_scan` が検知し `parse_syntax_error` でメッセージ出力、`last_status=258`。
- 展開/実行失敗: `parse_and_execute` 経由で `last_status` が 1 または executor 由来のコードに置き換わる。
- `Ctrl-C` 後の行: `should_skip_line` が `$?=130` に更新し行を無視。
- EOF (`Ctrl-D`): `is_eof` が "exit" を出力しループ終了。`$?` は変更しない。

## 7. リソース管理
- `t_free_table` が行ごとのトークン/パイプラインを追跡し、`ft_release` で `free_lexout`/`destroy_pipeline` を呼ぶ。
- `shell_destroy` が `envp` 配列と `prompt` を解放。`env_list` は `free_env_list` で別途解放。
- プロンプトは毎ループ再計算し、古い文字列を `free` してから新規作成。
- 読み込んだ行はスキップ判定や処理後に必ず `free`。
- シグナル状態は `init_signals` → `wait_children` 経由の `set_ignore_signals/init_signals` で親が復元される。

## 8. todoテスト
- `Ctrl-D` 入力時に "exit" を 1 回だけ表示し終了すること。
- `Ctrl-C` 直後に空行扱いとなり `$?` が 130 になること、履歴に残らないこと。
- 空行のみ入力で何も実行されず、履歴追加もされないこと。
- トークンが 0 件でも `ft_release` により解放されること。
- 構文エラー（例: `| ls`）で `$?=258`、以降の行で継続可能なこと。
- `last_status` が 256 を超える場合でも `update_prompt` で 0-255 に正規化されること。
- `should_exit` が立ったとき（exit builtin 経由など）にループが即座に抜けること。
- `add_history` がトークンありのときのみ呼ばれること。
- `shell_init` 環境複製失敗時に異常終了せずステータス 1 で終わること。
- 連続実行で `prompt` がリークせず再生成されていること。
