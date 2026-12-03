# 導入と利用の前提

## 前提

- `herdr --version` / `herdr --help` で利用中の Herdr を確認する（自動更新はしない）。
- 公式 **herdr** Skill を導入しておく（`herdr --skill` 等、当時の公式手順に従う）。

## インストール・更新と日常操作

- **インストール・更新**: [distribution-install.md](distribution-install.md)（配置先: `~/.agents/skills/herdr-orchestration`、CLI: `~/.local/bin/herdr-orchestrator`）。
- **日常操作（CLI リファレンス）**: [public-cli.md](public-cli.md)（`HERDR_ENV=1` のペインから `herdr-orchestrator` コマンドを実行）。
- **Task Registry 格納場所**: `${XDG_STATE_HOME:-~/.local/state}/herdr-orchestrator/tasks/`（JSON ファイルの直接編集は禁止。必ず `herdr-orchestrator` CLI 経由で操作する）。
