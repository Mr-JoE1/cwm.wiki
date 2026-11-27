An index of every architectural decision, one line each. The full text, with reasoning, lives in the repo: [docs/PLAN.md](https://github.com/Mr-JoE1/cwm/blob/main/docs/PLAN.md) (D1–D27, D31–D46, D49–D116) and [docs/ARCH-V2.md](https://github.com/Mr-JoE1/cwm/blob/main/docs/ARCH-V2.md#decisions-maintainer-2026-11-18) (D28–D30, D47, D48).

## How decisions work

- Decisions are numbered **D1, D2, …** and dated. PLAN.md lists them newest first.
- A decision is **binding until a newer entry supersedes it**. A superseding entry says so explicitly. Example: D36 supersedes D27's "macOS has no terminal path".
- Numbers are never reused. D31–D39 (v0.6) and D40–D46 (v0.7) were assigned on parallel branches, so v0.7 started at D40 to avoid collisions.
- **Adding one:** if your change affects architecture, a security property, a dependency, the sync layout or a public contract (CLI output, `--json` shapes, `/api/*`), add an entry with the **next free number, currently D117**, to `docs/PLAN.md` in the same PR, and cite it in the commit message, e.g. `feat(gui): … (D49)`. See [Contributing](Contributing#design-decisions).

| Src | Link |
|---|---|
| PLAN | [docs/PLAN.md](https://github.com/Mr-JoE1/cwm/blob/main/docs/PLAN.md) |
| ARCH | [docs/ARCH-V2.md](https://github.com/Mr-JoE1/cwm/blob/main/docs/ARCH-V2.md) |

## v0.1 — foundations (2026-11-02)

| # | Decision | Src |
|---|---|---|
| D1 | Product name `cwm` (Claude Workspace Manager), repo `Mr-JoE1/cwm`, MIT license | PLAN |
| D2 | Workspace dir stays `~/.claude-me` in v0.1; v0.2 makes it configurable with migration | PLAN |
| D3 | Session identity via `CLAUDE_CODE_PROJECT_DIR_NAME` pinning, not OS path slugs: the cross-OS core | PLAN |
| D4 | `repos.tsv` TSV manifest (name, tab, origin URL), written by the SessionStart hook | PLAN |
| D5 | WIP handoff via `sync/<sanitized-hostname>` branches; non-force pushes; hooks always exit 0 | PLAN |
| D6 | Sync engine is Syncthing P2P; pairing automated via its REST API; no cloud service, ever | PLAN |
| D7 | GUI is an embedded localhost web UI in the Go binary; the CLI stays first-class | PLAN |
| D8 | `cl` kept as a legacy alias for `cwm` for one major version | PLAN |
| D9 | `doctor` is local-only by default; `--net` opts into the SSH probe | PLAN |

## v0.2 — accounts and workspace (2026-11-02 / 03)

| # | Decision | Src |
|---|---|---|
| D10 | cwm is all-in-one: absorbs every account-switcher feature, no dependency on other tools | PLAN |
| D11 | Workspace-first: `workspace/` (synced) + `accounts/<name>/` (credentials, never synced) + `launch/<account>/` (assembled, `CLAUDE_CONFIG_DIR`) | PLAN |
| D12 | Account "usage lens" = identity + login freshness only; no fabricated usage numbers | PLAN |
| D13 | MCP = `workspace/mcp.json` + `--mcp-config` at launch; `.claude.json` never rewritten | PLAN |
| D14 | Link modes symlink/junction/copy, probed at init, stored as `link_mode` in `config.toml` | PLAN |
| D15 | Hooks are `cwm hook session-start` / `session-end` subcommands wired from the generated `settings.json` | PLAN |

## v0.3 — automated pairing (2026-11-03)

| # | Decision | Src |
|---|---|---|
| D16 | Deletions sync normally; safety net is staggered versioning, 30 days; "ignore-delete" advice withdrawn | PLAN |
| D17 | cwm never supervises the Syncthing daemon; `cwm pair --start` spawns one detached instance | PLAN |
| D18 | Syncthing folder ID is the fixed string `cwm-workspace` on every device | PLAN |

## v0.4 — session browser (2026-11-04 / 09)

| # | Decision | Src |
|---|---|---|
| D19 | Session discovery: raw `projects/*/<uuid>.jsonl` is the source of truth; the index file only enriches | PLAN |
| D20 | Resume reuses the launcher passthrough (`claude --resume <id>` via `Open`); no second launch path | PLAN |
| D21 | `cwm wip dirty` scans the local repos root only | PLAN |
| D22 | CI platform contract: windows runs build/vet/platform logic; POSIX-stub tests skip with a message; real-Windows test is opt-in | PLAN |

## v0.5 — web dashboard (2026-11-17)

| # | Decision | Src |
|---|---|---|
| D23 | GUI stack: stdlib `net/http` + `embed`, vanilla JS, no build step, no new deps, no tray icon | PLAN |
| D24 | GUI security model: loopback bind, random token → HttpOnly cookie, auth on `/api/*`, POST + CSRF header, Host allow-list | PLAN |
| D25 | Installers: tar.gz/zip + `.deb` via goreleaser nfpms; no scoop/brew; winget deferred to v1.0 | PLAN |
| D26 | One data layer: CLI `--json` and `/api/*` share the `internal/status` structs | PLAN |
| D27 | GUI actions open a real terminal from argv arrays only; 501 + copyable command when none exists; HMAC-derived CSRF value | PLAN |

## Architecture v2 (2026-11-18)

| # | Decision | Src |
|---|---|---|
| D28 | No Docker: containers can't open the host browser/terminals or share the IDE's Claude config; native install only | ARCH |
| D29 | Install URL: GitHub Pages `https://mr-joe1.github.io/cwm/install.sh` / `.ps1` until a project domain exists | ARCH |
| D30 | Dependencies: v0.8 may add exactly two (a PTY library with ConPTY, a WebSocket library); otherwise stdlib + BurntSushi/toml | ARCH |

## v0.6 — one-line install + always-on (2026-11-18)

| # | Decision | Src |
|---|---|---|
| D31 | `cwm agent` = the GUI server made persistent: token in `server.toml` (0600), saved port, single-instance lock, rotation via polling, token never logged | PLAN |
| D32 | Non-loopback bind only via explicit `--bind`; plain-HTTP warning; Host allow-list grows by the bind IP + `--allow-host` | PLAN |
| D33 | Live updates via SSE from a cheap 5 s snapshot diff; additive `/api/events`, `/api/agent`, `/healthz`, `/login` | PLAN |
| D34 | Autostart per user, split into agent + opener: systemd `--user` + XDG, Task Scheduler (HKCU Run fallback), LaunchAgents | PLAN |
| D35 | Windows without consoles: `cwmd.exe` (`-H=windowsgui`) runs `cwm.exe` hidden; double-clicked `cwm.exe` opens the dashboard | PLAN |
| D36 | macOS is a first-class target: darwin builds; Terminal.app via `osascript` with tested two-layer quoting | PLAN |
| D37 | Installers verify or refuse: mandatory SHA-256 against `checksums.txt`, per user, marked PATH lines, harness-tested | PLAN |
| D38 | CLI conveniences: `--version`/`-v`; single-dash long flags (not for claude passthrough); new reserved names | PLAN |
| D39 | CI covers what v0.6 ships: `feat/**` pushes, darwin/windows vet, legacy kit, shellcheck, installer harness, PS 5.1 parse; Pages workflow | PLAN |

## v0.6.2 — accounts tab, verified claude, quiet fresh installs (2026-11-19)

| # | Decision | Src |
|---|---|---|
| D54 | A claude counts because of what it does: `--version` must exit 0 with a Claude Code version line (semver + "claude"); every PATH hit is a candidate; no folder is trusted or distrusted; a saved `claude_path` that fails is cleared with a note | PLAN |
| D55 | Login state (`never / in_progress / done / failed`) is written by the `cwm` process running the login; the agent adds dead-pid, 90 s and 15 min transitions and streams them | PLAN |
| D56 | Accounts API = the CLI's semantics: skeleton first, login in a terminal (501 → command), backup-first remove, never the last account, default promoted | PLAN |
| D57 | Accounts tab (6th, key `6`), cards with status pills, retry inline, first-account banner, remove dialog; v0.7 rules unchanged | PLAN |
| D58 | A fresh install shows no noise: legacy-kit checks only when used, `config-dir` unix-only, duplicate-PATH note (count only, PATH never rewritten), `/api/devices` not_configured is 200 | PLAN |
| D59 | The installer banner is data (`scripts/banner.txt`); install.ps1 builds backtick/apostrophe from code points; CI compares it byte for byte under PowerShell 5.1 (`-File` and `irm \| iex`) and sh = pwsh | PLAN |

## v0.7 — cyber UI + brand (2026-11-18)

| # | Decision | Src |
|---|---|---|
| D40 | Brand: hexagon + terminal-prompt mark, hand-written SVG, legible at 16 px | PLAN |
| D41 | Design tokens, dark-first; light theme passes WCAG AA; system font stacks only | PLAN |
| D42 | No-flash theme via a synchronous external `/theme.js` (CSP forbids inline scripts) | PLAN |
| D43 | The background costs nothing when idle: ≤ 30 fps, pauses when hidden, freezes after 30 s without input | PLAN |
| D44 | Feedback via toasts; the 501 fallback is a sticky toast with a Copy button | PLAN |
| D45 | Live updates: feature-detected SSE, else 15 s polling; tolerant client | PLAN |
| D46 | Asset rules enforced by test: no external refs, no HTML sinks, no inline script/style, 150 KB budget | PLAN |

## v0.7.1 — stats & activity (2026-11-20)

| # | Decision | Src |
|---|---|---|
| D60 | What counts: top-level `projects/*/*.jsonl` only; each `message.id` once, usage from the line with the most output tokens; prompts exclude tool results and `isMeta`; `<synthetic>` ignored; bad lines skipped | PLAN |
| D61 | Incremental scan with a per-file cache (`cache/stats.json`: size, mtime, offset, head hash); 15-minute UTC buckets, so range and time zone are re-aggregations, never rescans; a bad cache is a rescan | PLAN |
| D62 | Accounts only from Claude Code's `session-owner` entries mapped through recorded uuids, else `unattributed`; camelCase `oauthAccount` keys read; raw uuids never shown | PLAN |
| D63 | Cost is an API-equivalent estimate from one static list-price table with a date; unknown models $0 and listed; always labelled "est., list prices — your plan may be flat-rate" | PLAN |
| D64 | One stats engine per agent: background single-flight scan at most every 60 s, requests aggregate the cached index; `stats` fingerprint in the `/api/events` snapshot; `cwm stats --json` = the API body; tzdata embedded | PLAN |
| D65 | Stats tab (7th, key `7`): KPI cards, accessible 53-week heatmap, breakdowns, 30-day trend; browser zone in `?tz=` | PLAN |
| D66 | Polish: 16 px favicon, tab digits as key caps, near-opaque panels, installer wrap, `account remove --delete-config`, `mcp add` keeps unknown fields and gains `--env/--url/--type/--header`, no repos.tsv warning on a fresh workspace | PLAN |

## v0.8.3 — the first real Windows migration (2026-11-25)

| # | Decision | Src |
|---|---|---|
| D101 | A migration pauses the running agent (`POST /api/agent/pause`, a renewed lease; option (a)); an agent that can't pause gets "stop it first: cwm service stop"; runtime files (`*.lock`, `agent.lock`, `server.toml`, `cache/`, `session-env`, `shell-snapshots`) are never backed up or rolled back; a locked file is `skipped: locked` unless the plan needs it; incomplete backups are never rollback targets and are cleaned up (`cwm migrate clean`) | PLAN |
| D102 | A live login no account matches goes to the only account, or the default, when it has no saved login; a new account only when there are none or the identity provably differs; `cwm doctor --fix` saves the vault before migration | PLAN |
| D103 | Desktop-app copy: `<ver>` and one or two levels below, plus the macOS `claude.app` bundle; newest copy of every family probed first; newest verified version wins, desktop on a tie; empty version folder named in the debug bundle | PLAN |

## v0.9.0 — dashboard UX (2026-11-26)

| # | Decision | Src |
|---|---|---|
| D105 | Home replaces the Stats tab: 8 tabs, Home first (keys 1–8, every key from Sessions on moved up by one, a one-time toast); status strip, Continue where you left off, Needs attention, Uncommitted work and Activity (the former Stats tab, loaded last; hidden by `features.stats` off or `display.home_activity = false`); phone bar Home, Sessions, Projects, Health, More; `default_tab "stats"` (and the old default `"sessions"`) → `"home"`, `hidden_tabs "stats"` → `home_activity = false`, `#stats` → Home at Activity, migrated once at agent start | PLAN |
| D106 | Asset budget 260 KB raw / 75 KB gzip for code (html, css, js, svg) and a separate 60 KB for self-hosted fonts; supersedes D71; enforced by a test and the release gate | PLAN |
| D107 | v0.9.0 is every P0 and P1 item of the UX brief (B6 included); P2 (HUD card chrome, segmented meters, boot log, small touches, the Effects setting, F6–F10) is v0.9.1; the motion toggle moves into the header menu unchanged | PLAN |
| D108 | Roadmap: the in-dashboard terminal moves to v0.10; v1.0 is unchanged (the statusline, removing the bash kit, a docs site) | PLAN |
| D109 | UX checks run on demo data with the repo's own zero-dependency tools (`tools/ux/`, `demo.sh`); captures stay out of git; release bar: phone width = device width, 0 low-contrast text, 0 unnamed controls, 0 console errors | PLAN |
| D110 | The dashboard runs `cwm doctor --fix` for an allow-list (`POST /api/doctor/fix`: `stignore`, `mcp-bridge`, `cwm-hooks`, `settings`, `vault`; anything else 400); same gates as `/api/migrate/apply`; `?dry_run=1` plan shown before applying; runs under the agent's tick lock (409 while paused); fresh checks returned and a `doctor` change on `/api/events`; installs, service restarts, logins and pairing stay copy-only | PLAN |

## v0.9.1 (2026-11-27)

| # | Decision | Src |
|---|---|---|
| D112 | The Microsoft Store desktop app is its own source (`desktop-app-store`): `%LOCALAPPDATA%\Claude-Data\claude_*\claude-code\<ver>\{,*\}claude.exe` and the package's `LocalCache\Roaming\Claude\claude-code`; newest build dir by mtime; `WindowsApps\…\Claude.exe` never probed; the debug bundle notes an installed Store app with no copy yet | PLAN |
| D113 | `launch.claude` = `auto` (resolved claude by absolute path, in a terminal) \| `cli` (standalone only) \| `vscode` (open the folder, then `vscode://anthropic.claude-code/open?session=<id>`) \| `desktop` (`claude --desktop --resume`, else `claude://code/new?folder=`, labelled); `--with` on `cwm sessions resume` and `cwm run`; `with` on the launch endpoints is allow-listed (400) and an unavailable option is 424; argv arrays only | PLAN |
| D114 | Effects is Off / Subtle / Full and replaces the motion toggle (on→Full, off→Off); reduced motion caps it at Subtle; HUD chrome, LED meters, count-up KPIs and the boot log are Full only | PLAN |
| D115 | The sessions table uses `table-layout:fixed` from 721 px up, with one-line prompts and the full prompt in the title; phone cards and Continue clamp to two lines | PLAN |
| D116 | v0.9.1 ships when a full capture shows 0 regressions against the v0.9.0 audit | PLAN |

## Planned direction (2026-11-18)

| # | Decision | Src |
|---|---|---|
| D47 | Web-only UX: the browser dashboard is the only UI; interactive sessions and logins run in the in-dashboard terminal; every CLI action gets a web equivalent | ARCH |
| D48 | Stats are local and derived from the synced session JSONL only; tokens shown as counts; optional cost labelled an estimate | ARCH |

---

**See also:** [Architecture](Architecture) · [Roadmap](Roadmap) · [Contributing](Contributing)
