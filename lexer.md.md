# lexer

## Sources
- include/lexer.h
- src/lexer/lexer.c
- src/lexer/scan.c
- src/lexer/handle_gen.c
- src/lexer/handle_quote.c
- src/lexer/push.c
- src/lexer/finalize.c
- src/lexer/grow.c
- src/lexer/utils.c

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
- 1 行の文字列をトークン列に分解し、各文字のクォート状態を保持した `t_lexout` を生成する。
- 対応演算子は `|`, `<`, `>`, `<<`, `>>` のみで、その他は WORD として扱うシンプルなスキャナ。
- 解析中は状態遷移（通常/シングルクォート/ダブルクォート）でクォートを除去しつつマスクを記録し、終了時に開きクォートが残っていないか検査する。

## 2. 責務 / 非責務
- 責務: 入力行のバッファリングとトークン分割、クォートマスク（`QM_NONE=0`, `QM_SQ=1`, `QM_DQ=2`）の付与、演算子トークン化、未閉クォート検出。
- 非責務: 構文検証（parser に委譲）、環境変数展開やパス解決、ヒアドキュメント本文の読込やリダイレクト解釈。

## 3. 入出力とデータ構造
- 入力: `const char *line`。
- 出力: `t_lexout`（`argv`=トークン文字列配列、`qmask`=各文字のマスク配列、`len`=文字数、`kind`=`t_tok_kind` 列挙、`count`=トークン数）。
- 内部: `t_lexer` がワークバッファ `work/mask`（元文字列とマスク）とメタ配列（トークン開始位置と長さ）を保持。状態は `t_lexer_state`（`LEX_GEN/LEX_SQ/LEX_DQ`）。
- トークン種別: `TOK_WORD`, `TOK_PIPE`, `TOK_LT`, `TOK_GT`, `TOK_DLT`, `TOK_DGT`。
- 主なフィールド/変数:
  - `t_lexer.work/mask`: 解析途中の文字とクォートマスクの連続領域。演算子もここに書き込む。
  - `t_lexer.args/masks/lens/kinds`: 各トークンの先頭ポインタ、マスクポインタ、長さ、種別。`args` は終端 NULL を含む。
  - `t_lexer.read_pos/write_pos`: 入力走査位置と書き込み先インデックス。
  - `t_lexer.token_start`: 現在のトークン開始位置（未開始は `-1`）。
  - `t_lexer.state`: 解析状態（通常/シングル/ダブル）。クォート境界で切替。
  - `t_lexout.argv/qmask/len/kind/count`: 出力トークン列。`qmask` は各文字のクォート種別を保持し、後段展開で利用。
```c
// include/lexer.h より抜粋
typedef enum e_tok_kind
{
    TOK_WORD,
    TOK_PIPE,
    TOK_LT,
    TOK_GT,
    TOK_DLT,
    TOK_DGT
}   t_tok_kind;

typedef struct s_lexout
{
    char            **argv;
    unsigned char   **qmask;
    size_t          *len;
    t_tok_kind      *kind;
    size_t          count;
}   t_lexout;

typedef struct s_lexer
{
    char            *work;
    unsigned char   *mask;
    char            **args;
    unsigned char   **masks;
    size_t          *lens;
    t_tok_kind      *kinds;
    size_t          read_pos;
    size_t          write_pos;
    size_t          args_len;
    size_t          args_cap;
    ssize_t         token_start;
    t_lexer_state   state;
}   t_lexer;
```

## 4. Public API（宣言元付き）
- `t_lexout *tokenize(const char *line);` (`include/lexer.h`)
- `void free_lexout(t_lexout *lx);` / `void lexout_free(t_lexout *o);` (`include/lexer.h`, 実装は同等の解放関数)
- 補助: `void scan_line(...)`, `void push_current_token(...)`, `void push_operator_token(...)`, `void cleanup_lexer(...)` などは内部利用。

## 5. 主要フロー
- 初期化: 入力長をもとに `t_lexer` を `init_lexer` で確保し、`grow_meta` でメタ配列を初期容量確保。
- 走査 (`scan_line`): 文字を 1 文字ずつ読み、状態に応じてハンドラを切り替え。
  - `handle_gen`: クォート開始で状態遷移。空白でトークン区切り。`|`, `<`, `>` を検知し演算子トークンをプッシュ。その他はマスク `QM_NONE` で書き込み。
  - `handle_squote`: `QM_SQ` で書き込み。`'` で状態を通常へ戻す。
  - `handle_dquote`: `QM_DQ` で書き込み。`\` の直後に `"`, `\`, `$`, `` ` `` があればエスケープして格納。`"` で通常に戻す。
  - 連続演算子 `<<`, `>>` は `handle_double_operator` が優先的に消費。
- トークンプッシュ: `push_current_token` が `token_start` から `write_pos` までを WORD として格納し、`push_operator_token` は直前トークンを確定させたうえで演算子を格納。
- 終了処理 (`finalize_lexer`): 解析完了後に未閉クォートを検査。正常なら `t_lexout` を新規確保しワークバッファ内容を複製して返す。
- 状態遷移図（クォートを含むスキャン全体）:
```mermaid
stateDiagram-v2
    [*] --> GEN
    GEN --> GEN : blank\n(push if open)
    GEN --> SQ : '\\''
    GEN --> DQ : '\"'
    GEN --> GEN : operator | word\n(store with QM_NONE)
    SQ --> SQ : any char / QM_SQ
    SQ --> GEN : '\\'' (close)
    DQ --> DQ : '\\' escapable\nor other / QM_DQ
    DQ --> GEN : '\"' (close)
```

## 6. 境界条件・エラー
- 未閉クォートで `finalize_lexer` が `minishell: lexer: unclosed quotes` を `STDERR_FILENO` へ出力し `NULL` を返す。
- 入力 `NULL` の場合 `tokenize` は `NULL` を返し、呼び出し側がステータスを設定。
- ダブルクォート内エスケープは `"`, `\`, `$`, `` ` `` のみ特別扱い。それ以外の `\` はそのまま文字として扱われる。
- 空トークン（例: ""）も長さ 0 の WORD として保持される。

## 7. リソース管理
- `ft_xmalloc/ft_xcalloc` によりメモリ確保し、`cleanup_lexer` でワークバッファ/メタ配列を解放。
- 出力 `t_lexout` は `free_lexout` または `lexout_free` で `argv/qmask/len/kind` をまとめて解放。
- `t_free_table` の `ft_release` が行末で `t_lexout` を回収するため、呼び出し側は二重解放を避ける。

## 8. todoテスト
- `|`, `<`, `>`, `<<`, `>>` の各演算子が単独/連続入力で正しく分割されること。
- 先頭・末尾の空白や複数空白でトークンが分離し、空白のみの行では `count=0` になること。
- シングルクォート内で `$VAR` が展開禁止になるよう `qmask` が `QM_SQ` になっていること。
- ダブルクォート内の `\$` や `\"` が 1 文字として格納されること。
- 未閉シングル/ダブルクォートで `NULL` が返りエラーメッセージが出ること。
- `""` や `''` のような空文字列が長さ 0 の WORD として保持されること。
- `a>>b` のように空白なしでも `>>` と `b` に分割されること。
- 入力末尾が演算子（例: `echo hi |`）の場合でもトークン列自体は生成され、後続の parser がエラーを検出できること。
- `tokenize` 失敗時に呼び出し元がステータス 1 を設定するフローが崩れないこと。
- 長大な入力でも `grow_meta` により容量拡張が行われること。

