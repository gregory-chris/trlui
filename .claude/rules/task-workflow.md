---
description: Follow .tasks units, verify DoD, update progress
alwaysApply: true
---

# Task workflow

- Implement from `.tasks/0N-*.md`. Respect wave order and Depends On in `.tasks/INDEX.md`.
- Stay inside the task’s file ownership; Wave 2/4 parallel tasks must not edit each other’s trees.
- Match Spec § sections listed on the task; do not expand scope.
- Run the task’s Testing & Verification steps before calling it done.
- Update `.tasks/INDEX.md` status (`In Progress` → `Done`) when finished.
- Prefer injectable bases (`TrluiPaths::from_base`) so tests never touch real `~/.trlui/`.
