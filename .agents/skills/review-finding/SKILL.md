---
name: review-finding
description: >-
  Validates, standardizes, and creates GitHub Finding Issues from code review
  findings. Ensures severity/blocking consistency, deduplication, and
  post-merge verification lifecycle.
---

# review-finding — GitHub Finding Issue 起票・管理 Skill

GitHub 管理対象レビュー（通常 PR レビュー、ワイドレビュー等）で検出された未解決指摘（マージ前是正または将来追跡 `defer`）を **GitHub Finding Issue** として起票・管理するためのリポジトリ専用 Skill（ローカル内部レビュー完結時は起票しない）。権限境界と実行条件の正本は **[repo-workflow §7](../repo-workflow/SKILL.md#github-write-matrix)** および **[GITHUB_WRITE_ROLES_DESIGN.md §5](../../../docs/reviews/GITHUB_WRITE_ROLES_DESIGN.md#sec-5)** に従う。

## 1. 起票前の確認（3 点）

1. **重複確認**: `gh issue list --label review-finding --state all` 等で既存 Finding との重複がないこと（重複時は起票を中止し既存 Issue を報告）。
2. **根拠と判定の整合**: 対象ファイル・発生条件・影響・客観的根拠が揃い、重大度（P0〜P3）・Blocking 判定・ラベル（`review-finding,severity:pX,status:ready-to-fix`、Blocking のみ `blocking:yes`）が [criteria.md](../repo-review/references/criteria.md#review-principles) と整合していること。レビュー担当の判定を独断で改変しない（矛盾時は差し戻す。反証確認の記載は必須ではない）。
3. **是正完了条件**: 修正確認に使える客観的な是正完了条件と回帰テスト要件があること。

## 2. 起票とライフサイクル（Bot 操作）

- **起票（Bot）**: 本文を `.input/tmp/finding-<id>.md` に用意し、`bash scripts/review-sync.sh issue-create --title "[Finding] <PR/ScopeID>-<連番>: <概要>" --body-file .input/tmp/finding-<id>.md --label "review-finding,severity:<pX>,status:ready-to-fix[,blocking:yes]" && rm -f .input/tmp/finding-<id>.md` で起票し、検出元 PR / Issue に相互リンクする。
- **修正 PR のリンク方式**: Finding Issue の修正 PR 本文には原則 **`Refs #<FindingIssue番号>`** を記載する（マージ時の自動クローズにせず、再検証を経て閉じる）。
- **Phase 1（マージ後再検証）**: 人間による PR マージ後、依頼元エージェントがマージコミット SHA に対してテストおよび是正完了条件を検証し、`bash scripts/review-sync.sh comment-issue` で結果を記録する。
- **Phase 2（ラベル更新・クローズ / 再オープン）**: 再検証合格後、**メイン（Bot）**が `bash scripts/review-sync.sh issue-label <N> --remove-label status:ready-to-fix --add-label status:verified` および `bash scripts/review-sync.sh issue-close <N> --comment "<再検証合格 SHA 等>"` を実施する（再検証失敗時は `issue-reopen`。人間がブラウザで行ってもよい）。
