# 配布パッケージ・CI・自動リリース設計

配布用インストーラの利用者向け手順は [distribution-install.md](../skills/herdr-orchestrator/references/distribution-install.md)、開発時ローカルインストールは [dev-local-install.md](dev-local-install.md) を参照。本書はリポジトリ保守者向けの配布パッケージ仕様・GitHub Actions CI/Release ワークフロー設計・インストーラ内部復旧モデル・将来 `update` 仕様の正本である。

※ **対象動作環境**: **WSL2（Ubuntu）** 限定。Windows ネイティブ環境および macOS への対応は不要。電源断、WSL 強制終了、SIGKILL からの自動復旧は保証対象外とし、通常のスクリプトエラーやシグナル中断に対する既存インストールの保護・復旧を保証する。

---

## 1. 配布パッケージ仕様（Release Tarball）

### 1.1 アーカイブ構成

配布パッケージはリポジトリ全体のソースではなく、Skill 実行に必要なファイルツリーのみで構成する。

- **アーカイブ名**: `herdr-orchestration-vX.Y.Z.tar.gz`
- **チェックサム**: `herdr-orchestration-vX.Y.Z.tar.gz.sha256`
- **アーカイブ含有物**:
  - `SKILL.md` (Skill 定義正本)
  - `scripts/` (`herdr-orchestrator`, `task-registry.py`, 内部 Python モジュール群)
  - `references/` (エージェント参照用リファレンス群)
  - `LICENSE` (MIT ライセンス全文)

※ テスト（`tests/`）、リポジトリ設計書（`docs/`）、CI 設定、開発用スクリプトはパッケージに含めない。
※ アーカイブ内には通常ファイルおよびディレクトリのみを含め、シンボリックリンク、ハードリンク、特殊デバイスファイル等は含めない。

### 1.2 アーカイブ作成コマンド

```bash
tar -czf "herdr-orchestration-${VERSION}.tar.gz" \
    -C skills/herdr-orchestrator \
    SKILL.md scripts references \
    -C ../.. LICENSE
```

展開先で直下に `SKILL.md` / `scripts` / `references` / `LICENSE` が配置されるルート構成とする（リポジトリ直下の `setup.sh` 経由の導入では `SKILL.md` / `scripts` / `references` のみをコピーするため `LICENSE` は配置されない）。

### 1.3 完全性と真正性の保証方針

- **完全性（Integrity）の確認**:
  - SHA256 チェックサムファイル（`.sha256`）を配布物と同一の Release アセットとして提供する。
  - インストーラおよび更新 CLI は、ダウンロード後にローカルでハッシュ値を計算して照合し、通信経路上の欠損やダウンロード破損を検知する。
- **真正性（Authenticity）の担保とリダイレクト制御**:
  - チェックサム照合は「ダウンロードした tarball がチェックサムファイルと一致すること」を保証するものであり、配布元そのものの真正性を単独で証明するものではない。
  - 配布元 URL を公式リポジトリ（`https://github.com/okinawa-systembit/herdr-orchestration`）に厳密に固定し、HTTPS 通信を必須とする。
  - GitHub Release アセット取得時のリダイレクト先は、GitHub が管理する正規の配布ドメイン（`github.com`, `raw.githubusercontent.com`, `*.githubusercontent.com`）に限定し、未知の外部ドメインへのリダイレクトは拒否する。
  - 将来的なセキュリティ要件の強化として、GitHub Artifact Attestations（ビルド証明）や署名検証の導入を検討可能な設計とする。

### 1.4 バージョン命名規則と成果物の不変性ポリシー

- **SemVer 規則の強制**:
  - 正式リリースタグは `^v[0-9]+\.[0-9]+\.[0-9]+$`（例: `v0.1.0`）とする。
  - プレリリースは `^v[0-9]+\.[0-9]+\.[0-9]+-[a-zA-Z0-9.]+$`（例: `v0.1.0-rc.1`）とする。
  - 不正な形式のタグ（例: `v-test`, `v-next`）でのリリース作成はワークフロー冒頭で拒否する。
- **リリースの不変性（Immutability）の徹底**:
  - 一度公開されたリリース成果物は**完全不変（Immutable）**とする。同名タグに対する再パッケージングやアセットの上書き公開（破壊的再公開）は禁止する。
  - 修正が必要な場合は、必ずパッチバージョンをインクリメント（例: `v0.1.1`）して新しいリリースとして公開する。

---

## 2. GitHub Actions 自動リリースワークフロー

### 2.1 トリガー方針と安全設計

- **トリガー**: `push: tags: ['v*']` および手動実行 `workflow_dispatch`
- **意図しないリリースの防止**:
  - 通常の `main` へのプルリクエストマージ（リポジトリ専用スキル `.agents/skills/` や設計ドキュメントの修正など）ではアクションは**起動しない**。
  - 開発者が明示的にバージョンタグをプッシュ、または手動 dispatch したときのみ実行される。
- **手動実行（`workflow_dispatch`）時の実行コンテキストと対象コミット**:
  - GitHub Actions の仕様上、手動実行時のワークフロー定義自体はディスパッチを実行したブランチ（通常 `main`）からロードされるが、`resolve` ジョブで指定タグから解決されたコミット SHA を Reusable CI（`ci.yml`）および `release` ジョブのチェックアウト ref として厳格に引き渡す。これにより、手動実行時でも検証・パッケージング対象のコードは指定タグのコミット SHA に完全に固定される。
  - リリース対象コミットに所定のテスト定義が含まれている前提で動作するため、手動指定時も SemVer に準拠した有効なリリースコミットを指定する。
- **権限（Permissions）の最小化方針**:
  - ワークフロー全体での不用意な権限剥奪（トップレベル設定による意図しない全権限の一律 none 化）を防止しつつ最小権限（Least Privilege）を確立するため、各ジョブ単位で明示的に権限を宣言する。`resolve` ジョブおよび `verify` ジョブ（Reusable CI 含む）には `permissions: contents: read` を付与し、Release 作成が必要な `release` ジョブにのみ `permissions: contents: write` を明示付与するジョブ単位の最小権限ポリシーを採用する。
- **並行実行制御（`concurrency`）の適用範囲と重複実行防止**:
  - プルリクエスト（PR）への連続プッシュ時や、同一ブランチでの連続コミット時に古いアクションが滞留・並行して実行されるのを防ぐため、CI ワークフロー単位で `concurrency` を導入する。
  - `concurrency: group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}, cancel-in-progress: true` により並行制御を行う。
    - **キーの分割**: PR イベント時は PR 番号（`${{ github.event.pull_request.number }}`）をキーとし、同一 PR への連続 push 時の先行ジョブを自動キャンセルする。push イベント時は Git ref（`${{ github.ref }}`、例: `refs/heads/main`）をキーとし、同一ブランチへの連続 push 時の先行ジョブを自動キャンセルする。
    - **PR と main 実行の独立性**: PR 番号とブランチ名は異なるグループキーとなるため、PR の実行とマージ後の main push 実行は相互にキャンセルせず、それぞれの最新状態が独立して検証される。
    - **Release ワークフローへの非適用**: `release.yml` には無条件に `cancel-in-progress: true` を適用しない。タグ検証、tarball ビルド、アセット添付などの不可逆な公開処理が途中で強制中断されるリスクを回避するためである。
    - **キャンセルの性質**: `concurrency` は先行ジョブへのキャンセル要求であり、ステップ実行中のタイミングによっては即時停止しない場合がある。
- **PR マージ結合テストの維持と参照消失エラー対策**:
  - **マージ結合テストの維持**: `pull_request` イベントでは、PR ブランチ単体ではなく最新の base（`main`）と結合した「仮想マージ結果（`refs/pull/<PR番号>/merge`）」をテストすることで、マージ後に発生し得る競合やテスト破損を事前に検知する品質保証水準（マージゲート）を維持する。
  - **参照消失とジョブ起動の競合モデル**: PR がマージまたはクローズされると、GitHub 側の仮想マージ参照（`refs/pull/<PR番号>/merge`）は即座に削除・無効化される。ジョブ実行条件 `if: github.event.pull_request == null || github.event.pull_request.state == 'open'` は、イベント発火時点で既にクローズされていた不要な実行（遅延起動や手動再実行など）をスキップするガードとして機能する。
  - **競合の限界と複合アプローチ**: ただし、`github.event.pull_request.state` はワークフロー起動時のイベントペイロードのスナップショットであるため、キュー滞留中に PR がマージ・クローズされた場合、参照消失とチェックアウト実行の競合を完全に排除できるものではない。このため、`concurrency` による古い実行の即座キャンセルによってキュー滞留時間を極小化し、競合発生確率を低減する設計とする。万一マージ直後に取り残された古い PR ジョブで参照消失による checkout エラーが生じた場合でも、マージ後の `main` への push CI が独立して実行されて最新コミットが検証されるため、リポジトリ全体の整合性は維持される。
  - **Reusable 呼び出し時の優先度**: Reusable Workflow（`workflow_call`）から `inputs.target_ref` が渡された場合はそれが最優先され、タグ・コミット固定のリリース検証要件も完全に維持する。

### 2.2 採用アクションライブラリ（最新版）

| ライブラリ             | 採用バージョン  | 役割                                             |
| :--------------------- | :-------------- | :----------------------------------------------- |
| `actions/checkout`     | `v7` (`v7.0.1`) | リポジトリの安全なチェックアウト                 |
| `actions/setup-python` | `v7` (`v7.0.0`) | Python 3 実行環境（ユニットテスト用）            |
| `actions/setup-node`   | `v7`            | Node.js 実行環境（Prettier / markdownlint 用）   |
| `gh` CLI               | ランナー標準    | 公式 GitHub CLI によるリリース作成・アセット添付 |

### 2.3 ワークフロー設計（CI・Release の検証対象コミット一致保証）

テスト・リント検証手順を重複定義しないため、GitHub Actions の **Reusable Workflows (`workflow_call`)** を採用する。

手動リリース（`workflow_dispatch`）時にも CI と配布物が同一コミットを対象とすることを保証するため、**最初の `resolve` ジョブで解決した同一のタグ/ref を Reusable CI（`ci.yml`）と `release` ジョブの双方に渡す構成**とする。

また、プロセスハング防止のため `timeout-minutes: 10` を設定し、Node.js は最新 LTS の **Node.js 24** を使用する。

- 共通 CI ワークフロー: `.github/workflows/ci.yml`
- リリースワークフロー: `.github/workflows/release.yml`（`resolve` → `verify` → `release` の直列構成）

---

## 3. インストーラ（`install.sh`）の安全な配置切替と復旧モデル

インストーラは途中で障害が発生しても、既存の正常なインストール環境を破壊しないよう安全に動作する。各 rename 操作は原子的だが、切替全体としては極小の移行期間が存在することを前提とし、プロセス内異常時は自動ロールバック復旧する。

1. **パイプ切断保護**: スクリプト全体を `main() { ... }` 関数でラップし、末尾で `main "$@"` を呼ぶ。冒頭に `set -euo pipefail` を指定する。
2. **事前環境確認**: `curl`, `tar`, `python3`, `flock` の存在確認。
3. **インストール排他ロック**: `~/.agents/skills/.herdr-orchestrator.install.lock` に対し、`flock -n 200` による非ブロッキング排他ロックを取得。
4. **バージョン解決・ダウンロード・SHA256 検証**: `--version` 未指定時は最新安定版を取得。GitHub 管理下の正規ホストへの HTTPS リダイレクトのみ許可し、SHA256 を照合。
5. **アーカイブ安全性検証**: 展開前に `tar -ztf` / `tar -tvf` で絶対パス・`..`・シンボリックリンク・特殊ファイル・許可ツリー外ファイルを拒否。
6. **Staging 展開と事前動作検証**: 一時ステージングディレクトリへ展開し、実行権限設定後に `scripts/herdr-orchestrator --help` を事前検証。
7. **配置切替と障害モデル**:
   - 既存配置がある場合は一時バックアップへ `mv` 退避し、ステージングを正式配置先へ `mv` 配置。
   - プロセス内障害（通信断、展開・検証失敗、SIGINT/SIGTERM/SIGHUP）は `trap` で自動ロールバック復旧。ロールバック失敗時はバックアップを削除せず手動復旧手順を表示。
   - 外部強制終了（SIGKILL、電源断、WSL 強制終了）からの自動復旧は保証対象外。
8. **CLI シンボリックリンク更新**: `~/.local/bin/herdr-orchestrator` を更新（通常ファイル・ディレクトリが存在する場合はデフォルト拒否、`--force` のみ上書き）。

---

## 4. 将来仕様: `herdr-orchestrator update`

現行版では `herdr-orchestrator update` コマンドは未実装であり、更新は `install.sh` 再実行で行う。将来 `update` CLI を実装する際の方針は以下の通り。

- **コマンド**: `herdr-orchestrator update [--version <tag>] [--force] [--dry-run]`
- **`HERDR_ENV=1` の免除**: セッション外から実行可能とする。
- **自動更新の禁止**: バックグラウンドでの自動更新は行わない。
- **排他制御**: `install.sh` と同一のインストールロック（`~/.agents/skills/.herdr-orchestrator.install.lock`）を使用。通常の Orchestrator CLI 処理にはロックを追加しない。
- **実行中タスクの事前確認（Fail-Closed）**: 未完了タスク（`dispatched` / `in_progress` / `completion.status == processing`）が存在する場合はデフォルト拒否（`--force` で明示上書き）。
- **開発インストールの保護**: git checkout ツリー検知時は警告して中止（`--force` 要求）。
- **Registry スキーマ互換性**: 新旧 CLI 間で canonical schema の下位互換性を維持。

---

## 5. 開発用インストールとの対比

| 項目                 | 開発用（`dev-local-install.sh`）       | 配布用（`install.sh` / 将来: `update`）                  |
| :------------------- | :------------------------------------- | :------------------------------------------------------- |
| **入手元**           | ローカル checkout ツリー               | GitHub Release Tarball                                   |
| **前提条件**         | git リポジトリクローン済み             | curl, tar, python3, flock（git 不要、WSL2 Ubuntu）       |
| **配置先**           | `~/.agents/skills/herdr-orchestration` | `~/.agents/skills/herdr-orchestration`（同一）           |
| **CLI リンク**       | `~/.local/bin/herdr-orchestrator`      | `~/.local/bin/herdr-orchestrator`（同一）                |
| **切り替え・復旧**   | 手動再実行                             | ステージング切替 (各 mv) + 自動ロールバック              |
| **実行中タスク制御** | 開発者の責任                           | デフォルト更新拒否 (Fail-Closed) + 運用制約              |
| **更新方法**         | `npm run install:orchestrator-dev`     | `install.sh` 再実行（将来: `herdr-orchestrator update`） |
