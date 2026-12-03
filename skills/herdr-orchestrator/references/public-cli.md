# Herdr Orchestrator — CLI 補足リファレンス

コマンド一覧と各引数・オプションの最新仕様は CLI 自身のヘルプを参照してください。

```bash
herdr-orchestrator --help
herdr-orchestrator <subcommand> --help
```

- インストール後リンク: `~/.local/bin/herdr-orchestrator`
- Task Registry の JSON ファイル直接編集は禁止されています。すべての更新は `herdr-orchestrator` CLI 経由で行います。
- エージェント固有の実行承認・共有デーモン対策は [agent-specific.md](agent-specific.md) を参照してください。

---

## 1. 環境変数と `HERDR_ENV=1`

- **`HERDR_ENV=1`**: `handoff` / `result-submit` / `task-status` / `task-result` / `task-list` / `role set` / `doctor` / 各種 completion・dispatch 復旧コマンドは Herdr ペイン内（`HERDR_ENV=1`）で実行します。`identity` / `role show` / `role clear` / `project` / `cleanup-registry` / `cancel-task` はセッション外からも実行できます。
- **`XDG_STATE_HOME`**: 状態ファイルの既定格納先は `${XDG_STATE_HOME:-~/.local/state}/herdr-orchestrator/`（`tasks/` は全リポジトリ共通、`roles/` はスコープ別）。
- **`HERDR_ORCHESTRATOR_REQUIRE_FOREGROUND_CWD`**: `1` に設定すると、`foreground_cwd` 不在ペインに対する `pane_cwd` 代用を拒否し、`role set` や検証で `foreground_cwd` 必須にします（未設定・空文字・`0` は既定の代用あり）。安全側の切り替えのため、`1` / `0` 以外の不正値が指定された場合は標準エラーに警告を出した上で**厳格モード**として扱います。
- **`HERDR_ORCHESTRATOR_STALE_IN_PROGRESS_SEC`**: `doctor` の `stale_in_progress` 弱い信号（経過時間超過）のしきい値秒数を上書きします（既定: 86400 秒。不正値は既定値にフォールバック）。

---

## 2. 主なエラー・警告と取るべき行動

| コード / 状態                                                                                                                                                             | 意味と取るべき行動                                                                                                                                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `worker_role_not_bound`                                                                                                                                                   | 宛先ロールが未登録。出力 JSON の `available_roles` と `herdr pane list` を人間に提示して確認する（依頼元自身のペインに誤登録しない）。                                                       |
| `worker_role_scope_ambiguous`                                                                                                                                             | ローカルとグローバルに同名ロールが重複。出力 JSON の候補（`display_summary`）を人間に提示し、`--scope local` / `global` を指定して再実行する。                                               |
| `role_binding_outdated`                                                                                                                                                   | 指紋を持たない旧形式の Role Binding。対象ペインで `herdr-orchestrator role set` を再実行するよう案内する。                                                                                   |
| `role_target_context_changed` / `role_target_pane_closed_multiple_candidates` / `role_target_pane_not_found` / `worker_pane_closed_or_missing` / `worker_context_changed` | 宛先ペインの変化や閉鎖で自動追従できない。出力 JSON の候補と理由を人間に示して確認する。                                                                                                     |
| `env_pane_cwd_mismatch`                                                                                                                                                   | ペイン引数省略時に残留 `HERDR_PANE_ID` と CWD が不一致。`herdr pane list` で自ペインを特定し `--pane <pane_id>` を明示する。                                                                 |
| `git_repository_not_initialized`                                                                                                                                          | 対象ディレクトリが Git 未初期化。`git init` は自動実行せず、原因と対処を人間に報告して中断する。                                                                                             |
| `caller_not_task_participant`                                                                                                                                             | 呼び出し元ペインがタスクの正当な参加者ではない。誤配送または環境変数残留の可能性が高いため作業せず人間に報告する（共有デーモン起因の場合は [agent-specific.md](agent-specific.md) を参照）。 |
| `registry_conflict`                                                                                                                                                       | タスクが既にキャンセル済み・終端済み・処理中などで更新競合。再試行せず `task-status <task_id>` で状態を確認して人間に報告する。                                                              |
| `foreground_cwd_unavailable` / `cwd_source=pane_cwd`                                                                                                                      | `foreground_cwd` が取得できず `pane_cwd` で代用された警告。`worker-receive` 側はこの警告だけで作業を止めない。依頼元側で人間に伝えるかは状況に応じて判断する。                               |
| `completion.status == "skipped"`                                                                                                                                          | Requester が `working` 等で完了通知がスキップされた。Worker はそのまま人間へ 1 行添えて報告する（`working` 中に `recover-completion` を呼んでも再び `skipped` になる）。                     |

---

## 3. クラッシュ・再起動後のタスク状態確認手順（`task-list`）

PC や Herdr の再起動・異常終了後に残存タスクを確認するときは、次の手順で読み取り確認します。

1. `herdr-orchestrator task-list --worktree "$(git rev-parse --show-toplevel)"` を実行する（`HERDR_ENV=1` ペイン内）。
2. `exit = 0` かつ `complete = true` で正常取得。`exit = 3` の場合は一部ファイルが破損しているため、`anomalies` を人間に報告する。
3. `truncated = true` の場合は件数上限で切り詰められているため、対象タスクが見当たらなくても不存在と断定せず、`--limit` を増やすか `--status` 等で絞り込んで再実行する。
4. 各タスクの `overview.warnings` を確認する。`inconsistent_state_combination` がある場合は `overview.state` が `closed` でも正常完了とみなさず、状態不整合として人間に報告する。`completion_skipped` は不整合ではなく、タスク自体は終端化しており完了通知だけがスキップされた状態を示す。
5. `open` / `uncertain` や警告ありのタスクは `herdr-orchestrator task-status <task_id>` で詳細を確認し、後続操作（`task-result` / `recover-completion` / `reconcile-dispatch` / `cancel-task` 等）を判断する。

---

## 4. 運用上の補足

- **`role show` の読み取り専用と `pane_missing` の扱い**: `role show` は Role Binding JSON を書き換えず、`live_status` に関わらず終了コード `0` を返します（ファイル破損時のみ `1`）。Herdr 再起動直後は一時的に `pane_missing` になりますが、保存された指紋がエージェント再起動後の新ペイン自動追従の手がかりになるため自動削除は行いません。不要になったロールは `herdr-orchestrator role clear <role>` で明示的に整理します。
- **破棄済みリポジトリの Role ファイル手動削除**: ディスクから削除したリポジトリ（または Non-Git ディレクトリ）の Role ファイルを掃除する場合は、対象スコープで CLI が実行中でないこと、および JSON 内の `targets[*].cwd` が存在しないことを確認した上で、`${XDG_STATE_HOME:-~/.local/state}/herdr-orchestrator/roles/` 配下の該当 `<repository-id>.json`（または `dir_<hash16>.json`）と `.lock` を手動削除します（`global.json` は削除しない）。
- **`result-submit` の `--result-ref` と lazy cleanup**: `--result-ref` はローカルの Task Registry に worktree 相対パス文字列を記録するのみで、ファイル内容の読み込みや外部送信は一切行いません。また `result-submit` 完了時には、完了後 30 日以上経過した古いタスクと孤立ロックを 1 日 1 回 best-effort で自動整理します（手動整理は `cleanup-registry --dry-run` / `cleanup-registry`）。
- **`doctor` の診断項目**: 環境診断に加え、古い Role Binding、stale dispatch、`stale_in_progress`（`strong` / `weak` 信号）、`skipped_completion`、`registry_cleanup`（全リポジトリ共通の蓄積状況）を読み取り専用で報告します。
