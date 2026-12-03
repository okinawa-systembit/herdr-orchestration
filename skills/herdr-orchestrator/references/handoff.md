# Handoff 概要

- sync: Registry の `result.status` が terminal になるまで待機して完了（`agent prompt --wait` だけに依存しない）。
- async: dispatch 確定後に復帰。完了は `result-submit` 連鎖または `resume-task`、あるいは [requester-receive.md](requester-receive.md) の待ち方で回収する。
- 配送安全: 最小 prompt + 受信側 Registry 検証（[worker-receive.md](worker-receive.md) / [requester-receive.md](requester-receive.md)）。
- 委託前のロール確認・セルフ作業禁止・曖昧時の人間確認は [../SKILL.md](../SKILL.md) に従う。

## エラー・警告で止まったときの対応

- **宛先解決・スコープ重複・ペイン変化・別プロジェクト連携のエラー**（`worker_role_not_bound`、`worker_role_scope_ambiguous`、`role_binding_outdated`、`role_target_context_changed`、`role_target_pane_closed_multiple_candidates`、`role_target_pane_not_found`、`worker_pane_closed_or_missing`、`worker_context_changed`）:
  - CLI が配送前に安全停止する。止まったら出力 JSON の候補・理由を人間に示して確認する（依頼元自身のペインへ委託先ロールを誤登録しない）。
- **Git 未初期化ディレクトリ（`git_repository_not_initialized`）**:
  - `git init` を自動で実行しない。原因と対処（対象ディレクトリで `git init` すること）を人間に報告して中断する。
- **`foreground_cwd` 不在ペインでの代用警告（`foreground_cwd_unavailable`）**:
  - 出力 JSON の `warnings` に `foreground_cwd_unavailable` が含まれた場合、人間に伝えるかどうかは状況に応じてエージェントが判断する。

## Recovery Runbook（Worker 途中停止時の復旧手順）

`handoff --mode async` 後に完了通知が返らず、Worker の利用枠切れ・クラッシュ・ペイン閉鎖等で未完了のまま滞留している場合は、以下の判断フローで終端化する（Registry JSON の直接編集や `rm` は厳禁）：

1. **残存未完了タスクの確認**:
   `herdr-orchestrator doctor` の `stale_in_progress`、`herdr-orchestrator task-list --status in_progress`（または `unknown`）、および `herdr-orchestrator task-status <task_id>` で対象タスクの状態を確認する。
2. **Worker ペイン・worktree 生存確認**:
   `herdr pane list` 等で対象 Worker ペイン（`worker.pane_id`）および `context.worktree.path` が生存しているかを確認する。
3. **分岐 A: Worker ペインが生存（同一 cwd / 同一リポジトリ維持）**:
   同一ペインで再起動・枠回復可能な場合は、その Worker ペインから `herdr-orchestrator result-submit <task_id> --result-status unavailable --summary "<中断理由>"` を提出させて正規に `failed` 終端化する。`worker_context_unverified` 等で拒否された場合は分岐 B へ進む。
4. **分岐 B: Worker ペイン喪失・worktree 削除・別用途転用等で復帰不能**:
   `herdr-orchestrator cancel-task <task_id> --reason "<中断理由>"` を実行し、`task.status = cancelled` へ安全に終端化する。

## Orchestrator が使えないときの迂回（縮退）手順

Recovery Runbook は Worker が途中停止した場合の復旧手順であり、本節は Orchestrator 自体のコマンドが使えない場合の迂回手順です。

1. **前提（黙って迂回しない）**: Orchestrator のコマンドが止まったら、まず原因（エラーコード等）を人間にチャットで報告する。人間が了承した場合に限り、Herdr 公式 CLI を使う。
2. **使うコマンド**: `herdr agent list` / `herdr agent get <pane_id>`（宛先の確認）、`herdr agent prompt <target> "<依頼文>"`（送信）、`herdr agent read <target>`（画面を読む）。
3. **細部の調べ方**: オプションや挙動の細部は Herdr のバージョンに依存するため、`herdr agent --help`、`herdr --skill`（`HERDR_ENV=1` 前提）、[https://herdr.dev/llms.txt](https://herdr.dev/llms.txt) から確認する。
4. **固有の運用方針（バージョン非依存）**:
   - **送る前に宛先を確認する**: 宛先の `pane_id` とリポジトリが正しいこと、および**宛先が `idle` / `done` であること**を `herdr agent get` で自ら確認する。`working` / `blocked` / `unknown` の場合は送らず、待つか人間に報告する。宛先と同じロールを担えそうな別のペインへ、勝手に切り替えない。
   - **結果の確認**: 結果は通常の成果物や会話（人間の仲介）で確認する。Herdr の `settled`（`idle` / `done`）はタスク完了の根拠にしない。
   - **二重送信の防止**: 送信がタイムアウトや失敗になっても、入力が送られていないとは限らない。再送の前に必ず `herdr agent read` で状態を確認する。
   - **迂回時の制約**: この迂回では、Task Registry による追跡、sync の結果待ち、`doctor` の検出、および配送前の安全確認が**効かない**。
5. **依頼先（受け取る側）の扱い**:
   - 依頼元は、依頼文の先頭に「Orchestrator 迂回依頼（task.id なし）」と明記する。
   - 依頼先は `task.id` の無い迂回依頼を [worker-receive.md](worker-receive.md) の手順の対象外として扱い、`task-status` / `result-submit` は実行しない。
   - 依頼先は作業の前に、自分のリポジトリ・作業ディレクトリが依頼文の想定と合っているかを自ら確かめ、合わない場合は作業せず人間に報告する。
