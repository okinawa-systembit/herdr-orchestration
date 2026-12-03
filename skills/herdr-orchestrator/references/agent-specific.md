# エージェント固有のトラブル対処と設定

利用するエージェント CLI の仕様によって、`herdr-orchestrator` の実行承認や環境変数伝搬に調整が必要になる場合があります。以下は症状別の対処と既知の例です。

---

## 1. 実行承認で CLI が止まる場合

エージェントの自律実行中に、読み取り系や結果提出の `herdr-orchestrator` コマンドが毎回承認プロンプトで停止する場合は、エージェント側の許可ルール（allowlist）を設定します。

### 既知の例: Codex CLI（`execpolicy`）

`~/.codex/rules/default.rules` に許可ルールを追加します（コマンド名や設定形式はバージョンによって変わりうるため、`codex --help` 等で最新の仕様を確認してください）。

```python
# 読み取り・診断系（自動許可）
prefix_rule(pattern=["herdr-orchestrator", ["doctor", "task-status", "task-result", "task-list"]], decision="allow")
prefix_rule(pattern=["herdr-orchestrator", "identity", "show"], decision="allow")
prefix_rule(pattern=["herdr-orchestrator", "role", "show"], decision="allow")

# メンテナンス系（自動許可: 内部メタデータ整理）
prefix_rule(pattern=["herdr-orchestrator", "cleanup-registry"], decision="allow")

# 結果提出（自動許可）
prefix_rule(pattern=["herdr-orchestrator", "result-submit"], decision="allow")
```

- **副作用を伴うコマンド（`role set`, `role clear`, `handoff`）の扱い**: Role Binding の書き換え・UI 表示名変更・他ペインへの送信を伴うため、自動許可（`allow`）からは外し、人間の承認を経て実行することを推奨します。`role` 全体を一括許可すると `role clear --all --global` まで自動実行されるリスクがあります。
- 実行環境の安全判定（例: Cursor の Auto-review）で `result-submit` 等がブロックされた場合は、引数を言い換えて回避せず、人間に承認を求めてください。

---

## 2. ペイン ID が誤って伝わる場合（`caller_not_task_participant` 等）

エージェントが複数のペインで共有バックグラウンドデーモンや常駐シェルプロセスを再利用している場合、最初に起動したペインの環境変数（`HERDR_PANE_ID` 等）が別ペインに残留し、タスク受信時の本人確認（`caller_not_task_participant`）で安全停止することがあります。

### 既知の例: Codex CLI（共有デーモンが有効な場合の推奨設定）

共有デーモン（`app-server`）が有効な環境で `caller_not_task_participant` が発生する場合は、共有デーモンを無効化して各ペインのシェルプロセスツリー配下で動作させることを推奨します（詳細は Herdr 公式 [#4649](https://github.com/herdrdev/herdr/issues/4649) を参照。オプション名や設定キーはバージョンによって変わりうるため、実行前に `codex --help` で確認してください）。

1. **恒久設定**:
   ```bash
   codex features disable daemon_auto_start
   ```
   または `~/.codex/config.toml` の `[features]` テーブルに `daemon_auto_start = false` を追加します（既に `[features]` がある場合は重複宣言せず 1 行のみ追加）。
2. **デーモンの停止と再起動**:
   他のペインで実行中のセッションがないことを確認した上で、デーモンを停止して各ペインで再起動します。
   ```bash
   codex app-server daemon stop
   ```
3. **単一セッションでの一時回避**:
   設定を変更せず起動オプションで回避することもできます（`codex --help` で対応を確認してください）。
   ```bash
   codex --no-daemon
   ```
