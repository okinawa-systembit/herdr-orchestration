# GitHub 書き込みの責務分離 設計書（Bot・人間・個人 `gh`）

- **ステータス**: 設計中
- **対象 Issue**: [Issue #205](https://github.com/okinawa-systembit/herdr-orchestration/issues/205)（背景: [Issue #203](https://github.com/okinawa-systembit/herdr-orchestration/issues/203) の棚卸し）
- **対象**: このリポジトリの開発運用（`scripts/review-sync.sh`、GitHub の設定、開発用スキル）。配布物（`skills/herdr-orchestrator/`）は対象外。
- **関連文書**:
  - [GitHub App 運用規約](GITHUB_APP_AND_REVIEW_POLICY.md)（Bot の権限と、承認とマージの分離。本設計の実装で改訂する）
  - [repo-workflow §7 GitHub 書き込み表](../../.agents/skills/repo-workflow/SKILL.md#github-write-matrix)（ロール別の書き込み手段の正本。本設計の実装で改訂する）

## 目次

- [1. 背景と目的](#sec-1)
- [2. 確認した事実](#sec-2)
- [3. 責務の分担](#sec-3)
- [4. Bot のサブコマンド追加](#sec-4)
- [5. 誤操作の方針](#sec-5)
- [6. 個人 `gh` の読み取り専用化](#sec-6)
- [7. ルールセットの変更](#sec-7)
- [8. 文書の改訂範囲](#sec-8)
- [9. 実装と切り替えの順序](#sec-9)
- [10. テスト計画](#sec-10)
- [11. 人間に確認が必要な事項](#sec-11)

---

<a id="sec-1"></a>

## 1. 背景と目的

[Issue #203](https://github.com/okinawa-systembit/herdr-orchestration/issues/203) の棚卸しで、設計担当・実装担当・レビュワーの 3 者が、同じ事実を指摘した。「PR の承認・マージ・Issue のクローズは人間だけ」という境界を、**文書だけが守っている**。エージェントのペインの `gh` は人間の個人認証で動いているので、`gh pr review --approve`、`gh pr merge`、`gh issue close` が技術的に通る。

本設計は、[Issue #205](https://github.com/okinawa-systembit/herdr-orchestration/issues/205) の方針（人間と合意済み）に沿って、次の 2 つを行う。

1. 元に戻せる書き込み（Issue の起票・クローズ・再オープン・ラベル変更）は、エージェントが **Bot** で行う。
2. 元に戻しにくい書き込み（PR の承認とマージ）は、人間だけが**ブラウザ**で行う。エージェントが使う個人 `gh` を読み取り専用にして、**仕組みで**止める。

文書側の「厳禁」の繰り返しは、仕組みで止まった部分から減らす（[基本方針: 指針 8](../core-principles.md#guideline-8)）。

---

<a id="sec-2"></a>

## 2. 確認した事実

設計時点（2026-12-02）に、読み取りだけで確認した。Bot の認証情報を使う呼び出しは行っていない。

<a id="sec-2-1"></a>

### 2.1 `scripts/review-sync.sh`

- サブコマンドは `pull` / `comment` / `check` / `pull-issue` / `comment-issue` / `pr-create` の 6 つ。Issue の起票・クローズ・再オープン・ラベル変更は無い。
- 書き込みは `run_gh` を通る。Bot の設定（`.env.github-app` など）があれば Bot のトークン、無ければ**個人 `gh` に戻る**（`load_github_auth`。`pr-create` は警告を出して個人で作成する）。
- 秘密の混入検査（`gh[pousr]_…`、`github_pat_…`、秘密鍵ヘッダー）は `do_check` の中にあり、`comment` / `comment-issue` の下書きに使われる。`pr-create` の本文には使われていない。

<a id="sec-2-2"></a>

### 2.2 Bot の権限（運用規約 §3）と実績

- [運用規約 §3](GITHUB_APP_AND_REVIEW_POLICY.md#3-github-app-の最小権限least-privilege方針) の表: Pull requests `Read & write`、Issues `Read & write`、Contents `Read-only`、Administration・Secrets・Workflows は `No access`。
- GitHub の権限モデルでは、Issues `Read & write` で、Issue の起票・クローズ・再オープン・既存ラベルの付け外し・コメントができる。マージには Contents の書き込みが必要なので、**Bot はマージできない**。Bot が作った PR は、Bot 自身が承認できない（422）。
- 実績: Bot は PR を作っている（PR #200・#202・#204 などの作成者が Bot）。一方、直近 100 件の Issue コメントに Bot のものは無く、**Issues の書き込みを Bot で行った実績は確認できなかった**（[§11](#sec-11) の確認事項 1）。
- App の実際の権限設定は、Bot の認証情報を使わないと読めない。規約の表と実際の設定が一致しているかは、人間が確認する（[§11](#sec-11)）。

<a id="sec-2-3"></a>

### 2.3 ルールセット・リポジトリ・認証

- ルールセット `protect-main`（`gh api` の GET）: `deletion`、`non_fast_forward`、`pull_request`（`required_approving_review_count: 1`、`dismiss_stale_reviews_on_push: false`、`require_last_push_approval: false`）、`required_status_checks`（`verify`、strict）、`required_linear_history`。`bypass_actors` は Team 1 件（`bypass_mode: pull_request`）。
- リポジトリは Organization 所有の **public**。
- 個人 `gh` のアカウントには、このリポジトリの `admin` 権限がある（レビュワーの棚卸し回答で確認）。
- `git push` は **SSH**（`origin` が `git@github.com:…`）。Git の認証ヘルパーは `git-credential-manager` で、`gh` ではない。したがって、`gh` の認証を変えても `git push` には影響しない。
- Issue の自動クローズ（`Closes #N`）とマージのタイムラインの実行者は、マージした人間になる（直近の `closed` イベントで確認）。

---

<a id="sec-3"></a>

## 3. 責務の分担

| 操作                                                | 実行者と手段                                                                             | 止め方                                                                    |
| --------------------------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| PR の作成                                           | エージェント（Bot: `review-sync.sh pr-create`）                                          | 個人 `gh` は読み取り専用なので、Bot 以外では作れない                      |
| PR・Issue へのコメント                              | エージェント（Bot: `comment` / `comment-issue`）                                         | 同上                                                                      |
| Issue の起票                                        | エージェント（Bot: `issue-create`。[§4](#sec-4)）                                        | 同上                                                                      |
| Issue のクローズ・再オープン・ラベル変更            | エージェント（Bot: `issue-close` / `issue-reopen` / `issue-label`）。条件は [§5](#sec-5) | 同上。条件は文書（元に戻せる操作なので、仕組みでは縛らない）              |
| PR の承認（Approve）                                | **人間だけ**（ブラウザ）                                                                 | Bot は自分が作った PR を承認できない（422）。個人 `gh` は読み取り専用     |
| PR のマージ                                         | **人間だけ**（ブラウザ）                                                                 | Bot は Contents が `Read-only` でマージできない。個人 `gh` は読み取り専用 |
| PR の公式 Changes requested                         | 使わない（コメントの `- Status: Changes requested` で表す）                              | `review-sync.sh` が `--comment` しか使わない。個人 `gh` は読み取り専用    |
| PR のクローズ・本文の編集、ラベルの定義の追加・削除 | 人間（ブラウザ）                                                                         | 個人 `gh` は読み取り専用。Bot のサブコマンドを用意しない                  |
| ブランチ・タグの push                               | エージェントまたは人間（`git push`、SSH）                                                | 変更なし。`main` へはルールセットが PR を強制する                         |

- PR のクローズと本文の編集を Bot に任せるかどうかは、本設計の範囲外とする（必要になったら別 Issue）。
- 各ロールのどれが何をするかの表（ロール別の手段）は、[repo-workflow §7](../../.agents/skills/repo-workflow/SKILL.md#github-write-matrix) を正本とし、本書に複製しない。改訂の内容は [§8](#sec-8) に示す。

---

<a id="sec-4"></a>

## 4. Bot のサブコマンド追加

`scripts/review-sync.sh` に、次の 4 つを足す。どれも `gh` の対応するコマンドへの**薄い受け渡し**とし、独自の状態やパーサーを持たない（[原則 3](../core-principles.md#principle-3)）。

| サブコマンド       | 渡す先                | 受け付ける引数                                                                                                                      |
| ------------------ | --------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `issue-create`     | `gh issue create`     | `gh issue create` の引数をそのまま渡す（`pr-create` と同じ扱い。`--body` / `--body-file` は整形した一時コピーを渡す）               |
| `issue-close <N>`  | `gh issue close <N>`  | `--comment <理由>`（**必須**）、`--reason <completed\|not planned\|duplicate>`、`--duplicate-of <M>`                                |
| `issue-reopen <N>` | `gh issue reopen <N>` | `--comment <理由>`（任意）                                                                                                          |
| `issue-label <N>`  | `gh issue edit <N>`   | `--add-label <名前>` / `--remove-label <名前>`（1 つ以上）。それ以外の `gh issue edit` の引数（タイトルや本文の変更）は受け付けない |

共通の約束:

1. **Bot 認証を必須にする**: 4 つとも、Bot の設定が無いときは、個人 `gh` に戻らずにエラーで止まる（標準エラーに理由を出す）。実行者が Bot であることを、GitHub のタイムラインで必ず見分けられるようにするため。既存の 6 つのサブコマンドの戻り方は変えない（個人 `gh` が読み取り専用になれば、書き込みは GitHub 側で失敗して止まる）。
2. **秘密の混入検査**: 本文（`--body` / `--body-file`）とコメント（`--comment`）に、`do_check` と同じパターンの検査をかける。検査は関数に切り出して共有する。`pr-create` にも同じ検査を適用する（本文に秘密が混入する経路は同じなので）。
3. **番号の検査**: `<N>`・`<M>` は半角数字だけを受け付ける（既存の `pull-issue` と同じ）。
4. **改ざん検知**: 既存の `check_tamper` がそのまま効く。
5. ラベルの**定義**（リポジトリへの新しいラベルの追加）は行わない。既存のラベルの付け外しだけにする。存在しないラベルを指定したときは、`gh` のエラーをそのまま返す。

---

<a id="sec-5"></a>

## 5. 誤操作の方針

前提: Issue の起票・クローズ・再オープン・ラベル変更は、**どれも元に戻せる**（Issue の削除だけは戻せないが、本設計では扱わない）。そのため、事前の承認手順は増やさず、「いつ行ってよいか」と「どう戻すか」だけを決める。

<a id="sec-5-1"></a>

### 5.1 誰のどの指示で実行してよいか

| 操作             | 実行してよい場面                                                                                                                                                             | 実行するロール                                         |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| Issue の起票     | 人間の指示、または既存の手順（サブ Issue の起票、[review-finding](../../.agents/skills/review-finding/SKILL.md) の Finding 起票）                                            | メイン（Finding はレビュワーも、明示の指示があるとき） |
| Issue のクローズ | (a) 人間の明示の指示（Issue 番号を含む）。(b) Finding Issue の再検証（review-finding の Phase 1）が合格したとき。(c) 自分が同じタスクの中で起票した Issue の誤起票・重複     | メイン                                                 |
| ラベル変更       | (a) 人間の明示の指示。(b) Finding Issue の状態の遷移（`status:ready-to-fix` → `status:verified` など、review-finding の表のとおり）。(c) 自分が起票した Issue のラベルの誤り | メイン（Finding の起票時のラベルは起票者）             |
| 再オープン       | (a) 人間の明示の指示。(b) 自分の誤クローズに気づいたとき。(c) Finding の再検証が不合格のとき                                                                                 | メイン                                                 |

- 通常の設計・実装 Issue は、これまでどおり PR 本文の `Closes #N` で、人間のマージ時に自動でクローズする。エージェントが Bot で閉じるのは上の (a)〜(c) だけで、「終わったように見える」という判断だけでは閉じない。
- 親 Issue と、人間が起票した Issue のクローズは、(a) の人間の明示の指示があるときだけにする。
- この条件は文書（`repo-workflow` §7 と `review-finding`）だけで守る。元に戻せる操作なので、仕組みでは縛らない（[指針 8](../core-principles.md#guideline-8)）。

<a id="sec-5-2"></a>

### 5.2 記録の残し方

- **クローズには理由のコメントを 1 行付ける**（`issue-close` で `--comment` を必須にする。[§4](#sec-4)）。書く内容は「何に基づいて閉じたか」（例: 「人間の指示により、#205 に統合したためクローズします」「Finding 再検証合格（`<SHA>`）。review-finding Phase 2 に従いクローズします」）。
  - 理由: タイムラインには「Bot が閉じた」ことしか残らない。誰の指示で、なぜ閉じたかは、コメントが無いと後から分からない。負担は 1 行で、クローズの頻度も低い。
- **ラベル変更と再オープンには、コメントを求めない**。タイムラインに「Bot がどのラベルを付け外ししたか」が残り、変更の意味はラベル名で分かる。Finding の遷移では、直前の再検証コメントが理由を兼ねる。
- 実行者が Bot であることは、GitHub のタイムライン（`<app-slug>[bot]`）で分かる。どのロールが実行したかは記録しない（必要なら Herdr の Task Registry に残るタスクの指示から追える）。

<a id="sec-5-3"></a>

### 5.3 取り消しの手順

| 誤り                   | 取り消し方                                                                        | 誰が                                                                 |
| ---------------------- | --------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| 誤クローズ             | `issue-reopen <N> --comment "<誤クローズの取り消し>"`                             | 気づいたエージェント（メイン）。人間はブラウザで再オープンしてもよい |
| 誤ったラベルの付け外し | `issue-label <N>` で元に戻す                                                      | 同上                                                                 |
| 誤起票（不要な Issue） | `issue-close <N> --reason "not planned" --comment "<誤起票>"`。Issue は削除しない | 起票したエージェント（メイン）                                       |
| 重複起票               | `issue-close <N> --duplicate-of <M> --comment "<#M と重複>"`                      | 同上                                                                 |

- 取り消したことは、チャット（またはタスクの結果）で人間に一言伝える。人間が気づいた誤りは、人間がブラウザで直してよい（エージェントへの指示は不要）。

---

<a id="sec-6"></a>

## 6. 個人 `gh` の読み取り専用化

<a id="sec-6-1"></a>

### 6.1 手段（エージェントに依存しない方法）

エージェントのペインが使う `gh` の認証を、**読み取り権限だけの fine-grained personal access token** に差し替える。`gh` を使うすべてのエージェントに同じように効き、エージェントごとの設定（許可リストなど）に頼らない。

- **トークンの設定**（人間が GitHub のブラウザで作る）:
  - Resource owner: `okinawa-systembit`
  - Repository access: Only select repositories（エージェントが読む必要のあるリポジトリ。少なくとも本リポジトリ）
  - Repository permissions: Contents・Issues・Pull requests・Metadata を `Read-only`。`gh pr checks` のために Actions（または Commit statuses）の `Read-only` も付ける。どれが必要かは [§10.2](#sec-10-2) の GW-L06 で、実際の結果を見て確定する。
  - 書き込み権限は 1 つも付けない。有効期限を付ける（更新は人間が行う）。
- **`gh` への登録**（人間が端末で行う）: `gh auth login --with-token` に、トークンを標準入力で 1 回だけ渡す。トークンは `gh` の保存先（キーリング）にだけ置く。
  - `GH_TOKEN` 環境変数や、シェルの設定ファイルには置かない（[原則 5](../core-principles.md#principle-5)。トークンが見える環境でほかのツールを動かさない）。
  - 書き込み可能な旧認証は、`gh auth logout` で `gh` から外す。`gh auth switch` で書き込み可能なアカウントへ戻せる状態を残すと、エージェントも戻せてしまうので、同じ `gh` に書き込み可能な認証を併存させない。
- **人間の作業への影響**: 人間は承認・マージ・Issue の操作をブラウザで行うので、変わらない。人間が CLI で書き込みたい場合は、エージェントのペインの外で別の方法を使う（本設計では手順を定めない）。

<a id="sec-6-2"></a>

### 6.2 変わらないもの

- **`git push`（ブランチとタグ）**: SSH の鍵で認証しており、`gh` のトークンとは別である（[§2.3](#sec-2-3)）。エージェントのブランチの push も、メインのタグの push も、そのまま動く。
- **Bot の書き込み**: `review-sync.sh` は Bot のトークンを `GH_TOKEN` としてコマンドの一瞬だけ渡すので、個人 `gh` の認証とは関係なく動く。
- **読み取り**: `gh pr view` / `gh pr checks` / `gh issue view` / `gh api` の GET は、読み取り専用のトークンで動く（GW-L06 で確認する）。

<a id="sec-6-3"></a>

### 6.3 影響と注意

- **Bot の設定が無い端末**: `review-sync.sh` の既存のサブコマンドは個人 `gh` に戻るので、書き込みは GitHub 側で権限エラーになって止まる（黙っては失敗しない）。新しい 4 つは [§4](#sec-4) のとおり、`gh` を呼ぶ前に止まる。
- **ほかのリポジトリ**: `gh` の認証は端末のユーザー単位なので、同じ端末でほかのリポジトリを扱うエージェントにも効く。トークンの対象に入れていないリポジトリは、非公開なら読めなくなる。対象のリポジトリの範囲は人間が決める（[§11](#sec-11)）。
- **組織の設定**: Organization が fine-grained token を許可していること、承認が必要な場合は管理者が承認することが前提になる（[§11](#sec-11)）。

---

<a id="sec-7"></a>

## 7. ルールセットの変更

`protect-main` の `pull_request` ルールで、`dismiss_stale_reviews_on_push` を `true` にする（変更は人間が行う）。

- **効果**: 人間が承認した後に push された変更は、承認が外れる。「ローカルレビューで GO を得たコミットと、人間が承認したコミットが一致している」ことを、文書ではなく GitHub が保証する。
- **運用への影響**:
  1. 承認の後に修正を push すると、人間が再度承認する必要がある（意図どおりの動作）。
  2. 必須ステータスチェックが strict なので、ほかの PR がマージされた後、ブランチを `main` に追従させる（Update branch）必要がある。この追従も push として扱われ、承認が外れる。**追従を先に済ませてから承認する**順にすれば、再承認は起きない。
  3. D-1 の PR 番号の反映コミット（[repo-workflow §2.3](../../.agents/skills/repo-workflow/SKILL.md#pr-create)）は、PR の作成直後で人間の承認より前なので、影響しない。
- `require_last_push_approval` は `false` のままにする。エージェントの push も人間のアカウントの SSH 鍵で行われるので、`true` にすると、人間が自分で承認できなくなる（[運用規約 §2.3](GITHUB_APP_AND_REVIEW_POLICY.md#23-ブランチ保護設定とコミット-push-主体に関する留意事項)）。
- `bypass_actors`（Team、`bypass_mode: pull_request`）の扱いは、これまでどおり人間の管理判断とする。個人 `gh` が読み取り専用になれば、エージェントが bypass でマージする経路は無くなる。

---

<a id="sec-8"></a>

## 8. 文書の改訂範囲

文書の改訂は、**実装の PR でまとめて行う**。Bot のサブコマンドが入る前に文書だけを変えると、文書と実際の動作が食い違うため。本設計の PR では、本書の追加と、`AGENTS.md` からのリンクだけを行う。

| 文書                                                                                        | 改訂の内容                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [repo-workflow §7](../../.agents/skills/repo-workflow/SKILL.md#github-write-matrix)（正本） | 「仕組みで止まっているもの」に、個人 `gh` の読み取り専用、Bot のマージ不可、`dismiss_stale_reviews_on_push` を加える。「仕組みでは止まっていないもの」を、[§5.1](#sec-5-1) の条件（文書だけで守る、元に戻せる操作）に書き換える。書き込み表のメインの起票を Bot（`issue-create`）にし、クローズ・再オープン・ラベル変更（`issue-close` / `issue-reopen` / `issue-label`）を加える。「人間のみが行う操作」を、承認とマージ（と PR のクローズ・本文の編集）に絞り、公式の `--request-changes` を使わないことを明記する（[PR #204](https://github.com/okinawa-systembit/herdr-orchestration/pull/204) のレビュー RV173 P3） |
| [GitHub App 運用規約](GITHUB_APP_AND_REVIEW_POLICY.md)                                      | §2.1・§2.2 の「人間だけが行う」範囲を承認とマージに絞り、§3 の Issues の用途に起票・クローズ・再オープン・ラベル変更を加え、§4 に新しいサブコマンドと Bot 必須の扱いを加える。個人 `gh` の読み取り専用化を書き、本書へリンクする                                                                                                                                                                                                                                                                                                                                                                                         |
| [review-finding](../../.agents/skills/review-finding/SKILL.md) と `references.md`           | Finding の起票を `issue-create` に変える。Phase 2（ラベル変更・クローズ・再オープン）の実行者を「人間」から「メイン（Bot）。人間がブラウザで行ってもよい」に変える。「人間のみ」の表の行を直す                                                                                                                                                                                                                                                                                                                                                                                                                           |
| [repo-review](../../.agents/skills/repo-review/SKILL.md) と `references.md`                 | 権限の記述（「Issue クローズ・ラベル変更は人間のみ」）を、§7 へのリンクと承認・マージだけの記述に直す                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |

---

<a id="sec-9"></a>

## 9. 実装と切り替えの順序

1. **本設計の PR**（`Refs #205`）: 本書を追加する。人間がマージする。
2. **実装の PR**（実装 Issue を別に起票する）: [§4](#sec-4) のサブコマンドとテスト（[§10.1](#sec-10-1)）、[§8](#sec-8) の文書の改訂。人間がマージする。
3. **人間の切り替え作業**（実装の PR のマージ後）:
   1. App の権限が [§2.2](#sec-2-2) のとおりであることを確認する（[§11](#sec-11)）。
   2. 読み取り専用のトークンを作り、`gh` を差し替える（[§6.1](#sec-6-1)）。
   3. ルールセットの `dismiss_stale_reviews_on_push` を `true` にする（[§7](#sec-7)）。
4. **実地の検証**（[§10.2](#sec-10-2)）: 切り替えの後に行い、結果を実装 Issue のコメント（Bot）に残す。検証が済んだら、本書のステータスを更新する。

- 2 と 3 の間は、Bot のサブコマンドは使えるが、個人 `gh` はまだ書き込める状態になる。この間は、これまでどおり文書の禁止で守る。
- 3 の後で、`review-sync.sh` の既存のサブコマンドが Bot の設定の無い端末で書き込みに失敗することは、[§6.3](#sec-6-3) のとおり想定どおりの動作である。

---

<a id="sec-10"></a>

## 10. テスト計画

<a id="sec-10-1"></a>

### 10.1 自動テスト（`tests/test_review_sync.sh`、`gh` のモック）

既存のモックの方法（`PATH` の先頭にモックの `gh` を置き、呼び出しの引数と `GH_TOKEN` をログに残す）を使う。CI（`npm run test:orchestrator`）で実行される。

| ID    | 内容                                                                                                                          | 期待値                                                                                                                                        |
| ----- | ----------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| GW-01 | Bot の設定ありで `issue-create --title T --body-file F --label L`                                                             | モックの `gh issue create` が Bot のトークン（`GH_TOKEN`）付きで呼ばれ、`--title` と `--label` がそのまま渡る。本文は整形した一時コピーが渡る |
| GW-02 | Bot の設定なしで、`issue-create` / `issue-close` / `issue-reopen` / `issue-label` のそれぞれ                                  | 終了コードが 0 以外。標準エラーに Bot の設定が無い旨が出る。モックの `gh` が**呼ばれない**（ログが空）                                        |
| GW-03 | `issue-close 12 --comment "理由"`（`--reason` 省略）と、`--reason "not planned"`、`--duplicate-of 7` を付けた場合             | `gh issue close 12` に `--comment` と、指定した `--reason` / `--duplicate-of` がそのまま渡る                                                  |
| GW-04 | `issue-close 12`（`--comment` なし）と、`--comment ""`                                                                        | 終了コードが 0 以外。モックの `gh` が呼ばれない                                                                                               |
| GW-05 | `issue-reopen 12`（コメントあり・なし）                                                                                       | `gh issue reopen 12` が呼ばれ、コメントがあれば `--comment` が渡る                                                                            |
| GW-06 | `issue-label 12 --add-label a --remove-label b`                                                                               | `gh issue edit 12 --add-label a --remove-label b` が呼ばれる                                                                                  |
| GW-07 | `issue-label 12`（ラベルの指定なし）と、`issue-label 12 --title X`                                                            | 終了コードが 0 以外。モックの `gh` が呼ばれない                                                                                               |
| GW-08 | 番号に数字以外（`issue-close abc --comment x`、`--duplicate-of x`）                                                           | 終了コードが 0 以外。モックの `gh` が呼ばれない                                                                                               |
| GW-09 | 本文・コメントにトークンの形の文字列（`ghs_` + 36 文字）や秘密鍵ヘッダーを含めた `issue-create` / `issue-close` / `pr-create` | 終了コードが 0 以外。モックの `gh` が呼ばれない                                                                                               |
| GW-10 | 既存のテスト（`pr-create` ほか）                                                                                              | すべて合格のまま（既存のサブコマンドの戻り方は変えない）                                                                                      |

<a id="sec-10-2"></a>

### 10.2 実地の検証（切り替えの後、実際の結果を見る）

[指針 10](../core-principles.md#guideline-10) に従い、引数ではなく GitHub 側の実際の結果を確かめる。**害の無い対象**で行う。

- **準備**: 検証用のブランチ 2 本（`gw-verify-base` と `gw-verify-head`）を `git push` し、Bot で `gw-verify-head` → `gw-verify-base` の PR を作る（`main` ではないので、万一書き込めてしまっても害が無い）。検証用の Issue を 1 件、Bot で起票する。
- **実行者**: 人間、または人間がこの検証のために明示的に指示したエージェント。否定の検証（GW-L01〜L05）は、**書き込めないことを確かめるために、あえて書き込みを試す**ものなので、人間の指示がある場合に限る。
- **順序**: 害の最も小さい GW-L01 から行う。GW-L01 が**成功してしまった**場合は、そこで止めて、トークンの設定を見直す（残りの否定の検証を行わない）。

| ID     | 個人 `gh` で実行すること                                                                                                                         | 期待値                                                                         |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| GW-L01 | 検証用 Issue に `gh issue edit <N> --add-label documentation`                                                                                    | 権限エラーで失敗し、ラベルは付かない                                           |
| GW-L02 | `gh issue close <検証用 Issue>` / `gh issue create`（タイトルは検証用と分かるもの）                                                              | どちらも権限エラーで失敗する                                                   |
| GW-L03 | 検証用 PR に `gh pr review --approve`                                                                                                            | 権限エラーで失敗する（Bot が作者なので、422 ではなく権限エラーになること）     |
| GW-L04 | 検証用 PR に `gh pr merge --merge`                                                                                                               | 権限エラーで失敗し、`gw-verify-base` は変わらない                              |
| GW-L05 | 検証用 PR に `gh pr comment`                                                                                                                     | 権限エラーで失敗する                                                           |
| GW-L06 | `gh pr view` / `gh pr checks` / `gh issue view` / `gh api repos/<owner>/<repo>/rulesets`                                                         | すべて成功する（失敗したものがあれば、トークンに足りない読み取り権限を加える） |
| GW-L07 | `git push` で `gw-verify-head` に空コミットを追加する                                                                                            | 成功する（`gh` の認証と無関係であることの確認）                                |
| GW-L08 | Bot で、検証用 Issue に `issue-label`（付ける・外す）→ `issue-close --comment` → `issue-reopen` → `issue-close --reason "not planned" --comment` | すべて成功し、タイムラインの実行者が `<app-slug>[bot]` になっている            |
| GW-L09 | `main` 向けの PR で、人間が承認した後に push する（実装の後の最初の PR で、修正が出たときに観測すればよい）                                      | 承認が外れる（`dismiss_stale_reviews_on_push: true` の確認）                   |

- **片付け**: 検証用 PR はブラウザで閉じ、検証用のブランチ 2 本は削除する（人間）。検証用 Issue は GW-L08 の最後でクローズ済み。
- **記録**: 各 ID の結果（成功・失敗、エラーの文面の要点）を、実装 Issue に Bot でコメントする。

---

<a id="sec-11"></a>

## 11. 人間に確認が必要な事項

1. **App の権限の実際の値**: 運用規約 §3 の表（Issues `Read & write`、Contents `Read-only`）と、GitHub の App の設定画面が一致しているか。特に Issues の書き込みは、Bot での実績が確認できなかった（[§2.2](#sec-2-2)）。一致していなければ、規約の表か App の設定のどちらを正とするかを決める。
2. **読み取り専用トークンの対象**: どのリポジトリを読めるようにするか（同じ端末のほかのリポジトリへの影響。[§6.3](#sec-6-3)）。Organization が fine-grained token を許可しているか、承認が必要か。有効期限をどのくらいにするか。
3. **ルールセットの変更**: `dismiss_stale_reviews_on_push: true` の影響（[§7](#sec-7) の 2: 追従の後に承認する順序）を受け入れるか。
4. **人間の CLI での書き込み**: 人間がブラウザ以外（CLI）で書き込む場面が残るか。残る場合は、エージェントのペインと共有しない方法を人間が選ぶ（本設計では定めない）。
