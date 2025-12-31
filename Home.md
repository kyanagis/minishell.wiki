# minishell

- [shell](./shell.md)
- [lexer](./lexer.md)
- [parser](./parser.md)
- [expand](./expand.md)
- [executor](./executor.md)
- [sig](./sig.md)
- [builtins](./builtins.md)

## Sources
- src/main.c
- src/main_utils.c
- src/shell_init.c
- src/prompt.c
- src/lexer/*.c
- src/parser/**/*
- src/expand/*.c
- src/executor/*.c
- src/signals.c
- include/*.h
- src/utils/free/*.c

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
- minishell は 1 行単位のループで入力を取得し、lexer → parser（線形パイプライン生成） → expander → executor → wait を順に実行する。AST は作らず、コマンド配列とリダイレクトリストで表現。
- `$?` は `t_shell.last_status` に保持され、構文エラー/展開失敗/実行結果/シグナルによって更新される。`update_prompt` が毎回 0-255 に丸めてプロンプトに反映。
- パイプ・リダイレクト・heredoc を実装。heredoc は実行直前に読み込み、delimiter のクォート有無で展開の有無を切り替え、サイズ閾値で一時ファイル/パイプに振り分ける。
- シグナルは親（readline 用）/子（デフォルト）/待機中（ignore）で切り替える。heredoc でも同じ設定が使われ、親側での中断は `g_sig` を通じて 130 を返す。
- builtin コードは存在するが、このドキュメントでは外部コマンド基準で記述する（executor からは `exec_builtin` 呼び出しあり）。

## 2. 責務 / 非責務
- 責務: プロセス全体のライフサイクル管理（初期化→入力→解析→展開→実行→待機→後始末）、終了コードとプロンプトの管理、パイプ/FD/シグナル/一時リソースの制御。
- 非責務: 個々の builtin の仕様、グロブ/フィールド分割など未実装のシェル機能、外部ライブラリ（readline/libft）の内部挙動。

## 3. 入出力とデータ構造
- t_shell（include/minishell.h）: `last_status`, `envp`（execve 用配列）, `env_list`（リスト形式環境）, `prompt`, `should_exit`。
- t_free_table（include/free_table.h）: 1 行ごとに `tokens`（t_lexout）と `pipeline`（t_pipeline）を登録し、`ft_release` で一括解放。
- t_lexout（include/lexer.h）: `argv`（トークン文字列）, `qmask`（各文字のクォート種別）, `len`, `kind`（`TOK_*`）, `count`。
- t_pipeline/t_cmd/t_redir（include/parser.h）: パイプライン長 `ncmds` と `t_cmd*` 配列。`t_cmd` は `argv/argc/tok_idx_argv/redirs`。`t_redir` は `kind`, `arg`, `delim_quoted`, `tok_idx`, `next`。
- executor 補助: `t_fd_target`（入出力の最終 FD ターゲット）、heredoc 用 `t_hd_chunk`（データ片の連結リスト）。
- グローバル: `g_sig` が SIGINT を検知するフラグ（親で設定、各所で参照）。
- データ構造詳細:
  - `t_shell`: `last_status` は `$?` の元データ。`envp` は `shell_init` で複製し `shell_destroy` で解放。`env_list` は `ensure_env_list` が初期化し、一度のみ生成。`prompt` は `update_prompt` が毎回再生成。`should_exit` は exit 要求で true。
  - `t_free_table`: `has_tokens/has_pipeline` フラグで二重解放を防ぐ。`ft_set_tokens/ft_set_pipeline` で登録、`ft_release` が `free_lexout/destroy_pipeline` を呼ぶ。
  - `t_lexout`: `argv[count]=NULL` で終端。`qmask[i][j]` が文字単位のクォート情報（0/1/2）。`kind` は `TOK_WORD/TOK_PIPE/TOK_LT/TOK_GT/TOK_DLT/TOK_DGT`。
  - `t_cmd`: `argv` は展開前の文字列（expander が上書き）。`tok_idx_argv` に元トークン index を保持し、`qmask/len` へアクセスする。`redirs` は入力順の単方向リスト。
  - `t_redir`: `kind` に応じて `arg` がファイルパスまたは heredoc delimiter。`delim_quoted` は heredoc 本文展開を判定するフラグ。`tok_idx` は expander がマスクを取得するために使う。
  - `t_fd_target`: `in_fd/out_fd` が `dup2` の対象。`init_fd_target` でデフォルトに戻し、`close_fd_target` が標準以外を閉じる。
  - `t_hd_chunk`: heredoc 本文 1 行分（改行含む）。`next` で連結し、`total_len` が 4096 以上なら一時ファイル経由、未満ならパイプ経由で供給。
- コード抜粋:
```c
// include/minishell.h
typedef struct s_env
{
    char        *key;
    char        *value;
    struct s_env    *next;
}   t_env;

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
- 初期化/破棄: `void shell_init(t_shell *sh, char **envp);`, `void shell_destroy(t_shell *sh);`, `void update_prompt(t_shell *sh);` (`include/minishell.h`)
- 入力制御: `bool is_eof(char *line);`, `bool should_skip_line(t_shell *sh, char *line);`, `void parse_and_execute(...)` (`include/main_utils.h`)
- lexer: `t_lexout *tokenize(const char *line);`, `void free_lexout(t_lexout *lx);` (`include/lexer.h`)
- parser: `bool parse_tokens(t_shell *sh, t_lexout *tokens, t_pipeline **pl, t_free_table *table);` (`include/parser.h`)
- expander: `bool expand_pipeline(t_shell *sh, const t_lexout *lexer, t_pipeline *pipeline, t_free_table *table);` (`include/expander.h`)
- executor: `int execute_commands(t_shell *sh, t_pipeline *pl);` 以下各種補助（FD/PIPE/PATH/heredoc/wait 等） (`include/executor.h`)
- signals: `init_signals`, `set_default_signals`, `set_ignore_signals`, `handle_sigint` (`include/sig.h`)

## 5. 主要フロー
- データフロー概要（所有権/失敗時処理付き）:
  - 入力取得: `readline(prompt)` → 文字列（呼び出し側所有）。EOF で `NULL`、`is_eof` が "exit" 出力。
  - lexer: `tokenize` → `t_lexout*`（`ft_xmalloc` で確保。`ft_set_tokens` が `t_free_table` に登録）。未閉クォートで `NULL` を返し `$?=1`。
  - parser: `parse_tokens` → `t_pipeline*`（各文字列は `ft_xstrdup` で新規確保。`ft_set_pipeline` で登録）。構文エラーで `last_status=258`、登録済みトークンは `ft_release` で回収。
  - expander: `expand_pipeline` が `pipeline` 内文字列を上書き。`R_HEREDOC` はスキップ。失敗時は現在の `pipeline` を保持したまま `ft_release` に委譲し `$?` を 1 に補正。
  - executor: `execute_commands` が `pipeline` を参照して fork/exec。`ensure_env_list` が初回に環境リスト生成。終了コードを返し `last_status` に設定。
  - 後始末: `ft_release` が `pipeline/tokens` を解放。ループ継続。
- 実行シーケンス例:
  - 単発コマンド `ls -l`:
    1. tokenize → WORD2 個。
    2. parse → `ncmds=1`, `argv=["ls","-l"]`。
    3. expand → 変化なし。
    4. executor → `is_builtin` false → `fork` → 子で `execve`、親が待機し終了コード反映。
  - 2 段パイプ `cat a | grep x`:
    1. parse → `ncmds=2`, それぞれの `argv`/`redirs`。
    2. executor: run_pipeline が 1 本のパイプを作成。子1 は `out_fd=pipe[1]`、子2 は `in_fd=pipe[0]`。親は書き込み側を閉じ、読み側を次段 `prev_read` に渡す。`wait_children` が両子を待ち、最後の子（grep）のステータスを返す。
  - リダイレクト `cmd < in > out >> out2`:
    - parser が順番通りリスト化。`prepare_redirections` が開くたびに既存同方向 FD を閉じ、最終的に `in_fd`=`in`、`out_fd`=`out2(append)` で `dup2`。
  - heredoc `cat <<EOF | wc`（delimiter 非クォート）:
    - parser が `delim_quoted=false` を記録。パイプライン子の `execute_child` が `prepare_redirections` 中に `collect_chunks` で readline。各行は `expand_word` にかけられ、全長が 4096 未満ならパイプで供給。`wc` 側はパイプ経由で受け取る。SIGINT なら子がシグナル終了し、`wait_children` が 130 を返す。
  - Ctrl-C タイミング:
    - プロンプト待ち: `handle_sigint` が改行・再描画し、`should_skip_line` が `$?=130` でスキップ。
    - 実行待機中: `wait_children` が `SIGINT` を検知し改行だけ出力、128+SIGINT=130 を返す。
    - heredoc 親実行（builtin の場合など）: `g_sig` を見て 130 を返しリダイレクト失敗扱い。
- デバッグ/再現手順: `valgrind --leak-check=full ./minishell` でリーク確認（readline の抑制は `readline_tinfo.supp` を併用）。`gdb --args ./minishell` でブレークポイントを lexer/parser/exec に置く。`strace -f ./minishell` で `fork/exec/pipe/dup2` のシステムコールを確認（環境によっては readline 出力が乱れるため注意）。
- 全体フロー図（所有権とエラー伝搬）:
```mermaid
flowchart TD
    A["readline line"] -->|ft_set_tokens| B["tokenize -> t_lexout"]
    B -->|ok| C["parse_tokens -> t_pipeline"]
    B -->|fail| L["last_status = 1"]

    C -->|syntax ok| D["expand_pipeline<br/>(update argv/redir arg)"]
    C -->|syntax err| M["last_status = 258"]

    D -->|ok| E["execute_commands<br/>(fork/exec/wait)"]
    D -->|fail| N["last_status = 1"]

    E --> F["last_status = status_from_exec"]

    L --> G["ft_release(table)"]
    M --> G
    N --> G
    F --> G
    G --> H["next prompt"]
```

## 6. 境界条件・エラー
- 環境複製失敗で起動即終了（ステータス 1）。
- 未閉クォート → lexer がエラー出力し `tokenize=NULL`、`last_status=1`。
- 構文エラー（先頭/末尾/連続 `|`、リダイレクト引数欠落）→ parser がエラー出力し `last_status=258`。
- 展開失敗やメモリ不足 → `last_status` を 1 に補正。
- PATH 未設定またはコマンド未発見 → `cmd_not_found` 表示で 127。ディレクトリ/実行不可 → 126。
- heredoc 中断 → 親で 130 を返すか、子がシグナル終了して `wait_children` が 130 を返す。EOF 先行時は警告のみ。
- `Ctrl-D`（EOF） → "exit" を表示し、直前の `$?` を保持したまま終了。

## 7. リソース管理
- メモリ: `t_free_table` がトークン/パイプラインを追跡し行末で `free_lexout`/`destroy_pipeline`。`shell_destroy` が `envp/prompt` を解放、`free_env_list` が環境リストを解放。
- FD/プロセス: `prepare_redirections` と `close_fd_target` が FD を整理し、`run_pipeline`/`close_child_fds` がパイプ FD を適切に閉じる。`wait_children` が全子プロセスを待ち、親のシグナル設定を復元。
- heredoc: `collect_chunks` が確保した `t_hd_chunk` を必ず `free_chunks` で解放。大きい場合は `.heredoc_<hex>` を生成し、読み取り FD を開いた後 `unlink`。
- 環境: `ensure_env_list` で 1 度だけリスト化し、`sync_envp` で `envp` を再構築する（主に builtin 実行後）。

## 8. TODOテスト
- プロンプトでの `Ctrl-C` が `$?=130` を設定し履歴に残さないこと。
- 未閉クォートで `tokenize` が `NULL` を返し、`ft_release` によってリークしないこと。
- `|` だけの入力や `echo >` で `258` が返ること。
- `$?` 展開が直前の終了コードに一致すること（成功時 0、`command not found` 後 127 など）。
- 2 段以上のパイプで最後のコマンドの終了コードが採用されること。
- リダイレクトを複数指定したときに最後の指定が有効で、開いた FD が適切に閉じられること。
- heredoc のクォート有無で本文展開の挙動が変わること、4096 バイト閾値で一時ファイル/パイプに切り替わること。
- heredoc 中の `Ctrl-C` が 130（またはシグナル由来コード）で反映され、後続処理が中止されること。
- PATH が空/未設定でも絶対パス指定は実行できること、相対/コマンド名指定は 127 になること。
- builtin を含む単一コマンドで親実行となり、リダイレクト適用後に `sync_envp` が呼ばれること（builtin の挙動自体は対象外）。

