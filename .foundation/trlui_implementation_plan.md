# Implementation Plan: Trlui

Based on [`trlui_technical_specification.md`](./trlui_technical_specification.md) (Spec revision 2 · 2026-12-22)

---

## 1. Purpose & Engineering Principles

This document translates the Trlui Technical Specification into an actionable, end-to-end engineering plan. Every milestone is decomposed into concrete work packages, file structures, Rust data models, invariants, edge-case rules, and verification gates.

### Core Architectural Invariants
1. **Strict `trlui-core` / `trlui-app` separation:** `trlui-core` must **never** depend on `gpui`, `gpui-component`, or `alacritty_terminal`. This keeps `trlui-cli` fast to compile and instant to launch, and allows all config, Git, IPC, and Claude protocol logic to be exhaustively tested headlessly.
2. **No `tokio`:** All async work runs on GPUI's `smol` executor family (`smol::process`, `smol::channel`, `smol::Timer`). Avoid pulling `tokio` transitively wherever possible.
3. **Single writer for `config.json`:** Only `AppState` mutates persisted state and drives the debounced/atomic writer (§10.3). No background task writes `config.json` directly.
4. **Fail-closed safety on destructive operations:** Worktree deletion never touches files outside `<main>.worktrees/` unless Git itself removes the worktree, and never removes the main worktree. Unknown future config versions abort without overwriting `config.json`.
5. **Minimal wrapper discipline:** Honor every MVP non-goal in §14 (no editor, no diff viewer, no dark mode, no settings UI, no bare repos, no persistent "always allow" rules, no terminal persistence).
6. **macOS-first, cross-platform clean:** Platform-specific behavior (`nix` process groups, `open -a`, Finder reveal, `osascript`, Unix socket path length) lives behind small, well-typed `#[cfg(...)]` platform modules so Linux and Windows continue to compile and run cleanly.

---

## 2. Repository & Crate Architecture

### 2.1 Target Directory Layout
```text
trlui/
├── Cargo.toml                           # Workspace root + pinned [workspace.dependencies]
├── Cargo.lock
├── trlui_technical_specification.md
├── trlui_implementation_plan.md
├── assets/
│   └── icons/
│       └── Trlui.icns                   # macOS app bundle icon (plus PNG sources)
├── scripts/
│   ├── bundle-macos.sh                  # Release build, cargo-bundle, CLI embed, ad-hoc codesign
│   └── verify-claude-protocol.sh        # Runner for §15 live CLI protocol checks
└── crates/
    ├── trlui-core/                      # Zero GPUI dependencies
    │   ├── Cargo.toml
    │   ├── src/
    │   │   ├── lib.rs
    │   │   ├── error.rs                 # Typed error hierarchy (thiserror)
    │   │   ├── ids.rs                   # ProjectId, WorktreeId, SessionId (ULID), ClaudeSessionId (UUID v4)
    │   │   ├── paths.rs                 # ~/.trlui layout, tilde-shortening, strict descendant checks
    │   │   ├── logging.rs               # tracing subscriber + 5 MB × 3 rotating file writer
    │   │   ├── config/
    │   │   │   ├── mod.rs               # Config v1 structs, defaults, validation
    │   │   │   └── store.rs             # Load, future-version guard, corrupt backup, atomic write
    │   │   ├── env/
    │   │   │   ├── mod.rs               # ResolvedEnv, login shell probe, fallback PATH, binary lookup
    │   │   │   └── versions.rs          # Git (>=2.36) and Claude (>=2.1.352) version parsing & status
    │   │   ├── ipc/
    │   │   │   ├── mod.rs               # Socket path resolution (104-byte limit + trlui.sockpath)
    │   │   │   ├── lock.rs              # Single-instance File::try_lock guard
    │   │   │   ├── protocol.rs          # NDJSON v1 IpcRequest / IpcResponse framing
    │   │   │   ├── server.rs            # Async interprocess listener (smol)
    │   │   │   └── client.rs            # Blocking/async client connect + 10 s request/response
    │   │   ├── git/
    │   │   │   ├── mod.rs               # High-level GitEngine API
    │   │   │   ├── runner.rs            # smol::process runner, GIT_TERMINAL_PROMPT=0, timeouts, cancel
    │   │   │   ├── porcelain.rs         # `worktree list --porcelain -z` parser
    │   │   │   ├── open_path.rs         # §4.1 OpenPath resolution with same_file::is_same_file
    │   │   │   ├── branch.rs            # User prefix + deunicode, base remote, 6-step default branch, live HEAD
    │   │   │   ├── worktree_create.rs   # Feature name validator, pre-checks, cancellable fetch, worktree add
    │   │   │   └── worktree_delete.rs   # Inspection (dirty/unpushed), branch guards, 6-step delete
    │   │   ├── claude/
    │   │   │   ├── mod.rs               # Public session runtime handle & events
    │   │   │   ├── protocol.rs          # Stream-JSON wire types (incoming & outgoing)
    │   │   │   ├── process.rs           # Spawn (process_group(0)), handshake, stdout/stderr/stdin tasks
    │   │   │   ├── ring_buffer.rs       # 64 KB bounded stderr ring buffer + 4 KB tail extractor
    │   │   │   ├── shutdown.rs          # §11.1 escalation (interrupt -> EOF -> SIGTERM -> SIGKILL)
    │   │   │   ├── hints.rs             # §8.6 known failure pattern matcher
    │   │   │   └── title.rs             # §6.1 auto-title extractor (45-char word boundary)
    │   │   └── transcript/
    │   │       ├── mod.rs               # TranscriptRecord enum (§10.2)
    │   │       └── store.rs             # Append-only writer, 64 KB UTF-8 truncation, crash-safe reader
    │   ├── examples/
    │   │   └── protocol_probe.rs        # §15 automated verification against real `claude` CLI
    │   └── tests/
    │       ├── config_tests.rs
    │       ├── git_integration_tests.rs
    │       ├── ipc_tests.rs
    │       ├── claude_protocol_tests.rs # Uses fake-claude test helper binary
    │       └── bin/fake_claude.rs       # Deterministic mock Claude CLI for headless tests
    ├── trlui-cli/
    │   ├── Cargo.toml                   # Depends ONLY on trlui-core + platform launch helpers
    │   └── src/
    │       ├── main.rs                  # Argument parsing, pre-checks, IPC send, detached GUI launch
    │       └── launcher.rs              # macOS `open -a <bundle>` vs sibling `trlui-app` detached spawn
    └── trlui-app/
        ├── Cargo.toml                   # Depends on trlui-core, gpui, gpui-component, alacritty_terminal, notify, nucleo-matcher
        └── src/
            ├── main.rs                  # Lock, IPC start, GPUI Application bootstrap, window bounds
            ├── platform/
            │   ├── mod.rs
            │   ├── macos.rs             # Finder reveal, Open Config Folder, shell cmd installer, app menu/reopen
            │   └── fallback.rs          # Best-effort Linux/Windows equivalents
            ├── theme.rs                 # §7.1 exact light-theme tokens & gpui-component theme wiring
            ├── actions.rs               # GPUI actions & keybindings (§7.6)
            ├── state/
            │   ├── mod.rs
            │   ├── app_state.rs         # Root GPUI Entity: Config, debounced save, env readiness, selection
            │   ├── head_watcher.rs      # notify v9 watcher on HEAD parent dirs (200 ms debounce)
            │   ├── session_entity.rs    # Per-session GPUI Entity: live transcript, status, streaming, cards
            │   └── terminal_entity.rs   # Per-terminal GPUI Entity: alacritty_terminal bridge, exit/restart
            └── ui/
                ├── mod.rs
                ├── workspace.rs         # Root layout: banner + resizable sidebar + main panel + modals + toasts
                ├── banner.rs            # Tool missing / outdated persistent banner (§2.1)
                ├── sidebar/
                │   ├── mod.rs           # Sidebar tree container & keyboard navigation
                │   ├── project_row.rs   # Project header, inline rename, `+` and `⋯` menus
                │   ├── worktree_row.rs  # Two-line worktree node, hover/selected/focused actions, Missing state
                │   └── item_row.rs      # Session row (status badge, archive), Terminal row (close), Archived group
                ├── chat/
                │   ├── mod.rs           # Main panel Claude Chat View container
                │   ├── transcript.rs    # Virtualized list, auto-scroll latch, dividers
                │   ├── message_block.rs # User block + Assistant markdown TextView with code copy
                │   ├── tool_card.rs     # Collapsible tool card + tool-specific headers + nested Task subagents
                │   ├── prompt_card.rs   # Interactive AskUserQuestion & Permission cards (§8.4)
                │   ├── error_card.rs    # Error card + 4 KB stderr tail + §8.6 hints + Open Terminal button
                │   ├── composer.rs      # Resizable multi-line input, Enter/Shift+Enter, Stop button
                │   └── status_bar.rs    # 28 px status bar (tokens+tooltip, time, path, branch, model, cost)
                ├── terminal/
                │   ├── mod.rs           # Terminal View container + exited overlay + 28 px status bar
                │   ├── canvas.rs        # GPUI canvas grid renderer, light ANSI palette, cursor, selection
                │   └── input.rs         # Key/Ctrl/Cmd translation, bracketed paste, mouse & wheel routing
                └── modals/
                    ├── mod.rs
                    ├── new_worktree.rs  # Feature input, validation, existing-branch, cancellable fetch
                    ├── attach_worktree.rs # nucleo-matcher fuzzy picker
                    ├── delete_worktree.rs # Stats, branch checkbox, locked double-confirm
                    ├── confirm.rs       # Reusable confirms (Remove Project, Close Terminal, Delete Session, Quit)
                    └── install_cli.rs   # ~/.local/bin vs /usr/local/bin installer + PATH snippet
```

### 2.2 Workspace `Cargo.toml` Dependency Pinning (§2.1, §2.2)
- `rust-version = "1.100"`, `edition = "2024"` set in `[workspace.package]`.
- Pin versions from §2.2 in `[workspace.dependencies]`:
  - `gpui = "=0.3.0"` (matching `gpui-component` 1.1.0 pin)
  - `gpui-component = "1.1.0"`
  - `smol = "2.0"`
  - `alacritty_terminal = "0.26.0"`
  - `interprocess = "2.4"`
  - `nucleo-matcher = "0.3.1"`
  - `notify = "9.0"`
  - `serde = { version = "1.0", features = ["derive"] }`
  - `serde_json = "1.0"`
  - `ulid = "3.0"`
  - `uuid = { version = "1.29", features = ["v4", "serde"] }`
  - `chrono = { version = "0.4", features = ["serde"] }`
  - `dirs = "7.0"`
  - `same-file = "1.0.6"`
  - `which = "8.0"`
  - `deunicode = "1.6"`
  - `anyhow = "1.0"`
  - `thiserror = "2.0"`
  - `tracing = "0.1"`
  - Under `[target.'cfg(unix)'.dependencies]`: `nix = { version = "0.32", features = ["signal", "process"] }`
- Dev/bundle metadata in `crates/trlui-app/Cargo.toml` under `[package.metadata.bundle]` for `cargo-bundle` 0.12:
  - `name = "Trlui"`
  - `identifier = "dev.trlui.Trlui"`
  - `icon = ["../../assets/icons/Trlui.icns"]`
  - `osx_minimum_system_version = "13.0"`

### 2.3 Concurrency & Ownership Model (§2.4)
```text
┌─────────────────────────────────────────────────────────────────────────┐
│ GPUI Main Thread (ForegroundExecutor)                                   │
│  • AppState Entity (sole owner of Config, debounced writer, selection)  │
│  • SessionEntity per session (transcript items, status, cards, draft)   │
│  • TerminalEntity per live terminal (canvas state, exit code, title)    │
│  • UI Views & Modals                                                    │
└──────▲──────────────────────▲───────────────────────────▲───────────────┘
       │ smol::channel        │ smol::channel             │ EventProxy wakeup
       │ (IPC / Git / Env)    │ (ClaudeEvent)             │ (Notify -> GPUI)
┌──────┴──────────────┐ ┌─────┴────────────────────┐ ┌────┴──────────────┐
│ GPUI BackgroundExec │ │ Per-Claude Process Tasks │ │ alacritty_terminal│
│ (smol thread pool)  │ │  • stdout NDJSON reader  │ │ EventLoop Thread  │
│  • Env resolution   │ │  • stderr 64 KB ring buf │ │  • PTY read/write │
│  • Git commands     │ │  • stdin serialized task │ │  • VT parser      │
│  • IPC server loop  │ │  • idle timeout timer    │ │  • FairMutex<Term>│
│  • Atomic config IO │ └──────────────────────────┘ └───────────────────┘
│  • HEAD notify task │
└─────────────────────┘
```

**Strict threading rules:**
- No blocking filesystem I/O, Git invocation, or socket I/O on the GPUI main thread (exception: initial startup lock/config load before window paints, and final synchronous config flush on quit per §11.2).
- `TerminalEntity` only locks `FairMutex<Term>` during short snapshot/input/resize operations — never while allocating GPUI paint batches across unrelated work.
- All state updates from background tasks arrive on the foreground executor via `cx.spawn` + `smol::channel` or `AsyncApp::update_entity`.

---

## 3. Core Data Models & Key Invariants (`trlui-core`)

### 3.1 Persisted Config Schema (`config.json`, version 1 — §10.4)
```rust
pub const SUPPORTED_CONFIG_VERSION: u32 = 1;

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Config {
    pub version: u32,
    #[serde(default)]
    pub ui: UiConfig,
    #[serde(default)]
    pub defaults: DefaultsConfig,
    #[serde(default)]
    pub projects: Vec<Project>,
}

#[derive(Debug, Clone, Copy, Serialize, Deserialize, PartialEq, Eq, Default)]
#[serde(rename_all = "camelCase")]
pub enum PermissionMode {
    #[default]
    BypassPermissions,
    AcceptEdits,
    Auto,
    Manual,
    DontAsk,
    Plan,
}
```
- **Defaults:**
  - `ui`: `sidebar_width = 280.0`, `sidebar_visible = true`, `composer_height = 96.0`, `window_bounds = None` (falls back to 1280×820 centered), `show_cost_estimate = false`.
  - `defaults`: `branch_user_prefix = None`, `permission_mode = PermissionMode::BypassPermissions`, `claude_idle_timeout_minutes = 30`, `claude_path = None`, `git_path = None`.
  - `stats`: `turns = 0`, `input_tokens = 0`, `output_tokens = 0`, `cache_read_tokens = 0`, `cache_creation_tokens = 0`, `turn_duration_ms = 0`, `cost_usd_estimate = 0.0`, `last_model = None`.
- **Typed IDs:** Newtypes `ProjectId`, `WorktreeId`, `SessionId` wrapping `String`, generated via `format!("{prefix}_{}", ulid::Ulid::new())` (`proj_`, `wt_`, `sess_`). `claude_session_id` is `uuid::Uuid` (v4).
- **Invariants:**
  - `project.root_path` is always absolute, canonical, and identical to its single `is_main == true` worktree's `path`.
  - Branch names and runtime session status (`Idle`/`Running`/`Waiting`/`Error`) are **never** serialized into `config.json`.
  - Deserialize tolerates missing optional fields via `#[serde(default)]`, but checks `version > SUPPORTED_CONFIG_VERSION` **before** failing on unknown schema fields (two-pass peek `{ "version": u32 }` first so a v2 file with changed fields still triggers the clean "newer version" error instead of "corrupt file"!).

### 3.2 Transcript JSONL Schema (`sessions/<id>.jsonl` — §10.2)
```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(tag = "t", rename_all = "snake_case")]
pub enum TranscriptRecord {
    User { ts: DateTime<Utc>, text: String },
    Assistant {
        ts: DateTime<Utc>,
        message_id: String,
        text: String,
        #[serde(default, skip_serializing_if = "Option::is_none")]
        parent_tool_use_id: Option<String>,
    },
    ToolUse {
        ts: DateTime<Utc>,
        id: String,
        name: String,
        input: serde_json::Value,
        parent_tool_use_id: Option<String>,
    },
    ToolResult {
        ts: DateTime<Utc>,
        tool_use_id: String,
        content: String, // truncated to <= 64 KB UTF-8 safe
        is_error: bool,
        #[serde(default, skip_serializing_if = "is_false")]
        truncated: bool,
    },
    Permission {
        ts: DateTime<Utc>,
        request_id: String,
        tool_name: String,
        decision: PermissionDecision, // allow | deny
        #[serde(default, skip_serializing_if = "Option::is_none")]
        answers: Option<BTreeMap<String, String>>,
    },
    Divider { ts: DateTime<Utc>, kind: DividerKind }, // interrupted | resumed
    TurnEnd {
        ts: DateTime<Utc>,
        status: TurnEndStatus, // ok | error | interrupted
        duration_ms: u64,
        usage: TokenUsage,
        cost_usd: f64,
        #[serde(default, skip_serializing_if = "Option::is_none")]
        error: Option<String>,
    },
}
```
- **Crash recovery on load (§6.2, §10.2):**
  1. Parse line-by-line. If the **last** non-empty line fails JSON parsing, log a warning and ignore it (crash mid-write). Malformed interior lines are logged and skipped.
  2. Track whether any turn activity (`User`, `Assistant`, `ToolUse`, `ToolResult`, `Permission`) occurred after the final `TurnEnd` record. If yes, the previous run crashed mid-turn: append a `Divider { kind: Interrupted }` to the loaded display state (and persist it so subsequent restarts don't add duplicates).
- **UTF-8 safe truncation:** Truncate `tool_result.content` to 65,536 bytes using `str::floor_char_boundary(65_536)` (stable in Rust 1.91+).

### 3.3 Session State Machine (§6.2, §8.3–§8.5)
```text
                   send prompt
          ┌──────────────────────────────┐
          │                              ▼
      ┌──────┐    result(ok) /       ┌─────────┐    control_request     ┌─────────┐
      │ Idle │◄── interrupt done ────│ Running │─── (can_use_tool) ────►│ Waiting │
      └──────┘                       └─────────┘                        └─────────┘
          ▲                           │   ▲   │                            │   │
          │    send prompt            │   │   └──── user answers ◄─────────┘   │
          │   ┌───────────────────────┘   │         or cancel_request          │
          │   │                           │                                    │
      ┌───────┴┐   result(is_error) /     │               Stop (deny pending   │
      │ Error  │◄─ unexpected exit / ─────┘               + interrupt) ────────┘
      └────────┘   spawn/handshake fail                         │
          ▲                                                     ▼
          └──────────────────────────────────────────────────► Idle
```
- Track `ExitIntent { Unexpected, IdleTimeout, UserStop, AppShutdown }` on the process handle:
  - Process exit with `Unexpected` while `Running` or `Waiting` -> `Error` + Error card with 4 KB stderr tail + hints.
  - Process exit while `Idle` (any intent) -> stay `Idle`, clear process handle (next prompt spawns with `--resume`).
  - Process exit during `UserStop` -> stay/transition to `Idle`, add `Interrupted` divider.

### 3.4 Quit Timing Reconciliation (§11.1 vs §11.2)
§11.1 defines a single-process stop escalation totaling up to 10 s (`5s interrupt + 3s stdin EOF + 2s SIGTERM -> SIGKILL`), while §11.2 caps total app quit wait at **6 s**.
- Parameterize `StopBudgets`:
  - `StopBudgets::single()` (archive / remove project / delete worktree / close terminal): `interrupt: 5s`, `eof: 3s`, `sigterm: 2s` (terminal `sighup: 2s`).
  - `StopBudgets::quit()` (app quit, run in parallel across all live processes): `interrupt: 2.5s`, `eof: 1.5s`, `sigterm: 1.5s` (terminal `sighup: 1.5s`), wrapped in a global `6s` hard deadline that issues immediate `SIGKILL` to any straggler at `t = 5.5s`, leaving `0.5s` to flush `config.json`, remove the socket, and release the lock.

---

## 4. Milestone-by-Milestone Execution Plan

---

### Milestone 1: Shell, Config, Environment & Single-Instance IPC
*Spec coverage: §2, §3, §7.1, §7.2, §10.1, §10.3, §10.4*

#### M1.1 — Cargo Workspace, Pinned Dependencies & Logging
- **Files:** `Cargo.toml`, `crates/trlui-core/Cargo.toml`, `crates/trlui-cli/Cargo.toml`, `crates/trlui-app/Cargo.toml`, `crates/trlui-core/src/{lib.rs,error.rs,ids.rs,paths.rs,logging.rs}`.
- **Tasks:**
  1. Initialize Cargo workspace with edition 2024, MSRV 1.100, and exact crate versions from §2.2.
  2. Implement `TrluiPaths` resolving `~/.trlui/` via `dirs::home_dir()` (with an injectable base dir constructor for tests so unit tests never touch the user's real `~/.trlui/`):
     - `config_path()` -> `config.json`
     - `lock_path()` -> `trlui.lock`
     - `default_socket_path()` -> `trlui.sock`
     - `socket_pointer_path()` -> `trlui.sockpath`
     - `logs_dir()` -> `logs/`
     - `sessions_dir()` -> `sessions/`
     - `session_transcript_path(id)` -> `sessions/<id>.jsonl`
     - `shorten_tilde(path)` helper for UI display.
  3. Implement rotating log writer (`~/.trlui/logs/trlui.log`, rotate when file size ≥ 5 MB, keep `trlui.log`, `trlui.log.1`, `trlui.log.2` — 3 files total) wired into `tracing`. Create `~/.trlui/logs/` and `~/.trlui/sessions/` on init.
  4. Verify `trlui-core` and `trlui-cli` dependency trees contain **zero** `gpui` or `tokio` crates (`cargo tree`).

#### M1.2 — Config Schema v1 & Atomic Persistence
- **Files:** `crates/trlui-core/src/config/{mod.rs,store.rs}`.
- **Tasks:**
  1. Implement `Config`, `UiConfig`, `WindowBounds`, `DefaultsConfig`, `PermissionMode`, `Project`, `Worktree`, `Session`, `SessionStats`.
  2. Implement `ConfigStore::load(paths) -> Result<LoadOutcome, ConfigLoadError>`:
     - Missing file -> return `LoadOutcome::Loaded(Config::default())` (do not write until first mutation, or write default cleanly).
     - Existing file -> peek `{ "version": u32 }` first. If `version > 1`, return `Err(ConfigLoadError::UnsupportedVersion { found, supported: 1 })` without modifying disk.
     - Parse full `Config`. On JSON/schema error, rename `config.json` to `config.json.corrupt-<YYYYMMDDTHHMMSSZ>` and return `LoadOutcome::RecoveredFromCorruption { config: Config::default(), backup_path }`.
  3. Implement `ConfigStore::save_atomic(paths, &config)`:
     - Serialize pretty JSON (`serde_json::to_vec_pretty`).
     - Write to `config.json.tmp`, call `file.sync_all()`.
     - `std::fs::rename(tmp, config.json)`.
     - On Unix, open `~/.trlui/` directory and call `dir.sync_all()`.

#### M1.3 — Login Environment Resolution & Tool Version Checks
- **Files:** `crates/trlui-core/src/env/{mod.rs,versions.rs}`.
- **Tasks:**
  1. Implement shell resolution order (§3.3): `$SHELL` env var -> Unix passwd lookup (`nix::unistd::User::from_uid`) -> `/bin/zsh` (macOS) / `/bin/sh` (Linux).
  2. Implement `resolve_login_env()` (async on `smol`):
     - On Windows: return process environment map directly.
     - On Unix: spawn `<shell> -l -i -c 'printf "\0__TRLUI_ENV__\0"; env -0'` with `stdin(Stdio::null())`, stdout/stderr piped, 10 s timeout (`smol::Timer`).
     - Locate `\0__TRLUI_ENV__\0` marker in stdout bytes (ignoring any noisy login banner printed before the marker!), split remaining bytes on `\0`, parse `KEY=VALUE` (split on first `=`).
     - On failure, non-zero exit, missing marker, or timeout: log warning, clone `std::env::vars()`, prepend `/opt/homebrew/bin:/usr/local/bin:<home>/.local/bin` to `PATH`.
  3. Implement binary lookup: respect `defaults.git_path` / `defaults.claude_path` overrides; otherwise `which::which_in(bin, resolved_env.get("PATH"), cwd)`.
  4. Implement version probes:
     - Run `<git> --version` -> parse `git version X.Y.Z` -> verify `>= (2, 36, 0)`.
     - Run `<claude> --version` -> parse `X.Y.Z` (first semver-like triple in output) -> verify `>= (2, 1, 352)`.
     - Return structured `ToolchainStatus { env, git: ToolCheck, claude: ToolCheck }` where `ToolCheck` is `Ok { path, version }` | `Missing` | `TooOld { path, found, minimum }`.

#### M1.4 — Single-Instance Lock & IPC Server/Client
- **Files:** `crates/trlui-core/src/ipc/{mod.rs,lock.rs,protocol.rs,server.rs,client.rs}`.
- **Tasks:**
  1. Implement `InstanceLock::try_acquire(paths)` opening `~/.trlui/trlui.lock` (creating parent dirs) and calling `File::try_lock()` (stable since Rust 1.89). Returns `Acquired(InstanceLock)` (holds open `File` until drop) or `AlreadyRunning`.
  2. Implement socket path resolution (§3.2 step 2):
     - On Unix: check `default_socket_path().as_os_str().as_encoded_bytes().len() < 104`.
       - Fits: bind `~/.trlui/trlui.sock`, remove any stale `~/.trlui/trlui.sockpath`.
       - Too long: compute `$TMPDIR/trlui-<uid>.sock` (using `std::env::temp_dir()` and `nix::unistd::geteuid()`), write path to `~/.trlui/trlui.sockpath`.
     - On Windows: use `interprocess` local socket named pipe (`trlui-<username>` or `trlui`).
     - Server startup (while holding lock): unlink stale socket file before binding.
     - Client lookup: read `~/.trlui/trlui.sockpath` if present, else use `~/.trlui/trlui.sock`.
  3. Implement `IpcRequest` / `IpcResponse` NDJSON serialization:
     - Requests: `{"v":1,"type":"focus"}` and `{"v":1,"type":"open_path","path":"..."}`.
     - Unknown `v != 1` or unknown `type` deserializes cleanly into an error response `{"ok":false,"error":"Unsupported IPC version or message type"}` without dropping the server loop.
     - One request, one response per connection; cap incoming line length (e.g., 64 KB) for safety.
  4. Implement async `IpcServer::start` on `smol` forwarding each request + oneshot responder channel to `AppState`.

#### M1.5 — `trlui-cli` Binary (`focus` + Detached Launch)
- **Files:** `crates/trlui-cli/src/{main.rs,launcher.rs}`.
- **Tasks:**
  1. Parse CLI args:
     - No args -> `focus`.
     - One positional `<path>` -> canonicalize (`std::fs::canonicalize`), exit `1` with `trlui: <path>: no such file or directory` on failure; run `git -C <path> rev-parse --show-toplevel`, exit `1` with `trlui: <path> is not inside a Git working tree` on failure; prepare `open_path` request.
     - Support `-h`/`--help` and `-V`/`--version`.
  2. Implement `connect_and_send(req)` with 10 s response timeout:
     - If connected: write JSON line, read response line; if `ok: true` exit `0`, else print `error` to stderr and exit `1`.
     - If connection refused / socket missing: launch GUI detached via `launcher.rs`:
       - macOS bundled: inspect `std::fs::canonicalize(std::env::current_exe()?)`. If it sits at `<App>.app/Contents/Resources/bin/trlui`, compute `<bundle>` (3 levels up from `bin/`, i.e. 4 `.parent()` calls from binary -> `<App>.app`) and run `open -a <bundle>`.
       - Unbundled dev build / Linux / Windows: locate sibling `trlui-app` next to `current_exe()`, spawn detached (`pre_exec` `setsid` on Unix, `CREATE_NEW_PROCESS_GROUP | DETACHED_PROCESS` on Windows, stdin/stdout/stderr null).
     - Poll socket every 100 ms for up to 15 s. Once connected, send request and handle response. On timeout: print `trlui: timed out waiting for Trlui to start` and exit `1`.

#### M1.6 — GPUI Shell, Theme, Window Bounds & Resizable Sidebar
- **Files:** `crates/trlui-app/src/{main.rs,theme.rs,state/app_state.rs,ui/workspace.rs,ui/banner.rs}`.
- **Tasks:**
  1. Startup sequence in `main.rs` strictly matching §3.2:
     - Acquire `InstanceLock`. If `AlreadyRunning`, send `focus` over IPC and exit `0`.
     - Start `IpcServer` on background executor.
     - Load `Config`. If `UnsupportedVersion`, show a native alert / error window with no write and exit `1`. If `RecoveredFromCorruption`, queue error toast.
     - Open single GPUI window using persisted `config.ui.window_bounds`: validate bounds intersect/fit an active display from `cx.displays()`; otherwise default 1280×820 centered. Enforce minimum size 900×600.
     - Handle macOS Dock reopen event (`on_reopen`) -> focus/activate existing window.
  2. Configure light theme tokens (§7.1) and wire `gpui-component` light theme palette (`#FFFFFF`, `#F7F7F8`, `#E4E4E7`, `#18181B`, `#71717A`, `#EEF2FF`, `#4F46E5`, status colors, system UI 13 px, monospace stack 12 px).
  3. Build `AppState` entity:
     - Holds `Config`, `ToolchainStatus` (initially `Resolving` + broadcast/notify readiness waiter so Git/Claude ops queue cleanly until resolved), active selection, and debounced save timer (500 ms) + `flush_now()` method.
     - Observe window bounds changes -> persist into `config.ui.window_bounds` (debounced).
  4. Build `WorkspaceView`:
     - Top persistent `ToolBanner` when Git or Claude is missing/too old (§2.1), naming binary, found version, minimum version, and disabling project features (if Git missing) or Claude sessions (if Claude missing).
     - Resizable sidebar (`gpui-component` resizable panel or custom 4 px drag handle with 1 px `#E4E4E7` visible border): width clamped `[220, 520]`, default `280`, main panel guaranteed `>= 480`, visibility controlled by `ui.sidebar_visible`.
     - Empty-state placeholder in main panel ("Select a session or terminal, or add a project").
     - Wire IPC `focus` -> `window.activate_window()` and `cx.activate(true)`.

#### Milestone 1 Exit Gate
- [ ] `trlui-core` unit tests pass: config v1 roundtrip, atomic write, corrupt recovery rename, v2 refusal, login env marker parsing, version parsers, IPC framing, socket path > 103 byte fallback.
- [ ] Launching `trlui-app` opens light-theme window, restores bounds & sidebar width across restarts.
- [ ] Running a second `trlui-app` or `trlui` (no args) focuses the running window and exits `0`.
- [ ] Running `trlui` when GUI is closed launches the GUI and focuses it within 15 s.
- [ ] Missing/outdated Git or Claude displays the exact §2.1 banner without crashing.

---

### Milestone 2: Projects & Git Engine
*Spec coverage: §4, §5, §7.3*

#### M2.1 — Async Git Runner & `worktree list --porcelain -z` Parser
- **Files:** `crates/trlui-core/src/git/{mod.rs,runner.rs,porcelain.rs}`.
- **Tasks:**
  1. Implement `GitRunner` using `smol::process::Command`:
     - Always uses resolved binary path (`git`), resolved login env (§3.3), and sets `GIT_TERMINAL_PROMPT=0`.
     - Timeout enforcement: 60 s for network commands (`fetch`, `ls-remote`), 15 s for local commands. On timeout, kill child process and return `GitError::Timeout`.
     - Support external cancellation token (for modal Cancel button during `fetch`).
     - Always capture stdout and stderr; return stderr verbatim on non-zero exit.
  2. Implement `parse_worktree_porcelain_z(bytes: &[u8]) -> Result<Vec<WorktreeRecord>>`:
     - Records are separated by empty NUL-terminated tokens (`\0\0`); fields within a record are NUL-terminated:
       - `worktree <path>`
       - `HEAD <sha>`
       - `branch refs/heads/<name>`
       - `bare`
       - `detached`
       - `locked` or `locked <reason>`
       - `prunable` or `prunable <reason>`
     - Handle paths containing spaces, quotes, unicode, and newlines safely (why `-z` is required!).

#### M2.2 — `OpenPath` Resolution & CLI `trlui <path>`
- **Files:** `crates/trlui-core/src/git/open_path.rs`, `crates/trlui-app/src/state/app_state.rs`.
- **Tasks:**
  1. Implement `GitEngine::resolve_open_path(target: &Path) -> Result<OpenPathResolution>`:
     - Run `git -C <target> rev-parse --path-format=absolute --show-toplevel`.
     - Run `git -C <toplevel> worktree list --porcelain -z`.
     - Inspect first record: if `bare`, return `OpenPathError::BareRepository`.
     - Filter out `prunable` records.
     - Match `<toplevel>` against records using `same_file::is_same_file`. Fallback to main worktree with a `tracing::warn!` if none match.
     - Return `{ main_path, matched_path, is_main }`.
  2. Implement `AppState::open_path(target, create_session)`:
     - Await env/Git readiness; abort with toast if Git unavailable.
     - Match existing project by `same_file::is_same_file(project.root_path, main_path)`. Create project if missing (`name = folder_name(main_path)`, one main worktree with `is_main: true, created_by_trlui: false, owns_branch: false`).
     - If `matched_path` is a linked worktree not yet present (compared via `is_same_file`), attach it (`is_main: false, created_by_trlui: false, owns_branch: false`).
     - Expand project, select worktree, refresh live branch, register `HEAD` watcher.
     - If `create_session == true`: check for an existing non-archived session on this worktree with no messages yet (no transcript records / `turns == 0` and empty transcript); focus it if found, else create a new empty session and focus composer.
  3. Wire IPC `open_path`: execute `AppState::open_path(path, true)`, reply `{"ok":true}` or `{"ok":false,"error":...}`, and activate/focus window on success.

#### M2.3 — Add Project, Remove Project & On-Disk Validation
- **Files:** `crates/trlui-app/src/state/app_state.rs`, `crates/trlui-app/src/ui/modals/confirm.rs`.
- **Tasks:**
  1. **Add Project (§4.2):** trigger `cx.prompt_for_paths(PathPromptOptions { files: false, directories: true, multiple: false, .. })`, canonicalize chosen path, run `open_path(path, false)`.
  2. **Remove Project (§4.3):**
     - Collect all live/running sessions (`Running` or `Waiting`, plus any spawned Claude processes) and live terminals under the project.
     - Show confirmation modal listing them if any exist.
     - On confirm: stop all project processes in parallel (§11.1), delete `~/.trlui/sessions/<id>.jsonl` for every session (active + archived) in every worktree of the project, stop `HEAD` watchers, remove project from `Config`, flush/save. Never touch repository files.
  3. **On-Disk Validation (§4.4):**
     - Triggered at startup (after env/Git ready) and on app activation.
     - For each project: check `root_path.exists()`. If missing, mark entire project `Missing` (only action: Remove Project from Trlui).
     - Otherwise run `git -C <root_path> worktree list --porcelain -z` once per project. For each configured worktree, verify both `wt.path.exists()` and that it appears (via `is_same_file`) as a non-prunable entry in the list. Otherwise mark worktree `Missing`:
       - Greyed out with **Missing** label; transcripts remain readable; prompt sending & terminal creation disabled.
       - Hover actions: **Remove from Trlui** (delete transcripts + config entry) and **Prune** (`git -C <main> worktree prune`, then remove from Trlui).

#### M2.4 — Live Branch Names & `HEAD` File Watchers
- **Files:** `crates/trlui-core/src/git/branch.rs`, `crates/trlui-app/src/state/head_watcher.rs`.
- **Tasks:**
  1. Implement `GitEngine::read_live_branch(wt_path)`:
     - Run `git -C <wt> symbolic-ref --short -q HEAD`.
     - If exit 0 -> `LiveBranch::Branch(name)`.
     - Else run `git -C <wt> rev-parse --short HEAD` -> `LiveBranch::Detached(short_sha)`.
  2. Implement `GitEngine::resolve_head_file_path(wt_path)`:
     - Run `git -C <wt> rev-parse --path-format=absolute --git-path HEAD`.
  3. Implement `HeadWatcherManager` using `notify` 9.0:
     - **Important atomic-rename resilience:** Git modifies `HEAD` by writing `HEAD.lock` and atomically renaming it over `HEAD`. Watch the **parent directory** of the resolved `HEAD` path (`RecursiveMode::NonRecursive`) and filter incoming `notify::Event`s for paths whose filename equals `HEAD`.
     - Deduplicate watches when multiple worktrees share no parent (each linked worktree has `.git/worktrees/<name>/HEAD`, main has `.git/HEAD`).
     - Debounce events per worktree by **200 ms** on a background `smol` task, then re-read live branch and emit update to `AppState` only if changed.
     - Also trigger branch refresh at startup, on app activation, and after every Claude turn (§5.6).

#### M2.5 — User Prefix, Base Remote & Default Branch Detection
- **Files:** `crates/trlui-core/src/git/branch.rs`.
- **Tasks:**
  1. Implement `sanitize_user_prefix(raw: &str) -> String`:
     - `deunicode::deunicode(raw).to_ascii_lowercase()`
     - Replace every contiguous run of chars outside `a..=z | 0..=9` with single `-`.
     - Trim leading and trailing `-`.
     - Unit test `"Grégory Chris"` -> `"gregory-chris"`, empty/punctuation-only -> `""`.
  2. Implement `resolve_user_prefix(defaults, repo_root)`:
     - Precedence: `defaults.branch_user_prefix` -> `git -C <repo_root> config user.name` -> `$USER` (`$USERNAME` on Windows) -> `"user"`. First non-empty after sanitize wins.
  3. Implement `resolve_base_remote(project)`:
     - Precedence: `project.base_remote` -> `"origin"` if listed by `git remote` -> sole remote if `remotes.len() == 1` -> `None` (local-only).
  4. Implement `resolve_default_branch(project, base_remote)` (6-step precedence per §5.2):
     1. `project.default_branch` override.
     2. `git symbolic-ref --short refs/remotes/<remote>/HEAD` (strip `<remote>/` prefix).
     3. If `base_remote` exists: `git ls-remote --symref <remote> HEAD` (60 s timeout, cancellable), parse `ref: refs/heads/<name>\tHEAD`.
     4. `git config init.defaultBranch`, only if `refs/heads/<val>` exists locally.
     5. Local `refs/heads/main`, then local `refs/heads/master`.
     6. Return exact error string: `"Couldn't determine the default branch. Set default_branch for this project in config.json."`

#### M2.6 — Creating a New Worktree (`+` → New Worktree…)
- **Files:** `crates/trlui-core/src/git/worktree_create.rs`, `crates/trlui-app/src/ui/modals/new_worktree.rs`.
- **Tasks:**
  1. Input normalization & validation:
     - As user types, replace whitespace runs with `-`.
     - Validate: length `1..=100`, first char ASCII alphanumeric, remaining chars `[A-Za-z0-9._-]`, does not end with `.lock`, does not contain `..`, no `/`.
  2. Compute:
     - `worktrees_container = <parent_of_main>/<main_folder_name>.worktrees`
     - `worktree_path = <worktrees_container>/<feature-name>`
     - `branch_name = <user>/<feature-name>`
     - Display live preview of both `branch_name` and `worktree_path` in modal.
  3. Pre-checks (shown inline in modal):
     - `git check-ref-format --branch <branch_name>`
     - `!worktree_path.exists()`
     - `git show-ref --verify --quiet refs/heads/<user>` must NOT succeed (if it does, show inline error advising `branch_user_prefix`).
     - `git show-ref --verify --quiet refs/heads/<branch_name>`: if it exists, surface **Use existing branch** option (`git worktree add <worktree_path> <branch_name>`, no `-b`, registers `created_by_trlui: true, owns_branch: false`).
  4. Fetch phase (when creating a new branch):
     - Show spinner `"Fetching latest from <remote>…"` + working **Cancel** button (cancels child `git fetch`).
     - Remote present: `git -C <main> fetch <remote> <default_branch>` -> `base_ref = refs/remotes/<remote>/<default_branch>`. On failure/timeout, show stderr inline with **Use local `<default_branch>`** (`refs/heads/<default_branch>`) and **Cancel**.
     - Local-only: directly use `refs/heads/<default_branch>`.
     - Verify `base_ref` exists (`git rev-parse --verify --quiet <base_ref>`).
  5. Create & register:
     - `std::fs::create_dir_all(&worktrees_container)`
     - `git -C <main> worktree add --no-track -b <branch_name> <worktree_path> <base_ref>` (or existing-branch variant).
     - Register worktree in `AppState`, start `HEAD` watcher, select worktree, create empty session, focus composer.

#### M2.7 — Attaching Existing Worktrees (`+` → Attach Existing Worktree…)
- **Files:** `crates/trlui-app/src/ui/modals/attach_worktree.rs`.
- **Tasks:**
  1. Run `git -C <main> worktree list --porcelain -z`.
  2. Exclude: main worktree (index 0), `prunable` records, `bare` records, and any worktree already attached to the project (`same_file::is_same_file`).
  3. Wire `nucleo-matcher` 0.3.1 fuzzy filter over `branch` (or `(detached at <short-sha>)`) + tilde-shortened `path`.
  4. Render modal list: keyboard navigation (Up/Down/Enter/Esc), branch/detached label, muted tilde path, and `🔒` badge for locked worktrees (tooltip with lock reason if present).
  5. On select: attach with `created_by_trlui: false, owns_branch: false`, start `HEAD` watcher, select worktree.

#### M2.8 — Deleting a Worktree
- **Files:** `crates/trlui-core/src/git/worktree_delete.rs`, `crates/trlui-app/src/ui/modals/delete_worktree.rs`.
- **Tasks:**
  1. Never allow delete on `is_main == true`.
  2. Inspection step (runs when modal opens):
     - Full path & live branch (or detached state).
     - Uncommitted change count: count non-empty lines from `git -C <wt> status --porcelain`.
     - Unpushed commit count: try `git -C <wt> rev-list --count @{u}..HEAD`; if no upstream, run `git -C <wt> rev-list --count HEAD --not --remotes`.
     - Count running sessions & terminals under this worktree.
     - Determine branch checkbox state:
       - Disabled if: detached HEAD, branch == project default branch, or branch is checked out in any other worktree (check `worktree list --porcelain -z`).
       - Default checked: `owns_branch && !disabled`.
       - Label: `"Also delete branch <branch>"`, appending `" (N unpushed commits will be lost)"` when unpushed > 0.
     - Also capture `locked` status and lock reason from `worktree list --porcelain -z`.
  3. Ordered 6-step execution (abort remaining on error except step 4):
     1. Stop all Claude processes and terminals under the worktree (§11.1).
     2. Run `git -C <main> worktree remove --force <path>`. If worktree is locked, present secondary confirmation (**Unlock and Delete**, displaying lock reason) and run `git -C <main> worktree remove --force --force <path>`.
     3. Residual directory check: if `<path>` still exists on disk:
        - Check `created_by_trlui == true` AND `is_strict_descendant(path, worktrees_container)` (canonicalizing parent components without following leaf symlinks out of container).
        - If both hold, `std::fs::remove_dir_all(&path)`.
        - Otherwise leave intact and emit a warning toast explaining why it was left.
     4. If checkbox checked: `git -C <main> branch -D <branch>`. On failure: emit warning toast and **continue** to steps 5–6.
     5. `git -C <main> worktree prune`.
     6. Stop `HEAD` watcher, delete all `~/.trlui/sessions/<id>.jsonl` for this worktree, remove worktree from `Config`.

#### M2.9 — Complete Left Sidebar Tree UI
- **Files:** `crates/trlui-app/src/ui/sidebar/{mod.rs,project_row.rs,worktree_row.rs,item_row.rs}`.
- **Tasks:**
  1. Top `[ + Add Project ]` button.
  2. Project header rows (in order added): expand/collapse chevron, display name (double-click or `⋯ → Rename Project` inline edit — updates config `name` only), `+` menu (**New Worktree…**, **Attach Existing Worktree…**), `⋯` menu (**Rename Project**, **Remove Project from Trlui**). Missing project styling & restricted menu.
  3. Worktree rows (main first, then linked in attach order):
     - Two lines: Line 1 medium-weight live branch (or `(detached) <short-sha>`), Line 2 muted tilde-shortened path with full path tooltip.
     - Hover / selected / keyboard-focused action icons: `+✦` (new session), `+>_` (new terminal), `🗑` (delete — hidden on `is_main`).
     - Missing worktree styling + **Remove from Trlui** and **Prune** hover actions.
  4. Child items under each worktree in strict §7.3 order:
     1. Active sessions (`archived == false`), sorted by `created_at` ascending: `✦`, title, status indicator (§6.2), hover archive icon.
     2. Live terminals, sorted by creation time ascending: `>_`, title, greyed if exited, hover `×`.
     3. Collapsible `▸ Archived (N)` row (shown only when `N >= 1`), state persisted to `worktree.show_archived`, expanding to show archived sessions with **Unarchive** and **Delete Permanently**.
  5. Selection semantics (§7.3):
     - Clicking a session/terminal selects it as active main-panel view AND sets its parent worktree as target worktree.
     - Clicking a worktree node sets target worktree (for `Cmd+N`/`Cmd+T`) **without** changing the currently displayed main panel.

#### Milestone 2 Exit Gate
- [ ] Integration tests against real temporary Git repos (main + linked + locked + detached + bare + local `file://` remote + symlinks) pass for: `porcelain -z` parsing, `OpenPath`, user prefix sanitization, 6-step default branch resolution, worktree create (`--no-track`, existing branch, fetch fallback), and 6-step worktree delete (all branch-checkbox disable conditions & strict-container safety).
- [ ] `trlui /path/to/repo/or/worktree` from terminal registers/selects project & worktree, reuses empty session or creates one, and focuses composer.
- [ ] Running `git checkout -b test-branch` in an external terminal updates the sidebar worktree branch live within ~200 ms.

---

### Milestone 3: Claude Code Integration & Chat UI
*Spec coverage: §6.1, §6.2, §6.4, §7.4, §8, §10.2, §11.1 (Claude), §15*

#### M3.0 — §15 Protocol Verification Gate (Run Early!)
- **Files:** `crates/trlui-core/examples/protocol_probe.rs`, `scripts/verify-claude-protocol.sh`.
- **Tasks:**
  1. Build a small standalone probe using `trlui-core` that spawns real `claude` (≥ 2.1.352) in a disposable temp directory and verifies all 5 §15 protocol invariants:
     1. `initialize` `control_request` returns matching `control_response`; `--permission-prompts host` delivers `can_use_tool` for a permission-gated tool (in `manual` mode) AND for `AskUserQuestion` (in `bypassPermissions` mode).
     2. `AskUserQuestion` response with `updatedInput.answers` keyed by question text is accepted and reflected by Claude.
     3. `interrupt` `control_request` terminates an active turn with a `result` event, and emits `control_cancel_request` if a `can_use_tool` prompt was pending when interrupted.
     4. Inspect `usage` and `total_cost_usd` across 2 consecutive turns on the **same** process to confirm whether they are **per turn** or **cumulative**.
     5. `--session-id <uuid>` on spawn #1 followed by `--resume <uuid>` on spawn #2 preserves the same `session_id` in `system/init`.
  2. Document exact observed wire shapes. If any field or behavior differs from §8, update `trlui_technical_specification.md` §8 and adjust `trlui-core/src/claude/protocol.rs` accordingly before finalizing Milestone 3.

#### M3.1 — Claude Process Manager, Stdin/Stdout/Stderr & Lifecycle
- **Files:** `crates/trlui-core/src/claude/{mod.rs,process.rs,ring_buffer.rs,shutdown.rs}`.
- **Tasks:**
  1. Implement `StderrRingBuffer` (fixed 64 KB circular byte buffer, UTF-8 lossy extraction of last 4 KB for error cards).
  2. Implement `ClaudeProcess::spawn(opts)`:
     - Command args strictly matching §8.1:
       ```text
       claude -p
         --input-format stream-json
         --output-format stream-json
         --verbose
         --include-partial-messages
         --permission-mode <mode>
         --permission-prompts host
         [--session-id <uuid> | --resume <uuid>]
       ```
     - **Never** pass `--bare`.
     - Set `current_dir(worktree_path)`, resolved login env, piped stdin/stdout/stderr.
     - On Unix, call `process_group(0)` (`CommandExt::process_group` / `pre_exec` `setpgid(0, 0)`) so process-group signals hit tool subprocesses too.
  3. Spawn 3 coordinated background tasks:
     - **Stdin writer:** receives serialized JSON lines over `smol::channel`, writes line + `\n` + flush; dropping sender closes stdin cleanly.
     - **Stderr reader:** streams bytes into shared `StderrRingBuffer` (protected by lightweight mutex).
     - **Stdout reader:** reads lines (`AsyncBufReadExt::read_line`), parses NDJSON into `ClaudeWireEvent`, logs & skips unparseable lines, forwards to `SessionEntity`.
  4. **Initialize handshake (§8.1):** immediately send `{"type":"control_request","request_id":"trlui-1","request":{"subtype":"initialize"}}`, wait up to 10 s for matching `control_response`. Timeout or premature exit kills process and surfaces spawn failure (`Error` status).
  5. **Idle timeout (§6.1):** manage a resettable `smol::Timer` of `defaults.claude_idle_timeout_minutes` (default 30 min). Timer starts only when status transitions to `Idle` and is cancelled when a turn starts. On expiry, set `ExitIntent::IdleTimeout` and close stdin for clean exit.
  6. **Escalation stop (`shutdown.rs` — §11.1):**
     - If turn running: deny pending `can_use_tool` requests -> send `interrupt` `control_request` -> wait up to `budgets.interrupt` for `result`.
     - Close stdin -> wait up to `budgets.eof` for process exit.
     - Unix: `nix::sys::signal::killpg(pgid, Signal::SIGTERM)` -> wait up to `budgets.sigterm` -> `killpg(pgid, Signal::SIGKILL)`.
     - Windows: `child.kill()`.

#### M3.2 — Stream-JSON Parser & Session State Machine
- **Files:** `crates/trlui-core/src/claude/protocol.rs`, `crates/trlui-app/src/state/session_entity.rs`.
- **Tasks:**
  1. Parse all §8.3 events cleanly (using permissive `serde_json::Value` fallback for unknown fields so CLI updates don't break parsing):
     - `system` (`subtype == "init"`): extract `model`, `session_id`.
       - First init: set `claude_session_started = true`, flush `config.json` immediately (§8.2, §10.3).
       - If `init.session_id != stored`: update `claude_session_id`, flush `config.json` immediately, append `Divider::Resumed` to transcript & UI.
       - Update `stats.last_model`.
     - `stream_event`:
       - `message_start`: create/reset ephemeral streaming assistant message keyed by `message.id`.
       - `content_block_delta` with `delta.type == "text_delta"`: append text to ephemeral message (in memory only — never written to `.jsonl`).
       - Ignore other stream events.
     - `assistant`:
       - Extract `message.id`, `parent_tool_use_id`, and `message.content` blocks (`text` and `tool_use`).
       - **Replace** ephemeral message with matching `message.id` (or append if none).
       - Emit `TranscriptRecord::Assistant` (for text blocks) and `TranscriptRecord::ToolUse` (for each `tool_use` block keyed by `id`).
       - If `parent_tool_use_id` is `Some(parent_id)`, attach the item inside the parent `Task` tool card's child list rather than the top-level transcript.
     - `user` (CLI-emitted):
       - Extract `tool_result` blocks (`tool_use_id`, `content` normalized from string or content-block array, `is_error`).
       - Truncate `content` to 64 KB UTF-8 safe, attach to matching tool card by `tool_use_id`, persist `TranscriptRecord::ToolResult`.
     - `control_request` (`subtype == "can_use_tool"`):
       - Transition status to `Waiting`, enqueue pending interactive card (`request_id`, `tool_name`, `input`, `tool_use_id`).
     - `control_cancel_request`:
       - Remove pending card matching `request_id`; if no other pending prompts remain, transition back to `Running`.
     - `result`:
       - Extract `usage` (`input_tokens`, `output_tokens`, `cache_read_input_tokens`, `cache_creation_input_tokens`), `duration_ms`, `total_cost_usd`, `is_error`.
       - Feed through `TurnStatsAccumulator` (per-turn by default, delta-capable per §15 item 4) -> update `session.stats` (`turns += 1`, token sums, `turn_duration_ms`, `cost_usd_estimate`) and `session.updated_at`.
       - Persist `TranscriptRecord::TurnEnd`.
       - Set status to `Idle` (or `Error` if `is_error == true`, adding an error card).
       - Trigger live branch refresh for the session's worktree (§5.6).

#### M3.3 — Transcript JSONL Persistence
- **Files:** `crates/trlui-core/src/transcript/{mod.rs,store.rs}`.
- **Tasks:**
  1. `TranscriptWriter`: opens `~/.trlui/sessions/<id>.jsonl` in append mode (`O_APPEND`), serializes one compact JSON line + `\n`, flushes per finalized record.
  2. `TranscriptReader`: loads all records on session open/restore, skips corrupt final line, detects unclosed turn (adds `Interrupted` divider), rebuilds top-level items + `tool_use_id -> card` map + `parent_tool_use_id -> Task children` map.
  3. Lazy loading: keep transcripts on disk until a session is first opened (or parse lightweightly on restore only to check if empty/interrupted) so startup stays instant even with hundreds of sessions.

#### M3.4 — Session Lifecycle Operations & Auto-Title
- **Files:** `crates/trlui-core/src/claude/title.rs`, `crates/trlui-app/src/state/app_state.rs`.
- **Tasks:**
  1. **Create (§6.1):** UI-only record (`title = "New Session"`, `id = sess_<ULID>`, `claude_session_id = Uuid::new_v4()`, `claude_session_started = false`, `title_is_custom = false`, `archived = false`). No process spawned.
  2. **Auto-title (`title.rs`):** On first prompt sent when `!title_is_custom`:
     - Take first non-empty line.
     - Strip markdown markers (`#`, `*`, `_`, `` ` ``, `>`, list prefixes `- `, `* `, `1. `, link syntax `[text](url)` -> `text`).
     - Collapse whitespace runs to a single space and trim.
     - If > 45 chars, cut at last word boundary `<= 45` (or hard cut at 45 if a single long token) and append `…`.
  3. **Rename:** double-click or context menu -> inline edit -> sets `title_is_custom = true`.
  4. **Archive / Unarchive:** Archive stops process (§11.1) and sets `archived = true`. Unarchive sets `archived = false` (restores into `created_at` sort order).
  5. **Delete Permanently:** available only for archived sessions, gated by confirmation modal; removes config entry and `~/.trlui/sessions/<id>.jsonl` (never touches `~/.claude/`).

#### M3.5 — Interactive Questions, Permissions & Stop/Interrupt
- **Files:** `crates/trlui-app/src/ui/chat/prompt_card.rs`, `crates/trlui-app/src/state/session_entity.rs`.
- **Tasks:**
  1. **`AskUserQuestion` card (§8.4):**
     - Parse `input.questions` array (question text, header, options with label/description, `multiSelect`).
     - Render single-select (radio/pills) or multi-select (checkboxes) plus an `"Other"` free-text input per question.
     - **Submit:** construct `updatedInput` = clone of original `input` with `answers` map `{ "<question text>": "<selected labels joined with ', ' or free text>" }`. Send `control_response` (`subtype: "success"`, `behavior: "allow"`, `updatedInput`).
  2. **Generic Tool Permission card (§8.4):**
     - Render tool name + formatted summary matching the tool card style + expandable raw JSON input.
     - **Allow:** send `behavior: "allow"`, `updatedInput: original_input`.
     - **Deny:** send `behavior: "deny"`, `message: "Denied by user"`.
  3. Persist `TranscriptRecord::Permission`, keep resolved decision card visible in transcript (read-only), transition status back to `Running`.
  4. **Stop (`Cmd+.` or Stop button — §8.5):**
     - Deny all pending `can_use_tool` requests first.
     - Send `interrupt` `control_request`.
     - Wait up to 5 s for `result`. If received, add usage if present, write `TurnEnd { status: Interrupted }`, add `Interrupted` divider, set `Idle`.
     - If 5 s elapses with no `result`: kill process via §11.1, add `Interrupted` divider, set `Idle`.

#### M3.6 — Failure Hint Classifier (§8.6)
- **Files:** `crates/trlui-core/src/claude/hints.rs`, `crates/trlui-app/src/ui/chat/error_card.rs`.
- **Tasks:**
  1. Match `result` error text + 4 KB stderr tail against known failure signatures:
     - **Not logged in** (e.g., auth/login required messages): hint `"Run \`claude\` in a terminal and sign in."` + interactive **Open Terminal** button that creates & focuses a new terminal in this worktree.
     - **Bypass permissions disabled by policy**: hint `"Your organization disables bypass mode. Set \`defaults.permission_mode\` to \`acceptEdits\` or \`manual\` in \`~/.trlui/config.json\`."`
     - **Claude binary missing or too old**: reuse the exact §2.1 startup banner wording.
  2. Render Error Card with primary error text, collapsible/scrollable last 4 KB of stderr in monospace, and matched hint callouts.

#### M3.7 — Claude Chat View UI (§7.2, §7.4)
- **Files:** `crates/trlui-app/src/ui/chat/{mod.rs,transcript.rs,message_block.rs,tool_card.rs,composer.rs,status_bar.rs}`.
- **Tasks:**
  1. **Virtualized Transcript (`transcript.rs`):**
     - Use GPUI `ListState` / virtualized list so long sessions with hundreds of messages/tool cards stay smooth.
     - Auto-scroll latch: stay pinned to bottom while user is at bottom; any upward scroll disengages auto-scroll; scrolling back to bottom (or sending a new prompt) re-engages it.
  2. **Messages (`message_block.rs`):**
     - User messages: full-width block, `#F4F4F5` background, clean padding, selectable text.
     - Assistant messages: `gpui-component` `TextView` markdown rendering, with a working **Copy** button on every fenced code block.
  3. **Tool Call Cards (`tool_card.rs`):**
     - Collapsed single-line summary by tool name:
       - `Read`, `Write`: `▸ <Tool> <path relative to worktree>`
       - `Edit`: `▸ Edit <path> (+A −R)` computed from line counts of `new_string` and `old_string`
       - `Bash`: `▸ Bash: <first line of command>`
       - `Grep`, `Glob`: `▸ <Tool> <pattern>`
       - Other: `▸ <tool name>`
     - Failed `tool_result` (`is_error == true`): card icon turns red `#DC2626`.
     - Expanded inline view: formatted raw input + output (showing `"truncated at 64 KB"` note when truncated).
     - `Task` card: renders nested subagent messages and tool cards (`parent_tool_use_id == task.id`) inside its expanded body instead of the main transcript.
  4. **Resizable Composer (`composer.rs`):**
     - Drag handle above composer; height clamped to `[64 px, 50% of main panel height]`, default `96 px`, persisted to `config.ui.composer_height`.
     - Multi-line input: `Enter` sends, `Shift+Enter` inserts newline.
     - State handling:
       - `Running`: button changes to **Stop** (`Cmd+.`), `Enter` is a no-op, typed draft is preserved.
       - `Waiting`: composer disabled with hint to answer the active card.
       - Worktree `Missing` or `claude` unavailable: composer disabled with clear explanation.
  5. **Status Bar (`status_bar.rs` — 28 px fixed):**
     - `#F7F7F8` background, 1 px `#E4E4E7` top border, 12 px muted text, `[Icon] [Data]` items:
       - `⇅ 18.4k in / 4.2k out` (`in = input + cache_creation + cache_read`; tooltip breaks down input / cache read / cache creation / output + turns).
       - `⏱ 12m 08s` (`stats.turn_duration_ms` formatted cleanly).
       - `📁 ~/dev/hibob.worktrees/my-feature` (click copies full path + subtle confirmation; `Cmd`+click reveals in Finder).
       - `⎇ <live branch>`
       - `✦ <last_model>` (omitted or `—` until first `system/init`).
       - `💲 ~$0.14 est.` (rendered **only** when `config.ui.show_cost_estimate == true`).

#### Milestone 3 Exit Gate
- [ ] **All 5 §15 protocol checks pass** against live `claude ≥ 2.1.352` (and §8 updated if any discrepancies found).
- [ ] Headless integration tests with `fake_claude` verify: handshake timeout, streaming replacement (zero duplicate messages), `tool_use`/`tool_result` pairing, `parent_tool_use_id` nesting, `AskUserQuestion` & permission allow/deny, `control_cancel_request`, `interrupt` + fallback kill, idle timeout exit + `--resume`, `session_id` change on init, crash-truncated `.jsonl` recovery, and failure hint matching.
- [ ] End-to-end manual run with real Claude Code in a worktree: multi-turn conversation, streaming markdown, collapsible tool cards, subagent `Task` nesting, Stop mid-turn, restart app -> transcript restored & `--resume` continues seamlessly.

---

### Milestone 4: Embedded Terminal Engine & View
*Spec coverage: §6.3, §7.5, §9, §11.1 (Terminal)*

#### M4.1 — `alacritty_terminal` PTY & EventLoop Bridge
- **Files:** `crates/trlui-app/src/state/terminal_entity.rs`.
- **Tasks:**
  1. Spawn PTY with `alacritty_terminal::tty::new`:
     - Shell: resolved `$SHELL` with `["-l"]` on Unix; `%COMSPEC%` on Windows.
     - Working directory: worktree path.
     - Environment: resolved login env (§3.3) — or current fallback if env resolution still in flight — plus `TERM=xterm-256color`, `COLORTERM=truecolor`, `TERM_PROGRAM=Trlui`.
  2. Configure `alacritty_terminal::term::Config` with `scrolling_history: 10_000`.
  3. Implement `EventProxy` (`alacritty_terminal::event::EventListener`) forwarding events to `TerminalEntity`:
     - `Event::Wakeup` -> coalesced repaint notification (prevent flooding main thread on high-throughput output like `yes` or `cat` of huge files!).
     - `Event::Title(_)` / `Event::ResetTitle` -> ignored (titles are Trlui-controlled per §9).
     - `Event::ClipboardStore(_, text)` -> write to GPUI system clipboard.
     - `Event::ClipboardLoad(_, formatter)` -> read GPUI clipboard and write back via `PtyWrite`.
     - `Event::PtyWrite(text)` -> forward bytes to `EventLoopSender` (`Notifier`).
     - `Event::ChildExit(code)` -> transition terminal to `Exited(code)` state, notify sidebar & terminal view.
  4. Background buffering: `EventLoop` runs continuously whether the terminal is active in the main panel or not; switching back repaints the live grid immediately.

#### M4.2 — Terminal Lifecycle, Naming & Restart
- **Files:** `crates/trlui-app/src/state/{app_state.rs,terminal_entity.rs}`.
- **Tasks:**
  1. **Naming (§6.3):** derive `<shell_name>` from shell binary basename (e.g., `zsh`, `bash`, `fish`, `cmd`). Compute `N` = smallest positive integer (`1, 2, 3, …`) not currently used by any live (non-closed) terminal in that worktree (`<shell_name> (N)`).
  2. **Rename:** double-click or context menu inline edit (never persisted).
  3. **Exit & Restart:** on `ChildExit(code)`, keep terminal entry in sidebar (greyed out), display `[Process exited with code X]` banner with **Restart** button inside Terminal View; Restart spawns a fresh PTY in the same worktree reusing the terminal's entity & title.
  4. **Close (`×`):** if shell is running, prompt confirmation modal; on confirm, drop PTY master (`SIGHUP`), wait up to 2 s for exit, else `SIGKILL` (§11.1), and remove from sidebar. If already exited, close immediately without confirmation.
  5. Verify terminals are never written to `config.json` and never restored after restart.

#### M4.3 — GPUI Canvas Grid Renderer
- **Files:** `crates/trlui-app/src/ui/terminal/canvas.rs`.
- **Tasks:**
  1. Measure monospace cell metrics (`cell_width`, `line_height`, baseline ascent) using GPUI `TextSystem` with the §7.1 monospace stack (`SF Mono` -> `JetBrains Mono` -> `Menlo`, 12 px).
  2. Define a high-contrast **light-theme** ANSI 16-color palette on `#FFFFFF` background (dark foreground `#18181B`, legible yellow/cyan/green for light backgrounds), plus standard xterm 256-color and 24-bit RGB mapping, bold/dim/italic/underline/strikethrough/inverse attributes.
  3. Paint pass inside GPUI `canvas`:
     - Briefly lock `FairMutex<Term>` and extract visible `RenderableContent` (`display_iter`, `cursor`, `selection`, `display_offset`). Release lock before painting.
     - Batch adjacent cells with identical non-default background colors into merged horizontal rects.
     - Highlight active selection cells (`#EEF2FF` or light-blue selection tint).
     - Shape & paint text runs per row (handling wide CJK/emoji 2-cell characters cleanly).
     - Paint cursor (block / underline / beam, hollow outline when unfocused).
  4. Coalesce `Wakeup` events to at most one repaint per frame to sustain smooth UI responsiveness under heavy stdout floods.

#### M4.4 — Terminal Input, Clipboard, Mouse, Resize & Status Bar
- **Files:** `crates/trlui-app/src/ui/terminal/{mod.rs,input.rs}`.
- **Tasks:**
  1. **Keyboard translation (`input.rs`):**
     - Pass all terminal keys through to PTY, including `Ctrl+C` (`0x03`), `Ctrl+D`, `Ctrl+Z`, `Esc`, `Tab`, arrows (respecting `TermMode::APP_CURSOR`), Home/End/PgUp/PgDn, F1–F12, Backspace (`0x7F`), Enter (`\r`).
     - `Cmd+C` (macOS): if selection is non-empty, copy selected text to clipboard; if empty, do nothing (never send `ETX` on `Cmd+C`).
     - `Cmd+V` (macOS): read clipboard; if `TermMode::BRACKETED_PASTE` is set, wrap with `\x1b[200~` and `\x1b[201~`; send to PTY.
     - Ensure global Trlui shortcuts (`Cmd+N`, `Cmd+T`, `Cmd+B`, `Cmd+W`, `Cmd+Q`) still work when terminal is focused.
  2. **Mouse & Scrollback:**
     - When `TermMode::MOUSE_MODE` is active (e.g., `vim`, `tmux`, `htop`) and `Shift` is not held, forward SGR/normal mouse press/release/drag/wheel events to PTY.
     - Otherwise: click-drag character selection, double-click word selection, triple-click line selection, and scroll wheel scrolls `display_offset` through the 10,000-line scrollback buffer (clamped to history bounds; typing snaps back to bottom).
  3. **Dynamic Resize:**
     - Observe canvas element layout bounds; compute `cols = floor(width / cell_width).max(2)` and `rows = floor(height / line_height).max(1)`.
     - When `(cols, rows)` changes, call `term.resize(...)` and `notifier.on_resize(WindowSize { num_lines, num_cols, cell_width, cell_height })`.
  4. **Status Bar:** reuse shared 28 px status bar layout with `📁 <worktree path>` (click copy, `Cmd`+click Finder), `⎇ <live branch>`, and `PID <n>` or `exited <code>`.

#### Milestone 4 Exit Gate
- [ ] Terminals spawn in the selected worktree with resolved login env (`which claude`, `echo $TERM_PROGRAM` == `Trlui`).
- [ ] Interactive TUI apps (`vim`, `htop`, `git log --color`, `claude`) render accurately, resize cleanly when dragging sidebar or window, and handle mouse/scrollback properly.
- [ ] `Ctrl+C` interrupts foreground command; `Cmd+C`/`Cmd+V` copies selection and pastes with bracketed paste.
- [ ] Heavy output (`seq 1 200000`) does not freeze sidebar or chat responsiveness.
- [ ] Exiting shell (`exit 42`) greys out sidebar item, shows `[Process exited with code 42]` + working **Restart** button.

---

### Milestone 5: Packaging, macOS Integration & Polish
*Spec coverage: §7.6, §11.2, §12, §14*

#### M5.1 — Keyboard Shortcuts, Focus Management & App Menu
- **Files:** `crates/trlui-app/src/{actions.rs,platform/macos.rs,platform/fallback.rs}`.
- **Tasks:**
  1. Register global GPUI actions & bindings (§7.6):
     - `Cmd+N` -> New Claude session in target worktree (disabled if no target worktree or target is Missing).
     - `Cmd+T` -> New terminal in target worktree (disabled if no target worktree or target is Missing).
     - `Cmd+B` -> Toggle sidebar (`config.ui.sidebar_visible`).
     - `Cmd+.` -> Stop running Claude turn in active session.
     - `Cmd+W` / `Cmd+Q` -> Route both through the unified Quit flow (§11.2, single-window app).
  2. Build native macOS menu bar:
     - **Trlui:** About Trlui, **Install 'trlui' Shell Command…**, **Open Config Folder** (reveals `~/.trlui/`), Hide, Quit (`Cmd+Q`).
     - **File:** New Session (`Cmd+N`), New Terminal (`Cmd+T`), Add Project…, Close Window (`Cmd+W`).
     - **Edit:** Undo, Redo, Cut, Copy, Paste, Select All.
     - **View:** Toggle Sidebar (`Cmd+B`).
  3. Implement `reveal_in_finder(path)` (`open -R <path>` on macOS; `xdg-open <parent>` on Linux; `explorer /select,<path>` on Windows) and `open_config_folder()` (`open ~/.trlui`).

#### M5.2 — Quit Flow & Bounded 6-Second Shutdown (§11.2)
- **Files:** `crates/trlui-app/src/state/app_state.rs`, `crates/trlui-app/src/ui/modals/confirm.rs`.
- **Tasks:**
  1. Intercept window close (`on_window_should_close`) and `Quit` action:
     - Count sessions currently in `Running` or `Waiting`.
     - If count > 0, show modal: `"N Claude sessions are still working. Quit anyway?"` (with Cancel / Quit).
  2. On confirmed quit (or count == 0):
     - Stop all live Claude processes and terminals **in parallel** using `StopBudgets::quit()` capped at a **6 s** hard deadline (§3.4 above).
     - Stop `HEAD` watchers and IPC server.
     - Flush `config.json` synchronously (`ConfigStore::save_atomic`).
     - Remove socket file (and `trlui.sockpath` if created) and drop `InstanceLock`.
     - Exit cleanly with `cx.quit()`.

#### M5.3 — `Trlui.app` Bundle Script (§12.1)
- **Files:** `scripts/bundle-macos.sh`, `crates/trlui-app/Cargo.toml`, `assets/icons/Trlui.icns`.
- **Tasks:**
  1. Create minimal, crisp light-style `Trlui.icns` app icon.
  2. Author `scripts/bundle-macos.sh` (`set -euo pipefail`):
     1. `cargo build --release -p trlui-app -p trlui-cli`
     2. `cargo bundle --release -p trlui-app` (produces `Trlui.app` with `CFBundleIdentifier = dev.trlui.Trlui` and `LSMinimumSystemVersion = 13.0`).
     3. `mkdir -p "$APP/Contents/Resources/bin"` and copy `target/release/trlui-cli` to `"$APP/Contents/Resources/bin/trlui"` with `chmod +x`.
     4. `codesign --force --deep -s - "$APP"`.
     5. Verify with `codesign --verify --deep --strict "$APP"` and print install command (`cp -R "$APP" /Applications/Trlui.app`).

#### M5.4 — `'trlui'` Shell Command Installer (§12.2)
- **Files:** `crates/trlui-app/src/platform/macos.rs`, `crates/trlui-app/src/ui/modals/install_cli.rs`.
- **Tasks:**
  1. Locate embedded CLI binary relative to running app bundle (`<App>.app/Contents/Resources/bin/trlui`, preferring `/Applications/Trlui.app/Contents/Resources/bin/trlui` when installed there or warning if running from a temporary build dir).
  2. Modal offers two options:
     - **`~/.local/bin/trlui` (default, no admin rights):** `create_dir_all("~/.local/bin")`, replace/create symlink to `<bundle>/Contents/Resources/bin/trlui`. Check whether `~/.local/bin` is present in the resolved login `PATH` (§3.3); if not, display copyable shell profile snippet (`export PATH="$HOME/.local/bin:$PATH"`).
     - **`/usr/local/bin/trlui` (admin rights):** run `osascript -e 'do shell script "mkdir -p /usr/local/bin && ln -sf ... /usr/local/bin/trlui" with administrator privileges'` with proper shell escaping.
  3. Confirm symlink works end-to-end (CLI canonicalizes `current_exe()` through symlink -> finds `Trlui.app` -> launches via `open -a`).

#### M5.5 — Cross-Platform Guard Audit & Final QA Polish
- **Tasks:**
  1. Audit all `#[cfg(unix)]`, `#[cfg(target_os = "macos")]`, and `#[cfg(windows)]` modules for clean compilation without warnings.
  2. Verify log rotation (`~/.trlui/logs/trlui.log` rotates at 5 MB, retains max 3 files) and confirm zero secrets or raw prompt bodies leak unnecessarily if undesirable (keep diagnostic logs structured and clean).
  3. Run full manual QA checklist (Section 5.4 below).

#### Milestone 5 Exit Gate
- [ ] `scripts/bundle-macos.sh` produces a signed `Trlui.app` that launches from Spotlight when copied to `/Applications/Trlui.app`.
- [ ] Installing `trlui` via both `~/.local/bin/trlui` and `/usr/local/bin/trlui` works cleanly from fresh terminal windows.
- [ ] All §7.6 shortcuts, menu items, and bounded 6 s Quit flow (with and without active sessions) pass.

---

## 5. Testing & Verification Strategy

### 5.1 Unit Tests (`trlui-core`)
Run fast, offline, deterministic tests covering:
- `config`: v1 roundtrip, default values, future version rejection (`v2` untouched on disk), corrupt file rename to `config.json.corrupt-<ts>`, atomic write integrity.
- `env`: `\0__TRLUI_ENV__\0` marker extraction with noisy stdout prefix, fallback PATH prepending, Git & Claude version parsers (boundary versions: `2.35.9` fail, `2.36.0` pass; `2.1.351` fail, `2.1.352` pass).
- `git`: `porcelain -z` parser (normal, detached, bare, locked with/without reason, prunable, spaces/unicode in paths), `sanitize_user_prefix` (`"Grégory Chris"` -> `"gregory-chris"`), feature-name regex & `.lock`/`..`/`/` rejections, `is_strict_descendant` path traversal tests.
- `claude`: wire JSON parsing for every event type, unknown-event tolerance, 64 KB `StderrRingBuffer` wraparound + 4 KB tail extraction, auto-title 45-char word-boundary & markdown stripping, §8.6 failure hint patterns.
- `transcript`: UTF-8 safe 64 KB truncation (splitting mid-multi-byte char), malformed final line recovery, crash-without-`turn_end` detection.
- `ipc`: v1 encode/decode, unknown version/type error reply, socket path > 103 bytes fallback to `$TMPDIR` + `trlui.sockpath`.

### 5.2 Git Integration Tests (`crates/trlui-core/tests/git_integration_tests.rs`)
Uses real `git` against temp directories (no network required — simulate remotes with local bare `file://` repos):
- `OpenPath` from repo root, subdirectory, linked worktree, symlinked alias, nested submodule, non-git dir (error), and bare repo (error).
- 6-step default branch detection across every fallback level.
- Worktree creation (`--no-track`, `refs/heads/<user>` conflict error, existing branch reuse with `owns_branch: false`, offline fetch failure -> local fallback).
- Worktree deletion: dirty & unpushed counters, branch delete disabled on default/detached/checked-out-elsewhere, locked worktree double-confirm (`--force --force`), residual folder cleanup honoring `created_by_trlui` + strict container check.

### 5.3 Headless Claude Session Tests (`fake_claude` test binary)
Build a tiny Rust test binary (`crates/trlui-core/tests/bin/fake_claude.rs`) that speaks the exact stream-json protocol driven by scenario env vars:
- Normal multi-turn conversation with `stream_event` deltas + final `assistant` + `tool_use` + `tool_result` + `result`.
- Subagent `Task` card with `parent_tool_use_id` nested messages.
- `can_use_tool` for `AskUserQuestion` and generic tool (allow + deny).
- `interrupt` while `Running` and while `Waiting` (verifying `control_cancel_request` and `deny` before `interrupt`).
- Unresponsive process during `interrupt` -> verifies escalation to `SIGTERM` / `SIGKILL` of entire process group (including a spawned grandchild `sleep`!).
- `system/init` returning a different `session_id` -> verifies immediate config flush and `resumed` divider.
- Unexpected crash mid-turn with stderr -> verifies `Error` status, 4 KB stderr tail, and failure hints.
- Idle timeout firing cleanly without marking `Error`, followed by `--resume`.

### 5.4 Live Protocol & Manual macOS Acceptance Suite
1. **§15 Live CLI Probe:** run `scripts/verify-claude-protocol.sh` against real `claude ≥ 2.1.352` before signing off Milestone 3.
2. **macOS Manual Acceptance Checklist:**
   - Spotlight launch of `/Applications/Trlui.app` inherits full login `PATH` (including `~/.local/bin`, Homebrew, nvm/volta/mise).
   - Dock click / `trlui` / second launch activates existing window.
   - Multi-monitor disconnect restores window cleanly within visible bounds.
   - `trlui /path/to/worktree` from external terminal attaches worktree and focuses composer.
   - Concurrent Claude sessions + interactive terminals across multiple worktrees with no UI jank.
   - Quit with active Claude turn prompts confirmation, terminates all subprocess trees cleanly within 6 s, flushes `config.json`, removes socket/lock.

---

## 6. Key Technical Risks & Mitigations

| Risk | Why It Matters | Mitigation |
| :--- | :--- | :--- |
| **Claude CLI protocol drift (§15)** | Field names, `AskUserQuestion` answer shape, or cumulative vs per-turn `usage`/`cost` could differ in `claude ≥ 2.1.352`. | Run M3.0 `protocol_probe` *before* finalizing Milestone 3; isolate `TurnStatsAccumulator` for trivial switch between per-turn and delta accounting; parse unknown fields permissively. |
| **`notify` v9 misses `HEAD` updates** | Git updates `HEAD` via atomic rename (`HEAD.lock` -> `HEAD`), which breaks single-file watches on macOS/Linux. | Watch `HEAD`'s parent directory non-recursively and filter events for filename `HEAD`, plus refresh on app activation and after every Claude turn. |
| **macOS 104-byte Unix socket limit** | Long usernames make `~/.trlui/trlui.sock` exceed `sun_path` capacity and fail to bind. | Check byte length `< 104` up front; fall back to `$TMPDIR/trlui-<uid>.sock` and persist pointer in `~/.trlui/trlui.sockpath`; clean stale pointer file when default fits. |
| **Orphaned tool subprocesses on Stop/Quit** | Claude spawns `bash`/test runners that survive if only the parent PID is killed. | Spawn Claude with `process_group(0)` on Unix and signal the entire group via `nix::sys::signal::killpg` (`SIGTERM` -> `SIGKILL`). Verify with grandchild test in `fake_claude`. |
| **Quit 6 s cap vs 10 s single-stop escalation** | Waiting 10 s sequentially would violate §11.2's 6 s quit bound. | Parameterize `StopBudgets` (`single()` vs `quit()`) and shut down all sessions/terminals concurrently under a 6 s hard cap. |
| **Terminal light-theme legibility & repaint floods** | Default dark-terminal ANSI colors (yellow/cyan/white) become unreadable on `#FFFFFF`; high-volume output can starve GPUI main thread. | Ship a tuned light-background ANSI 16 palette; coalesce `Event::Wakeup` per animation frame; release `FairMutex<Term>` immediately after copying render snapshot. |
| **Symlinks & case-insensitive APFS paths** | `/var` vs `/private/var` or differently cased paths cause duplicate projects/worktrees. | Always compare paths via `same_file::is_same_file` (device + inode identity) rather than string equality, and canonicalize stored paths. |
| **Accidental deletion outside `.worktrees/`** | Bugs in residual cleanup could delete user code if a worktree was attached from an arbitrary location. | Strictly enforce `created_by_trlui == true` AND `is_strict_descendant(path, worktrees_container)` without following leaf symlinks. |
| **`gpui` 0.3 / `gpui-component` 1.1 API nuances** | Rapidly evolving GPUI APIs (text shaping, canvas painting, `TextView`, virtualized lists). | Build minimal GPUI shell + `TextView` + `canvas` early (M1.6) so any component or layout quirks surface immediately before complex features land. |

---

## 7. Spec Requirements Traceability Matrix

| Spec Section | Requirement Summary | Plan Work Package(s) |
| :--- | :--- | :--- |
| §2.1–§2.4 | Toolchain, crate pins, workspace layout, threading model | M1.1, M1.3, §2 |
| §3.1–§3.3 | Binaries, GUI startup sequence, login env resolution | M1.3, M1.4, M1.6 |
| §3.4–§3.5 | `trlui [path]` CLI, detached launch, NDJSON IPC v1 | M1.4, M1.5, M2.2 |
| §4.1–§4.4 | `OpenPath`, Add/Remove Project, On-disk validation (`Missing`, `Prune`) | M2.2, M2.3 |
| §5.1–§5.2 | User prefix (`deunicode`), base remote, 6-step default branch | M2.5 |
| §5.3 | New Worktree validation, pre-checks, fetch + fallback, `--no-track` | M2.6 |
| §5.4 | Attach Existing Worktree fuzzy modal (`nucleo-matcher`) | M2.7 |
| §5.5 | Delete Worktree stats, branch checkbox rules, locked 2nd confirm, 6-step delete | M2.8 |
| §5.6 | Live branch names, `HEAD` watcher (200 ms debounce), refresh triggers | M2.4 |
| §6.1–§6.2, §6.4 | Session lifecycle, auto-title, statuses, crash `Interrupted` divider, concurrency | M3.2, M3.3, M3.4 |
| §6.3, §9 | Terminal lifecycle, `<shell> (N)`, exit/restart, `alacritty_terminal` bridge | M4.1, M4.2 |
| §7.1–§7.3 | Light theme tokens, 2 resizable panels, Sidebar tree & selection | M1.6, M2.9 |
| §7.4 | Claude Chat View (transcript, markdown, tool cards, subagents, composer, status bar) | M3.7 |
| §7.5 | Terminal View (canvas, input, clipboard, bracketed paste, mouse, resize, status bar) | M4.3, M4.4 |
| §7.6 | Keyboard shortcuts (`Cmd+N`, `Cmd+T`, `Cmd+B`, `Cmd+.`, `Cmd+W`/`Cmd+Q`) | M5.1 |
| §8.1–§8.6 | Claude CLI spawn, handshake, session IDs, parsing, `can_use_tool`, Stop, failure hints | M3.1, M3.2, M3.5, M3.6 |
| §10.1–§10.4 | `~/.trlui/` layout, JSONL transcript, atomic config writer, schema v1 | M1.1, M1.2, M3.3 |
| §11.1–§11.2 | Process stop escalation & bounded 6 s Quit flow | M3.1, M4.2, M5.2 |
| §12.1–§12.2 | `scripts/bundle-macos.sh`, `Trlui.app`, `'trlui'` shell command installer | M5.3, M5.4 |
| §15 | 5 mandatory live Claude CLI protocol checks before Milestone 3 exit | M3.0 |
