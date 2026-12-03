# Worker 受信側

prompt だけを信頼しない。Registry を正本とする。

- ※ `task.id` の無い迂回依頼は本手順の対象外（扱いは [handoff.md（迂回手順）](handoff.md#orchestrator-が使えないときの迂回縮退手順) を参照）。

## 手順

1. 最小 Task Envelope から `task.id` を取り出す。
2. `herdr-orchestrator task-status <task.id>` を実行し JSON を読む。
3. **受信者・ロールの本人確認（`recipient_verification`）**:
   - 出力 JSON の `recipient_verification.verified == true` かつ `recipient_verification.caller_role_in_task == "worker"` であることを最初に確認する（同一ペインがローカルとグローバルで別ロールを兼任している場合でも、登録ロール群に宛先 `worker.role` が含まれていれば `verified == true` となる）。
   - **`verified == false` または `caller_role_in_task != "worker"` の場合**:
     - 誤配送またはロール再バインド後の別タスク通知であるため、**タスクの作業および `result-submit` を一切行わず、自分のチャット画面で人間に「別ロール／別タスク宛ての通知（`task.id` / 理由: `recipient_verification.reason`）を受信したため作業を停止した」旨を報告して即座に終了する**。
4. `dispatch.status` の扱い:
   - `pending` → 間隔を空けて `task-status <task.id>` を数回確かめ、`sent` / `uncertain` になったら 5 へ進む。変わらなければ作業を開始せず、人間に報告して止まる。
   - `sent` / `uncertain` → 5 へ（task / result が当該ロールの作業開始を許可するか確認）。
   - `failed` / `skipped` → 作業しない（人間へ報告）。
5. `worker.cwd`（または同一 worktree タスクでは `context.worktree.path`）が自分の環境と一致（同一 worktree 内サブディレクトリであれば親和照合）することを確認（不一致なら作業しない）。
   - `task.status == "cancelled"`（キャンセル済み）を観測した場合は作業を開始せず、人間または Requester へ報告して終了する。
6. 5 まで成功したら `task.instruction`（Registry 正本）に従って作業する。
   - `foreground_cwd` を返さないペインで実行した際の `cwd_source=pane_cwd` 警告だけを理由に作業を止めず、`recipient_verification.verified` の判定に従う。

## 結果登録

- 成果物ファイルがある場合は worktree に保存し `--result-ref` に相対パスを指定する。成果物ファイルを作らない場合は `--summary` のみで提出できる（`--result-ref` と `--summary` の少なくとも一方が必須）。
- `herdr-orchestrator result-submit <task.id> --result-status … [--result-ref …] [--summary …]`（`HERDR_ENV=1` かつ Worker ペインから実行）。
- `dispatch_not_ready`（retryable）なら**同一 payload** で間隔を空けて再試行する。
- `result-submit` が `registry_conflict`（実行中にキャンセルされた場合等）で拒否された場合は再試行せず、`task-status <task.id>` で状態を確認して人間または Requester へ報告して終了する。
- 手順 6 で作業を開始した後、エラーや入力不足などで作業を完了せずに中断すると判断した場合は、黙って終了せず理由を `--summary` に書いて提出する（成果物ファイルを worktree に残した場合は `--result-status failed --result-ref <path>`、残していない場合は `--result-status unavailable`）。手順 3〜5 で作業しないと決めた場合は対象外。
- `result-submit` 返却 JSON の `completion_chain.completion.status` が `skipped` だった場合、依頼元が `working` のうちは `recover-completion` を呼んでも再び `skipped` になるため、追加コマンドは実行せず人間への報告に「completion 通知がスキップされた（`task.id` / 理由: `completion_chain.completion.reason` / Requester に未通知）」旨を 1 行添える。
- 実行環境の安全判定（例: Cursor の Auto-review）で `result-submit` がブロックされた場合は、引数を言い換えて再試行せず、人間に承認を求める。人間が `--result-ref` を使わないよう指示した場合に限り、`--summary` 単独（成果物の worktree 相対パスを含める）で提出してよい。
