# Task 07: Embedded Terminal Engine & Terminal View

- **Wave:** 4 (Can run in parallel with Task 06)
- **Depends On:** Task 05 (Sidebar & `AppState` worktrees)
- **Spec Coverage:** §6.3, §7.5, §9, §11.1 (Terminal)
- **Plan Reference:** M4.1, M4.2, M4.3, M4.4 ([`trlui_implementation_plan.md`](../.foundation/trlui_implementation_plan.md))
- **Status:** Not Started

---

## Goal

Build the embedded terminal subsystem powered by `alacritty_terminal` 0.26.0 and a custom GPUI canvas grid renderer: PTY spawning with resolved login environment, coalesced repaints, light-theme ANSI 16/256/truecolor palette, full keyboard/clipboard/bracketed-paste/mouse/scrollback/resize handling, terminal lifecycle (`<shell> (N)` naming, inline rename, exit banner + Restart, close confirmation), and shared 28 px status bar.

---

## Prerequisites & Parallel Safety

- Requires Task 05 (sidebar tree, worktree selection, reusable confirmation modal).
- **Parallel safety with Task 06:** Owns `crates/trlui-app/src/state/terminal_entity.rs` and `crates/trlui-app/src/ui/terminal/*`. Keep edits to shared files (`app_state.rs`, `workspace.rs`, `item_row.rs`) scoped strictly to terminal handling so Task 06 merges cleanly.

---

## Files to Create / Modify

```text
crates/trlui-app/src/state/terminal_entity.rs  # Per-terminal GPUI Entity: alacritty_terminal PTY/EventLoop, exit/restart
crates/trlui-app/src/state/app_state.rs        # Terminal registry (in-memory only), naming, stop-all hooks
crates/trlui-app/src/ui/workspace.rs           # Mount TerminalView when ActiveView::Terminal
crates/trlui-app/src/ui/sidebar/item_row.rs    # Wire live terminal rows, rename, exited greyed state, close `×`
crates/trlui-app/src/ui/terminal/mod.rs        # Terminal View container + exited overlay + 28 px status bar
crates/trlui-app/src/ui/terminal/canvas.rs     # GPUI canvas grid renderer, light ANSI palette, cursor, selection
crates/trlui-app/src/ui/terminal/input.rs      # Key/Ctrl/Cmd translation, bracketed paste, mouse & wheel routing
```

---

## Detailed Tasks

### 1. `alacritty_terminal` PTY & EventLoop Bridge (M4.1)
1. Spawn PTY via `alacritty_terminal::tty::new`:
   - Shell: resolved `$SHELL` with `["-l"]` on Unix; `%COMSPEC%` on Windows.
   - Working directory: worktree path.
   - Env: resolved login env (§3.3, or fallback if still resolving) plus `TERM=xterm-256color`, `COLORTERM=truecolor`, `TERM_PROGRAM=Trlui`.
2. Configure `alacritty_terminal::term::Config` with `scrolling_history: 10_000`.
3. Implement `EventProxy` (`alacritty_terminal::event::EventListener`) forwarding to `TerminalEntity`:
   - `Event::Wakeup` → coalesced repaint notification (at most one repaint per frame so high-volume output like `seq 1 200000` never floods the GPUI main thread).
   - `Event::Title(_)` / `Event::ResetTitle` → ignored (titles are Trlui-controlled per §9).
   - `Event::ClipboardStore(_, text)` → write to GPUI system clipboard.
   - `Event::ClipboardLoad(_, formatter)` → read GPUI clipboard and write back via `PtyWrite`.
   - `Event::PtyWrite(text)` → forward bytes to `EventLoopSender` (`Notifier`).
   - `Event::ChildExit(code)` → transition to `Exited(code)`, notify sidebar & terminal view.
4. Keep `EventLoop` running continuously in the background when the user switches to another session/terminal; switching back repaints the live grid immediately.

### 2. Terminal Lifecycle, Naming, Close & Restart (M4.2)
1. **Naming (§6.3):** `<shell_name>` from shell binary basename (`zsh`, `bash`, `fish`, `cmd`); `N` = smallest positive integer (`1, 2, 3, …`) not currently used by any live (non-closed) terminal in that worktree → `<shell_name> (N)`.
2. **Rename:** double-click or context menu inline edit (in-memory only).
3. **Exit & Restart:** on `ChildExit(code)`, keep terminal in sidebar (greyed out), display `[Process exited with code X]` banner with **Restart** button inside Terminal View; Restart spawns a fresh PTY in the same worktree reusing the entity & title.
4. **Close (`×`):**
   - If running: prompt confirmation modal → on confirm, drop PTY master (`SIGHUP`), wait up to `budgets.sighup` (2 s single / 1.5 s quit), else `SIGKILL` (§11.1), and remove from sidebar.
   - If already exited: close immediately with no confirmation.
5. **Never persisted:** verify terminals are never written to `config.json` and never restored on restart.

### 3. GPUI Canvas Grid Renderer (`ui/terminal/canvas.rs` — M4.3)
1. Measure monospace cell metrics (`cell_width`, `line_height`, baseline ascent) using GPUI `TextSystem` with §7.1 monospace stack (`SF Mono` → `JetBrains Mono` → `Menlo`, 12 px).
2. Define a high-contrast **light-theme** ANSI 16-color palette on `#FFFFFF` background (dark `#18181B` foreground; legible yellow, cyan, green, bright variants on white), plus xterm 256-color and 24-bit truecolor mapping, and bold/dim/italic/underline/strikethrough/inverse attributes.
3. Paint pass inside GPUI `canvas`:
   - Briefly lock `FairMutex<Term>`, snapshot visible `RenderableContent` (`display_iter`, `cursor`, `selection`, `display_offset`), and **release the lock before painting**.
   - Batch adjacent cells with identical non-default backgrounds into merged horizontal rects.
   - Highlight active selection cells (`#EEF2FF` / light-blue selection tint).
   - Shape & paint text runs per row, handling wide CJK/emoji 2-cell glyphs cleanly.
   - Paint cursor (block / underline / beam; hollow outline when unfocused).

### 4. Terminal Input, Clipboard, Mouse, Resize & Status Bar (`ui/terminal/{mod.rs,input.rs}` — M4.4)
1. **Keyboard translation (`input.rs`):**
   - Forward terminal keys to PTY: `Ctrl+C` (`0x03`), `Ctrl+D`, `Ctrl+Z`, `Esc`, `Tab`, arrows (honoring `TermMode::APP_CURSOR`), Home/End/PgUp/PgDn, F1–F12, Backspace (`0x7F`), Enter (`\r`).
   - `Cmd+C` (macOS): copy non-empty selection to clipboard; if empty, do nothing (never send `0x03`).
   - `Cmd+V` (macOS): read clipboard; wrap with `\x1b[200~` … `\x1b[201~` if `TermMode::BRACKETED_PASTE` is active.
   - Allow global Trlui shortcuts (`Cmd+N`, `Cmd+T`, `Cmd+B`, `Cmd+W`, `Cmd+Q`) to propagate cleanly (wired globally in Task 08).
2. **Mouse & Scrollback:**
   - When `TermMode::MOUSE_MODE` is active (`vim`, `tmux`, `htop`) and `Shift` is not held, forward SGR/normal mouse press/release/drag/wheel events to PTY.
   - Otherwise: click-drag char selection, double-click word selection, triple-click line selection, scroll wheel scrolls `display_offset` through 10,000-line scrollback (typing snaps back to bottom).
3. **Dynamic Resize:**
   - Observe canvas element layout bounds; compute `cols = floor(width / cell_width).max(2)`, `rows = floor(height / line_height).max(1)`.
   - On `(cols, rows)` change, call `term.resize(...)` and `notifier.on_resize(WindowSize { ... })`.
4. **28 px Status Bar:** reuse shared 28 px status bar layout with `📁 <tilde path>` (click copy, `Cmd`+click Finder hook), `⎇ <live branch>`, and `PID <n>` or `exited <code>`.

---

## Testing & Verification

1. **Build:** `cargo build -p trlui-app`.
2. **Manual verification:**
   - Spawn terminal in a worktree → verify `pwd`, `which claude`, and `echo $TERM_PROGRAM` == `Trlui`.
   - Open two terminals → verify `zsh (1)` and `zsh (2)`; close `(1)` and open another → verify reuse of `zsh (1)`.
   - Run interactive TUIs (`vim`, `htop`, `git log --color`, `claude`) → verify light-theme color legibility, dynamic resize when dragging sidebar or window, and mouse/scrollback handling.
   - Verify `Ctrl+C` interrupts foreground command; `Cmd+C` copies selection; `Cmd+V` uses bracketed paste.
   - Run `seq 1 200000` → verify sidebar and window stay responsive with no UI freeze.
   - Run `exit 42` → verify greyed sidebar item, `[Process exited with code 42]` banner, and working **Restart** button; verify closing a running terminal prompts confirmation while closing an exited terminal closes immediately.

---

## Definition of Done

- [ ] `TerminalEntity` and GPUI canvas renderer render light-theme 16/256/truecolor output smoothly without freezing under heavy stdout.
- [ ] All keyboard, clipboard, bracketed paste, mouse, scrollback, dynamic resize, and lifecycle behaviors match Spec §6.3, §7.5, and §9.
- [ ] Terminals are strictly in-memory and never persisted to `config.json`.
- [ ] Update status to `Done` in [`INDEX.md`](./INDEX.md).
