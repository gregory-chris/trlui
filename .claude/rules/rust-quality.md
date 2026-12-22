---
description: Rust quality bar for Trlui implementation
alwaysApply: true
---

# Rust quality

- Prefer `thiserror` for library errors and typed outcomes over stringly failures.
- Fail closed on destructive or irreversible paths; surface clear errors to UI/CLI.
- Add or update unit/integration tests named in the task when behavior is specified.
- After substantive edits: `cargo check` (and `cargo test` for the touched package(s) when the task requires it).
- No `unsafe` unless unavoidable and commented with why.
- Comments describe current behavior only; keep them short.
