# 配布インストール・更新・アンインストール

GitHub Releases の Release Tarball を使って、リポジトリを clone せずに導入・更新する手順です。

- **対象動作環境**: WSL2（Ubuntu）
- **前提コマンド**: `curl`, `tar`, `python3`, `flock`
- **配置先（既定）**:
  - Skill: `~/.agents/skills/herdr-orchestration`
  - CLI シンボリックリンク: `~/.local/bin/herdr-orchestrator`

---

## 1. インストール

```bash
# 最新安定版のインストール
curl -fsSL 'https://raw.githubusercontent.com/okinawa-systembit/herdr-orchestration/main/install.sh' | bash

# バージョン指定・ドライラン（ファイル変更なし）
curl -fsSL 'https://raw.githubusercontent.com/okinawa-systembit/herdr-orchestration/main/install.sh' | bash -s -- --version v0.1.0 --dry-run
```

スクリプト内容を事前に確認してから実行する場合（2 ステップ手順）:

```bash
curl -fsSL 'https://raw.githubusercontent.com/okinawa-systembit/herdr-orchestration/main/install.sh' -o /tmp/herdr-install.sh
less /tmp/herdr-install.sh
bash /tmp/herdr-install.sh
rm /tmp/herdr-install.sh
```

`~/.local/bin` が `PATH` に含まれていない場合は、シェル設定（`~/.bashrc` 等）へ追加してください:

```bash
export PATH="${HOME}/.local/bin:${PATH}"
```

### オプション

- `--version <tag>`: インストールするタグを指定（既定: 最新安定版リリース。プレリリースは除外）
- `--dest <path>`: Skill の配置先を変更（既定: `~/.agents/skills/herdr-orchestration`）
- `--bin-dir <path>`: CLI シンボリックリンク先を変更（既定: `~/.local/bin`）
- `--dry-run`: ファイルを変更せず実行予定内容を表示
- `--force`: 既存の開発用インストール（git の配置先）や、シンボリックリンクではない CLI ファイルを上書きして続行
- `-h, --help`: ヘルプを表示

---

## 2. 更新（アップデート）

バックグラウンドでの自動更新は行いません。更新するときはインストール時と同じ `install.sh` を再実行します（`HERDR_ENV=1` は不要）。

```bash
curl -fsSL 'https://raw.githubusercontent.com/okinawa-systembit/herdr-orchestration/main/install.sh' | bash
```

### 更新時の注意

- 更新処理中は、他のペインで Orchestrator CLI（`handoff` や `result-submit` 等）を実行しないでください。
- `install.sh` は未完了タスクを自動では確認しません。更新の前に `herdr-orchestrator task-list` 等で未完了タスクが無いことを自分で確認してください。
- 途中で通信エラーや検証失敗が起きた場合は、既存インストールへ自動ロールバックされます。

---

## 3. アンインストール

配置された Skill ディレクトリと CLI シンボリックリンクを削除します。Task Registry や Role Binding（`${XDG_STATE_HOME:-~/.local/state}/herdr-orchestrator/`）は別管理のため、履歴を残したい場合は消さずにおきます。

```bash
rm -rf ~/.agents/skills/herdr-orchestration
rm -f ~/.local/bin/herdr-orchestrator

# 状態ファイル（Task Registry / Role Binding）も完全に削除したい場合のみ
# rm -rf "${XDG_STATE_HOME:-$HOME/.local/state}/herdr-orchestrator"
```
