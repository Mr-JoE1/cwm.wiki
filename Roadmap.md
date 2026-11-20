Where cwm is, and where it is going. The authoritative plan is [docs/ARCH-V2.md](https://github.com/Mr-JoE1/cwm/blob/main/docs/ARCH-V2.md#new-roadmap). Every row below links back to the decisions behind it ([Decision-Log](Decision-Log)).

**On this page:** [At a glance](#at-a-glance) · [Released](#released) · [v0.7.1 — Stats and activity](#v071--stats-and-activity) · [v0.8 — Everything in the browser](#v08--everything-in-the-browser) · [v1.0 — Launch](#v10--launch) · [Open verification items](#open-verification-items) · [Not planned](#not-planned)

## At a glance

| Version | Theme | Status |
|---|---|---|
| v0.1 | Bash kit: cross-OS session pinning, clone on demand, WIP handoff | ✅ released (`v0.1.0`, `v0.1.1`) |
| v0.2 | Go core, workspace-first account system, MCP, import/migrate | ✅ released (`v0.2.0`) |
| v0.3 | Automated Syncthing pairing (`cwm pair`, `cwm devices`) | ✅ released (`v0.3.0`) |
| v0.4 | Session browser (`cwm sessions --pick`), `wip dirty`, Windows-green CI | ✅ released (`v0.4.0` – `v0.4.2`) |
| v0.5 | Web dashboard, setup wizard, resume and pair from the browser, `.deb` | ✅ released (`v0.5.0`, beta) |
| v0.6 | One-line install, always-on agent, autostart on 3 OSes, macOS builds | ✅ released (`v0.6.0`) |
| v0.7 | Cyber UI + brand: themes, live updates, mobile layout | ✅ released (shipped in `v0.6.0`) |
| v0.6.x | Windows field fixes, Claude Code lookup, debug bundle; Accounts tab, verified claude, quiet fresh installs | ✅ released (`v0.6.1`, `v0.6.2`) |
| v0.7.1 | Stats & activity heatmap | ✅ done |
| v0.8 | Everything in the browser + in-dashboard terminal | 🚧 next |
| v1.0 | Launch | 🗓️ planned |

## Released

The [latest release](https://github.com/Mr-JoE1/cwm/releases/latest) has Linux, Windows and macOS archives and `.deb` packages, and the [one-line installers](Installation) install it. Per-release scope: `SPEC.md` (v0.1) and `SPEC-V0.2.md` … `SPEC-V0.7.1.md` in the repo.

**v0.6 — one-line install + always-on** ([SPEC-V0.6](https://github.com/Mr-JoE1/cwm/blob/main/SPEC-V0.6.md), D31–D39, tagged `v0.6.0`): `install.sh` / `install.ps1` with mandatory checksum verification; `cwm agent` with a persistent token and single-instance lock; `cwm dashboard`; `cwm service install|uninstall|status|start|stop|rotate-token` for systemd `--user` + XDG, Task Scheduler and LaunchAgents; `cwmd.exe`; macOS builds and the Terminal.app launcher; `--version`/`-v`; single-dash flags; SSE live updates (`/api/events`), `/healthz`, `/login`.

**v0.7 — cyber UI + brand** ([SPEC-V0.7](https://github.com/Mr-JoE1/cwm/blob/main/SPEC-V0.7.md), D40–D46, shipped in `v0.6.0`): logo and icons; design tokens; system/dark/light themes without flash; an idle-frozen canvas background; toasts; keyboard shortcuts; phone layout; SSE with polling fallback.

**v0.6.1 — Windows field fixes** ([SPEC-V0.6.1](https://github.com/Mr-JoE1/cwm/blob/main/SPEC-V0.6.1.md), D49–D53): the step-by-step installer look, readable output on legacy Windows consoles, finding Claude Code off `PATH`, `cwm debug` and **Copy debug logs**.

**v0.6.2 — accounts tab, verified claude, quiet fresh installs** ([SPEC-V0.6.2](https://github.com/Mr-JoE1/cwm/blob/main/SPEC-V0.6.2.md), D54–D59): the dashboard's **Accounts** tab, `cwm account login`, behaviour-verified `claude`, no doctor noise on a fresh install.

## v0.7.1 — Stats and activity

**Status: done** ([SPEC-V0.7.1](https://github.com/Mr-JoE1/cwm/blob/main/SPEC-V0.7.1.md), D60–D66). It ships with the first release tagged v0.7.1 or later; until then, build from `main` (`go install github.com/Mr-JoE1/cwm/cmd/cwm@main`, Go 1.25+).

Local usage statistics, computed only from the session JSONL files already in your workspace (**D48**: no Anthropic API, no telemetry). They cover every device and account that wrote into the workspace. User docs: [Statistics](Statistics).

- `internal/stats`: incremental scan of `workspace/projects/*/*.jsonl` with a per-file cache in `~/.cwm/cache/stats.json` (unchanged files reused, grown files resumed); every `message.id` counted once (D60, D61)
- tokens split into input / output / cache write / cache read, per model, per project and per account; accounts attributed only from Claude Code's own `session-owner` entries, else `unattributed` (D62)
- `GET /api/stats?range=…&tz=…` and `cwm stats [--range] [--tz] [--json]`; a `stats` change in the `/api/events` snapshot (D64)
- the **Stats** tab (`7`): KPI cards (sessions, messages, total tokens, active days, current/longest streak), a 53-week **activity heatmap** (sessions, messages or tokens; keyboard-navigable, with tooltips), top projects, models and accounts, the token-kind split, a 30-day token trend (D65)
- an "API-equivalent cost" from a static per-model list-price table, always labelled an estimate (subscription plans are flat-rate) (D63)
- polish (D66): a hand-tuned 16 px favicon, tab shortcut digits as key caps, near-opaque panels, installer notes that wrap, `cwm account remove --delete-config`, `cwm mcp add --env / --url` with unknown fields kept, no repos.tsv warning on a fresh workspace

**Exit test:** numbers match hand-computed golden fixtures exactly; on 1,000 generated sessions a full scan takes < 2 s and a rescan of an unchanged workspace < 200 ms.

## v0.8 — Everything in the browser

**D47:** the browser dashboard becomes the only user interface. The CLI stays for scripting and power users, but every action gets a web equivalent.

- **In-dashboard terminal** (`internal/webterm`): PTY ⇄ WebSocket, xterm-style, with tabs. Resume runs `claude --resume` inside the page, and Add account runs `claude auth login` inside the page. The desktop terminal launcher (D27) is removed from the UI.
- **Full CLI parity in the UI:** accounts list/use/remove, MCP add/list/remove, import, WIP status/push, session search, pair/devices, health, and service settings (autostart, open-at-login, rotate token).
- **Dependencies (D30):** exactly two new ones are allowed: a PTY library with Windows ConPTY support and a WebSocket library.
- **Security:** the web terminal is the highest-risk surface: loopback-only by default, CSRF + token, an idle timeout and an audit log.

**Exit test:** a user installs with one line and never opens a terminal again. Setup, login, resume, MCP and pairing all happen in the browser.

## v1.0 — Launch

- Items carried over from the original v0.6 plan: a statusline, scheduled-task portability, doctor extensions
- the legacy v0.1 bash kit is removed (`bin/`, `hooks/`, `templates/`, `bootstrap.*`, `tests/test.sh`)
- a docs site
- winget packaging (deferred from D25)
- a **real-hardware matrix**: Windows, Linux and macOS, plus a two-device pairing run

**Exit test:** 100 external installs.

## Open verification items

These are implemented and covered by unit tests, fakes, CI or headless runs, but **not yet confirmed on real hardware**. Help is welcome: report results with `cwm version` and your OS on an issue.

| Item | Status |
|---|---|
| A real terminal window opening from the dashboard (Resume, Add account) on a Linux desktop, Windows and macOS | fake launcher + headless only |
| Autostart on real Windows (Task Scheduler / HKCU Run fallback) and macOS (LaunchAgents) across reboot and login | plan-level unit tests with a fake runner; CI on `windows-latest`; no macOS runner |
| Dashboard in a real browser on Windows | not yet run |
| Lighthouse accessibility score ≥ 90 (target of v0.7) | contrast, labels, roles, focus and reduced motion checked by hand |
| Idle CPU in a GPU-backed desktop browser | measured only in headless software-rendered Chromium |
| SSE live updates against the real v0.6 `/api/events` from the v0.7 UI | built on parallel branches; merged, needs an end-to-end check |

## Not planned

- **Docker** (D28): a container can't open the host browser or terminals, and the IDE never sees its Claude config.
- **A cloud sync service** (D6): sync stays peer-to-peer.
- **Homebrew / Scoop** (D25), and a tray icon (D23: it needs cgo or native dependencies).

---

**See also:** [Decision-Log](Decision-Log) · [Release-Process](Release-Process) · [Architecture](Architecture) · [Contributing](Contributing)
