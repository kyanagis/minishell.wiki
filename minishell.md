# minishell

## アーキテクチャ概要
- 入力→Lex→Parse→Expand→Exec の直列パイプライン。各段は専用構造体を引き継ぎ、失敗時は早期に `last_status` を設定。
- 環境は起動時に `env_dup` で複製し、`t_env` リスト + `envp` 配列の二重構造で管理。
- シグナルは親と子で異なるハンドリングを設定し、リソースは `t_free_table` で一括解放する(したい)。

## 全体フローチャート (図解)
```
[readline(prompt, last_status)]
        ↓
   [Lexer] --unclosed quote--> error(1)
        ↓ t_lexout{argv,qmask,kind}
   [Parser] --syntax error--> status=258, stop
        ↓ t_pipeline{cmds,redirs}
   [Expander] --expand fail--> status=1, stop
        ↓ expanded pipeline
   [Executor]
        ├ single + builtin -> parent apply redirs -> builtin
        ├ single + external -> fork -> execve
        └ pipeline -> fork per cmd with pipe
        ↓
[wait_children/update last_status]
```

## 各モジュールとの関係・役割
- Lexer: 文字列をトークン化しクオートマスクを付与。出力は Parser の入力。
- Parser: 構文検証し `t_pipeline` を組み立て。Expander が参照する tok_idx と heredoc quoted を保持。
- Expander: 環境展開と `$?` を適用し、Executor へ渡す最終 argv/redir を生成。
- Executor: リダイレクト/ヒアドキュメントを開き、ビルトイン/外部コマンドを実行。終了ステータスを `last_status` に反映。
- Signals & Free: シグナルモードの切替と `t_free_table` による資源解放を横断的に提供。

## エラー処理と責任
- Lexer: 未閉じクオート検知でエラーメッセージを出し、NULL で終了。
- Parser: 予期せぬトークンで `syntax error ...` を出力し `last_status=258`。
- Expander: 展開失敗で false を返し、呼び出し側が `last_status=1` として停止。
- Executor: リダイレクト/パス解決失敗を 1/126/127/130 で返却。ヒアドキュメント中の SIGINT は 130 を返すよう `last_status` に記録。
- Built-ins: 引数エラー (exit の非数値、cd の chdir 失敗など) を標準エラーへ出力し、対応ステータスで終了。

## メモリ解放・管理方針
- `t_free_table` が lexer 出力と pipeline を保持し、`ft_release` で一括解放。
- 中間ビルダーは Parser の cleanup、展開失敗は Expander cleanup、実行系は redir 失敗時に fd を閉じる。
- ヒアドキュメントは収集後にチャンク/一時ファイルを必ず解放・unlink。

## 終了ステータス
- 一般エラー: `STATUS_GENERAL_ERR` (1)。
- コマンド未発見: `STATUS_CMD_NOT_FOUND` (127)。
- 実行不可 (ディレクトリ/権限なし): `STATUS_CMD_NOT_EXEC` (126)。
- SIGINT/SIGQUIT: 128 + signal (例: Ctrl-C は 130)。
- 解析エラー: 258 (syntax error)。
- `$?` とプロンプト表示は `last_status` を 0–255 に正規化して利用。

## 公式 bash との既知の差分
- プロンプトは `minishell:<last_status>` 形式（提出時に修正します）。

## 主要構造体 (全体で共有)
- `t_shell`: シェルのグローバル状態 (last_status, envp, prompt, env_list, should_exit)。
- `t_pipeline` / `t_cmd` / `t_redir`: 解析～実行で共有されるコマンド表現。
- `t_lexout`: レキサーの出力トークン集合。
- `t_free_table`: パイプラインとトークンの所有を明示し、一括解放を行う管理テーブル。

### 構造体定義とフィールド
```c
typedef struct s_shell
{
	int		last_status;
	char	**envp;
	char	*prompt;
	t_env	*env_list;
	bool	should_exit;
}	t_shell;
```
- `last_status`: 直近コマンドの終了ステータス（0–255 に正規化）。
- `envp`: execve に渡す環境配列。
- `prompt`: 動的に生成されるプロンプト文字列。
- `env_list`: 環境リスト (t_env)。
- `should_exit`: `exit` などでシェル終了を要求されたか。
