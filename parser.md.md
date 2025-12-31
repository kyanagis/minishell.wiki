# parser

## Sources
- include/parser.h
- src/parser/parse_core/parser.c
- src/parser/parse_core/pipeline_parser.c
- src/parser/parse_core/parse_finalize.c
- src/parser/parse_core/parse_context.c
- src/parser/parse_core/parse_cleanup.c
- src/parser/parse_core/parse_utils.c
- src/parser/parse_syntax/redir_syntax_scan.c
- src/parser/parse_tokens/token_word_handler.c
- src/parser/parse_tokens/token_pipe_handler.c
- src/parser/parse_tokens/token_redir_handler.c
- src/parser/parse_tokens/token_dispatcher.c
- src/parser/parse_builders/command_builder.c
- src/parser/parse_builders/pipeline_builder.c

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
- AST は構築せず、トークン列を線形モデル（パイプライン配列と各コマンドのリダイレクト単方向リスト）へ変換する。
- 構文エラー（パイプ位置やリダイレクト被演算子欠落）を早期に検出し、エラー時は executor に進ませない。
- ヒアドキュメント終端のクォート有無をマスク情報から抽出し、`t_redir.delim_quoted` に保持する。

## 2. 責務 / 非責務
- 責務: トークン列の構文スキャン、パイプライン/コマンド/リダイレクト構造体の構築、トークン index を保持して後続の展開が元マスクにアクセスできるようにする。
- 非責務: 変数展開・グロブ・クォート解釈（expander に委譲）、コマンド実行や PATH 解決（executor）、ビルトイン挙動（対象外）。

## 3. 入出力とデータ構造
- 入力: `t_lexout *tokens`（lexer 出力）。
- 出力: `t_pipeline`（`ncmds`, `cmds`）。各 `t_cmd` は `argv` 配列（`argc` 長）、`tok_idx_argv`（元トークン index）、`redirs`（`t_redir` 単方向リスト）。`t_redir` は `kind`（`R_IN/R_OUT/R_HEREDOC/R_APPEND`）, `arg`, `delim_quoted`, `tok_idx` を持つ。
- ビルダー: `t_work_context`（トークン参照・現コマンドビルダー・パイプラインビルダー・heredoc クォートキャッシュ・フラグ類）、`t_work_state`（現在 index/kind/ok/クォートフラグ）。
- 主なフィールド/変数:
  - `t_work_context.tokens`: lexer 出力の参照（所有権なし）。
  - `t_work_context.current_builder` (`t_work_command`): 一時的な `argv`/`tok_idx_argv` バッファ、リダイレクト先頭/末尾ポインタ、容量 `cap`。
  - `t_work_context.pipeline_builder` (`t_work_pipeline`): `t_cmd*` 配列 `arr` と `len/cap`。
  - `t_work_context.heredoc_quote_cache`: heredoc delimiter のクォート有無キャッシュ（0=未判定,1=非クォート,2=クォート）。
  - `t_work_context.expecting_redir_arg/pending_redir_kind`: 直前のリダイレクト演算子を記録して引数待ちかどうかを示す。
  - `t_work_state.index/kind/ok`: 走査中のトークン index と種別、継続可否。`heredoc_delim_quoted` は直近 heredoc のフラグ。
  - `t_cmd.argv/argc/tok_idx_argv/redirs`: 確定したコマンドの引数配列と元トークン index、リダイレクトリスト。
  - `t_redir.kind/arg/delim_quoted/tok_idx/next`: 種別、パス（まだ展開前）、heredoc のクォート有無、元トークン位置、次ポインタ。
```c
// include/parser.h より抜粋
typedef enum e_redir_kind
{
    R_IN,
    R_OUT,
    R_HEREDOC,
    R_APPEND
}   t_redir_kind;

typedef struct s_redir
{
    t_redir_kind    kind;
    char            *arg;
    bool            delim_quoted;
    size_t          tok_idx;
    struct s_redir  *next;
}   t_redir;

typedef struct s_cmd
{
    char    **argv;
    size_t  argc;
    size_t  *tok_idx_argv;
    t_redir *redirs;
}   t_cmd;

typedef struct s_pipeline
{
    size_t  ncmds;
    t_cmd   **cmds;
}   t_pipeline;
```

## 4. Public API（宣言元付き）
- `bool parse_tokens(t_shell *sh, t_lexout *tokens, t_pipeline **pl, t_free_table *table);` (`include/parser.h`)
- 補助（外部利用想定なし）: `bool build_pipeline_from_tokens(...)`, `bool finalize_pipeline_success(...)`, `void dispatch_parse_token(...)` など。

## 5. 主要フロー
- 構文スキャン (`syntax_scan`): 各トークン種別に応じ `pipe_syntax_scan` や `*_syntax_scan` を呼び、パイプの前後やリダイレクトのオペランド有無をチェック。失敗で `parse_syntax_error` がメッセージを出力。
- パースループ (`build_pipeline_from_tokens`): `init_work_context/state` 後、トークンを順次 `dispatch_parse_token` へ渡す。
  - WORD: `handle_word_token` がリダイレクト引数待ちなら `t_redir` を生成し `pending_redir_kind` を消費。通常は `argv` に `ft_xstrdup` して積み、`tok_idx_argv` に元トークン index を記録。
  - リダイレクト演算子: `handle_redirection_operator` が `pending_redir_kind` をセットし、次の WORD を待つフラグを立てる。
  - `|`: `handle_pipe_token` が現在コマンドが空でないか/リダイレクト待ちでないかを確認後、`work_command_extract` で確定しパイプラインビルダーに積む。
- 終端処理 (`finalize_pipeline_success`): リダイレクト待ちや空コマンドを拒否し、最後のコマンドをパイプラインに押し込んで `work_pipeline_build` で `t_pipeline` を生成。
- 処理フロー図（トークンからパイプラインへ）:
```mermaid
flowchart TD
    A[tokens] --> B[syntax_scan\npipe/redir checks]
    B -->|ok| C[init_work_context/state]
    B -->|ng| Z[return false\nlast_status=258]
    C --> D[dispatch_parse_token loop]
    D -->|WORD| E[handle_word_token\nargv or redir arg]
    D -->|redir op| F[handle_redirection_operator\nset pending]
    D -->|PIPE| G[handle_pipe_token\nflush current cmd]
    G --> D
    E --> D
    F --> D
    D --> H[finalize_pipeline_success\nflush last cmd]
    H -->|ok| I[work_pipeline_build -> t_pipeline]
    H -->|ng| Y[parser_cleanup_on_error]
```

## 6. 境界条件・エラー
- 先頭/末尾/連続 `|` は `parse_syntax_error` で報告され、`parse_tokens` は `false` を返し `last_status=258` に設定される。
- リダイレクト後に WORD が無い場合も同様に構文エラー。
- パイプライン構築中に `ft_xcalloc` が失敗すれば `state->ok=false` となり、呼び出し側で `last_status` が 1 に補正される。
- `pending_redir_kind` が残ったまま終端に来た場合（オペランド欠落）や空コマンド（`||` 相当）は `finalize_pipeline_success` で拒否。

## 7. リソース管理
- ビルダー中断時 `parser_cleanup_on_error` が `dispose_command_builder` と `dispose_pipeline_builder` を呼び、途中までの `argv`/`redir`/コマンド配列を解放。
- 正常時も `dispose_command_builder` がビルダーを消去し、`free` した `heredoc_quote_cache` をクリア。
- 完成した `t_pipeline` は `t_free_table` に登録され、後段 `ft_release` → `destroy_pipeline` で解放される。

## 8. todoテスト観点
- `echo a |` や `| echo` で構文エラーと `last_status=258` になること。
- `>` の直後に演算子/空白終端があるケースで構文エラーになること。
- 単一コマンドのみのとき `ncmds=1` でパイプラインが生成されること。
- `cmd <<"EOF"` のようなクォート付き delimiter で `t_redir.delim_quoted` が `true` になること。
- 引数が多い場合でも `ensure_argument_capacity` が倍増し、全引数が保持されること。
- リダイレクトが複数あるときに順番通りリストが構築されること。
- パイプ数が増えても `work_pipeline_push` が動的拡張し、全コマンドが含まれること。
- `ft_set_tokens` 登録後、構文エラー時に `ft_release` でトークンが解放されること。
- `pending_redir_kind` が残存する入力（例: `echo >`）でパーサが失敗し executor に進まないこと。
- 元トークン index (`tok_idx_argv`) が保持され、expander が正しいマスクを参照できること。

