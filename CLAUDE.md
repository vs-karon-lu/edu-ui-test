# CLAUDE.md

這個檔案是給 Claude Code 的專案層指示。

## Commit 規則

- **不要主動 commit**，除非使用者明確說「commit」
- Commit 前先檢查 diff：若 `.claude/settings.json` 的變動只有自動追加的機器路徑（`Bash(git -C /Users/...)`），**跳過該檔案，不納入 commit**
- Commit message 使用 `skills/git-commit.md` 的格式

## Branch 規則

詳見 `skills/git-branch.md`。
