# expand

## Sources
- include/expander.h
- src/expand/expander.c
- src/expand/expand_word.c
- src/expand/expand_env.c
- src/expand/expand_buffer.c
- src/expand/expand_cleanup.c
- include/minishell.h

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
- lexer が付与したクォートマスクを参照しつつ `$` 展開を行い、パイプライン構造体内の引数/リダイレクトを更新する段階。
- 展開対象は `$?` と環境変数名（英数字と `_` のみ）。未定義変数は空文字列へ消える。フィールド分割やグロブ展開は行わない。
- ヒアドキュメントの delimiter トークン自体はスキップし、本文展開は executor 側の heredoc 読み込みで `delim_quoted` を参照して決まる。

## 2. 責務 / 非責務
- 責務: `t_pipeline` 内の `argv` とリダイレクト引数を `$` 展開する。クォート種別に応じて展開抑止を判断し、`$?` を `t_shell.last_status` から取得。
- 非責務: クォート除去は lexer で済んでおり、ここでは再解釈しない。ヒアドキュメント本文の読み取りやファイルオープンは executor が担当。

## 3. 入出力とデータ構造
- 入力: `t_shell *sh`, `const t_lexout *lexer`, `t_pipeline *pipeline`。各 `t_cmd` 内に `tok_idx_argv` があり、元トークンの `qmask/len` にアクセスする。
- 出力: 展開後の `pipeline`（引数/リダイレクト文字列が書き換わる）。失敗時は構造体は途中まで書き換わり得る。
- 作業バッファ: `t_expand_work_buf`（伸長する文字バッファ、`len/cap` 管理）。`t_expand_input` が元文字列/マスク/長さを束ねる。
- 主なフィールド/変数:
  - `t_expand_input.src/mask/len`: 展開対象文字列とクォートマスク、長さ。マスクは lexer の `qmask` を指す。
  - `t_expand_work_buf.data/len/cap`: 可変長の作業領域。`buf_append_*` が確保と追記を行う。
  - `t_cmd.argv` と `t_cmd.tok_idx_argv`: 展開前の文字列と元トークン index。展開成功後に新文字列へ差し替える。
  - `t_redir.arg/tok_idx/kind/delim_quoted`: heredoc 以外は `arg` を展開。`delim_quoted` は heredoc 本文展開可否を executor が判断するためのフラグ。
```c
// include/expander.h より抜粋
typedef struct s_expand_work_buf
{
    char    *data;
    size_t  len;
    size_t  cap;
}   t_expand_work_buf;

typedef struct s_expand_input
{
    const char          *src;
    const unsigned char *mask;
    size_t              len;
}   t_expand_input;
```

## 4. Public API（宣言元付き）
- `bool expand_pipeline(t_shell *sh, const t_lexout *lexer, t_pipeline *pipeline, t_free_table *table);` (`include/expander.h`)
- `bool expand_word(t_shell *sh, const t_expand_input *input, char **out);` (`include/expander.h`)
- 補助: `bool handle_dollar(...)`, `bool buf_append_char/str(...)`, `void init_work_buf(...)`, `void destroy_work_buf(...)`。

## 5. 主要フロー
- `expand_pipeline`: コマンド配列を走査し、`expand_cmd` で `argv` と（HEREDOC 以外の）リダイレクトを展開。失敗時は `expander_cleanup_on_error`（現在は no-op）を呼んで `false` を返す。
- `expand_argv`: 各引数に対応するトークン index から `qmask/len` を取得し、`expand_word` へ。
- `expand_redirs`: `R_IN/R_OUT/R_APPEND` の `arg` を展開。`R_HEREDOC` は読み飛ばす（本文展開は後段）。
- `expand_word`:
  - トークンが全て `QM_SQ` の場合はリテラルコピーして終了。
  - それ以外は `expand_word_loop` で 1 文字ずつ処理。`$` かつマスクが `QM_SQ` でない場合 `handle_dollar` へ。
  - `handle_dollar`: `$?` → `itoa(last_status)`, `$<name>` → `get_envp_value_len` で検索し連結。名前が空/未定義なら `$` をそのまま/空文字列にする。
  - 結果バッファが空なら空文字列を返す。
- フロー図（1 コマンド展開の流れ）:
```mermaid
flowchart LR
    A[t_cmd] --> B[argv[i] + tok_idx_argv[i]]
    B --> C[get qmask/len from lexer]
    C --> D[expand_word\n(qmask-aware)]
    D --> E[replace argv[i]]
    A --> F[redir list]
    F --> G[if kind!=HEREDOC\nexpand_word]
    G --> H[replace redir->arg]
```

## 6. 境界条件・エラー
- 未定義変数は何も挿入しないため文字が消える。`$` の直後が終端や非英数字/`_` の場合は `$` がリテラルとして残る。
- `QM_SQ` マスク部分は常に展開しない。`QM_DQ` では展開を許可。
- バッファ確保や `ft_strdup/ft_calloc` 失敗時は `false` を返し、`parse_and_execute` 側で `$?` が 1 に補正される。
- ヒアドキュメント delimiter がクォートされている場合、後段の heredoc 読み込みで展開が抑止される（ここでは何もしない）。

## 7. リソース管理
- `expand_word` は成功時に新規確保文字列を返し、元文字列を呼び出し側（`expand_argv/expand_redirs`）で `free` の上で差し替える。
- 作業バッファは失敗時 `destroy_work_buf` で解放。成功時は所有権を結果文字列に渡しバッファ構造体のみ初期化。
- 行全体の解放は上位 `t_free_table` に登録された `destroy_pipeline` が担う。

## 8. todoテスト
- `$?` が直前の `last_status` を文字列化して反映されること（例: エラー後のプロンプト表示と一致）。
- `$VAR` が存在する/しない場合の挙動（消滅または値挿入）。
- `$1` や `$-` のように名前がない場合 `$` が残ること。
- シングルクォート内の `$VAR` が展開されないこと、ダブルクォート内では展開されること。
- マスクが全て `QM_SQ` のトークンがそのまま複製されること。
- リダイレクトのパスでも展開が行われるが、`R_HEREDOC` は展開対象外であること。
- バッファ拡張が大きな出力でも失敗しないこと（多数の長い環境変数）。
- 展開後に空文字列になった引数が保持され（argv 中で空要素になる）後続 executor に渡ること。
- 連続 `$`（例: `$$USER`）で 1 つ目がリテラル、2 つ目以降が通常処理されること。
- 展開失敗時に `parse_and_execute` が `$?=1` にする経路が機能すること。

