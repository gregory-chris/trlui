# Task 08: Shortcuts, Menu, 6 s Quit, macOS Bundle & CLI Installer

- **Wave:** 5 (Final integration & packaging)
- **Depends On:** Task 06 (Claude Chat UI), Task 07 (Embedded Terminal)
- **Spec Coverage:** §7.6, §11.2, §12.1, §12.2, §14
- **Plan Reference:** M5.1, M5.2, M5.3, M5.4, M5.5 ([`trlui_implementation_plan.md`](../.foundation/trlui_implementation_plan.md))
- **Status:** Not Started

---

## Goal

Complete the desktop polish and macOS release pipeline: register all global keyboard shortcuts and the native macOS menu bar, implement platform Finder/Config folder helpers, wire the unified bounded 6-second parallel Quit flow across all Claude sessions and terminals, produce the signed `Trlui.app` bundle script with app icon, build the `'trlui'` shell command installer modal, audit cross-platform `#[cfg]` guards, and pass the final macOS acceptance suite.

---

## Prerequisites

- Requires Tasks 01–07 completed and merged so all sidebar, chat, and terminal actions and subprocess shutdown handles are in place.

---

## Files to Create / Modify

```text
crates/trlui-app/src/actions.rs                   # Global GPUI actions & §7.6 keybindings
crates/trlui-app/src/platform/mod.rs
crates/trlui-app/src/platform/macos.rs            # Finder reveal, Open Config Folder, CLI installer, native app menu
crates/trlui-app/src/platform/fallback.rs         # Best-effort Linux/Windows equivalents
crates/trlui-app/src/ui/modals/install_cli.rs     # ~/.local/bin vs /usr/local/bin installer + PATH snippet
crates/trlui-app/src/state/app_state.rs           # Unified Quit coordinator (6 s parallel shutdown + flush + cleanup)
crates/trlui-app/src/main.rs                      # Wire menus, actions, on_window_should_close -> Quit flow
crates/trlui-app/src/ui/chat/status_bar.rs        # Connect Cmd+click -> reveal_in_finder
crates/trlui-app/src/ui/terminal/mod.rs           # Connect Cmd+click -> reveal_in_finder
assets/icons/Trlui.icns                           # Light-style macOS app bundle icon (+ PNG source)
scripts/bundle-macos.sh                           # Release build, cargo-bundle, CLI embed, ad-hoc codesign
```

---

## Detailed Tasks

### 1. Global Keyboard Shortcuts, Native App Menu & Platform Helpers (M5.1 — §7.6)
1. Register GPUI actions & keybindings (`actions.rs`), working consistently whether Sidebar, Chat, or Terminal has focus:
   - `Cmd+N` → New Claude session in target worktree (no-op/disabled if no target worktree or target is `Missing`).
   - `Cmd+T` → New terminal in target worktree (no-op/disabled if no target worktree or target is `Missing`).
   - `Cmd+B` → Toggle sidebar (`config.ui.sidebar_visible`, persisted debounced).
   - `Cmd+.` → Stop running Claude turn in active session.
   - `Cmd+W` and `Cmd+Q` → Both route through the unified Quit flow (§11.2, single-window app).
2. Build native macOS menu bar (`platform/macos.rs`):
   - **Trlui:** About Trlui, **Install 'trlui' Shell Command…**, **Open Config Folder** (opens `~/.trlui/`), Hide, Quit (`Cmd+Q`).
   - **File:** New Session (`Cmd+N`), New Terminal (`Cmd+T`), Add Project…, Close Window (`Cmd+W`).
   - **Edit:** Undo, Redo, Cut, Copy, Paste, Select All.
   - **View:** Toggle Sidebar (`Cmd+B`).
3. Implement `reveal_in_finder(path)` (`open -R <path>` on macOS; `xdg-open <parent>` on Linux; `explorer /select,<path>` on Windows) and `open_config_folder()` (`open ~/.trlui`). Wire `Cmd`+click on the Chat & Terminal status bar path items to `reveal_in_finder`.

### 2. Unified Quit Flow & Bounded 6-Second Parallel Shutdown (M5.2 — §11.2, Plan §3.4)
1. Intercept both window close (`on_window_should_close`) and `Quit` (`Cmd+W` / `Cmd+Q` / Menu Quit):
   - Count sessions currently in `Running` or `Waiting`.
   - If count > 0, display confirmation modal: `"N Claude sessions are still working. Quit anyway?"` (Cancel / Quit).
2. On confirmed quit (or count == 0):
   - Stop **all** live Claude processes and terminals **in parallel** using `StopBudgets::quit()` (`interrupt: 2.5s`, `eof: 1.5s`, `sigterm: 1.5s`; terminal `sighup: 1.5s`), wrapped in a global **6 s** hard deadline that sends immediate `SIGKILL` to any straggler at `t = 5.5s`.
   - Stop all `HEAD` watchers and the IPC server.
   - Synchronously flush `config.json` via `ConfigStore::save_atomic`.
   - Remove socket file (and `trlui.sockpath` if created) and drop `InstanceLock`.
   - Exit cleanly via `cx.quit()`.

### 3. `Trlui.app` macOS Bundle Script & Icon (M5.3 — §12.1)
1. Create a clean, minimal light-style `assets/icons/Trlui.icns` (and keep its source PNG alongside it).
2. Author `scripts/bundle-macos.sh` (`set -euo pipefail`):
   1. `cargo build --release -p trlui-app -p trlui-cli`
   2. `cargo bundle --release -p trlui-app` (verifying `CFBundleIdentifier = dev.trlui.Trlui` and `LSMinimumSystemVersion = 13.0`)
   3. `mkdir -p "$APP/Contents/Resources/bin"` and copy `target/release/trlui-cli` → `"$APP/Contents/Resources/bin/trlui"` with `chmod +x`
   4. `codesign --force --deep -s - "$APP"`
   5. `codesign --verify --deep --strict "$APP"` and print the copy-to-`/Applications` install command.

### 4. `'trlui'` Shell Command Installer Modal (M5.4 — §12.2)
1. Locate embedded CLI binary relative to running app bundle (`<App>.app/Contents/Resources/bin/trlui`; prefer `/Applications/Trlui.app/Contents/Resources/bin/trlui` when present, or display a clear warning if running from a temporary `target/` build directory).
2. Modal (`ui/modals/install_cli.rs`) offers:
   - **`~/.local/bin/trlui` (default, no admin rights):** `create_dir_all("~/.local/bin")`, create/replace symlink to `<bundle>/Contents/Resources/bin/trlui`. Check whether `~/.local/bin` is in the resolved login `PATH` (§3.3); if missing, display a copyable snippet: `export PATH="$HOME/.local/bin:$PATH"`.
   - **`/usr/local/bin/trlui` (admin rights):** run `osascript -e 'do shell script "mkdir -p /usr/local/bin && ln -sf ... /usr/local/bin/trlui" with administrator privileges'` with proper shell quoting/escaping.
3. Verify symlink resolves end-to-end (`current_exe()` canonicalizes through symlink → finds `Trlui.app` → launches via `open -a`).

### 5. Cross-Platform Audit & Final QA Pass (M5.5)
1. Audit all `#[cfg(unix)]`, `#[cfg(target_os = "macos")]`, and `#[cfg(windows)]` modules for zero compiler warnings (`cargo clippy --workspace --all-targets`).
2. Verify log rotation (`~/.trlui/logs/trlui.log` rotates at 5 MB, max 3 files) and ensure structured logs do not leak unintended secrets.
3. Confirm all MVP non-goals in Spec §14 remain honored.

---

## Testing & Verification

1. **Automated checks:**
   - `cargo test --workspace`
   - `cargo clippy --workspace --all-targets`
   - `./scripts/bundle-macos.sh` succeeds and passes `codesign --verify --deep --strict`.
2. **Full macOS Manual Acceptance Checklist (Plan §5.4):**
   - Copy `Trlui.app` to `/Applications/Trlui.app` and launch from Spotlight → inherits full login `PATH` (Homebrew, `~/.local/bin`, nvm/volta/mise).
   - Install `'trlui'` shell command via both `~/.local/bin/trlui` and `/usr/local/bin/trlui` → works from a fresh terminal window.
   - Dock click, `trlui`, and second launch activate existing window.
   - Multi-monitor disconnect restores window cleanly within visible bounds.
   - `trlui /path/to/worktree` from external terminal attaches worktree and focuses composer.
   - All §7.6 shortcuts (`Cmd+N`, `Cmd+T`, `Cmd+B`, `Cmd+.`, `Cmd+W`, `Cmd+Q`) work from Sidebar, Chat, and Terminal focus.
   - `Cmd`+click status bar path reveals worktree in Finder; **Open Config Folder** opens `~/.trlui/`.
   - Concurrent Claude sessions + interactive terminals across multiple worktrees run smoothly.
   - Quit with active Claude turn prompts confirmation, terminates all subprocess trees cleanly within **6 s**, flushes `config.json`, and removes socket & lock.

---

## Definition of Done

- [ ] All §7.6 keyboard shortcuts, native menu items, and platform reveal helpers work across all views.
- [ ] Unified Quit flow prompts on active sessions and shuts down all processes cleanly within 6 s.
- [ ] `scripts/bundle-macos.sh` produces a signed `Trlui.app` and `'trlui'` CLI installer works end-to-end.
- [ ] Full workspace tests, clippy, and manual macOS acceptance checklist pass.
- [ ] Update status to `Done` in [`INDEX.md`](./INDEX.md).
