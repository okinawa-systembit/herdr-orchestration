---
name: repo-workflow
description: >-
  Repository-side Herdr Orchestrator workflow and common entry point for all
  agent tasks in this repo: role workflows for 設計担当 (design / 設計依頼 / 設計書)
  and 実装担当 (implementation / 実装依頼), Bot PR creation (review-sync.sh pr-create /
  PR作成), inter-agent discussion (相談), sync/async handoff, worker Registry
  verification (§11.4), result-submit, task-result readback, GitHub write rules,
  and Issue vs PR guidelines.
---

# Herdr Orchestrator — repository workflow（本リポジトリ共通入口）

中央 Skill: [skills/herdr-orchestrator/SKILL.md](../../../skills/herdr-orchestrator/SKILL.md)

本スキルは、このリポジトリで各ロール（`メイン`、`設計担当`、`実装担当`、`レビュワー`）がタスクを実行する際の**共通入口**である。個別の専門手順は [repo-review](../repo-review/SKILL.md)、[review-finding](../review-finding/SKILL.md)、[review-skill-audit](../review-skill-audit/SKILL.md)、[design-doc-markdown-format](../design-doc-markdown-format/SKILL.md) へリンクする。

---

## 1. 前提（環境と同一 worktree 直列運用ルール）

- `HERDR_ENV=1` の Agent pane からのみ Orchestrator CLI を実行する。
- Herdr 操作の意味論は **herdr** 公式 Skill に従う（CLI 説明をここに複製しない）。
- Registry 更新は **herdr-orchestrator** public CLI のみ。
- 実行前に中央 Skill を **`~/.agents/skills/herdr-orchestration`** へ install 済みであること（開発: `npm run install:orchestrator-dev`）。CLI は **`herdr-orchestrator`**（`~/.local/bin` → install 先 scripts）。

```bash
herdr-orchestrator --help
```

- **同一 worktree 直列運用（案 B）**:
  - 本リポジトリでは、`result-submit --result-ref`（Requester worktree 基準での成果物存在検査）および `scripts/repo-review-helper`（単一 worktree 固定状態）との整合性を保つため、全ロールが同一の Git worktree を共有する。
  - **ブランチを切り替える作業は同時に 1 つだけ**とし、`メイン` が直列にスケジュール管理する。
    - **ブランチを切り替える作業（直列）**: `設計担当` の設計ブランチ作業、`実装担当` の実装ブランチ作業（※ `レビュワー` は `review-sync.sh` の `--pr` オプションにより `main` に留まったまま作業するためブランチ switch は行わない）。
    - **作業ツリーを変更しない作業（並行可）**: `git archive` 等でスクラッチ展開して検証するローカルレビュー（RV）、およびエージェント間相談（[#discussion](#discussion)）。
  - **返却時の clean & `main` 復帰義務**: 各ロールは、ブランチを切り替える作業を終えたら、`result-submit`（または完了報告）を実行する直前に必ず **`git switch main`** を実行し、`git status` が空（clean）であることを確認してからタスクを返却する（未コミット差分のままレビューを依頼する特例時を除く）。

---

## 2. 共通手順（全ロール共通）

<a id="worker-receive"></a>

### 2.1 タスク受信確認（Worker: §11.4）

[worker-receive.md](../../../skills/herdr-orchestrator/references/worker-receive.md)（[設計 §11.4](../../../docs/herdr-orchestrator/06-results-and-workflows.md#sec-11-4)）に従う（prompt 単体を信頼せず Registry を正本とする）。

1. `herdr-orchestrator task-status <task.id>` を実行する。
2. `recipient_verification.verified == true` かつ `recipient_verification.caller_role_in_task == "worker"`、`dispatch.status`（`sent` / `uncertain`）、および `worker.cwd` 一致を確認してから作業を開始する（不一致時は作業せず人間に報告して停止）。

### 2.2 ブランチの作成（毎回 `main` から新規作成）

ブランチを伴う作業を開始する際は、`git status` が空（clean）であることを確認した上で、**毎回必ず `main` から新しいブランチを作成する（PR がマージされた古いブランチの再利用・追加 push は厳禁）**：

```bash
git switch main && git pull --ff-only
git switch -c <新しいブランチ名>
```

- ※ `git pull` が失敗した場合（SSH 認証エラー等を含む）は、先に進まず人間に報告する。
- ブランチ命名例:
  - 設計タスク: `issue-<N>-<topic>-design`
  - 実装タスク: `issue-<N>-<topic>-impl`
  - 文書・単発タスク: `issue-<N>-<topic>`

- **ブランチ作業中のローカルコミット一意化（C-15）**:
  - レビュー記録の `target_commit` SHA を一意に追跡可能とするため、ローカルレビューを依頼する前に必ずコミット（作業中であれば WIP コミット可）を作成する。未コミット差分でのレビュー依頼は例外的な場面に限定する。

<a id="pr-create"></a>

### 2.3 Pull Request の作成（正本: Bot アカウント必須）

エージェントが PR を作成する際は、設計 PR・実装 PR を問わず例外なく **`bash scripts/review-sync.sh pr-create`**（GitHub App Bot 認証ラッパー）を使用する。**個人の `gh pr create` を直接実行することは厳禁**とする。

- **理由**: PR 作成者を `<app-slug>[bot]` とすることで個人アカウントの自 PR 制限（GitHub API 422 エラー）を回避し、人間の開発者が自アカウントで公式 Approve を行えるようにするため（詳細は [GitHub App 運用規約 §4.1](../../../docs/reviews/GITHUB_APP_AND_REVIEW_POLICY.md) 参照）。
- **実行手順（必ず作業ブランチ上で push した直後、`git switch main` に戻る前に実行する）**:
  - PR 本文は、各エージェントの標準的なファイル操作機能で一時ファイル（例: `.input/tmp/pr-body.md`）に用意して `--body-file` で渡す（シェルのクォートや改行・バッククォート解釈の事故を防ぐため推奨。短い本文であれば `--body "..."` でもよい）：

```bash
git push -u origin <作業ブランチ名>

bash scripts/review-sync.sh pr-create \
  --title "<type>(<scope>): <変更要約>" \
  --body-file .input/tmp/pr-body.md
rm -f .input/tmp/pr-body.md
```

- ※ `git push` が失敗した場合（SSH 認証エラー等を含む）は、先に進まず人間に報告する。
- PR 作成後、`gh pr checks` で CI の通過を確認し、ローカルレビュー（`repo-review`）で GO を得たコミット SHA と PR の HEAD SHA が一致していることを確認してから、`git switch main` で作業ツリーを `main` に戻す。
  - ※ **GO 後の追加コミットの例外（D-1 PR 番号反映）**: ローカルレビュー GO 後に許容される追加コミットは、D-1 における設計書ヘッダーへの PR 番号反映（ステータス行の `PR #NN` 更新）のみとし、その差分は PR 最終判定コメント時にレビュワーへ伝える（それ以外の変更が入った場合は再度ローカルレビューを受ける）。

### 2.4 完了報告（Worker: `result-submit`）と結果確認（Requester: `task-result`）

- **Worker（`result-submit`）**:
  - `git switch main` 済みかつ `git status` が clean であることを確認した上で結果を提出する：
    ```bash
    herdr-orchestrator result-submit <task.id> \
      --result-status succeeded \
      [--result-ref <リポジトリ内相対パス>] \
      --summary "<200字以内の要約（PR番号・ローカルレビューRV番号等）>"
    ```
  - `--result-ref` には URL を指定できないため、リポジトリ内の相対パス（実装依頼書下書きや相談回答ファイル等）を指定するか、該当ファイルがない場合は `--summary` のみで提出する。
- **Requester（completion 後: [§11.4](../../../docs/herdr-orchestrator/06-results-and-workflows.md#sec-11-4) / [§9.12](../../../docs/herdr-orchestrator/05-completion-and-recovery.md#sec-9-12)）**:
  - [requester-receive.md](../../../skills/herdr-orchestrator/references/requester-receive.md) に従い、`herdr-orchestrator task-status <task.id>` / `task-result <task.id>` で result が terminal（`succeeded` / `failed`）になったことを確認してから次作業を開始する。
  - **非同期依頼の待ち方と定期確認（推奨・エージェント判断）**:
    - 待つときは応答を終えて待つ（前面で待ち続けたりサブエージェントに待たせたりすると、Herdr から `working` に見えて完了通知が届かない）。
    - バックグラウンドで待てて待機中に `idle` / `done` に見えるかはエージェントや Herdr の更新で変わり得るため、そのセッションで最初に非同期依頼を出すときに一度試し、結果はそのセッションの間だけ覚えて使う（新しいセッションではまた試す）。
    - バックグラウンドで待てる場合は、結果が出るまで一定間隔（目安 10 分）で `herdr-orchestrator task-status <task.id>` を確認する。結果が出ていれば通知が来ていなくても処理し、依頼先が `idle` / `done` なのに未提出ならペインを確認して、届いていなければ `cancel-task` して配送し直す。待てない場合はこれまでどおり通知を待つ。

---

<a id="requester-main"></a>

## 3. Requester（メイン）: タスクの統括・依頼

1. **依頼前の作業ツリー確認**:
   - ブランチを使うタスク（設計・実装）を依頼する前に、`git status` が空であり現在のブランチが `main` であること、および他のロールがブランチ作業中でないことを確認する。
2. **handoff モードとロール確認**:
   - 実行前に `herdr-orchestrator role show` で登録ロール名を確認し、`--to <role>`（または `--worker-role <role>`）に指定する。
   - **設計・実装の依頼**: 所要時間が既定の sync 待機時間（1800 秒 / 30 分）を超えうるため、`--mode async` を基本とする。
   - **ローカルレビュー（[repo-review](../repo-review/SKILL.md)、レビュースキル自体の改修検証時は [review-skill-audit](../review-skill-audit/SKILL.md)）・相談（[#discussion](#discussion)）**: `--mode sync` を使用する。
   - **1:N の相談・ローカルレビュー（複数依頼先への同時配送）**: 1:N の場合に限り `--mode async` で全件配送し、回収は [requester-receive.md（1:N 非同期回収手順）](../../../skills/herdr-orchestrator/references/requester-receive.md#1n-非同期回収手順限定例外) に従う（1:1 は `--mode sync` を維持）。
   - ※ CLI が `git_repository_not_initialized` を返した場合は、自動で `git init` せず [handoff.md](../../../skills/herdr-orchestrator/references/handoff.md) のテンプレートに従いチャットで人間に報告する。
   - ※ Orchestrator のコマンド自体が使えない場合は、まず原因を人間に報告し、了承を得た場合に限り [handoff.md（迂回手順）](../../../skills/herdr-orchestrator/references/handoff.md#orchestrator-が使えないときの迂回縮退手順) に従う。
3. **設計から実装への引き継ぎ（ブランチ積み重ね防止）と PR 最終判定依頼**:
   - PR（設計 PR または実装 PR）が作成された後、PR 上に最終判定コメントを記録する場合は、他のロールがブランチ作業中でない（作業ツリーが `main` で clean である）ことを確認してから `レビュワー` に最終判定コメント投稿を依頼する。
   - `設計担当` から返却された実装依頼書の下書き（`.input/inbox/implementation-request-issue-<N>.md`）を確認する。
   - **原則として、設計 PR が人間によって `main` にマージされたことを確認してから**、`実装担当` へ `handoff` する（未マージの設計ブランチの上に実装ブランチを積み重ねない）。特例でマージ前に並行着手させる場合は、依頼書に「設計ブランチから切り、設計 PR マージ後に `main` へ rebase すること」を明記する。
   - 実装 PR がマージされた後も、`result-submit --result-ref` の参照整合性（`artifact_missing` 防止）を保つため、実装依頼書ファイルは即削除せず保持する（30日保持期間およびクリーンアップ基準は [Phase 2 設計書](../../../docs/reviews/REVIEW_SKILL_PHASE2_DESIGN.md) を参照）。
4. **相談結果の正本化**:
   - エージェント間相談（[#discussion](#discussion)）で合意・決定した内容は、必ず GitHub Issue または設計書へ転記して正本化する。相談・回答ファイルは `result.ref` の参照整合性を保つため即削除せず保持する（保持期間は [Phase 2 設計書](../../../docs/reviews/REVIEW_SKILL_PHASE2_DESIGN.md) を参照）。

---

<a id="worker-designer"></a>

## 4. Worker（設計担当）: 設計タスクを受けたとき

- **責務範囲**: Issue 要件の整理、設計書執筆・改定、CLI 仕様（`public-cli.md`）、テスト計画（`CW-xx` 等の ID と期待値）の策定、PR 前ローカル設計レビュー対応、Bot での設計 PR 作成、および実装依頼書の下書き作成までを担当する。**設計担当から実装担当へ直接 `handoff` は行わず、メインへ結果を返す**。

### 手順

1. **受信確認とブランチ作成**:
   - 共通手順（2.1・2.2）に従い、`main` から `issue-<N>-<topic>-design` を新規作成する。
2. **設計書の作成・改定とステータス管理**:
   - [AGENTS.md](../../../AGENTS.md) の「文書の編集ルール」（章番号・`sec-N` アンカー維持、目次更新、単一正本）に従う。
   - **新規の個別設計書を作る場合**: ヘッダーの `- **ステータス**:` を `設計中` で作成し、ローカル設計レビューで GO が出たら `設計承認` に更新する（※ `AGENTS.md` や全体目次の一覧にはステータス語を記載しない）。
   - **既に `実装完了` の設計書に未実装の節・仕様を追補する場合**: ファイル先頭の `- **ステータス**: 実装完了（...）` は変更せず、追補した節の冒頭に `> [!NOTE]` で「本節（§X.Y）および CW-xx は **設計承認済み・未実装**（実装 Issue #M にて実装予定）」の注記を置く（実装 PR で解除させる）。
   - [design-doc-markdown-format](../design-doc-markdown-format/SKILL.md) に従い、編集後に必ず以下を実行してエラー 0 件を確認し、**ローカルコミット（未 push）**を作成する：
     ```bash
     npm run format:md && npm run check:md
     ```
3. **PR 作成前のローカル設計レビュー依頼（必須）**:
   - [repo-review の依頼側手順](../repo-review/references/requester.md#requester-procedure)に従い（`--tier STANDARD`、レビュースキルや関連レビュー文書自体の改修時は [review-skill-audit](../review-skill-audit/SKILL.md) モード B を使用）、PR 作成前にローカルレビュー（RV）で **GO（Blocking 0 件）** を獲得する。
   - 指摘への対応（自律修正とメイン・人間への返却の境界、GO 後の再レビュー不要）は正本 [reviewee.md](../repo-review/references/reviewee.md#reviewee-response-workflow) に従う。
4. **設計 PR の作成（Bot）**:
   - レビュー GO 後、ステータス（`設計承認` 等）の更新があれば反映して `npm run format:md && npm run check:md` を通し、共通手順（[2.3](#pr-create)）に従って `git push` と `bash scripts/review-sync.sh pr-create` を実行し、`gh pr checks` を確認する。
5. **実装依頼書の下書き作成（後続の実装 Issue がある場合）**:
   - `.input/inbox/implementation-request-issue-<実装Issue番号>.md` を作成する。仕様・範囲の正本は GitHub Issue および設計書であり、本文を言い換えず以下の 4 項目に絞って記載する（設計依頼書も同様）：
     - **Issue / 設計のリンク**: `Closes #<実装Issue>` / `Refs #<親Issue>`、前提設計 PR、および対象設計書の節アンカー（`#sec-X-Y`）。
     - **始め方**: 前提設計 PR の `main` マージ後に `main` から作業ブランチを新規作成する旨（ブランチ名例）。
     - **許可範囲（1 行）**: 「手順は [repo-workflow §5](#worker-implementer) に従う。GO 後の `git commit` / `git push` / `review-sync.sh pr-create`（Bot）まで許可し、PR のマージと Issue のクローズは厳禁」。
     - **Issue に書いていない注意点・やらないこと**: 他 Issue との境界、合格すべきテスト ID、該当する D-1〜D-3 の具体更新箇所など（非該当の D-x の空欄は書かない）。
6. **作業ツリーの clean 化・`main` 復帰と完了報告**:
   - `git switch main` を実行し、`git status` が clean であることを確認した上で、共通手順（2.4）に従い `result-submit`（`--result-ref` に実装依頼書下書きパス、`--summary` に設計 PR 番号と RV 番号）を実行する。

---

<a id="worker-implementer"></a>

## 5. Worker（実装担当）: 実装タスクを受けたとき

### 手順

1. **受信確認と依頼書・設計書の精読**:
   - 共通手順（2.1）で受信確認し、指定された実装依頼書（`.input/inbox/implementation-request-issue-<N>.md`）およびリンク先の設計書正本を精読する。
2. **ブランチ作成**:
   - 共通手順（2.2）に従い、`main`（特例指示がある場合は指定ブランチ）から `issue-<N>-<topic>-impl` を新規作成する。
3. **実装・文書更新・テスト検証**:
   - コードおよび単体テスト（設計書指定のテスト ID）を実装する。
   - 依頼書で指定された **差分外波及チェック（D-1〜D-3）** の更新（設計書ヘッダーの `実装完了（PR #NN にてマージ済み）` 更新、節冒頭の「未実装」注記の解除、`public-cli.md` / `--help` 整合など）を行う。
   - `npm run test:orchestrator`（必要に応じ `npm run verify:orchestrator`）、および Markdown を変更した場合は `npm run format:md && npm run check:md` を実行し、すべてパスした状態で**ローカルコミット（未 push）**を作成する。
4. **PR 作成前のローカル実装レビュー依頼（必須）**:
   - [repo-review の依頼側手順](../repo-review/references/requester.md#requester-procedure)に従い（レビュースキルや関連レビュー文書自体の改修時は [review-skill-audit](../review-skill-audit/SKILL.md) モード B を使用）、ローカルレビュー（RV）で **GO（Blocking 0 件）** を獲得する。
   - 指摘への対応（自律修正とメイン・人間への返却の境界、GO 後の再レビュー不要）は正本 [reviewee.md](../repo-review/references/reviewee.md#reviewee-response-workflow) に従う。
5. **実装 PR の作成（Bot）**:
   - レビュー GO 後（依頼書で push・PR 作成が許可されている場合）、共通手順（[2.3](#pr-create)）に従って `git push -u origin <作業ブランチ>` と **`bash scripts/review-sync.sh pr-create`**（**個人の `gh pr create` 直接実行は厳禁**）を実行する。
   - D-1 で設計書ヘッダーに実際の PR 番号（`PR #NN`）を反映する必要がある場合は、PR 作成直後に番号を更新して `npm run format:md && npm run check:md` を通し、追加コミット＆ push する。
   - `gh pr checks` で CI の通過を確認する。
6. **作業ツリーの clean 化・`main` 復帰と完了報告**:
   - `git switch main` を実行し、`git status` が clean であることを確認した上で、共通手順（2.4）に従い `result-submit`（`--summary` に実装 PR 番号、テスト結果、内部レビュー RV 番号を記載）を実行する。

---

<a id="discussion"></a>

## 6. エージェント間相談（Discussion）手順

設計方針や運用ルールの整理など、レビュー判定（GO / NO-GO）を伴わないロール間の意見伺い・協議は以下の手順で行う（専用 CLI は設けず、内部レビュー RV の連番にも含めない）：

1. **相談ファイルの作成（Requester）**:
   - `.input/inbox/discussion-<topic>.md` を作成する（機微情報を含まない一時ファイルのため過剰なパーミッション強制は行わない。`<topic>` は英小文字とハイフン、例: `role-binding-cleanup`）。
2. **相談の送信（Requester）**:
   ```bash
   herdr-orchestrator handoff \
     --mode sync \
     --to <相談先ロール> \
     --task-type research \
     --instruction "Read .input/inbox/discussion-<topic>.md carefully. Write your reply to .input/inbox/discussion-<topic>-response.md and submit via result-submit. DO NOT write to GitHub, commit, or push."
   ```
3. **回答の作成と提出（Worker）**:
   - `.input/inbox/discussion-<topic>-response.md` を作成する（過剰なパーミッション強制は不要）。
   - **回答の冒頭に「結論（先に要点）」を置き**、コードやコマンドで確認した**事実**と**推論・提案**を分けて記述する。
   - `herdr-orchestrator result-submit <task.id> --result-status succeeded --result-ref .input/inbox/discussion-<topic>-response.md --summary "<200字以内の要約>"` で提出する（GitHub への投稿やコミット・push は行わない）。
4. **正本化と保持（Requester）**:
   - **相談ファイルは正本ではない**（Git 追跡外）。相談で決まったことは、依頼元（メイン）が必ず **GitHub Issue または設計書へ転記して正本化**する（基本方針: 原則 6）。
   - 正本化が完了した後も、`result-submit --result-ref` の参照整合性（`artifact_missing` 防止）を保つため、相談ファイルと回答ファイルは即削除せず30日間保持する（保持期間およびクリーンアップ基準は [Phase 2 設計書](../../../docs/reviews/REVIEW_SKILL_PHASE2_DESIGN.md) を参照。ワイドレビュー A-7 では30日超の残存有無を点検）。

---

<a id="github-write-matrix"></a>

## 7. GitHub 書き込み表（ロール別手段マトリクス）

- **仕組みで止まっているもの**: `main` のルールセット（`protect-main`）が PR 必須・承認 1 件（`required_approving_review_count: 1`）・承認後 push での承認失効（`dismiss_stale_reviews_on_push: true`。`main` 追従時の順序は [設計書 §7](../../../docs/reviews/GITHUB_WRITE_ROLES_DESIGN.md#sec-7) 参照）・必須ステータスチェック `verify`・直列履歴（`required_linear_history`）・削除と force push 禁止を強制し、リポジトリ設定（`delete_branch_on_merge`）でマージ後ブランチを自動削除する。また、Bot は `Contents: Read-only` のためマージ不可であり、`review-sync.sh` は公式の `--approve` / `--request-changes` を呼ばない（詳細は [GitHub App 運用規約](../../../docs/reviews/GITHUB_APP_AND_REVIEW_POLICY.md) および [GitHub 書き込みの責務分離 設計書](../../../docs/reviews/GITHUB_WRITE_ROLES_DESIGN.md) 参照）。
- **仕組みでは止まっていないもの**: 個人 `gh` の読み取り専用化は**見送り中（採用していない将来の強化策）**であるため、エージェントが個人 `gh` 認証で `gh pr review --approve` / `--request-changes` / `gh pr merge`（`bypass_actors` による `--admin` を含む） / `gh issue ...` 等を実行できてしまうリスクが残る。そのため、下記の権限境界および [設計書 §5.1](../../../docs/reviews/GITHUB_WRITE_ROLES_DESIGN.md#sec-5-1) の実行条件を文書で守る。

各ロールが GitHub に書き込みを行う際は、以下の手段に従う：

| ロール                 | 書くもの                                                                                                                      | 手段                                                                                                                                                                                                                                                                                                                                                                                           |
| :--------------------- | :---------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **メイン**             | サブ Issue・Finding Issue の起票、Issue のクローズ・再オープン・ラベル変更、親 Issue の進捗管理・コメント                     | 起票: `bash scripts/review-sync.sh issue-create`（Bot、Finding は [review-finding](../review-finding/SKILL.md) 手順）<br>クローズ・再オープン・ラベル変更: `bash scripts/review-sync.sh issue-close` / `issue-reopen` / `issue-label`（Bot、条件は [設計書 §5.1](../../../docs/reviews/GITHUB_WRITE_ROLES_DESIGN.md#sec-5-1)）<br>コメント: `bash scripts/review-sync.sh comment-issue`（Bot） |
| **設計担当・実装担当** | PR の作成と本文（通常の設計・実装 Issue は `Closes #<対象Issue>`、親 Issue や Finding Issue は `Refs #<Issue>`）              | `bash scripts/review-sync.sh pr-create`（Bot）<br>※ Issue への個別の完了報告コメントは不要（PR のリンクで代替）                                                                                                                                                                                                                                                                                |
| **レビュワー**         | PR への最終判定コメント（1 ラウンドに 1 件、内部レビュー RV の経緯要約 3〜5 行を含む）、および明示指示時の Finding Issue 起票 | PR 判定: `bash scripts/review-sync.sh comment reviewer --pr <対象PR番号> --status <Approved\|"Changes requested">`（Bot）<br>Finding Issue（明示指示時のみ）: `bash scripts/review-sync.sh issue-create`（Bot、[review-finding](../review-finding/SKILL.md) 手順）                                                                                                                             |
| **全員**               | 読み取り（`view` / `list` / `checks` / `diff` / `api` の GET）                                                                | 個人の `gh` CLI でよい                                                                                                                                                                                                                                                                                                                                                                         |

- **人間のみが行う操作**: PR の公式 **Approve（承認）**、**マージ（`gh pr merge`）**、および **PR のクローズ・PR 本文の編集・ラベル定義の追加削除**は人間（ブラウザ）のみが行う。また、PR の公式 **`--request-changes`（`gh pr review --request-changes`）は使用しない**（コメント本文の先頭メタデータ `- Status: Changes requested` で表明する）。
- **エージェントの禁止事項**: 個人 `gh` が書き込み可能な状態が続くため、エージェントが `gh pr review --approve` / `--request-changes`、`gh pr merge`（`--admin` を含む）、および [設計書 §5.1](../../../docs/reviews/GITHUB_WRITE_ROLES_DESIGN.md#sec-5-1) の条件外の Issue クローズ・再オープン・ラベル変更（特に通常の設計・実装 Issue の手動クローズ、親 Issue や人間起票 Issue の無断クローズ）を実行することは厳禁とする。Issue の操作は必ず `scripts/review-sync.sh`（Bot）経由で行い、取り消し手順は [設計書 §5.3](../../../docs/reviews/GITHUB_WRITE_ROLES_DESIGN.md#sec-5-3) に従う。

---

<a id="issue-vs-pr"></a>

## 8. Issue と PR の使い分け基準

判断の基準は 1 つとする：

> **「その内容は、PR をマージ（またはクローズ）した後も追う必要があるか？」**
>
> - **はい（PR 終了後も残る・追跡する）** ➔ **GitHub Issue**
> - **いいえ（この PR の差分についてだけの話）** ➔ **GitHub Pull Request**

| 書く内容                                            | 場所                                                           | 補足                                                                                                                        |
| :-------------------------------------------------- | :------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------- |
| 要件、背景、設計の方針、合意したこと                | **対象の Issue**（親 Issue があれば親）                        | 「何を・なぜ作るか」の正本                                                                                                  |
| 作業の進み具合（どのサブ Issue・PR まで進んだか）   | **親 Issue**（本文のチェックリストか、短いコメント）           | 詳しいレビューのやり取りは書かない                                                                                          |
| PR 作成前・修正ラウンド途中のエージェント間レビュー | **ローカルの RV**（`docs/reviews/internal/<instance-id>/RV*`） | 途中のやり取りはローカルで完結させ、GitHub のタイムラインを埋めない                                                         |
| この差分の最終レビュー結果、マージしてよいかの判定  | **PR コメント**（`review-sync.sh comment reviewer`）           | 「この変更をどうするか」。内部レビュー（RV）の経緯を 3〜5 行で要約して載せる（※ PR 本文を書き換えてレビュー結果を書かない） |
| 特定の行への指摘                                    | **PR のインラインコメント**                                    |                                                                                                                             |
| `defer` した指摘、PR の範囲外で見つけた不具合       | **Finding Issue**（PR から番号でリンク）                       | PR を閉じても残る必要がある（起票は [review-finding](../review-finding/SKILL.md)）                                          |

---

<a id="cleanup-and-guardrails"></a>

## 9. 作業領域・レビュー記録の整理手順とセーフティガードレール

内部レビュー記録（`docs/reviews/internal/<instance-id>/`）および作業領域（`.input/`）の保持・整理は、[Phase 2 設計書](../../../docs/reviews/REVIEW_SKILL_PHASE2_DESIGN.md) の単一正本に従う。
※ 中央 Task Registry（`~/.local/state/herdr-orchestrator/`）の整理は直接 `rm` せず `herdr-orchestrator cleanup-registry` を使用する（[Task Registry クリーンアップ設計書 §7.2](../../../docs/herdr-orchestrator-task-registry-cleanup.md#sec-7-2)）。

### 9.1 整理手順（`cleanup-candidates` の利用）

人間から「不要ファイルを消して」「掃除して」等の整理指示を受けた場合は、以下の手順に従う：

1. **候補の抽出（読み取り専用）**:
   ```bash
   scripts/repo-review-helper cleanup-candidates [--json]
   ```
   - 30日経過（`> 30 days`）し、Active Task や制御ファイルに該当しない安全な候補（`archive_candidates` / `delete_candidates`）のみがリストアップされる。
2. **レビュー記録のアーカイブ（`archive_candidates`）**:
   - `mkdir -p docs/reviews/internal/<instance-id>/archive` を実行する。
   - コマンドが出力した個別ファイルパスを指定して移動する：
     `mv docs/reviews/internal/<instance-id>/RVNNN.md docs/reviews/internal/<instance-id>/archive/RVNNN.md`
   - `archive/INDEX.md` に過去の記録を追記する（自由記述形式）。
   - `scripts/repo-review-helper reindex` を実行し、直下の現役 `INDEX.md` を更新する。
3. **作業領域の削除（`delete_candidates`）**:
   - コマンドが `delete_candidates`（`.input/inbox/*`、`.input/review/sent/*`）として出力した個別ファイルパスに限って `rm <path>` を実行する。
   - ※ `.input/tmp/*` は単発コマンド用バッファのため、コマンド完了後に即時削除してよい。

### 9.2 セーフティガードレール（エージェント誤削除防止と例外規定）

詳細規定と背景は [Phase 2 設計書 §6](../../../docs/reviews/REVIEW_SKILL_PHASE2_DESIGN.md#sec-6)（単一正本）を参照する。エージェントは以下を厳守する：

1. **ワイルドカード・一括削除の禁止**: 必ず `cleanup-candidates` が出力した個別ファイルパスのみを対象とし、`rm -rf .input/*` 等は実行しない。
2. **30日以内ファイルの削除要求は人間に委任**: 人間から30日以内の一括削除を指示されても自ら削除せず、`artifact_missing` 等のリスクを説明して人間自身の手動操作に委任する。
3. **唯一の即時削除例外（秘密混入時）**: 認証トークン・鍵等の秘密混入時は30日保持に関わらず直ちに個別 `rm` を実行し、`artifact_missing` リスクを含め人間に報告する。

---

## 10. 復旧 / 参照

### 復旧

- stale dispatch: `doctor` → `reconcile-dispatch`（[設計 §6.12](../../../docs/herdr-orchestrator/03-task-registry.md#sec-6-12)）。
- completion 失敗: `reset-completion` + `resume-task` または `recover-completion`（初回 dispatch 失敗 terminal は reset 不可）。

### 参照

- [public-cli.md](../../../skills/herdr-orchestrator/references/public-cli.md)
- [handoff.md](../../../skills/herdr-orchestrator/references/handoff.md)
- [roles.md](../../../skills/herdr-orchestrator/references/roles.md)
- [repo-review SKILL.md](../repo-review/SKILL.md)
- [review-finding SKILL.md](../review-finding/SKILL.md)
- [review-skill-audit SKILL.md](../review-skill-audit/SKILL.md)
- [design-doc-markdown-format SKILL.md](../design-doc-markdown-format/SKILL.md)
