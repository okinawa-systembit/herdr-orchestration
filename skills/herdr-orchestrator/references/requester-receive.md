# Requester 受信側（completion・非同期の待ち方）

`resume_requester` の prompt も handoff と同型の最小 Envelope のみ。メッセージ本文を正本にしない。

## 完了通知を受けたときの手順

1. prompt から `task.id` を取得する。
2. `herdr-orchestrator task-status <task.id>` と `task-result <task.id>` で Registry を読む。
3. **受信者・ロールの本人確認（`recipient_verification`）**:
   - 出力 JSON の `recipient_verification.verified == true` かつ `recipient_verification.caller_role_in_task == "requester"` であることを確認する。
   - **`verified == false` または `caller_role_in_task != "requester"` の場合**: 誤配送または別タスクの完了通知であるため、**後続 workflow を一切開始せず、自分のチャット画面で人間に「別タスク／別ロール宛ての完了通知（`task.id` / 理由: `recipient_verification.reason`）を受信したため停止した」旨を報告して即座に終了する**。
4. `result.status` が terminal（`succeeded` / `failed` / `unavailable`）であることを確認する。
5. 4 まで成功したら後続作業を開始する。既に回収・処理済みのタスクについて後から完了通知を受けた場合は、後続作業を再実行せず処理済みである旨を報告して終える。

## 非同期の依頼の待ち方と回収

`--mode async` で 1 件または複数件（1:N）の依頼を出した後は、次の方針で待機・回収する。なお、依頼元が `working` のうちは `recover-completion` を実行しても再び `skipped` になる（回復実行は人間または第三者が依頼元の `idle` / `done` を確認してから行う。依頼元自身は `task-result` で直接回収すればよい）。

1. **待つときは応答を終える**: 前面で待つと Herdr から `working` に見えて、完了通知は送られない（`skipped`）。
2. **バックグラウンド待機が可能な場合**: バックグラウンドで待てて、待機中に `idle` / `done` に見えるなら、自分が出した `task.id` に限って間隔を空けて `herdr-orchestrator task-status <task.id>` を確かめてよい（`task-list` の全体走査はしない）。待てるかはセッションの最初に一度試し、そのセッションの間だけ覚える。
3. **依頼先が `idle` / `done` なのに結果が未提出のとき**: ペインを読む（依頼先がさらに別の担当に依頼して待っている場合もある）。届いていなければ `herdr-orchestrator cancel-task <task.id> --reason "<理由>"` で終わらせてから配送し直す。

### 終端の判断（`task-status` の結果）

`result.status` を基準に判断する（1:N で複数件を回収する場合も各 `task.id` ごとに同じ基準で評価する）：

| 観測された状態（`task-status`）                                                              | 扱い・対応                                                                                                                     |
| -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `result.status ∈ {succeeded, failed, unavailable}`                                           | **終端**。`completion.status` が `skipped` でも `sent` でも同じ扱いで、`herdr-orchestrator task-result <task.id>` で回収する。 |
| `task.status = cancelled`                                                                    | **終端（結果なし）**。まとめの報告に「キャンセル済み」と記載する。                                                             |
| `task.status = unknown`、または `dispatch.status = uncertain` かつ `result.status = pending` | **即時報告**。自分で再送や `reset-completion` を行わず、即時に人間へ報告する。                                                 |
| `task.status = in_progress` かつ `result.status = pending`                                   | **待機継続**（必要に応じて `doctor` の `stale_in_progress` や依頼先ペインの状態を確認する）。                                  |

- ※ Orchestrator のコマンド自体が使えない場合は [handoff.md（迂回手順）](handoff.md#orchestrator-が使えないときの迂回縮退手順) を参照。
