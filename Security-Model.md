How cwm protects your credentials, your workspace and the local dashboard, and which threats it does and does not defend against. To report a vulnerability, follow [SECURITY.md](https://github.com/Mr-JoE1/cwm/blob/main/SECURITY.md) (private reporting, never a public issue).

**On this page:** [Principles](#principles) · [Dashboard server](#dashboard-server-d24) · [Token lifecycle](#token-lifecycle-d31) · [Non-loopback binding](#non-loopback-binding-d32) · [CSRF](#csrf) · [Input validation and command execution](#input-validation-and-command-execution-d27) · [Frontend hardening](#frontend-hardening-d42-d46) · [Credentials and sync](#credentials-and-sync) · [Installers](#installers-d37) · [Autostart](#autostart-d34) · [Threat model](#threat-model)

## Principles

- **Local only.** No cwm server, no telemetry, no analytics. Sync runs peer-to-peer through Syncthing (D6). The dashboard binds to loopback.
- **Credentials never leave the machine** unless you copy them yourself.
- **Deny by default.** Strict allowlists for every input, argv arrays instead of shell strings, and a Host allow-list.
- **Per user, no privileges.** Install, agent and autostart all run as your user, with no sudo or admin.

## Dashboard server (D24)

| Control | Implementation |
|---|---|
| Bind | `127.0.0.1` only. A different address needs an explicit `cwm agent --bind` (see [D32](#non-loopback-binding-d32)); `cwm gui` refuses `--bind`. |
| Authentication | 32-byte `crypto/rand` token (64 hex). Every `/api/*` request needs the `cwm_gui_<port>` cookie or `Authorization: Bearer <token>`, else 401. Comparisons are constant-time. |
| Token in URL | Only once: `/?t=<token>` sets an HttpOnly, SameSite=Strict cookie and 303-redirects to `/`, so the token leaves the address bar and history. |
| State changes | POST only, `Content-Type: application/json`, `X-CWM-CSRF` header (else 403), body ≤ 16 KiB, unknown JSON fields rejected. |
| DNS rebinding | The `Host` header must be `127.0.0.1:<port>` or `localhost:<port>` (plus explicit additions under D32), else 403. |
| Headers | CSP `default-src 'none'; script-src 'self'; style-src 'self'; connect-src 'self'; img-src 'self' data:; base-uri 'none'; form-action 'none'; frame-ancestors 'none'`, `X-Frame-Options: DENY`, `nosniff`, `Referrer-Policy: no-referrer`, `Cache-Control: no-store` on the API. |
| Cookie scope | The cookie name includes the port, so two dashboards on different ports don't overwrite each other's token. |

Full request pipeline and status codes: [Local-API-Reference](Local-API-Reference#request-pipeline).

## Token lifecycle (D31)

- **Persistent.** Since v0.6 the token lives in `<cwm home>/server.toml`, written atomically with mode **0600** (on Windows, the user-profile ACL protects it). It survives restarts so a bookmarked dashboard keeps working. The agent's cookie has a 30-day Max-Age.
- **Rotation.** `cwm service rotate-token` writes a new token. The running agent polls `server.toml` every **2 s** and swaps the token in place. From then on, old cookies, bookmarks, Bearer tokens and open SSE streams are rejected (streams get an `unauthorized` event and close).
- **Never logged.** The agent never writes the token to journald, launchd logs or `logs/agent.log`. Only `cwm gui` and `cwm dashboard --no-open` print the sign-in link, to your terminal.
- **Recovery.** `GET /login` is a no-JS page that accepts the token from `server.toml`, and `cwm dashboard` opens the page already signed in.

## Non-loopback binding (D32)

Exposing the dashboard on a network is possible, but it is deliberately explicit:

- The bind address comes **only** from `cwm agent --bind ADDR`, never from `server.toml` or the environment. The recorded bind is informational.
- cwm prints a warning that the connection is **plain HTTP**. Put a TLS reverse proxy in front of it.
- The Host allow-list grows by exactly the concrete bind IP plus each `--allow-host H` (`H` matches `H:<port>`, `H:P` matches exactly). Wildcard addresses (`0.0.0.0`, `::`) are never accepted as a Host.

Running the agent on a non-loopback address without TLS is **out of scope** for security reports (see [SECURITY.md](https://github.com/Mr-JoE1/cwm/blob/main/SECURITY.md)).

## CSRF

Every POST needs `X-CWM-CSRF`. Two values are accepted:

1. **The token itself**, for scripts that already hold it.
2. **A derived value**: `hex(HMAC-SHA256(key = token, message = "cwm-gui-csrf-v1"))`. The page fetches it from `GET /api/csrf`.

The derived value means the HttpOnly token never appears in any response body, while the page can still send a header that a cross-site attacker cannot forge: SameSite=Strict keeps the cookie off cross-site requests, and the CORS-less API means other origins cannot read `/api/csrf`. Live updates (`/api/events`, D33) are read-only and re-check authentication on every poll.

## Input validation and command execution (D27)

Interactive work (Claude login, `claude` itself) runs in a **real terminal window**, opened by `internal/gui/term`. Everything else (init, pairing) runs in-process through the same functions the CLI uses (D26).

- **argv arrays only.** The terminal gets an exec argument array, never a shell string built from input.
  - Linux: `$TERMINAL` (one program name, never word-split), then `x-terminal-emulator`, `gnome-terminal --`, `konsole -e`, `xfce4-terminal -x`, `alacritty -e`, `kitty`, `xterm -e`.
  - Windows: `wt.exe -- <argv>`, else `cmd.exe /c start "cwm" <argv>` with each argument quoted by `syscall.EscapeArg`. Characters cmd.exe expands even inside quotes (`%`, `!`, `"`) are refused.
  - macOS (D36): Terminal.app via `osascript … do script`. The command line is built only from argv by POSIX single-quoting each element, then escaped as an AppleScript string literal. A unit test decodes both layers back to the original argv, hostile inputs included.
- **Only cwm commands.** The browser can request exactly two launches: `cwm account add <name>` and `cwm open <project> new --resume <id>`. It cannot name an arbitrary program.
- **Allowlists, not sanitizing.** Values are matched and rejected (400). Nothing is cleaned up.

| Input | Rule |
|---|---|
| account name | `^[a-z0-9][a-z0-9-]{0,31}$`, not all digits |
| project name | `^[A-Za-z0-9_][A-Za-z0-9._-]{0,99}$` (no separators, no leading dot or dash), not a reserved cwm command, **and** present in `repos.tsv` |
| session ID | `^[A-Za-z0-9][A-Za-z0-9-]{0,127}$` **and** a discovered session of that project |
| Syncthing device ID | 52–60 base32 characters (`A–Z`, `2–7`) |
| device name | `^[A-Za-z0-9][A-Za-z0-9 ._-]{0,63}$` |

- Terminals start detached (their own session or process group), so a Ctrl-C in `cwm gui` never reaches them. A failing command keeps its window open (`CWM_HOLD_ON_ERROR=1`).
- No terminal available → **501** with the copyable command. The page shows it and does not try anything else.
- Tests use a fake `Launcher`. No real terminal is spawned in tests.

> [!IMPORTANT]
> A real terminal window opening from the dashboard on a Linux desktop, Windows and macOS is **not yet verified on real hardware**. Coverage so far is unit tests with a fake launcher plus headless runs. v0.8 replaces desktop terminals with an in-dashboard terminal (D47), which becomes the highest-risk surface and gets loopback-only defaults, CSRF + token, an idle timeout and an audit log (ARCH-V2).

## Frontend hardening (D42, D46)

- The CSP forbids inline scripts and styles. The pre-paint theme logic is the external synchronous `/theme.js` instead of a hash or nonce exception (D42).
- A test walks every embedded asset and enforces: no external references (no CDN, no web fonts), no `innerHTML`/`outerHTML`/`insertAdjacentHTML`/`document.write`/`eval`, no inline `<script>` or `style=` in `index.html`, a synchronous `/theme.js`, and a 150 KB budget (D46).
- Server-provided text that contains `` `cmd` `` spans is rendered by splitting it into text and `<code>` nodes, never by parsing HTML.

## Credentials and sync

- Account logins (`.credentials.json`, `.claude.json`) live in `~/.cwm/accounts/<name>/`, **outside** the synced `workspace/` folder, so Syncthing never sees them (D11).
- Launch dirs get credentials **copied** in, never linked, and are machine-local.
- The workspace `.stignore` keeps machine-local files out of sync: generated `settings.json` (absolute paths), caches, telemetry/statsig, shell snapshots, logs and more.
- The API and `--json` return identity fields only (name, email, plan, default, last login), never tokens or credentials.
- Deletions sync normally, and Syncthing's staggered versioning keeps 30 days of history as a safety net (D16).

## Installers (D37)

- `install.sh` (POSIX sh) and `install.ps1` (PowerShell 5.1+) install **per user** only.
- They always check the archive's SHA-256 against the release's `checksums.txt` and abort **before writing anything** on a mismatch, a missing entry or a missing hash tool.
- The version string is validated (`v[A-Za-z0-9._+-]+`) before it is used in a URL.
- PATH changes are single marked lines (`# added by cwm installer`) or one user-Path entry, so `--uninstall` removes exactly those. The workspace is never deleted.
- `install.sh` runs as one function called on the last line, so a truncated download never executes half an installer.
- Script downloads carry no Mark-of-the-Web, so SmartScreen does not prompt. Release binaries are **not** Authenticode-signed yet (see [Windows-SmartScreen](Windows-SmartScreen)).

## Autostart (D34)

All autostart entries are per user and run with least privilege: a systemd `--user` unit plus an XDG autostart entry, a Task Scheduler task whose trigger and principal are the current user (LeastPrivilege, InteractiveToken) with an HKCU Run-key fallback, or LaunchAgents loaded into `gui/<uid>`. Files come from `text/template` with no user-controlled strings. Paths that the XDG `Exec` line cannot carry safely are refused.

> [!NOTE]
> The Windows and macOS autostart paths are covered by plan-level unit tests with a fake runner and by CI on `windows-latest`. They have **not yet been verified on real Windows or macOS hardware**.

## Threat model

**Assets:** Claude account credentials · the dashboard token · the workspace (sessions, memory, skills) · the integrity of the installed binary · your git remotes (WIP pushes).

| Threat | Mitigation |
|---|---|
| A malicious website calls the local API (CSRF, drive-by) | token required; SameSite=Strict cookie; POST + JSON + `X-CWM-CSRF`; no CORS |
| DNS rebinding to `127.0.0.1` | Host allow-list (403) |
| Another user on the same machine | loopback bind + token; `server.toml` 0600; credentials in your home directory |
| Someone on the LAN | loopback bind by default; non-loopback only with explicit `--bind` |
| Token leaking via URL, history, logs or Referer | one-time `?t=` exchange + redirect; never logged; `Referrer-Policy: no-referrer`; `rotate-token` |
| XSS in the dashboard | strict CSP; no inline scripts; no HTML-parsing sinks (enforced by test) |
| Command injection through the dashboard | argv only; allowlists; IDs looked up, not trusted; only two cwm commands launchable |
| Credentials syncing to other devices | accounts live outside the synced folder; `.stignore` |
| A tampered download or MITM | HTTPS + mandatory SHA-256 check against `checksums.txt` |
| A sync peer deleting your data | versioning, 30 days (D16) |
| A failed WIP push losing work | non-force pushes only; hooks always exit 0 (D5) |

**Out of scope:**

- An attacker who already runs code as your user or can read your home directory. They can read `server.toml` and your credentials directly.
- Running the agent with `--bind` on a non-loopback address without TLS in front of it.
- Vulnerabilities in Claude Code, Syncthing, git, your terminal emulator or your browser. Report those upstream.
- SmartScreen or Defender warnings about unsigned binaries.

---

**See also:** [Local-API-Reference](Local-API-Reference) · [Privacy-and-Data](Privacy-and-Data) · [Decision-Log](Decision-Log) · [Reporting-Issues](Reporting-Issues)
