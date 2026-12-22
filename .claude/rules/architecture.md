---
description: Crate boundaries, async runtime, and config ownership
alwaysApply: true
---

# Architecture invariants

- `trlui-core` and `trlui-cli` must never depend on `gpui`, `gpui-component`, `alacritty_terminal`, or `tokio`.
- All async work uses `smol` (GPUI’s executor family): `smol::process`, `smol::channel`, `smol::Timer`.
- Only `AppState` mutates persisted config and drives the debounced/atomic `config.json` writer.
- Keep headless logic in `trlui-core`; UI and process entities stay in `trlui-app`.
- Pin crate versions to Spec §2.2; do not bump without an explicit request.
