A map of the repository: what every directory and package is for, and where to look first when you change something. For how the pieces interact at runtime, see [Architecture](Architecture).

**On this page:** [Top level](#top-level) · [cmd/](#cmd) · [internal/](#internal) · [Tests and fixtures](#tests-and-fixtures) · [scripts/](#scripts) · [docs/ and specs](#docs-and-specs) · [.github/](#github) · [Legacy v0.1 bash kit](#legacy-v01-bash-kit)

## Top level

```text
cwm/
├── cmd/                 binaries: cwm (CLI), cwmd (windowless Windows agent)
├── internal/            all Go packages (not importable from outside the module)
├── test/                end-to-end tests (build tag e2e)
├── testdata/fakeclaude/ stub `claude` used by unit and e2e tests
├── scripts/             one-line installers, installer harness, Pages index
├── docs/                decision log, architecture, SmartScreen guide, brand, screenshots
├── .github/             CI, Release, Pages workflows; issue forms; PR template
├── SPEC*.md             per-release specs (SPEC.md = v0.1, SPEC-V0.2 … SPEC-V0.7)
├── .goreleaser.yaml     release builds, archives, checksums, .deb
├── go.mod / go.sum      module github.com/Mr-JoE1/cwm, Go 1.25, one dependency
├── bin/ hooks/ templates/ bootstrap.sh bootstrap.ps1 tests/   legacy v0.1 bash kit
└── README.md, CONTRIBUTING.md, SECURITY.md, CODE_OF_CONDUCT.md, LICENSE (MIT)
```

The only third-party dependency is `github.com/BurntSushi/toml`. See [Contributing](Contributing#rules) before adding one.

## cmd/

| Path | What it is |
|---|---|
| [`cmd/cwm/main.go`](https://github.com/Mr-JoE1/cwm/blob/main/cmd/cwm/main.go) | The `cwm` binary. Calls `cli.Run`. On Windows, a double-click from Explorer (no args, sole console process) runs `cwm dashboard` and keeps the window open on failure. |
| [`cmd/cwmd/main.go`](https://github.com/Mr-JoE1/cwm/blob/main/cmd/cwmd/main.go) | `cwmd.exe`, built for Windows only with `-H=windowsgui` (D35). With no args it starts the agent and opens the dashboard; otherwise it runs the sibling `cwm.exe` with the given args and a hidden console. Output goes to `logs/agent.log`, failures to a message box. |

## internal/

| Package | Responsibility | Key files |
|---|---|---|
| [`accounts`](https://github.com/Mr-JoE1/cwm/tree/main/internal/accounts) | `cwm account add/login/list/use/remove`: runs `claude auth login` into the vault entry `accounts/<name>/`, extracts the login identity, login state; *v0.8* the credential vault, save-back-then-swap switch, macOS Keychain store behind `CredStore` (untested on Mac hardware), running-claude detection | `accounts.go`, `identity.go`, `login.go`, `vault.go` |
| [`agent`](https://github.com/Mr-JoE1/cwm/tree/main/internal/agent) | Always-on agent plumbing (D31): `server.toml` (token, port; 0600, atomic), single-instance lock, `GET /api/agent` probe, port candidates (saved, then 47800–47809), background spawn, `logs/agent.log` | `config.go`, `lock_unix.go`, `lock_windows.go`, `probe.go`, `listen.go`, `spawn*.go` |
| [`cli`](https://github.com/Mr-JoE1/cwm/tree/main/internal/cli) | Argument parsing, global flags (`--account`, `--dry-run`, `-v`), single-dash rewriting (D38), reserved names, help text, and one file per command family | `cli.go`, `commands.go`, `agent_cmd.go`, `service_cmd.go`, `gui_cmd.go`, `pair.go`, `sessions_cmd.go`, `console_windows.go` |
| [`claudepaths`](https://github.com/Mr-JoE1/cwm/tree/main/internal/claudepaths) | *v0.8.* The one root resolver (D77): workspace root per mode, and per account the live config dir, `.claude.json`, credentials and `CLAUDE_CONFIG_DIR` | `claudepaths.go` |
| [`config`](https://github.com/Mr-JoE1/cwm/tree/main/internal/config) | `config.toml`: version, `default_account`, `link_mode`, `account` table entries; account-name validation; *v0.8* `mode`, `[sync]`, `[features]`, `[display]`, the synced-item list and the key registry behind `cwm config` and `/api/settings` | `config.go`, `settings.go` |
| [`doctor`](https://github.com/Mr-JoE1/cwm/tree/main/internal/doctor) | The health checks behind `cwm doctor`, `--json` and the Health tab; *v0.8* checks (`claude-reads-from`, `stignore`, `mcp-bridge`, `vault`, …) in `v08.go`. The text output is pinned by golden files | `doctor.go`, `v08.go`, `testdata/golden/` |
| [`gui`](https://github.com/Mr-JoE1/cwm/tree/main/internal/gui) | Dashboard HTTP server: D24 gates, token exchange, JSON API, actions, SSE `/api/events`, `/login`, `/healthz`, browser opener | `server.go`, `actions.go`, `events.go`, `open.go` |
| [`gui/term`](https://github.com/Mr-JoE1/cwm/tree/main/internal/gui/term) | Opens a real terminal window from an argv array (D27/D36): Linux terminal list, Windows Terminal / `cmd /c start`, macOS Terminal via `osascript` | `term.go`, `start_unix.go`, `start_windows.go` |
| [`gui/web`](https://github.com/Mr-JoE1/cwm/tree/main/internal/gui/web) | Embedded frontend: HTML, CSS, vanilla JS, no build step. `theme.js` is the synchronous no-flash theme script (D42), `bg.js` the canvas background (D43) | `index.html`, `app.js`, `app.css`, `theme.js`, `bg.js`, `favicon.svg` |
| [`launcher`](https://github.com/Mr-JoE1/cwm/tree/main/internal/launcher) | `cwm open <repo>` and `cwm run`: manifest lookup, clone on demand, sync hints, the account environment (*v0.8*: no `CLAUDE_CONFIG_DIR` for the default account in capture mode, a login-only dir for others) + `CLAUDE_CODE_PROJECT_DIR_NAME`, exec `claude` (Unix) / child process (Windows) | `launcher.go`, `exec_unix.go`, `exec_windows.go` |
| [`manifest`](https://github.com/Mr-JoE1/cwm/tree/main/internal/manifest) | `repos.tsv` (`name<TAB>origin-url`, D4) | `manifest.go` |
| [`mcp`](https://github.com/Mr-JoE1/cwm/tree/main/internal/mcp) | `mcp.json` add/list/remove (D13); *v0.8* the 3-way bridge into every live `.claude.json` (D82) | `mcp.go`, `bridge.go` |
| [`migrate`](https://github.com/Mr-JoE1/cwm/tree/main/internal/migrate) | *v0.8.* `cwm migrate` (D83/D90): backup with a sha256 manifest, plan, apply, verify, record in `state/migrations.json`, byte-identical rollback, adopt-in-place first run | `migrate.go`, `backup.go`, `apply.go` |
| [`pathmirror`](https://github.com/Mr-JoE1/cwm/tree/main/internal/pathmirror) | *v0.8.* Cross-device resume (D91/D92): Claude Code's project folder-name algorithm, normalised git remotes, the session→repo records, prefix-rule materialise with `cwd` rewrite, tick mirroring, divergence detection | `pathmirror.go`, `mirror.go`, `index.go`, `env.go` |
| [`service`](https://github.com/Mr-JoE1/cwm/tree/main/internal/service) | Autostart plans as pure data (D34): systemd `--user` unit `cwm-agent.service` + XDG `cwm-dashboard.desktop`; Task Scheduler task "cwm agent" (HKCU Run key fallback); LaunchAgents `io.github.mr-joe1.cwm.agent` / `.dashboard`. Applied through an injected `Runner` | `service.go`, `systemd.go`, `schtasks.go`, `launchd.go` |
| [`sessions`](https://github.com/Mr-JoE1/cwm/tree/main/internal/sessions) | Session discovery: raw `projects/*/<uuid>.jsonl` is the source of truth, `sessions-index.json` only enriches (D19) | `sessions.go` |
| [`stats`](https://github.com/Mr-JoE1/cwm/tree/main/internal/stats) | *v0.7.1.* Usage stats (D60–D64): JSONL prefilter and parser, incremental per-file scan with the `cache/stats.json` cache, aggregation by day/project/model/account, the static price table, the agent's single-flight engine | `scan.go`, `parse.go`, `cache.go`, `snapshot.go`, `prices.go`, `engine.go` |
| [`status`](https://github.com/Mr-JoE1/cwm/tree/main/internal/status) | The one data layer (D26): structs and snapshot functions shared by `--json` and `/api/*`; GUI actions (init, pair, setup state) | `status.go`, `actions.go` |
| [`storage`](https://github.com/Mr-JoE1/cwm/tree/main/internal/storage) | cwm home layout (`$CWM_HOME` or `~/.cwm`), atomic writes, copy/backup helpers, Claude binary discovery and version check (≥ 2.1.234) | `layout.go`, `fsutil.go`, `copy.go`, `claude.go` |
| [`syncengine`](https://github.com/Mr-JoE1/cwm/tree/main/internal/syncengine) | Pairing: add peer, share folder `cwm-workspace`, staggered 30-day versioning; `cwm pair --start` detached spawn | `syncengine.go`, `startdetached.go`, `detach_*.go` |
| [`syncthing`](https://github.com/Mr-JoE1/cwm/tree/main/internal/syncthing) | Discovers the local Syncthing (`config.xml`, or `CWM_SYNCTHING_URL` / `CWM_SYNCTHING_API_KEY`) and wraps its REST API | `discovery.go`, `client.go` |
| [`upkeep`](https://github.com/Mr-JoE1/cwm/tree/main/internal/upkeep) | *v0.8.* One maintenance pass (D89): `.stignore`, history conflict merge, login-only dir links, MCP bridge, hooks, path mirroring; run by the agent tick, before every launch and by `cwm doctor --fix` | `upkeep.go` |
| [`wip`](https://github.com/Mr-JoE1/cwm/tree/main/internal/wip) | SessionStart (record repo in manifest) and SessionEnd (commit + non-force push to `sync/<host>`) hooks; `cwm wip status` | `wip.go` |
| [`workspace`](https://github.com/Mr-JoE1/cwm/tree/main/internal/workspace) | `cwm init` skeleton, the allow-list `.stignore` (D81), login-only dirs with link-mode probing (D14, D80), cwm's hooks in `settings.json`, conflict detection and resolution (D87), migration from `~/.claude-me`, import from a Claude config dir or ccam | `init.go`, `stignore.go`, `logindir.go`, `linker.go`, `hooks.go`, `conflicts.go`, `migrate.go` |

Platform-specific code uses `_unix.go` / `_windows.go` file suffixes. Everything must build for linux, windows and darwin on amd64 and arm64.

## Tests and fixtures

| Path | What it is |
|---|---|
| `internal/**/_test.go` | Unit tests, next to the code. Fakes for every OS seam (service `Runner`, terminal `Launcher`, Syncthing client via `httptest`). |
| [`test/e2e_test.go`](https://github.com/Mr-JoE1/cwm/blob/main/test/e2e_test.go) | End-to-end tests behind the `e2e` build tag: builds the real binary, runs it against a sandbox `HOME`, local git remotes and fakeclaude (open/clone/resume, modes, MCP, SessionEnd push, doctor, sessions, `--json`, GUI state). |
| [`test/agent_e2e_test.go`](https://github.com/Mr-JoE1/cwm/blob/main/test/agent_e2e_test.go) | Agent lifecycle (start, second launch, token, stop) and `cwm service install` in dry-run mode. |
| [`testdata/fakeclaude/fakeclaude.sh`](https://github.com/Mr-JoE1/cwm/blob/main/testdata/fakeclaude/fakeclaude.sh) | POSIX `sh` stub for `claude`: `--version` (default `2.1.400`, `FAKECLAUDE_VERSION`), `auth login` (writes fake credentials), anything else appends a JSON line with args, cwd, `CLAUDE_CONFIG_DIR` and the pinned project name to `$FAKECLAUDE_CAPTURE`. |
| [`tests/test.sh`](https://github.com/Mr-JoE1/cwm/blob/main/tests/test.sh) | Legacy v0.1 bash-kit end-to-end test in a mktemp sandbox with stubbed binaries. Must stay green. |

How to run them: [Building-and-Testing](Building-and-Testing).

## scripts/

| Path | What it is |
|---|---|
| [`scripts/install.sh`](https://github.com/Mr-JoE1/cwm/blob/main/scripts/install.sh) | POSIX `sh` installer for Linux and macOS (D37). Must stay LF (`.gitattributes`) and shellcheck-clean. |
| [`scripts/install.ps1`](https://github.com/Mr-JoE1/cwm/blob/main/scripts/install.ps1) | Windows PowerShell 5.1+ installer, ASCII, committed with CRLF. |
| [`scripts/test-install.sh`](https://github.com/Mr-JoE1/cwm/blob/main/scripts/test-install.sh) | Installer harness: builds a fake release with goreleaser's archive names, serves it with `python3 -m http.server`, runs both installers in a throwaway `HOME`. |
| [`scripts/pages/index.html`](https://github.com/Mr-JoE1/cwm/blob/main/scripts/pages/index.html) | Landing page published with the installers by the Pages workflow. |

## docs/ and specs

| Path | What it is |
|---|---|
| [`docs/PLAN.md`](https://github.com/Mr-JoE1/cwm/blob/main/docs/PLAN.md) | The decision log (D1–D27, D31–D46), newest first. Index: [Decision-Log](Decision-Log). |
| [`docs/ARCH-V2.md`](https://github.com/Mr-JoE1/cwm/blob/main/docs/ARCH-V2.md) | Architecture v2 and the roadmap; D28–D30, D47, D48. |
| [`docs/WINDOWS-SMARTSCREEN.md`](https://github.com/Mr-JoE1/cwm/blob/main/docs/WINDOWS-SMARTSCREEN.md) | Unsigned binaries, SmartScreen and Defender. User version: [Windows-SmartScreen](Windows-SmartScreen). |
| [`docs/brand/`](https://github.com/Mr-JoE1/cwm/tree/main/docs/brand) | Logo, mark, icons, palette (D40, D41). |
| [`docs/img/`](https://github.com/Mr-JoE1/cwm/tree/main/docs/img) | Dashboard screenshots used by the README and this wiki. |
| `SPEC.md`, `SPEC-V0.2.md` … `SPEC-V0.7.md` | Per-release specs. The spec of the release in progress is authoritative for that release. |

Long-form user and developer documentation lives in this wiki. The repo keeps the sources of truth that the code, CI and wiki link to.

## .github/

| Path | What it is |
|---|---|
| [`workflows/ci.yml`](https://github.com/Mr-JoE1/cwm/blob/main/.github/workflows/ci.yml) | Build, vet, test, e2e, cross-builds, legacy kit, shellcheck, installer harness (ubuntu + windows). Runs on `main`, `feat/**`, PRs and on demand (D39). |
| [`workflows/release.yml`](https://github.com/Mr-JoE1/cwm/blob/main/.github/workflows/release.yml) | GoReleaser on `v*` tags. |
| [`workflows/pages.yml`](https://github.com/Mr-JoE1/cwm/blob/main/.github/workflows/pages.yml) | Publishes the installers to GitHub Pages from `main`. |
| `ISSUE_TEMPLATE/`, `PULL_REQUEST_TEMPLATE.md` | Bug and feature forms, PR checklist. See [Reporting-Issues](Reporting-Issues). |

## Legacy v0.1 bash kit

`bin/` (`cwm`, `cl`, `doctor.sh` and `.ps1`/`.cmd` twins), `hooks/` (`session-start`/`session-end` in sh and ps1), `templates/` (`settings.*.json.tmpl`, `stignore.tmpl`), `bootstrap.sh`, `bootstrap.ps1` and `tests/test.sh` are the original v0.1 kit with `~/.claude-me` as the workspace. They stay untouched and tested as a fallback, and are **removed in v1.0**. Users move off it with `cwm init --migrate`. `cl` is a legacy alias for `cwm` (D8).

---

**See also:** [Architecture](Architecture) · [Building-and-Testing](Building-and-Testing) · [Contributing](Contributing)
