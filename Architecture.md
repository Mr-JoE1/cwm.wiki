How cwm is put together: one Go codebase that ships a CLI, an always-on dashboard agent and per-user autostart, all on top of a single data layer. The direction is set by [docs/ARCH-V2.md](https://github.com/Mr-JoE1/cwm/blob/main/docs/ARCH-V2.md) ("install once, it just runs"); this page describes what is on `main` today and marks what is still planned.

**On this page:** [Big picture](#big-picture) · [The workspace / account / launch split](#the-workspace--account--launch-split) · [Launch data flow](#launch-data-flow) · [Hooks and WIP handoff](#hooks-and-wip-handoff) · [Device sync](#device-sync) · [One data layer](#one-data-layer) · [Agent, service and cwmd](#agent-service-and-cwmd) · [Packages](#packages)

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
                 │ internal/webterm  (v0.8) PTY ⇄ WebSocket terminal in dashboard    │
                 │ internal/gui/web  cyber UI: tokens, themes, canvas bg, logo       │
                 │ existing: status, sessions, accounts, workspace, syncengine, …    │
                 └───────────────────────────────────────────────────────────────────┘
```

> [!NOTE]
> **Planned:** `internal/webterm` (in-dashboard terminal, v0.8, D30/D47). See [Roadmap](Roadmap). `internal/stats` (v0.7.1, D48, D60–D64) is done.

Design principles that shape every package:

| Principle | Decision |
|---|---|
| Workspace first, accounts are pluggable logins | D10, D11 |
| Same session folder on every OS via name pinning | D3 |
| Peer-to-peer sync only, no cloud service | D6, D16–D18 |
| One data layer for CLI `--json` and the dashboard API | D26 |
| Dashboard = stdlib `net/http` + `embed`, no build step | D7, D23 |
| Loopback-only, token + CSRF + Host allow-list | D24, D31, D32 |
| Per-user install and autostart, no admin | D34, D37 |
| Minimal dependencies (BurntSushi/toml only) | D30 |

## The workspace / account / launch split

Decision **D11**: the workspace is the primary object, accounts attach to it.

```
~/.cwm/                    ($CWM_HOME overrides; %USERPROFILE%\.cwm on Windows)
├── config.toml            version, default_account, link_mode, account tables
├── server.toml            agent token + last port (0600)          ← per machine
├── workspace/             sessions, memory, skills, agents, commands, CLAUDE.md,
│                          repos.tsv, mcp.json, .stignore           ← synced (Syncthing)
├── accounts/<name>/       .credentials.json + .claude.json         ← per machine, never synced
├── launch/<account>/      assembled at launch: workspace items linked in,
│                          that account's credentials copied in     ← CLAUDE_CONFIG_DIR
├── backups/  state/  logs/
```

- **workspace/** is the only Syncthing folder (folder ID `cwm-workspace`, D18). Its `.stignore` (written by `cwm init`) keeps machine-local clutter out of sync: `settings.json`, `settings.local.json`, caches, `debug`, `telemetry`, `statsig`, `shell-snapshots`, `todos`, `logs`, OS junk and more.
- **accounts/** sits outside the synced folder, so credentials cannot sync.
- **launch/&lt;account&gt;/** is rebuilt from the workspace plus one account's credentials. Items are linked with the mode probed at `cwm init` (`link_mode = auto|symlink|junction|copy`, D14). Credentials are copied, never linked. The generated `settings.json` wires the hooks with an absolute path to the `cwm` binary (D15).

Every account attached to a workspace sees the same sessions, memory and skills. Isolation comes from separate workspaces, not from per-item sharing.

## Launch data flow

`cwm <repo>` (or `cwm open <repo> [new|last]`, `internal/launcher`):

```
cwm open alpha
  │
  ├─ 1. resolve the workspace       ~/.cwm/workspace must exist (else: run `cwm init` / pair)
  ├─ 2. look up the manifest        workspace/repos.tsv  →  alpha <TAB> git@github.com:you/alpha.git
  ├─ 3. clone on demand             ~/repos/alpha missing?  git clone <url>   ($CWM_REPOS_ROOT overrides ~/repos)
  ├─ 4. sync hints                  git fetch; print origin/sync/<host> branches ahead of HEAD
  ├─ 5. pick the config dir         launch/<account>  (--account, else default_account)
  ├─ 6. export                      CLAUDE_CONFIG_DIR=<launch dir>
  │                                 CLAUDE_CODE_PROJECT_DIR_NAME=alpha      ← cross-OS pinning (D3)
  └─ 7. exec claude                 [--mcp-config workspace/mcp.json] [--continue | --resume <id>] [extra args]
```

- **Name pinning (D3).** Claude Code normally names session folders after the absolute project path (`-home-me-repos-alpha` on Linux, `C--Users-me-repos-alpha` on Windows). Pinning `CLAUDE_CODE_PROJECT_DIR_NAME` (Claude Code ≥ 2.1.234) makes every OS write to `projects/alpha/`.
- **Modes.** `new` = plain `claude`, `last` = `claude --continue`, no mode = `claude --resume` (picker). Resuming a specific session is the D20 passthrough `cwm open <project> new --resume <id>`, which the session browser and the dashboard's Resume button both use.
- **MCP (D13).** If `workspace/mcp.json` is non-empty, `--mcp-config <abs path>` is prepended. The account's `.claude.json` is never rewritten.
- **Process model.** On Unix the launcher replaces itself with `claude` (exec). On Windows it runs `claude` as a child on the same console and propagates the exit code.

## Hooks and WIP handoff

The generated `settings.json` runs `<cwm> hook session-start` and `<cwm> hook session-end` (`internal/wip`, D15). Hooks always exit 0 (D5), and failures go to `logs/wip.log`.

| Hook | What it does |
|---|---|
| `SessionStart` | records `name<TAB>origin-url` of the current repo in `workspace/repos.tsv` (D4) |
| `SessionEnd` | if the tree is dirty, commits everything and pushes **non-force** to `sync/<sanitized-hostname>` on origin (D5) |

`cwm wip` runs the push on demand, `cwm wip status` lists `sync/*` branches, and `cwm wip dirty` scans only the local repos root (D21).

## Device sync

`internal/syncthing` discovers a running Syncthing from its `config.xml` (or `CWM_SYNCTHING_URL` / `CWM_SYNCTHING_API_KEY`) and talks to its REST API. `internal/syncengine` implements pairing: add the peer device, share the `cwm-workspace` folder, set staggered versioning for 30 days (D16). cwm never supervises the daemon (D17). `cwm pair --start` spawns one detached `syncthing serve --no-browser` when none runs.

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
- **Terminal windows (D27/D36).** Interactive work (Claude login, `claude` itself) runs in a real terminal opened by `internal/gui/term` from an argv array, never a shell string. v0.8 replaces this with the in-dashboard terminal (D47).

> [!IMPORTANT]
> Autostart on real Windows and macOS hardware, and real desktop terminal windows opened from the dashboard, are **not yet verified**. All checks so far ran in CI, headless, or with fake launchers and runners. See [Roadmap](Roadmap#open-verification-items).

## Packages

| Package | Responsibility |
|---|---|
| `cmd/cwm` | CLI entry point (calls `cli.Run`; double-click from Explorer runs `dashboard`) |
| `cmd/cwmd` | windowless Windows agent entry (D35) |
| `internal/cli` | argument parsing, global flags, single-dash rewriting (D38), command dispatch |
| `internal/config` | `config.toml` load/save, account CRUD |
| `internal/storage` | cwm home layout, atomic writes, backups, Claude binary/version helpers |
| `internal/workspace` | `cwm init`, `.stignore`, launch-dir assembly, link modes, migration/import |
| `internal/accounts` | `cwm account add/list/use/remove`, login identity extraction |
| `internal/launcher` | `cwm open`: manifest lookup, clone on demand, name pinning, exec `claude` |
| `internal/manifest` | `repos.tsv` read/write |
| `internal/sessions` | session discovery from `projects/*/<uuid>.jsonl` (D19) |
| `internal/wip` | SessionStart/SessionEnd hook logic, `sync/<host>` pushes |
| `internal/mcp` | workspace `mcp.json` management (D13) |
| `internal/syncthing` | Syncthing discovery and REST client (D17) |
| `internal/syncengine` | pairing, folder sharing, versioning, detached `--start` |
| `internal/status` | the one data layer (D26) |
| `internal/stats` | *v0.7.1.* usage stats from the transcripts: incremental scan + cache, dedupe, aggregation, price table (D60–D64) |
| `internal/doctor` | the 12 health checks, text + JSON |
| `internal/gui` | dashboard HTTP server, auth, actions, SSE, `/login`, `/healthz` |
| `internal/gui/term` | terminal launcher per OS (argv only) |
| `internal/gui/web` | embedded frontend: HTML/CSS/vanilla JS, no build step |
| `internal/agent` | persistent token, single-instance lock, probe, port selection, spawn |
| `internal/service` | autostart plans per OS: systemd `--user` + XDG, Task Scheduler, LaunchAgents |

Details per directory: [Project-Layout](Project-Layout).

---

**See also:** [Project-Layout](Project-Layout) · [Security-Model](Security-Model) · [Local-API-Reference](Local-API-Reference) · [Decision-Log](Decision-Log)
