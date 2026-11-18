Where cwm is, and where it is going. The authoritative plan is [docs/ARCH-V2.md](https://github.com/Mr-JoE1/cwm/blob/main/docs/ARCH-V2.md#new-roadmap). Every row below links back to the decisions behind it ([Decision-Log](Decision-Log)).

**On this page:** [At a glance](#at-a-glance) · [Released](#released) · [On main, not yet tagged](#on-main-not-yet-tagged) · [v0.7.1 — Stats and activity](#v071--stats-and-activity) · [v0.8 — Everything in the browser](#v08--everything-in-the-browser) · [v1.0 — Launch](#v10--launch) · [Open verification items](#open-verification-items) · [Not planned](#not-planned)

## At a glance

| Version | Theme | Status |
|---|---|---|
| v0.1 | Bash kit: cross-OS session pinning, clone on demand, WIP handoff | ✅ released (`v0.1.0`, `v0.1.1`) |
| v0.2 | Go core, workspace-first account system, MCP, import/migrate | ✅ released (`v0.2.0`) |
| v0.3 | Automated Syncthing pairing (`cwm pair`, `cwm devices`) | ✅ released (`v0.3.0`) |
| v0.4 | Session browser (`cwm sessions --pick`), `wip dirty`, Windows-green CI | ✅ released (`v0.4.0` – `v0.4.2`) |
| v0.5 | Web dashboard, setup wizard, resume and pair from the browser, `.deb` | ✅ released: **`v0.5.0` is the latest release** (beta) |
| v0.6 | One-line install, always-on agent, autostart on 3 OSes, macOS builds | 🟢 merged on `main`, **not tagged** |
| v0.7 | Cyber UI + brand: themes, live updates, mobile layout | 🟢 merged on `main`, **not tagged** |
| v0.7.1 | Stats & activity heatmap | 🚧 next |
| v0.8 | Everything in the browser + in-dashboard terminal | 🗓️ planned |
| v1.0 | Launch | 🗓️ planned |

## Released

The last tagged release is **v0.5.0** (beta), with Linux and Windows archives and `.deb` packages. The beta label stays until the [open verification items](#open-verification-items) for the dashboard are confirmed on real hardware. Per-release scope: `SPEC.md` (v0.1) and `SPEC-V0.2.md` … `SPEC-V0.5.md` in the repo.

## On main, not yet tagged

**v0.6 — one-line install + always-on** ([SPEC-V0.6](https://github.com/Mr-JoE1/cwm/blob/main/SPEC-V0.6.md), D31–D39): `install.sh` / `install.ps1` with mandatory checksum verification; `cwm agent` with a persistent token and single-instance lock; `cwm dashboard`; `cwm service install|uninstall|status|start|stop|rotate-token` for systemd `--user` + XDG, Task Scheduler and LaunchAgents; `cwmd.exe`; macOS builds and the Terminal.app launcher; `--version`/`-v`; single-dash flags; SSE live updates (`/api/events`), `/healthz`, `/login`.

**v0.7 — cyber UI + brand** ([SPEC-V0.7](https://github.com/Mr-JoE1/cwm/blob/main/SPEC-V0.7.md), D40–D46): logo and icons; design tokens; system/dark/light themes without flash; an idle-frozen canvas background; toasts; keyboard shortcuts; phone layout; SSE with polling fallback.

Until v0.6.0 is tagged, install these features from source:

```sh
go install github.com/Mr-JoE1/cwm/cmd/cwm@main     # Go 1.25+
```

The one-line installer URLs go live once the GitHub Pages source is enabled (see [Release-Process](Release-Process#installers-on-github-pages)). They install the latest **tagged** release, so they deliver v0.6 features only after the v0.6.0 tag.

## v0.7.1 — Stats and activity

Local usage statistics, computed only from the session JSONL files already in your workspace (**D48**: no Anthropic API, no telemetry). They cover every device and account that wrote into the workspace.

- `internal/stats`: incremental scan of `workspace/projects/*/*.jsonl`, cached per file by size + mtime in `~/.cwm/cache/stats.json`; assistant entries de-duplicated by `message.id`
- tokens split into input / output / cache-write / cache-read, per model, per project and per account
- `GET /api/stats?range=…` and `cwm stats [--json]`
- UI: KPI cards (sessions, messages, total tokens, active days, current/longest streak), a GitHub-style 53-week **activity heatmap** (sessions or tokens, hover tooltip), per-project and per-model breakdowns, a 30-day token trend
- an optional "API-equivalent cost" from a static per-model price table, always labelled an estimate (subscription plans are flat-rate)

**Exit test:** numbers match a reference count on demo fixtures exactly; a full scan of 1,000 sessions takes < 2 s, a re-scan < 200 ms.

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
| One-line installers served from GitHub Pages | Pages not enabled yet; tested with the local harness |

## Not planned

- **Docker** (D28): a container can't open the host browser or terminals, and the IDE never sees its Claude config.
- **A cloud sync service** (D6): sync stays peer-to-peer.
- **Homebrew / Scoop** (D25), and a tray icon (D23: it needs cgo or native dependencies).

---

**See also:** [Decision-Log](Decision-Log) · [Release-Process](Release-Process) · [Architecture](Architecture) · [Contributing](Contributing)
