# Lexer

## アーキテクチャ概要
- 1行を読み込み、状態遷移 (GEN/SQ/DQ) で文字列とクオートマスクを構築。
- トークンのメタ情報は `t_lexout` (argv, qmask, len, kind) にまとめ、後段が引用状態を参照できるようにする。
- 可変長バッファとメタ配列を `grow_meta` で段階的に拡張。

## 処理フロー 
```
[line] 
  ↓ scan_line (state machine)
 [GEN] --'\"'--> [DQ]
 [GEN] --'\''--> [SQ]
  ↓ tokens/masks push
  ↓ finalize_lexer
[t_lexout {argv,qmask,len,kind,count}]
```

## エラー処理 (該当コード)
```c
// src/lexer/finalize.c
if (lx->state != LEX_GEN)
{
	ft_putstr_fd("minishell: lexer: unclosed quotes\n", STDERR_FILENO);
	cleanup_lexer(lx);
	return (NULL);
}
```
- 未閉じクオートを検知すると標準エラーにメッセージを出し、NULL を返して後段処理を止める。

## モジュールの責任
- 入力行を構文上の単位に分割し、クオート有無をマスクで保持する。
- クオートを維持したままパーサへ情報を渡す（展開/ヒアドキュメント判定の前処理）。
- メモリ確保と解放 (`cleanup_lexer`/`free_lexout`) を完結させる。

## 主要構造体
- `t_lexer`: 状態機械のワークバッファ。`work/mask` が生文字列とクオート種別、`args/masks/lens/kinds` がトークン参照を保持。
- `t_lexout`: レキサーの最終出力。`argv` (文字列), `qmask` (クオートマスク), `len` (各長さ), `kind` (トークン種別), `count` (トークン数) を持ち、後段へ渡す。

### 構造体定義とフィールド
```c
typedef struct s_lexer
{
	char			*work;
	unsigned char	*mask;
	char			**args;
	unsigned char	**masks;
	size_t			*lens;
	t_tok_kind		*kinds;
	size_t			read_pos;
	size_t			write_pos;
	size_t			args_len;
	size_t			args_cap;
	ssize_t			token_start;
	t_lexer_state	state;
}	t_lexer;
```
- `work`/`mask`: 作業用の文字配列とクオート種別の並び。
- `args`/`masks`/`lens`/`kinds`: トークン開始位置へのポインタと長さ・種別。
- `read_pos`/`write_pos`: 入力読み位置と書き込み位置。
- `args_len`/`args_cap`: トークン配列の長さと容量。
- `token_start`: 現在のトークン開始インデックス (-1 は未開始)。
- `state`: 現在のレキサ状態 (GEN/SQ/DQ)。

```c
typedef struct s_lexout
{
	char			**argv;
	unsigned char	**qmask;
	size_t			*len;
	t_tok_kind		*kind;
	size_t			count;
}	t_lexout;
```
- `argv`: トークン文字列。
- `qmask`: トークンごとのクオートマスク。
- `len`: 各トークンの長さ。
- `kind`: トークン種別 (WORD/PIPE/REDIR など)。
- `count`: トークン総数。
