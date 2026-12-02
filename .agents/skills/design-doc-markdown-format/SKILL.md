---
name: design-doc-markdown-format
description: >-
  Formats and lints Markdown after creating or editing Herdr Orchestrator design
  documents. Use when changing AGENTS.md, docs/herdr-orchestrator-design.md,
  docs/herdr-orchestrator/*.md, docs/herdr-orchestrator-*.md,
  docs/herdr-agent-review-guidelines.md, docs/reviews/*.md, or when
  the user mentions 設計書, design doc, or Markdown formatting in this repo.
---

# Design doc Markdown format

Markdown を作成・変更したら、リポジトリルートで以下を実行して整形と lint を通す（CI の `verify` でも `npm run check:md` が必須チェックとして実行される）。

```bash
npm run format:md && npm run check:md
```

- `check:md` は Prettier・markdownlint-cli2・`check_docs_status.py`・`check_markdown_links.py` をまとめて検証する（`node_modules` が無い場合は先に `npm ci`）。
- 編集ルール（章番号・アンカー・目次・ステータス）は [AGENTS.md](../../../AGENTS.md)、設計ワークフローは [repo-workflow §4](../repo-workflow/SKILL.md#worker-designer) を参照する。
