How cwm is put together: one Go codebase that ships a CLI, an always-on dashboard agent and per-user autostart, all on top of a single data layer. The direction is set by [docs/ARCH-V2.md](https://github.com/Mr-JoE1/cwm/blob/main/docs/ARCH-V2.md) ("install once, it just runs"); this page describes what is on `main` today and marks what is still planned.

**On this page:** [Big picture](#big-picture) · [One workspace, accounts as logins](#one-workspace-accounts-as-logins) · [Launch data flow](#launch-data-flow) · [Hooks and WIP handoff](#hooks-and-wip-handoff) · [Device sync](#device-sync) · [One data layer](#one-data-layer) · [Agent, service and cwmd](#agent-service-and-cwmd) · [Packages](#packages)

## Big picture

The ARCH-V2 target architecture. Everything except `internal/webterm` exists on `main`.

```
                 ┌────────────────────── cwm (one Go codebase) ─────────────────────┐
 install.sh ───▶ │ cmd/cwm   (console)  CLI — every feature, scripts, terminals     │
 install.ps1     │ cmd/cwmd  (win GUI)  silent agent entry (Windows only)           │
                 │                                                                   │
                 │ internal/agent    long-running server: HTTP API + SSE live feed,  │
                 │                   persistent token, single-instance lock          │
                 │ internal/service  autostart per OS (systemd-user / schtasks /     │
                 │                   LaunchAgent) + "open browser at login"          │
                 │ internal/webterm  (v0.10) PTY ⇄ WebSocket terminal in dashboard   │
                 │ internal/gui/web  cyber UI: tokens, themes, canvas bg, logo       │
                 │ existing: status, sessions, accounts, workspace, syncengine, …    │
                 └───────────────────────────────────────────────────────────────────┘
```

> [!NOTE]
> **Planned:** `internal/webterm` (in-dashboard terminal, moved to v0.9 by the v0.8 spec and to v0.10 by D108, D30/D47). See [Roadmap](Roadmap). `internal/stats` (v0.7.1, D48, D60–D64) is done.

Design principles that shape every package:

| Principle | Decision |
|---|---|
| One workspace per machine; accounts are logins in a vault (*v0.8*) | D10, D76, D79, D80 (D11 superseded) |
| One root resolver for every path Claude Code reads (*v0.8*) | D77 |
| Same session on every OS: path mirroring (capture) or name pinning (isolated) | D3, D86, D91 |
| Peer-to-peer sync only, no cloud service | D6, D16–D18 |
| One data layer for CLI `--json` and the dashboard API | D26 |
| Dashboard = stdlib `net/http` + `embed`, no build step | D7, D23 |
| Loopback-only, token + CSRF + Host allow-list | D24, D31, D32 |
| Per-user install and autostart, no admin | D34, D37 |
| Minimal dependencies (BurntSushi/toml only) | D30 |

## One workspace, accounts as logins

*v0.8* (D76–D80, superseding the per-account launch dirs of D11): there is one
workspace per machine, and an account is only a login.

```
capture mode (default)                     isolated mode
~/.claude/        ← workspace root         ~/.cwm/workspace/  ← workspace root
~/.claude.json    ← default's identity     (its .claude.json and .credentials.json inside)

~/.cwm/                    ($CWM_HOME overrides; %USERPROFILE%\.cwm on Windows)
├── config.toml            mode, [sync], [features], [display], accounts, default_account
├── server.toml            agent token + last port (0600)                 ← per machine
├── accounts/<name>/       vault entry: .credentials.json + identity keys  ← never synced
│                          + links to the workspace for a parallel run (login-only dir)
├── backups/  state/  logs/
```

- **One root resolver** (`internal/claudepaths`, D77). `Root(mode)` is
  `~/.claude` or `~/.cwm/workspace`; `Live(mode, account)` returns the
  account's config dir, `.claude.json`, credentials and the
  `CLAUDE_CONFIG_DIR` value a launch sets (none for the default account in
  capture mode). Stats, sessions, list, open, handoff, doctor, the MCP bridge,
  Syncthing and the dashboard all resolve paths through it.
- **The workspace root is the only Syncthing folder** (folder ID
  `cwm-workspace`, D18). Its `.stignore` is an allow-list generated from
  `[sync]` (D81); everything not allowed stays local, credentials and
  `.claude.json` included.
- **The vault** (`internal/accounts`, D79). `cwm account use` saves the live
  login back into the old default's entry, backs up the live files, writes
  the new credentials and merges only the identity keys (`IdentityKeys`) into
  the live `.claude.json`. On macOS the credentials are Keychain items behind
  a `CredStore` interface (`security` CLI; tested with a fake, untested on
  Mac hardware).
- **Login-only dirs** (`internal/workspace`, D80). A non-default account runs
  with `CLAUDE_CONFIG_DIR=~/.cwm/accounts/<name>`, which holds its login, its
  own `.claude.json` and links to every shared item (symlinks; junctions for
  Windows dirs; symlink, else hard link with re-verify and merge-back for
  Windows files; `link_mode`).
- **Upkeep** (`internal/upkeep`, D89). One pass keeps a workspace
  consistent: the `.stignore`, the `history.jsonl` conflict merge (D87), the
  login-only dir links, the MCP bridge (3-way merge of `mcp.json` into every
  live `.claude.json`, D82), cwm's hooks in `settings.json`, and path
  mirroring (D91). The agent runs it on its tick, every launch runs
  `BeforeLaunch`, and `cwm doctor --fix` runs it once. It never runs on a
  pre-v0.8 config: `cwm migrate` (`internal/migrate`, D83/D90) comes first.

## Launch data flow

`cwm <repo>` (or `cwm open <repo> [new|last]`, `internal/launcher`):

```
cwm open alpha
  │
  ├─ 1. resolve the workspace       claudepaths: the mode's root must exist (else: run `cwm init` / pair)
  ├─ 2. look up the manifest        repos.tsv  →  alpha <TAB> git@github.com:you/alpha.git
  ├─ 3. clone on demand             ~/repos/alpha missing?  git clone <url>   ($CWM_REPOS_ROOT overrides ~/repos)
  ├─ 4. sync hints                  git fetch; print origin/sync/<host> branches ahead of HEAD
  ├─ 5. upkeep.BeforeLaunch         login-only dir links, MCP bridge, hooks
  ├─ 6. environment                 CLAUDE_CONFIG_DIR: unset (default, capture) | the root (default, isolated)
  │                                                    | ~/.cwm/accounts/<name> (any other account)
  │                                 CLAUDE_CODE_PROJECT_DIR_NAME=alpha      ← pinning (D3; ignored without CLAUDE_CONFIG_DIR, D86)
  └─ 7. exec claude                 [--mcp-config mcp.json, only if the bridge failed] [--continue | --resume <id>] [extra args]
```

- **Session identity across machines.** Claude Code names session folders after the absolute project path (`-home-me-repos-alpha` on Linux, `C--Users-me-repos-alpha` on Windows). In isolated mode and for parallel accounts the pin makes every OS write to `projects/alpha/`. In capture mode the pin is ignored, so `internal/pathmirror` (D91/D92) copies each session under the folder name the local clone of the same git remote produces, rewriting `cwd`, with a content-based prefix rule; `cwm sessions resume <id>` materialises and launches.
- **Modes.** `new` = plain `claude`, `last` = `claude --continue`, no mode = `claude --resume` (picker). Resuming a specific session is the D20 passthrough `cwm open <project> new --resume <id>`, or `cwm sessions resume <id>` in capture mode.
- **`cwm run [--account <name>]`** starts `claude` in the current directory with the same environment rules.
- **Process model.** On Unix the launcher replaces itself with `claude` (exec). On Windows it runs `claude` as a child on the same console and propagates the exit code.

## Hooks and WIP handoff

*v0.8:* cwm merges two entries into the workspace `settings.json`, identified by their command strings: the bare `cwm hook session-start` and `cwm hook session-end` (D89), so they work on every OS with `cwm` on `PATH` (`internal/wip` runs them). Every other key and hook is kept; `features.hooks = off` removes them; with `sync.settings = off` each machine keeps its own `settings.json` and still gets the hooks. Hooks always exit 0 (D5), and failures go to `logs/wip.log`.

| Hook | What it does |
|---|---|
| `SessionStart` | records `name<TAB>origin-url` of the current repo in `repos.tsv` (D4) and, *v0.8*, `<session id><TAB><remote>` in `session-repos/<host>.tsv` plus the local clone path in `~/.cwm/state/repo-paths.json` (D92) |
| `SessionEnd` | if the tree is dirty, commits everything and pushes **non-force** to `sync/<sanitized-hostname>` on origin (D5); skipped with `features.handoff_push = off` |

`cwm wip` runs the push on demand, `cwm wip status` lists `sync/*` branches, and `cwm wip dirty` scans only the local repos root (D21).

## Device sync

`internal/syncthing` discovers a running Syncthing from its `config.xml` (or `CWM_SYNCTHING_URL` / `CWM_SYNCTHING_API_KEY`) and talks to its REST API. `internal/syncengine` implements pairing: add the peer device, share the `cwm-workspace` folder (path = the mode's workspace root; a mode switch re-points it), set staggered versioning for 30 days (D16). *v0.8:* `features.private_sync` turns global discovery and relays off, and `cwm pair <id> --address` sets static addresses (D88). cwm never supervises the daemon (D17). `cwm pair --start` spawns one detached `syncthing serve --no-browser` when none runs.

## One data layer

Decision **D26**: `internal/status` builds plain structs (`Project`, `Session`, `Device`, `DirtyRepo`, `Check`, `Account`, `State`, `InitResult`, `PairResult`, `Version`). The CLI's `--json` output and the dashboard's `/api/*` bodies serialize exactly those structs. Text renderers only format them, and the `cwm doctor` text output is pinned byte-for-byte by golden files. A JSON shape change is therefore a public-contract change for both surfaces at once. See [Local-API-Reference](Local-API-Reference).

## Agent, service and cwmd

```
login ──▶ autostart (internal/service)
            ├─ agent entry ──▶ cwm agent --no-open        (Linux systemd --user / macOS LaunchAgent)
            │                  cwmd.exe agent --open      (Windows logon task)
            └─ opener ───────▶ cwm dashboard --wait 30    (XDG autostart / LaunchAgent)

cwm agent (internal/cli + internal/agent)
  ├─ single-instance lock (flock / share-mode-0 CreateFile; released by the kernel)
  ├─ server.toml: persistent token (0600), bound port written back
  ├─ listen: --port, else saved port, else 47800..47809 on 127.0.0.1
  ├─ internal/gui Server: static UI + /api/* + /api/events (SSE)
  └─ watch server.toml every 2 s → token rotation takes effect immediately

second launch / cwm dashboard ──▶ GET /api/agent with the token ──▶ open the browser there, exit 0
```

- **`cwm gui`** is the same agent in the foreground with the browser opened. It refuses `--bind`.
- **`cwmd.exe`** (D35, Windows only) is `cmd/cwmd` linked with `-H=windowsgui`. It runs the sibling `cwm.exe` with a hidden console (`CREATE_NO_WINDOW`) so child processes (git, syncthing, `claude --version`) never flash windows. Output goes to `logs/agent.log`, and failures show a message box. Double-clicking `cwm.exe` from Explorer runs `cwm dashboard` instead of flashing the help.
- **Terminal windows (D27/D36).** Interactive work (Claude login, `claude` itself) runs in a real terminal opened by `internal/gui/term` from an argv array, never a shell string. The in-dashboard terminal (D47) moved to v0.9, then to v0.10 (D108).

> [!IMPORTANT]
> Autostart on real Windows and macOS hardware, and real desktop terminal windows opened from the dashboard, are **not yet verified**. All checks so far ran in CI, headless, or with fake launchers and runners. See [Roadmap](Roadmap#open-verification-items).

## Packages

| Package | Responsibility |
|---|---|
| `cmd/cwm` | CLI entry point (calls `cli.Run`; double-click from Explorer runs `dashboard`) |
| `cmd/cwmd` | windowless Windows agent entry (D35) |
| `internal/cli` | argument parsing, global flags, single-dash rewriting (D38), command dispatch |
| `internal/config` | `config.toml` load/save, account CRUD; *v0.8* mode, `[sync]`, `[features]`, `[display]`, the key registry behind `cwm config` |
| `internal/claudepaths` | *v0.8.* the one root resolver: workspace root per mode, live `.claude.json` / credentials / `CLAUDE_CONFIG_DIR` per account (D77) |
| `internal/storage` | cwm home layout, atomic writes, backups, Claude binary/version helpers |
| `internal/workspace` | `cwm init`, the allow-list `.stignore`, login-only dirs and link modes, hooks merge, conflict detection and resolution, import |
| `internal/accounts` | `cwm account add/login/list/use/remove`, the credential vault and save-back-then-swap switch, Keychain store, login state, identity extraction |
| `internal/launcher` | `cwm open` / `cwm run`: manifest lookup, clone on demand, account environment, name pinning, exec `claude` |
| `internal/migrate` | *v0.8.* `cwm migrate`: backup with sha256 manifest, plan, apply, verify, record, rollback, adopt-in-place first run (D83/D90) |
| `internal/pathmirror` | *v0.8.* cross-device resume: Claude Code's folder-name algorithm, repo identity, prefix-rule materialise, tick mirroring (D91/D92) |
| `internal/upkeep` | *v0.8.* one maintenance pass (agent tick, before every launch, `cwm doctor --fix`, D89) |
| `internal/manifest` | `repos.tsv` read/write |
| `internal/sessions` | session discovery from `projects/*/<uuid>.jsonl` (D19) |
| `internal/wip` | SessionStart/SessionEnd hook logic, `sync/<host>` pushes |
| `internal/mcp` | workspace `mcp.json` management (D13) and the 3-way MCP bridge into every live `.claude.json` (D82) |
| `internal/syncthing` | Syncthing discovery and REST client (D17) |
| `internal/syncengine` | pairing, folder sharing, versioning, detached `--start` |
| `internal/status` | the one data layer (D26) |
| `internal/stats` | *v0.7.1.* usage stats from the transcripts: incremental scan + cache, dedupe, aggregation, price table (D60–D64) |
| `internal/doctor` | the health checks (v0.8 adds `claude-reads-from`, `migration`, `stignore`, `conflicts`, `mcp-bridge`, `cwm-hooks`, `vault`, `unknown-items`, `diverged-sessions`), text + JSON |
| `internal/gui` | dashboard HTTP server, auth, actions, SSE, `/login`, `/healthz` |
| `internal/gui/term` | terminal launcher per OS (argv only) |
| `internal/gui/web` | embedded frontend: HTML/CSS/vanilla JS, no build step |
| `internal/agent` | persistent token, single-instance lock, probe, port selection, spawn |
| `internal/service` | autostart plans per OS: systemd `--user` + XDG, Task Scheduler, LaunchAgents |

Details per directory: [Project-Layout](Project-Layout).

---

**See also:** [Project-Layout](Project-Layout) · [Security-Model](Security-Model) · [Local-API-Reference](Local-API-Reference) · [Decision-Log](Decision-Log)
