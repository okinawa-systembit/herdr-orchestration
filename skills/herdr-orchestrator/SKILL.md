---
name: herdr-orchestration
description: >-
  Central Herdr orchestration Skill (Task Registry, role routing, handoff).
  Use when the user instructs to delegate, hand off, or request tasks to other roles/panes via Herdr
  (e.g., 「herdr経由」「herdrで」「ハーダーで」「herdrオーケストラ経由で」
  「レビュー依頼をして」「〜に依頼して」「〜に頼んで」「委託して」)
  or instructs role configuration / scope modification
  (e.g., 「ロールを設定して」「ロールに設定して」「ロールを割り当てて」「グローバルに変更して」「ロールを解除して」).
  IMPORTANT: When the user asks to "依頼して" (request/delegate to another role), DO NOT perform
  the task (such as code review or investigation) yourself in the current pane;
  always hand it off to the target role via herdr-orchestrator.
  NOTE: If the user explicitly asks for official Herdr commands/behavior
  (e.g., 「herdr公式で」「公式Herdrで」), DO NOT use this skill; instead read the
  official Herdr skill installed globally (e.g., ~/.agents/skills/herdr/SKILL.md).
  If the user specifically asks for the official documentation (e.g., 「公式ドキュメントで」
  「herdrのドキュメントで」), also read the official documentation at https://herdr.dev/llms.txt.
---

# herdr-orchestration（中央 Skill）

リポジトリ: [https://github.com/okinawa-systembit/herdr-orchestration](https://github.com/okinawa-systembit/herdr-orchestration)

## Agent の原則

- **発動条件とセルフ作業の禁止**:
  - ユーザーから「herdr経由」「herdrで」「ハーダーで」「herdrオーケストラ経由で」が指定された場合、または登録ロール宛てに「レビュー依頼をして」「〜に依頼して」「〜に頼んで」「委託して」と指示された場合は本スキルを発動する。
  - **他者への委託（「依頼をして」等）を指示された場合、現在の自ペインでその作業（コードレビューや調査・実装など）を直接セルフ実行してはならない**。必ず `herdr-orchestrator handoff` を使って対象ロールへ委託する。
  - ロール設定・スコープ変更・解除を指示された場合も本スキルを発動する。
- **宛先ロールの照合と曖昧時の人間確認**:
  - `handoff` の前に `herdr-orchestrator role show` で登録ロール一覧を確認し、ユーザーの指示語に最も意味の合う登録ロール名を完全一致で `--to <role>` に指定する。
  - 完全一致がなく、意味的に合致する候補が 0 件または 2 件以上ある場合は独断で送らず、`role show` の一覧を人間に示して確認する。
  - `worker_role_not_bound` や `role_binding_outdated` で止まった場合、委託先ロールを依頼元自身のペインに誤登録してはならない。`available_roles` と `herdr pane list` を人間に示して対象ペインを確認する。
- **ロール設定・スコープ変更**:
  - 環境変数残留による誤登録を防ぐため、`role set` では自分のペインを推測せず、`herdr pane list` で自ペインを特定して `--pane <pane_id>` を明示する（特定できない場合は人間に確認する）。
  - 人間向けラベル（`--label`）の指定やスコープ変更手順の詳細は [references/roles.md](references/roles.md) を参照する。
- **公式 Herdr / 公式ドキュメント指定時の切り替え**:
  - 「herdr公式で」「公式Herdrで」など「公式」が明示された場合は、本 CLI は使わずグローバルの公式 **herdr** Skill（`~/.agents/skills/herdr/SKILL.md` 等）に従って raw の Herdr 操作を行う。
  - 「公式ドキュメントで」「herdrのドキュメントで」と指定された場合は [https://herdr.dev/llms.txt](https://herdr.dev/llms.txt) も参照する。
- **CLI 経由の厳守**:
  - Herdr 操作は **herdr** 公式 Skill の意味論に従う。
  - Task Registry の更新は **`herdr-orchestrator` public CLI** 経由のみ（JSON ファイルの直接編集禁止）。
  - `HERDR_ENV=1` のペイン外では handoff 等を実行しない。

## Public CLI とリファレンス

コマンド一覧と引数は `herdr-orchestrator --help` / `herdr-orchestrator <subcommand> --help` を参照。

- CLI の補足（エラーコード・環境変数・クラッシュ後の確認手順）: [references/public-cli.md](references/public-cli.md)
- ロール設定・Role Binding・プロジェクトカタログ: [references/roles.md](references/roles.md)
- Handoff・復旧・迂回手順: [references/handoff.md](references/handoff.md)
- エージェント固有の実行承認・共有デーモン対策: [references/agent-specific.md](references/agent-specific.md)
- 導入・前提: [references/adoption.md](references/adoption.md) / 配布インストール・更新: [references/distribution-install.md](references/distribution-install.md)

## 責務境界

| 層                         | 担当                                                                                |
| -------------------------- | ----------------------------------------------------------------------------------- |
| 中央 `herdr-orchestration` | role 命名、handoff、Registry、public CLI、dispatch/completion 復旧                  |
| herdr 公式 Skill           | pane / agent / prompt の意味論                                                      |
| repository Skill           | Review Scope・成果物形式・[worker/requester 受信手順](references/worker-receive.md) |

受信側必須手順（複製せずリンク）:

- Worker: [references/worker-receive.md](references/worker-receive.md)
- Requester（completion 後・非同期の待ち方）: [references/requester-receive.md](references/requester-receive.md)
