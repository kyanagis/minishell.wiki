# executor

## Sources
- include/executor.h
- include/exec_heredoc_internal.h
- src/executor/executor.c
- src/executor/exec_single.c
- src/executor/exec_pipeline.c
- src/executor/exec_pipeline_runner.c
- src/executor/exec_child.c
- src/executor/exec_cmd.c
- src/executor/exec_path.c
- src/executor/exec_redir.c
- src/executor/exec_fd_utils.c
- src/executor/exec_wait.c
- src/executor/exec_error.c
- src/executor/exec_env.c
- src/executor/exec_env_init.c
- src/executor/exec_heredoc.c
- src/executor/exec_heredoc_chunks.c
- src/executor/exec_heredoc_write.c
- src/executor/exec_heredoc_tempfile.c
- src/executor/exec_builtin_check.c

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
- parser から受け取った線形パイプラインを実プロセスへ展開し、リダイレクト/ヒアドキュメント/パイプを設定して外部コマンド（と存在するが対象外の builtin）を実行する層。
- PATH 検索やアクセスチェックを行い、見つからない/実行不可を `127/126` などのステータスで返す。終了コードは `execute_commands` を経由して `t_shell.last_status` に反映される。
- ヒアドキュメントは実行直前に読み込み、サイズ閾値でパイプまたは一時ファイルに分岐し、delimiter のクォート有無で展開を切り替える。

## 2. 責務 / 非責務
- 責務: パイプラインの fork/exec オーケストレーション、`dup2`/`close` による FD 配線、リダイレクト・heredoc オープン、PATH 解決、`waitpid` による終了コード集約、シグナル設定（子はデフォルト、親は待機中 ignore）。
- 非責務: lexer/parser/expander のロジック、各 builtin の仕様詳細（`exec_builtin` 呼び出しはあるが挙動は対象外）、プロンプトや入力取得。

## 3. 入出力とデータ構造
- 入力: `t_shell *sh`（`envp/env_list/last_status`）、`t_pipeline *pl`（`ncmds` と `t_cmd*` 配列）。`t_cmd` は `argv/argc/tok_idx_argv/redirs` を持つ。`t_redir` は `kind`（`R_IN/R_OUT/R_HEREDOC/R_APPEND`）, `arg`, `delim_quoted`, `tok_idx`, `next`。
- 出力: 各実行の終了ステータス（成功 0 / エラーコード）を返し、`execute_commands` が `last_status` に格納。
- 追加構造: `t_fd_target`（`in_fd/out_fd` が最終的に `dup2` される対象）。heredoc では `t_hd_chunk` リストと合計長が一時保持される。
- 定数: `STATUS_CMD_NOT_FOUND=127`, `STATUS_CMD_NOT_EXEC=126`, `STATUS_GENERAL_ERR=1`, `HEREDOC_PROMPT="> "`, `HEREDOC_TMP_THRESHOLD=4096` など。
- 主なフィールド/変数:
  - `t_fd_target.in_fd/out_fd`: コマンド実行時に標準入出力へ `dup2` される FD。デフォルトは `STDIN_FILENO/STDOUT_FILENO`。
  - `t_hd_chunk.data/len/next`: heredoc 行を保持する連結リスト要素。`len` は改行込み。
  - `t_chunk_state`（collect 中のみ）: `head/tail` への二重ポインタと `total_len` 参照。リスト構築に使う。
  - `pid_t *pids`: パイプラインの各子 PID を保持し、最後の PID が `wait_children` で終了コード採用対象となる。
  - `prev_read/pipefd[2]`: パイプライン走行時の前段読み取り FD と新規パイプの FD ペア。
  - 環境: `t_shell.env_list` は `ensure_env_list` で初期化され、`sync_envp` が `env_list` から `envp` を再構築する。
```c
// include/executor.h & exec_heredoc_internal.h より抜粋
typedef struct s_fd_target
{
    int in_fd;
    int out_fd;
}   t_fd_target;

typedef struct s_hd_chunk
{
    char                *data;
    size_t              len;
    struct s_hd_chunk   *next;
}   t_hd_chunk;
```

## 4. Public API（宣言元付き）
- `int execute_commands(t_shell *sh, t_pipeline *pl);` (`include/executor.h`)
- `int execute_single(t_shell *sh, t_cmd *cmd);`, `int execute_pipeline(t_shell *sh, t_pipeline *pl);`, `void execute_child(...);`, `ssize_t run_pipeline(...);`
- `int execute_external(t_shell *sh, char **argv);`, `char *resolve_path(t_shell *sh, const char *cmd, int *err_code);`
- `void init_fd_target(...)`, `int apply_fd_target(...)`, `void close_fd_target(...)`, `int prepare_redirections(...)`, `int open_heredoc(...)` (`include/executor.h`)
- `int wait_children(pid_t *pids, size_t count);`, `int status_from_wait(int status);`
- `int print_error(...)`, `int simple_error(...)`, `void cmd_not_found(const char *cmd);`, `bool is_builtin(const char *name);`
- 環境: `bool ensure_env_list(t_shell *sh);`, `bool sync_envp(t_shell *sh);`

## 5. 主要フロー
- エントリ: `execute_commands` が最初に `ensure_env_list` で `env_list` を 1 度だけ構築し、パイプライン長に応じて `execute_single` または `execute_pipeline` を呼ぶ。
- 単一コマンド:
  - `argv` が空ならリダイレクトだけ `prepare_redirections` → `close_fd_target` を行い終了。
  - builtin 判定（`is_builtin`）し、親で実行する場合は `dup` で `STDIN/STDOUT` を退避 → `prepare_redirections` → `apply_fd_target` → `exec_builtin` → 退避 FD を `dup2` で戻す。終了後 `sync_envp` で `env_list` を `envp` へ反映。
  - 外部 or パイプライン実行と同じ扱いにする場合は `fork_external_single`: `fork` → 子で `execute_child`、親で `wait_children`。
- パイプライン:
  - `run_pipeline` がコマンド数分ループし、必要なら `pipe` を生成。`prev_read` は直前パイプの read 側、`pipefd` は今回のパイプ。
  - `fork` し子 PID を `pids` に保存。子で `execute_child`。親は `close_parent_fds` で `prev_read`（既に次段へ接続済み）とパイプ書き込み側を閉じ、パイプ読み側を次段の `prev_read` として保持。
  - 親側は全 PID を収集後 `wait_children`。戻り値は最後のコマンドの終了ステータス。
- 子プロセス (`execute_child`):
  - `set_default_signals` で `SIGINT/SIGQUIT` をデフォルトに戻す。
  - `t_fd_target` を初期化し、`prev_read` があれば `in_fd` に、パイプ書き込みがあれば `out_fd` にセット。
  - `prepare_redirections` がリダイレクト/ヒアドキュメントを開き、失敗時はそのステータスで `exit`。
  - `apply_fd_target` で `dup2`。`close_child_fds` が未使用 FD を閉じたうえで `exec_builtin` を試み、`NOT_BUILTIN` であれば `execute_external` へ。
- PATH 解決 (`resolve_path`):
  - `cmd` に `/` が含まれる場合はそのまま存在/実行可否を `stat/access` でチェック。存在しなければ `127`、ディレクトリ/非実行なら `126` をエラーコードに設定。
  - パスが含まれない場合は `PATH` 環境変数を `:` で分割し、各ディレクトリ + `/cmd` をチェックして最初に実行可能なパスを返す。見つからなければ `NULL`（エラーコードは見つからなかった/非実行だった最後の理由）。
- リダイレクト:
  - `prepare_redirections` がリスト順に開く。`R_IN` は `O_RDONLY`、`R_OUT` は `O_WRONLY|O_CREAT|O_TRUNC`、`R_APPEND` は `O_WRONLY|O_CREAT|O_APPEND`。
  - 同方向に複数ある場合、直前までの FD を閉じて最後の指定を優先。
  - `R_HEREDOC` は `open_heredoc` で読み取り FD を取得。失敗時に `last_status==130` なら 130 を返し、それ以外は一般エラー。
- FD クローズ整理（パイプライン時）:
  - 親: fork 後に `prev_read` を閉じ、書き込み側 `pipefd[1]` を閉じる。読み側 `pipefd[0]` を次の `prev_read` として保持（最後のコマンドでは `-1`）。
  - 子: 使わない `prev_read`/`pipefd[0]`/`pipefd[1]` を閉じ、`tgt->in_fd/out_fd` が標準と異なれば閉じる。
- パイプライン接続図（3 コマンド例）:
```mermaid
flowchart LR
    classDef pipe fill:#eef,stroke:#66c

    subgraph parent["parent process"]
        P0["pipe0"]:::pipe
        P1["pipe1"]:::pipe
    end

    C1["cmd0 child"] -->|"stdout dup2 -> pipe0 write end (fd=1)"| P0
    P0 -->|"pipe0 read end (fd=0)"| C2["cmd1 child"]

    C2 -->|"stdout dup2 -> pipe1 write end (fd=1)"| P1
    P1 -->|"pipe1 read end (fd=0)"| C3["cmd2 child"]
```
- heredoc 処理フロー:
```mermaid
flowchart TD
    A["prepare_redirections<br/>redir kind = HEREDOC"]
      --> B["collect_chunks<br/>readline(&quot;&gt; &quot;)"]

    B -->|"EOF before delimiter"| C["set last_status = 130?<br/>and/or warning"]
    B -->|"delimiter matched"| D{"total_len >= 4096?"}

    D -->|"Yes"| E["open_temp_file<br/>write_chunks<br/>open for read<br/>unlink"]
    D -->|"No"|  F["pipe()<br/>write_chunks<br/>return read end"]

    E --> G["store as tgt.in_fd"]
    F --> G
```

## 6. 境界条件・エラー
- コマンド未指定: `execute_single` ではリダイレクトのみ処理し終了ステータスはリダイレクト結果（成功なら 0）。
- `fork` 失敗: `execute_single`/`run_pipeline` は `STATUS_GENERAL_ERR(1)` を返す。
- `execve` 失敗: `execute_external` が `STATUS_CMD_NOT_EXEC(126)` を返し、`print_error` でメッセージを出力。
- PATH 未設定/空: `resolve_path` は `NULL` を返し `cmd_not_found` を出力、`127` を返す。
- ヒアドキュメント読み込み中に `Ctrl-C` で `g_sig==SIGINT` のまま `readline` が `NULL` を返すと、`sh->last_status=130` を設定して失敗扱い。パイプライン子プロセスでは `set_default_signals` のため SIGINT により子が終了する（親の `wait_children` が 128+SIGINT を返す）。
- ヒアドキュメント EOF 前到達: delimiter 未一致で EOF になると警告を STDERR に出しつつ成功扱いで続行。
- `wait_children` は最後の PID の終了コードのみ返し、`SIGINT` なら改行、`SIGQUIT` なら "Quit (core dumped)" を出力する。

## 7. リソース管理
- `t_fd_target` は `init_fd_target` で初期化し、`close_fd_target` が標準以外の FD を閉じて再初期化する。
- リダイレクト開放: `prepare_redirections` が失敗するとそれまでに開いた FD を `close_fd_target` でクリーンアップ。
- PATH 解決で確保した文字列は `execve` 成功時にプロセスが置き換わるが、エラー時は `free` される。
- heredoc: 行ごとに `t_hd_chunk` を確保し、`write_chunks` 完了後に `free_chunks` で解放。大きさが閾値以上なら一時ファイルを `open_temp_file` で作成→書込→`unlink`。
- 親は `wait_children` 中に `set_ignore_signals` でシグナルを無視し、終了後 `init_signals` で readline 用ハンドラを戻す。

## 8. todoテスト
- 存在しないコマンドで `command not found` が表示され、終了コードが 127 になること。
- 実行権限のないファイル/ディレクトリ指定で 126 と "Permission denied"（またはディレクトリ扱い）が返ること。
- 1 コマンド + 入出力リダイレクトの組合せで最後に指定したリダイレクトが優先されること。
- 2 段以上のパイプで FD が正しく閉じられ、`lsof`/`valgrind` でパイプリークが無いこと。
- ヒアドキュメントが 4096 バイト未満でパイプ経由、それ以上で一時ファイル経由になること。
- ヒアドキュメント delimiter がクォートされたときに本文展開が行われないこと、非クォートでは `$VAR` が展開されること。
- ヒアドキュメント中の `Ctrl-C` でステータス 130（親実装時）または 128+SIGINT（子実装時）が反映されることと、その後のパイプラインが適切に中断されること。
- PATH が未設定の環境で直接パス指定は動くが、コマンド名だけでは 127 になること。
- パイプラインに builtin を含めた場合でも（詳細は対象外）プロセスが生成され、`wait_children` が最後の終了コードを返すこと。
- `exec_builtin` で親実行した後に `sync_envp` が呼ばれ、環境配列が更新されること。

