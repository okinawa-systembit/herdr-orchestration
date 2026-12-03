# Logical roles と Role Binding

## 標準ロールと日本語・カスタムロール名

| 標準 Role（Pattern A 対応） | 用途                 |
| --------------------------- | -------------------- |
| `design`                    | 設計・仕様           |
| `reviewer`                  | コード・設計レビュー |
| `implementer`               | 実装と実装伴うテスト |
| `orchestrator`              | 委譲・進行確認       |

- CLI は暗黙の自然言語同義語変換を持たず、`role set` で登録したロール名（NFKC 正規化＋ASCII 小文字化）をそのまま保存・照合する。
- 標準 4 ロール以外にも任意の日本語・カスタムロール名（例: `調査`, `レビュワー`, `実装担当`）を登録できる。システム予約値 `"unbound"` は登録できない。
- 日本語ロール名と英語ロール名（例: `レビュワー` と `reviewer`）や表記揺れ（`レビュワー` と `レビュアー`）は別ロールとして扱われる。同一リポジトリ内で表記を統一し、`handoff --to` には `role show` の登録名を完全一致で指定する。
- `--label` は Herdr UI 表示専用であり、`handoff` の宛先解決には使われない。
- 英語の標準 4 ロールのみ、Role Binding 未登録時に同一 Git worktree 内の Pattern A 命名（`r-<hash16>-<role>`）へフォールバックする。

## Role と `pane_id` の紐づけ（ローカル / グローバル）

Herdr 本体のセッション復元に干渉しないよう `herdr agent rename` は使わず、`herdr-orchestrator role`（`role set` は `HERDR_ENV=1` 必須、`role show` / `role clear` はセッション外可）で論理ロールと `pane_id`・指紋メタデータを管理する。

- **ローカル Role Binding**: 現在の Git リポジトリまたは Non-Git ディレクトリ固有の紐づけ。
- **グローバル Role Binding（`--global`）**: ワークスペースを跨いでどのディレクトリからでも呼び出せる共通ロール。
- **UI ラベル連動**: `role set` 時に Herdr UI のペイン表示名にも自動反映される（`role clear` 時は他スコープの現役ロールが残っていれば表示名を維持し、未バインドになった場合のみ解除）。同一ペインがローカルとグローバルを兼任する場合はローカルの表示名が優先される。

### 自ペイン特定とロール設定の手順

- **自ペイン特定（推測禁止）**: ツール実行環境の再利用により別ペインの環境変数（`HERDR_PANE_ID` 等）が残留することがあるため、エージェントは `role set` でペイン引数を省略・推測してはならない。まず `herdr pane list` を取得し、次の順で自ペインを一意に特定した上で `--pane <pane_id>` を明示する（同一 worktree 内で複数ペインが同じ CWD を共有するため、CWD 単独では判断しない）：
  1. `agent_session.value` が自身のランタイムのセッション ID と一致し、`foreground_cwd` と自身のエージェント種別が矛盾しないペイン。
  2. 上記で特定できない場合、作業ディレクトリ（`foreground_cwd` / `cwd`）と自身のエージェント種別（例: Claude Code / Codex / Antigravity 等）の両方が一致するペインが 1 件のみ存在する場合。
  3. 候補が 0 件または 2 件以上（または矛盾あり）の場合は推測せず、候補一覧を人間に提示して確認する。
- **誤登録の防止**: `handoff` が `worker_role_not_bound` や `role_binding_outdated` で止まったとき、委託先のロールを依頼元自身のペインに誤登録してはならない。
- **人間向けラベルの指定（推奨）**: Herdr UI 上で役割を識別しやすくするため、`--label "<人間向け表示名>"` の明示を推奨する（省略時は CLI がロール名を既定値として設定する）。
- **スコープ変更（ローカル⇔グローバル）の 2 段階移行（推奨）**: UI ラベルの途切れや同名重複を防ぐため、① 新スコープで `role set <role> --pane <pane_id> [--label "<表示名>"] [--global]` を実行し、② 旧スコープで `role clear <role> [--global]` を実行することを推奨する（旧スコープを消し忘れても、以降の `handoff` は `worker_role_scope_ambiguous` で確認停止する）。
- 完了報告時は、設定した論理ロール名と UI 表示名の両方を人間に伝える。

```bash
# 例: 日本語ロール名でローカル登録
herdr-orchestrator role set 実装担当 --pane w15:p1 --label "実装担当"
herdr-orchestrator role set レビュワー --pane w15:p2 --label "レビュワー"

# 例: グローバル共通ロールとして登録
herdr-orchestrator role set 調査 --pane w15:p1 --label "調査 (ログ解析)" --global

# 確認・解除
herdr-orchestrator role show
herdr-orchestrator role clear レビュワー
```

- 対象ペインでエージェントが起動していない場合は `role_target_agent_not_running` で拒否される。
- `foreground_cwd` 不在ペインは既定で `pane_cwd` で代用される（厳格モード `HERDR_ORCHESTRATOR_REQUIRE_FOREGROUND_CWD=1` では拒否）。
- 旧形式の Role Binding（`role_binding_outdated`）は対象ペインで `role set` を再実行して更新する。

## 複数プロジェクト連携（`project`）

別プロジェクトのローカルロールを相互に呼び出すため、各プロジェクトのルートで `herdr-orchestrator project register <alias>` によりカタログへ登録できる（確認: `project show`、解除: `project clear <alias>` / `--all`）。詳細なオプションは `herdr-orchestrator project --help` を参照。
