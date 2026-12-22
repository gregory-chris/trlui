---
description: Commit after finishing a task, feature, or bugfix
alwaysApply: true
---

# Commit after done

After completing a task, feature, or bugfix:

1. Confirm the Definition of Done / fix is verified.
2. Stage only the files for that work (no secrets, no IDE settings).
3. Create a git commit with a concise Conventional Commit message (`feat:`, `fix:`, `chore:`, `test:`, `refactor:`).
4. Prefer one logical unit per commit (one `.tasks` unit or one bugfix).

Do not leave finished work uncommitted. Branch and PR policy: `.claude/rules/stay-on-branch.md`.
