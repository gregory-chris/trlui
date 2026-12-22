# Technical Specification: Trlui

## 1. Overview & Design Philosophy
**Trlui** is a minimal, native, GPU-accelerated desktop wrapper for managing **Git Worktrees**, **Claude Code sessions**, and **local terminals**.

- **Minimal Wrapper Principle:** Trlui owns the layout, Git worktree orchestration, process lifecycle, and session metadata. All AI agent logic, OAuth subscription authentication, `CLAUDE.md` memory, MCP servers, and tool execution are delegated directly to the local `claude` CLI. All shell sessions are delegated to the system login shell via PTY.
- **Zero Proprietary Workspace:** Trlui does not move repositories into an app-managed workspace. Users register existing local Git folders. All Trlui configuration and cached transcripts live strictly inside `~/.trlui/`.
- **Platform Strategy:** **macOS-first** (packaged as `Trlui.app` for Spotlight launching, paired with a `trlui` CLI binary). Built using cross-platform Rust abstractions (`portable-pty`, `tokio`, `interprocess`/`uds`) for best-effort Linux and Windows compilation.
- **Visual Style:** Light theme only. High-contrast typography, clean borders, low visual noise, and resizable panels throughout.

---

## 2. Architecture & Tech Stack

| Layer | Technology / Crate | Purpose |
| :--- | :--- | :--- |
| **UI & Rendering** | `gpui` + `gpui-component` (or `gpui-kit`) | GPU-accelerated native views, resizable split panes, modals, inputs, fuzzy lists, and icons. |
| **Async Runtime** | `tokio` (or GPUI background executor + `smol`) | Non-blocking subprocess execution (`git`, `claude`) and IPC socket listening. |
| **Claude Engine** | `claude` CLI (`stream-json` mode) | Headless multi-turn JSON event streaming via local subscription auth. |
| **Terminal Engine** | `portable-pty` + `alacritty_terminal` | Spawning OS login shell PTYs and maintaining VT100/ANSI cell grid state for GPUI rendering. |
| **Single-Instance IPC** | Unix Domain Socket (`~/.trlui/trlui.sock`) / Windows Named Pipe (`interprocess`) | Routing `trlui <path>` CLI invocations to an already-running GUI window. |
| **Fuzzy Matching** | `nucleo-matcher` or `fuzzy-matcher` | Fast fuzzy search for discovering existing worktrees on disk. |
| **Persistence** | `serde` + `serde_json` | Atomic read/write of `~/.trlui/config.json` and local session UI history under `~/.trlui/sessions/`. |

---

## 3. Application Launch & CLI Routing

### 3.1 Launch Modes
1. **GUI Launch (`Trlui.app` via macOS Spotlight, or `trlui` with no args):**
   - Acquires the single-instance IPC listener (`~/.trlui/trlui.sock`). If an instance is already running, sends a `FocusWindow` message and exits.
   - Loads `~/.trlui/config.json`, validates registered projects/worktrees on disk, and restores non-archived Claude sessions in `Idle` state (ready to `--resume`). Terminals are not persisted across app restarts.
2. **CLI Path Launch (`trlui <path>`):**
   - Resolves `<path>` to a canonical absolute path (`std::fs::canonicalize`).
   - If a GUI instance is already running, sends `OpenPath { path }` over IPC, brings the existing `Trlui.app` window to the foreground, and exits `0`.
   - If no GUI instance is running, boots the GUI window and immediately dispatches `OpenPath { path }`.

### 3.2 `OpenPath` Resolution Algorithm
Given canonical `<target_path>`:
1. **Validate Git Context:**
   - Run `git -C <target_path> rev-parse --git-common-dir` and `git -C <target_path> rev-parse --show-toplevel`.
   - Resolve the **Main Repository Root** (the parent working tree of the common `.git` directory). If `<target_path>` is not inside a Git repository, display a non-blocking toast error in the UI.
2. **Resolve or Create Project:**
   - Search `config.projects` where `project.root_path == main_repo_root`.
   - **If not found:** Register a new Project with `name = folder_name(main_repo_root)`, `root_path = main_repo_root`, and populate its non-removable main worktree.
3. **Resolve Worktree & Spawn Session:**
   - Run `git -C <main_repo_root> worktree list --porcelain` and compare `<toplevel_of_target_path>` against listed worktrees.
   - **If matched to a non-main worktree:** Ensure that worktree is attached to the project in `config.json`, select it, and create + focus a **new Claude Session** under that worktree.
   - **If matched to the main worktree OR unrecognized:** Select the project's **main worktree** and create + focus a **new Claude Session** under it.

---

## 4. Git & Worktree Mechanics

### 4.1 User Prefix Detection (`<user>/<feature>`)
When creating branches, `<user>` is resolved in this order:
1. Explicit override in `~/.trlui/config.json` (`defaults.branch_user_prefix`), if non-null.
2. `git -C <repo_root> config user.name` -> trimmed, lowercased, whitespace/special-chars collapsed to single hyphens (e.g., `"Gregory Chris"` -> `"gregory-chris"`).
3. Environment variable `$USER` (or `$USERNAME` on Windows), sanitized the same way.

### 4.2 Default Branch Detection
For a given repository, the default branch (`<default_branch>`, e.g., `main` or `master`) is detected via:
1. `git -C <repo_root> symbolic-ref refs/remotes/origin/HEAD` (stripping `refs/remotes/origin/`).
2. Fallback if no remote `HEAD` is set: check local refs for `main`, then `master`, then the primary worktree's checked-out branch.

### 4.3 Creating a New Worktree (`+` -> Create New Worktree)
Input from user: `<feature-name>` (validated/sanitized as a valid Git ref slug, e.g., `my-feature`).
1. **Compute Paths & Names:**
   - `worktrees_container` = `<parent_of_repo_root>/<repo_folder_name>.worktrees`
   - `worktree_path` = `<worktrees_container>/<feature-name>` (e.g., `~/dev/hibob` -> `~/dev/hibob.worktrees/my-feature`)
   - `branch_name` = `<user>/<feature-name>` (e.g., `gregory-chris/my-feature`)
2. **Fetch Latest Default Branch:**
   - Show a loading spinner in the modal ("Fetching latest from origin...").
   - If `origin` remote exists, execute: `git -C <repo_root> fetch origin <default_branch>`.
   - Base ref is `origin/<default_branch>` (if remote exists and fetch succeeded; if offline or local-only repo, warn user or fall back to local `<default_branch>`).
3. **Create Worktree & Branch:**
   - Ensure `worktrees_container` directory exists (`std::fs::create_dir_all`).
   - Execute: `git -C <repo_root> worktree add -b <branch_name> <worktree_path> <base_ref>`.
4. **Register & Focus:**
   - Add the worktree to the project in `config.json` and automatically spawn an initial Claude Session inside it.

### 4.4 Discovering Existing Worktrees (`+` -> Find Existing Worktree)
1. Execute `git -C <repo_root> worktree list --porcelain`.
2. Filter out worktrees already visible under the project in the sidebar.
3. Present a fuzzy-searchable modal list displaying `<branch_name>` and `<worktree_path>`.
4. Selecting an entry attaches it to the project's sidebar list in `config.json`.

### 4.5 Deleting a Worktree
- **Constraint:** The main worktree (`is_main == true`) has no delete button and cannot be deleted.
- **Confirmation Modal:** Displays the exact directory path (`~/dev/hibob.worktrees/my-feature`) and branch name (`gregory-chris/my-feature`), warning that uncommitted changes, the folder, the branch, and active terminals/sessions under it will be removed.
- **Execution Order:**
  1. Terminate any active Claude subprocesses and PTY terminals belonging to that worktree.
  2. Execute `git -C <repo_root> worktree remove --force <worktree_path>`. (If leftover untracked directories remain on disk, clean up `<worktree_path>` safely after verifying it resides inside `*.worktrees/` or matches the exact registered worktree path).
  3. Execute `git -C <repo_root> branch -D <branch_name>`.
  4. Execute `git -C <repo_root> worktree prune`.
  5. Remove the worktree entry from `config.json`.

---

## 5. UI Layout & Interaction Design

### 5.1 Window & Resizable Panes
- **Light Theme Palette (Reference Tokens):**
  - App Background / Main Surface: `#FFFFFF`
  - Sidebar / Chrome Surface: `#F7F7F8`
  - Subtle Borders / Dividers: `#E4E4E7`
  - Primary Text: `#18181B` | Muted Text: `#71717A`
  - Accent / Selection: `#EEF2FF` background with `#4F46E5` indicator
- **Resizable Split Panels:**
  - Drag handle (`4px` hit target, `1px` visual border) between Left Sidebar (`min: 220px`, `default: 280px`, `max: 520px`) and Main Content Panel.
  - Any secondary internal panels (e.g., expanded tool output drawers or prompt input height) must also support drag-resizing. Panel sizes persist to `config.json`.

### 5.2 Left Sidebar Hierarchy
```text
[ + Add Project ]
▼ hibob                                    [+] [⋯]
  ▼ main (~/dev/hibob)                     [+✦] [+>_]
      ✦ Fix flaky webhook test             ● Idle
      >_ zsh (1)
  ▼ gregory-chris/my-feature               [+✦] [+>_] [🗑]
    (~/dev/hibob.worktrees/my-feature)
      ✦ Design auth middleware             ◉ Running
      ✦ Update API schema                  ◐ Waiting
      >_ zsh (1)
    ▸ Archived (2)
```
- **Project Header:**
  - Shows display name (double-click or `⋯ -> Rename` to rename in `config.json`; never renames the disk folder).
  - `+` icon opens a quick action menu: **New Worktree...** | **Attach Existing Worktree...** (fuzzy finder).
  - `⋯` menu allows **Rename Project** or **Remove Project from Trlui** (unregisters from `config.json` without touching disk files).
- **Worktree Node:**
  - Line 1: **Branch name** (bold/medium weight) + quick action icons on hover (`+✦` New Claude Session, `+>_` New Terminal, `🗑` Delete Worktree—hidden on main worktree).
  - Line 2: **Working directory** (tilde-shortened path, e.g., `~/dev/hibob.worktrees/my-feature`, full path tooltip on hover).
- **Session & Terminal Items:**
  - **Icon:** Distinct icon immediately left of the title (`✦` / chat icon for Claude Session, `>_` terminal icon for Terminal).
  - **Title:**
    - *Claude Session:* Defaults to `"New Session"` until the user sends the first prompt, then auto-titles from the first prompt (first line, trimmed to ~45 characters, stripping markdown/newlines). Supports inline **Rename** via double-click or right-click menu.
    - *Terminal:* Defaults to `<shell_name> (N)` (e.g., `zsh (1)`), also renameable.
  - **Status Indicator (Claude Sessions):**
    - `◉ Running` (Blue/Animated pulse): Subprocess active, streaming text or running tools.
    - `◐ Waiting` (Amber): Subprocess paused waiting on user answer/input (e.g., `AskUserQuestion` event or prompt hook).
    - `● Idle` (Muted gray / Subtle green): Turn finished cleanly, ready for follow-up prompt.
    - `✕ Error` (Red): Last CLI invocation exited non-zero (clears on next turn).
- **Archiving Sessions (Clean & Non-Intrusive):**
  - Right-clicking a session (or clicking an archive icon on hover) marks `archived: true` (stopping any running process first).
  - **Hidden by default:** Archived sessions disappear from the active list.
  - **Simple Discovery:** When a worktree has `>= 1` archived session, a subtle, muted collapsible row `▸ Archived (N)` appears at the bottom of that worktree's item list (or a small archive toggle button in the worktree hover bar). Expanding it reveals archived sessions with **Unarchive** (clicking or restoring resumes normal view) and **Delete Permanently** actions.

### 5.3 Main Panel: Claude Chat View
1. **Transcript Viewport:**
   - Virtualized or smooth-scrolling message list.
   - **User Bubbles:** Clean subtle gray/indigo card aligned top-right or full-width distinct block.
   - **Assistant Blocks:** Markdown rendering (headings, bold/italic, lists, fenced code blocks with copy button).
   - **Tool Call Cards:** Compact, single-line collapsible disclosures (e.g., `▸ Read src/auth.rs`, `▸ Bash: cargo check`, `▸ Edit src/main.rs (+14 -3)`). Clicking expands raw tool input/output.
2. **Resizable Composer:**
   - Multi-line text input (`Enter` to send, `Shift+Enter` for newline).
   - While `Running`: Displays a **Stop** button (sends `SIGINT` to the active `claude` child process).
3. **Session Bottom Status Bar:**
   - Fixed `28px` height bar at the bottom of the session view (`#F7F7F8` background, `#E4E4E7` top border, `12px` muted monospace/sans text).
   - Metrics separated by subtle spacing, each rendered as **`[Icon] [Data]`**:
     - `⇅ 18.4k in / 4.2k out` — Cumulative session input & output tokens (hover tooltip shows cache read/write breakdown).
     - `⏱ 12m 08s` — Active session uptime (elapsed time since session opened in current run, or cumulative turn duration).
     - `📁 ~/dev/hibob.worktrees/my-feature` — Working directory (click to copy path or reveal in Finder).
     - `⎇ gregory-chris/my-feature` — Current Git branch.
     - `✦ claude-sonnet-4-5` (or active model ID reported by `system/init` event).
     - `💲 $0.14` *(optional, shown only if `total_cost_usd` is non-zero in CLI result JSON)*.

### 5.4 Main Panel: Terminal View
- Renders the `alacritty_terminal` grid directly onto a GPUI canvas/element using a crisp monospace font (e.g., SF Mono / JetBrains Mono / Menlo fallback).
- Supports keyboard input, copy/paste (`Cmd+C` / `Cmd+V`), scrollback buffer, mouse selection, and dynamic PTY resize (`portable_pty::MasterPty::resize`) whenever the GPUI pane dimensions change.
- Bottom status strip (optional minimal mirror): `📁 <cwd>` and `⎇ <branch>` + shell PID/status.

---

## 6. Claude CLI Integration Protocol

### 6.1 Command Invocation
- **First Turn (before `session_id` is known):**
  ```bash
  claude -p "<user_prompt>" \
    --output-format stream-json \
    --verbose \
    --include-partial-messages \
    --dangerously-skip-permissions
  ```
  Executed with `.current_dir(worktree.path)`. Note: Do **not** pass `--bare`, so `claude` uses the user's existing subscription keychain/OAuth, `~/.claude` config, MCP servers, and `CLAUDE.md`.
- **Subsequent Turns:**
  ```bash
  claude -p "<user_prompt>" \
    --resume "<claude_session_id>" \
    --output-format stream-json \
    --verbose \
    --include-partial-messages \
    --dangerously-skip-permissions
  ```

### 6.2 `stream-json` Parsing & State Mapping
Read `stdout` line-by-line (newline-delimited JSON) on a background task and forward typed events over an async channel to the GPUI entity owning that session:
- `type == "system"` (`subtype == "init"`): Extract `session_id`, `model`, and available tools. Persist `claude_session_id` to `config.json` immediately.
- `type == "assistant"` / `stream_event`: Append text deltas and tool-use blocks (`tool_use`) to the active message in the transcript. State = `Running`.
- `type == "user"` (tool results emitted by CLI): Attach tool output (`tool_result`) to the matching `tool_use` card by `tool_use_id`.
- Interactive Question / Elicitation detection: If a tool-use event invokes user-question prompting or pauses waiting on stdin, transition status to `Waiting`.
- `type == "result"`: Extract `usage` (`input_tokens`, `output_tokens`, `cache_read_input_tokens`, `cache_creation_input_tokens`), `duration_ms`, and `total_cost_usd`. Accumulate token metrics for the bottom bar, persist transcript snapshot to `~/.trlui/sessions/<internal_id>.json`, and transition status to `Idle` (or `Error` if `is_error == true`).

### 6.3 Transcript Caching for UI Continuity
While Claude Code persists its own internal conversation context for `--resume`, Trlui caches a lightweight display transcript in `~/.trlui/sessions/<internal_session_uuid>.json` so that when the user quits and reopens Trlui, clicking an existing session immediately renders the previous chat bubbles, tool cards, and cumulative token counts.

---

## 7. Persistence & File Layout (`~/.trlui/`)

```text
~/.trlui/
├── config.json           # Projects, worktrees, session metadata, panel sizes
├── trlui.sock            # Unix domain socket for single-instance CLI routing (runtime)
└── sessions/
    └── <session_uuid>.json  # Cached UI chat history & cumulative token stats
```

### `config.json` Schema
```json
{
  "version": 1,
  "ui": {
    "sidebar_width": 280.0,
    "composer_height": 96.0,
    "window_bounds": { "x": 100, "y": 100, "width": 1280, "height": 820 }
  },
  "defaults": {
    "branch_user_prefix": null
  },
  "projects": [
    {
      "id": "proj_01J...",
      "name": "hibob",
      "root_path": "/Users/gregory/dev/hibob",
      "worktrees": [
        {
          "id": "wt_01J...",
          "path": "/Users/gregory/dev/hibob",
          "branch": "main",
          "is_main": true,
          "show_archived": false,
          "sessions": []
        },
        {
          "id": "wt_02J...",
          "path": "/Users/gregory/dev/hibob.worktrees/my-feature",
          "branch": "gregory-chris/my-feature",
          "is_main": false,
          "show_archived": false,
          "sessions": [
            {
              "id": "sess_01J...",
              "claude_session_id": "d8f3a1c0-...",
              "title": "Refactor auth middleware for multi-tenant",
              "archived": false,
              "created_at": "2026-12-22T15:00:00Z",
              "updated_at": "2026-12-22T15:14:22Z",
              "stats": {
                "input_tokens": 18420,
                "output_tokens": 4210,
                "cache_read_tokens": 42000,
                "elapsed_seconds": 728,
                "last_model": "claude-sonnet-4-5"
              }
            }
          ]
        }
      ]
    }
  ]
}
```

---

## 8. Packaging & macOS Integration
1. **macOS `.app` Bundle (`Trlui.app`):**
   - Packaged via `cargo-bundle` (or a clean `Makefile` build script generating `Trlui.app/Contents/MacOS/trlui` and `Info.plist`).
   - Placed in `/Applications/Trlui.app` so macOS **Spotlight** indexes and launches it natively without opening a Terminal window.
2. **CLI Symlink (`trlui`):**
   - Symlink `/usr/local/bin/trlui` (or `~/.local/bin/trlui`) -> `/Applications/Trlui.app/Contents/MacOS/trlui` (plus an optional `"Install 'trlui' Shell Command"` action inside the app menu, just like VS Code / Cursor).
   - When invoked from a terminal with `trlui <path>`, the binary runs its fast CLI argument check: if a running GUI socket answers, it forwards `<path>` in milliseconds and exits cleanly back to the shell prompt.

---

## 9. Suggested Implementation Milestones
1. **Milestone 1 — Shell, Config & IPC:** Initialize `gpui` + `gpui-component` light-theme window, resizable two-pane split, `~/.trlui/config.json` persistence, and single-instance Unix socket (`trlui <path>` routing).
2. **Milestone 2 — Git & Worktree Engine:** Implement `Add Project`, default branch & `git config user.name` detection, `git fetch` + `*.worktrees/<feature>` creation, fuzzy finder for existing worktrees, and confirmed worktree + branch deletion.
3. **Milestone 3 — Claude Session Wrapper:** Implement `claude -p --output-format stream-json --dangerously-skip-permissions` runner, `--resume` continuity, auto-titling, rename, archive toggle, status indicators, markdown/tool rendering, and the bottom metrics bar.
4. **Milestone 4 — Embedded PTY Terminal:** Integrate `portable-pty` + `alacritty_terminal` GPUI view with resize handling and background persistence across tab switches.
5. **Milestone 5 — macOS Bundle & Polish:** Package `Trlui.app` for Spotlight, add CLI symlink installer, keyboard shortcuts (`Cmd+N` new session, `Cmd+T` new terminal, `Cmd+B` toggle sidebar), and graceful shutdown cleanup.

---

## 10. Explicit MVP Non-Goals
- No code editor, file explorer tree, or Git diff viewer.
- No dark mode or custom theming engine.
- No multi-agent / non-Claude providers.
- No custom Anthropic API key billing prompts (relies strictly on existing local `claude` CLI login).