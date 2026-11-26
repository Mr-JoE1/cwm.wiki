The HTTP API served by the cwm agent on localhost. The dashboard uses it, and scripts can too. Everything here is taken from [`internal/gui/server.go`](https://github.com/Mr-JoE1/cwm/blob/main/internal/gui/server.go), [`actions.go`](https://github.com/Mr-JoE1/cwm/blob/main/internal/gui/actions.go) and [`events.go`](https://github.com/Mr-JoE1/cwm/blob/main/internal/gui/events.go). Response bodies are the [`internal/status`](https://github.com/Mr-JoE1/cwm/tree/main/internal/status) structs, the same ones `cwm … --json` prints (D26), so a shape change here is a public-contract change.

> [!NOTE]
> The API is local and unversioned while cwm is pre-1.0. Additive changes (new fields, new endpoints) can land in any release. Removals or renames get a decision entry in the [Decision-Log](Decision-Log).

**On this page:** [Base URL](#base-url) · [Authentication](#authentication) · [Request pipeline](#request-pipeline) · [Errors](#errors) · [Unauthenticated routes](#unauthenticated-routes) · [Read endpoints](#read-endpoints) · [Action endpoints](#action-endpoints) · [Live events (SSE)](#live-events-sse) · [curl examples](#curl-examples)

## Base URL

```
http://127.0.0.1:<port>      (or http://localhost:<port>)
```

- **Port.** `--port N` if given. Otherwise the agent tries the port it bound last time (saved in `~/.cwm/server.toml`), then the first free port in **47800–47809**.
- **Bind.** `127.0.0.1` only, unless the agent was started with an explicit `cwm agent --bind ADDR` (D32). `cwm gui` never accepts `--bind`.
- `cwm service status` prints the running agent's URL, PID and version.

## Authentication

Every `/api/*` request needs the dashboard **token**, a 64-character hex string (32 random bytes):

| How | Used by |
|---|---|
| Cookie `cwm_gui_<port>` | the browser. Set by the token exchange below. HttpOnly, SameSite=Strict, Path `/`. Max-Age 30 days when served by the agent, so bookmarks keep working. |
| `Authorization: Bearer <token>` | scripts |

The token is stored as `token = "…"` in `~/.cwm/server.toml` (mode 0600). It survives restarts and is replaced by `cwm service rotate-token`. The running agent re-reads the file every 2 seconds, after which old cookies, Bearer tokens and open event streams stop working.

**State-changing requests** (every POST) also need the header **`X-CWM-CSRF`**, carrying either:

- the token itself (scripts), or
- the derived CSRF value from [`GET /api/csrf`](#get-apicsrf): `hex(HMAC-SHA256(key = token, msg = "cwm-gui-csrf-v1"))`. The page uses this, so the HttpOnly token never appears in a response body.

### Token exchange: `GET /?t=<token>`

The URL printed by `cwm gui` / `cwm dashboard --no-open` carries the token once.

| Result | Status |
|---|---|
| valid token: sets the cookie, `Cache-Control: no-store`, redirects to `/` (token leaves the address bar and history) | **303** |
| invalid token | **401** (plain text, points to `cwm dashboard` and `/login`) |

## Request pipeline

Checks run in this order. The first failing check answers.

| # | Check | Failure |
|---|---|---|
| 1 | `Host` header is `127.0.0.1:<port>` or `localhost:<port>` (case-insensitive), the concrete non-wildcard `--bind` IP with the port, or an `--allow-host` entry (`H` matches `H:<port>`, `H:P` matches exactly). DNS-rebinding guard. | **403** (plain text) |
| 2 | Non-`/api` paths: only `GET`/`HEAD` (static files, `/healthz`, `/login`, `/?t=`) | **405**, `Allow: GET, HEAD` |
| 3 | `/api/*`: cookie or Bearer token | **401** |
| 4 | Method is `GET`, `HEAD` (read-only) or `POST` | **405**, `Allow: GET, HEAD, POST` |
| 5 | POST: `X-CWM-CSRF` matches the token or the derived value | **403** |
| 6 | Path is a known endpoint | **404** `no such endpoint …` |
| 7 | Endpoint supports the method: GET on a POST-only endpoint, or POST on a read-only one | **405**, `Allow: POST` or `Allow: GET, HEAD` |
| 8 | POST: `Content-Type: application/json` | **415** |
| 9 | POST: body ≤ 16 KiB | **413** |
| 10 | POST: exactly one JSON object, no unknown fields, no trailing data | **400** |

`HEAD` is treated as read-only everywhere. POST handlers are serialized server-wide, so two tabs cannot race on config files.

**Headers on every response:** `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, and

```
Content-Security-Policy: default-src 'none'; script-src 'self'; style-src 'self'; connect-src 'self';
                         img-src 'self' data:; base-uri 'none'; form-action 'none'; frame-ancestors 'none'
```

All `/api/*` responses carry `Cache-Control: no-store` and `Content-Type: application/json; charset=utf-8`, except [`/api/debug`](#get-apidebug), which is `text/plain; charset=utf-8`.

## Errors

Every non-2xx `/api/*` response has this body:

```json
{ "error": "human-readable message", "command": "cwm account add work" }
```

`command` is present only when a terminal launch did not happen (501 or 500 on launch endpoints, or 424 when Claude Code is missing, *v0.6.1*). It is the exact command to copy into a terminal: the cwm command for 501/500, the official Claude Code install command for 424.

*v0.6.1:* the agent remembers its last 100 non-2xx `/api/*` answers (time, method, endpoint, status, message) in memory for the [debug bundle](#get-apidebug). 401s are not recorded.

## Unauthenticated routes

### `GET /healthz`

Liveness probe, no token needed.

```json
{ "app": "cwm", "ok": true }
```

`200` · `Cache-Control: no-store`.

### `GET /login`

Server-rendered HTML page without JavaScript. A form asks for the token and submits it to `/?t=`. It is the way back in when the cookie is gone. It has its own stricter CSP (a style hash, `form-action 'self'`). `200`.

### Static files

`GET /` and the embedded assets (`/app.js`, `/app.css`, `/theme.js`, `/bg.js`, `/favicon.svg`, …). The page loads without a token and then calls the API, which answers 401 until the cookie exists.

## Read endpoints

All read endpoints are `GET` (or `HEAD`), need auth, and do **not** need CSRF.

| Endpoint | Returns | Status codes |
|---|---|---|
| [`/api/version`](#get-apiversion) | build identity | 200 |
| [`/api/agent`](#get-apiagent) | who is serving | 200 |
| [`/api/state`](#get-apistate) | setup-wizard state | 200, 500 |
| [`/api/projects`](#get-apiprojects) | workspace projects | 200, 409, 500 |
| [`/api/sessions`](#get-apisessions) | sessions, newest first | 200, 400 |
| [`/api/accounts`](#get-apiaccounts) | accounts (identity only) | 200, 500 |
| [`/api/devices`](#get-apidevices) | paired Syncthing devices | 200, 502 |
| [`/api/wip`](#get-apiwip) | repos with uncommitted work | 200, 500 |
| [`/api/doctor`](#get-apidoctor) | health checks | 200 |
| [`/api/csrf`](#get-apicsrf) | derived CSRF value | 200 |
| [`/api/claude`](#get-apiclaude) | where cwm finds Claude Code (*v0.6.1*) | 200 |
| [`/api/debug`](#get-apidebug) | redacted plain-text debug bundle (*v0.6.1*) | 200 |
| [`/api/stats`](#get-apistats) | usage stats from the local transcripts (*v0.7.1*) | 200, 400, 500 |
| [`/api/settings`](#get-apisettings) | mode, live paths and every `cwm config` key (*v0.8*) | 200, 500 |
| [`/api/migrate`](#get-apimigrate) | the dashboard's migration job (*v0.8*) | 200, 500 |
| [`/api/conflicts`](#get-apiconflicts) | Syncthing conflict copies in the workspace (*v0.8*) | 200, 500 |
| [`/api/events`](#live-events-sse) | SSE stream | 200 |

### `GET /api/version`

```json
{ "version": "0.6.0", "commit": "abc1234", "os": "linux", "arch": "amd64" }
```

### `GET /api/agent`

The probe that `cwm dashboard`, a second `cwm agent` launch and `cwm service status|stop` use.

```json
{ "agent": true, "pid": 4242, "port": 47800, "bind": "127.0.0.1",
  "started": "2026-11-18T09:00:00Z", "version": "0.6.0" }
```

`started` is an RFC 3339 timestamp (UTC). *v0.8.3:* `paused_by` (omitted
when empty) names the migration that has the agent's upkeep paused.

### `GET /api/state`

What the setup wizard needs. An unreachable Syncthing is normal before pairing, not an error.

```json
{
  "initialized": true,
  "accounts": [ { "name": "main", "email": "<email>", "plan": "…", "default": true, "last_login": "2026-11-18T08:00:00Z" } ],
  "deviceID": "ABCDEFG…",
  "paired": 1,
  "syncthing": true
}
```

| Field | Type | Meaning |
|---|---|---|
| `initialized` | bool | the workspace root and `config.toml` exist |
| `accounts` | array of [Account](#get-apiaccounts) | configured accounts |
| `deviceID` | string, omitted when Syncthing is unreachable | this device's Syncthing ID |
| `paired` | int | configured peers other than this device |
| `syncthing` | bool | the local Syncthing API answered |
| `stats` | bool (*v0.8*) | `false` while `features.stats` is off: the page hides Home's Activity section (*v0.9.0*; the Stats tab before) |
| `claude` | object (*v0.6.1*) | `{found, path?, onPath, pathHint?, install, error?}`: the wizard's view of the claude lookup, cached for 5 s. Full details: [`/api/claude`](#get-apiclaude). |

`500` when the config cannot be read.

### `GET /api/projects`

Same data as `cwm list --json`, sorted by name.

```json
[ { "name": "alpha", "sessions": 12, "modified": "2026-11-18T08:59:12.345Z" },
  { "name": "beta",  "sessions": 0 } ]
```

`modified` (newest session file mtime) is omitted when a project has no sessions. `409` when the workspace does not exist yet (run `cwm init`), `500` on other errors. An empty workspace returns `[]`.

### `GET /api/sessions`

Same data as `cwm sessions --json`, newest first.

| Query | Default | Meaning |
|---|---|---|
| `project` | all | only this project |
| `limit` | `50` | maximum rows. `0` = no cap. Must be a non-negative integer, else `400`. |

```json
[ { "project": "alpha", "id": "3f2c81a4-…", "firstPrompt": "fix the flaky e2e test",
    "summary": "…", "messages": 42, "branch": "feat/resume", "modified": "2026-11-18T08:59:12Z" } ]
```

`modified` is RFC 3339 with second precision. A workspace without sessions returns `[]`.

### `GET /api/accounts`

Same data as `cwm account list --json`, plus (*v0.6.2*) the login state and freshness. **Identity fields only, never credentials or the account folder.**

```json
[ { "name": "main", "email": "<email>", "plan": "…", "default": true, "last_login": "2026-11-18T08:00:00Z",
    "is_default": true, "has_recorded_login": true, "last_used": "2026-11-19T07:40:00Z",
    "login_status": "done", "login_updated": "2026-11-18T08:00:00Z", "config_dir_ready": true },
  { "name": "lab", "email": "", "plan": "", "default": false,
    "is_default": false, "has_recorded_login": false,
    "login_status": "failed", "login_error": "accounts: claude auth login failed: exit status 1", "login_updated": "2026-11-19T08:01:12Z" } ]
```

| Field | Meaning |
|---|---|
| `last_login` | RFC 3339, the credentials file's mtime; omitted before the first login |
| `is_default` | same as `default` (snake_case, like the other v0.6.2 fields) |
| `has_recorded_login` | `config.toml` holds this account's login identity (the CLI's signal) |
| `last_used` | *v0.8:* when the account last ran in parallel from its login-only dir (`cwm run --account`); omitted if never. The default account runs in the workspace root and has none |
| `login_status` | `never`, `in_progress`, `done` or `failed` (see [Accounts → Login states](Accounts#login-states)) |
| `login_error` | why the last login failed (one line) |
| `login_updated` | when the state last changed |
| `config_dir_ready` | default account only: its vault folder exists |
| `running_now` | *v0.8.* `true`/`false` when cwm can tell whether a running claude uses this login (Linux, from the process environment); **absent** elsewhere, never guessed |
| `parallel` | *v0.8.* `true` for every account that is not the default: it runs beside the default from its login-only dir |

### `GET /api/devices`

Same data as `cwm devices --json`.

```json
[ { "id": "7A2FQK…", "name": "tower", "connected": true, "address": "192.168.1.20:22000",
    "inBytes": 432013312, "outBytes": 39845888, "completion": 100 } ]
```

*v0.6.2:* when Syncthing is not set up or not running on this machine, the answer is **`200`** with an object instead of the array, and it is not recorded as an API error:

```json
{ "status": "not_configured", "error": "syncthing not configured — …", "hint": "Syncthing keeps the workspace in sync … run `cwm pair --start` on both devices." }
```

Check for an array first. `502` when Syncthing answered with an error. (Before v0.6.2 the not-configured case was a `503`.)

### `GET /api/wip`

Same data as `cwm wip dirty --json`: local clones under the repos root with uncommitted changes (D21).

```json
[ { "name": "gamma", "changed": 1, "lastCommit": "fix: guard nil account in launch" } ]
```

A missing repos root returns `[]`.

### `GET /api/doctor`

Same data as `cwm doctor --json`. **Never runs the SSH probe** (`--net`): the dashboard stays local-only (D9).

```json
[ { "name": "workspace", "status": "ok", "detail": "workspace dir exists (/home/<you>/.claude)" },
  { "name": "wip-log", "status": "ok", "detail": "WIP log tail (last 3 lines of logs/wip.log):", "lines": ["…"] } ]
```

`status` is `ok`, `warn` or `fail`. `lines` is optional. The check names are listed on [Troubleshooting](Troubleshooting). *v0.9.0:* some of them can be fixed with [`POST /api/doctor/fix`](#post-apidoctorfix).

### `GET /api/csrf`

```json
{ "csrf": "<64 hex chars>" }
```

The derived value for `X-CWM-CSRF`, never the token itself.

### `GET /api/claude`

*v0.6.1.* Where cwm finds Claude Code, resolved fresh on every call (read-only: it never writes `claude_path`), plus what to tell the user. Field names on this endpoint are snake_case.

```json
{
  "found": true,
  "path": "/home/<you>/.local/bin/claude",
  "source": "standalone",
  "source_label": "standalone install, found in a well-known install folder",
  "on_path": false,
  "hint": "cwm uses claude at …, but its folder is not on PATH, so a plain `claude` in a new terminal will not find it. …",
  "path_command": "echo 'export PATH=\"/home/<you>/.local/bin:$PATH\"' >> ~/.profile",
  "install": [
    { "label": "Terminal", "command": "curl -fsSL https://claude.ai/install.sh | bash" },
    { "label": "npm (Node.js 22+)", "command": "npm install -g @anthropic-ai/claude-code" }
  ],
  "os": "linux",
  "bundled": false
}
```

| Field | Meaning |
|---|---|
| `found` | cwm can run `claude` |
| `path`, `source` | the file, and the lookup step that found it: `env` (`$CWM_CLAUDE`), `config` (`claude_path`), `path` (`PATH`), `standalone` (a well-known install folder or `npm prefix -g`; *before v0.8.1* `discovered`), `desktop-app` or `vscode-extension` (*v0.8.1*: the copy bundled with the Claude desktop app or the VS Code extension) |
| `bundled`, `bundle` | *v0.8.1.* `bundled` is `true` for `desktop-app` / `vscode-extension`; `bundle` names the app (`the Claude desktop app`, `the VS Code extension`, `the VS Code extension in Cursor`, …). A bundled copy is never saved as `claude_path` and gets no `path_command`: its folder changes with every app update |
| `on_path` | a fresh shell would find this `claude` too |
| `hint` | one sentence for the user |
| `path_command` | only when found off `PATH`: the copy-paste command for this OS (PowerShell on Windows, a `~/.profile` / `~/.zprofile` line elsewhere) |
| `install` | the official install commands from the [Claude Code setup docs](https://code.claude.com/docs/en/setup), recommended first. Windows: PowerShell `irm https://claude.ai/install.ps1 \| iex`, CMD `curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd`, `winget install Anthropic.ClaudeCode`; macOS adds `brew install --cask claude-code`; all add `npm install -g @anthropic-ai/claude-code` |
| `error` | why it was not found, or why an explicit setting was rejected |
| `verified` | *v0.6.2.* the file answered `--version` with a Claude Code version line (exit 0, a semantic version and the word "claude") |
| `version` | *v0.6.2.* the version from that line, e.g. `2.1.319` |
| `probe_output` | *v0.6.2.* what the probe printed, at most 200 characters |
| `candidates` | *v0.6.2.* up to 5 probed files in lookup order: `{ "path", "on_path", "verified", "result" }`. `result` is `verified: <line>` or the reason it failed (`exit status 1`, `timed out after 5s`, `no Claude Code version line in its --version output`, …). Also filled when nothing verified |
| `cleared` | *v0.6.2.* the last saved `claude_path` cwm cleared because it no longer verified (one line, when there is one) |

### `GET /api/debug`

*v0.6.1.* The debug bundle behind the dashboard's **report a bug** and **copy debug logs** buttons and `cwm debug`, as `text/plain`. Sections start with `== title ==`: `version`, `agent`, `service`, `claude`, `config.toml`, `workspace`, `syncthing`, `doctor`, `logs`, `recent API errors`.

The text is **redacted as a whole** before it is sent: tokens and values under secret-looking keys (`token`, `secret`, `key`, `password`, … in any case and in JSON, TOML, env or header form), `?t=…` and similar URL parameters, 64+ character hex strings, e-mail addresses, PEM/SSH private keys, the user's home folder (→ `~`) and user name inside paths, other users' home folders (→ `<user>`), and (*v0.8.1*) the same inside Claude Code's dash-encoded folder names and on any drive (`F:\Home\<user>`). Session folder names are replaced by `<project-N>` everywhere in the text. Account folders, `.credentials.json` and `server.toml` are never read. It still needs the token, like every `/api/*` endpoint.

### `GET /api/stats`

*v0.7.1.* Sessions, messages, tokens, streaks and the cost estimate, computed from the session transcripts in the workspace (D60–D64). The same body is what `cwm stats --json` prints. What is counted and how: [Statistics](Statistics).

```
GET /api/stats?range=30d&tz=Europe/Paris
```

| Parameter | Values | Default |
|---|---|---|
| `range` | `7d`, `30d`, `90d`, `365d` (alias `1y`) or `all` | `30d` |
| `tz` | an IANA zone name; days are counted in it | the agent's local zone |

*v0.8:* with `features.stats` off nothing is scanned and the answer is `200` `{"disabled": true, "reason": "…"}`.

Authenticated like every GET, no CSRF. An unknown `range` or `tz` is **`400`** (`unknown range "2w" (want 7d, 30d, 90d, 365d or all)`, `unknown time zone "…"`). `500` only if the first scan of the workspace fails.

```json
{
  "range": "365d", "tz": "Europe/Paris", "from": "2025-11-21", "to": "2026-11-20",
  "totals": {"sessions": 0, "messages": 0, "user_messages": 0, "assistant_messages": 0,
             "tokens": {"input": 0, "output": 0, "cache_write": 0, "cache_read": 0, "total": 0},
             "active_days": 0, "first_activity": "…", "last_activity": "…"},
  "streaks": {"current": 0, "longest": 0, "longest_start": "…", "longest_end": "…"},
  "daily": [{"date": "2026-11-20", "sessions": 0, "messages": 0,
             "tokens": {"input": 0, "output": 0, "cache_write": 0, "cache_read": 0, "total": 0}}],
  "calendar": [{"date": "…", "sessions": 0, "messages": 0, "tokens": 0}],
  "top_projects": [{"name": "…", "sessions": 0, "messages": 0, "tokens": {…}}],
  "top_models":   [{"name": "…", "sessions": 0, "messages": 0, "tokens": {…}, "cost_usd": 0}],
  "accounts":     [{"name": "…|unattributed", "sessions": 0, "messages": 0, "tokens": {…}}],
  "cost_estimate": {"usd": 0, "prices_updated": "2026-11-20", "note": "est., list prices — your plan may be flat-rate"},
  "unpriced": ["…"],
  "scanned_files": 0, "scan_ms": 0, "cache_hit_ratio": 0
}
```

| Field | Meaning |
|---|---|
| `range`, `tz` | the canonical range (`1y` comes back as `365d`) and the zone used |
| `from`, `to` | the first and last day of the range (`YYYY-MM-DD`, in `tz`); for `all`, `from` is the first active day |
| `totals` | the range's sessions, messages (= `user_messages` + `assistant_messages`), tokens by kind (`total` is the sum), active days. `first_activity` / `last_activity` (RFC 3339, in `tz`) are omitted when nothing is counted |
| `streaks` | all-time, independent of the range: `current`, `longest` and the longest run's first and last day (omitted while there is none) |
| `daily` | one row per day from `from` to `to`, zero days included |
| `calendar` | always the last 378 days (54 weeks, enough for a 53-week grid with either week start), totals only; `tokens` is the day's total |
| `top_projects`, `top_models` | at most 10 each, by total tokens, then messages, then name. Only models carry `cost_usd` |
| `accounts` | every account with activity in the range, same order; `unattributed` for messages without a known owner. Names only, never account uuids |
| `cost_estimate` | the API-equivalent estimate at list prices: `usd`, the price table's date and the caveat that must be shown with it |
| `unpriced` | models without a price, counted as $0 (empty array when none) |
| `scanned_files`, `scan_ms`, `cache_hit_ratio` | describe the scan the answer came from: transcripts seen, how long that scan took, the share of files reused unchanged from the cache. A cached answer reports that earlier scan |

The request never waits for a scan once the agent has one: it re-aggregates the index in memory (a millisecond job) and, when that index is older than 60 seconds, starts a background rescan for the next request. Only the very first request after the agent starts waits for the first scan (which reads the cache in `~/.cwm/cache/stats.json`). A different `range` or `tz` never triggers a rescan.

`/api/debug` contains no stats data.

### `GET /api/settings`

*v0.8* (D95). What the Settings tab shows. Paths carry `~`; never a credential value.

```json
{
  "mode": "capture",
  "needs_migration": false,
  "root": "~/.claude",
  "live": { "mode": "capture", "default": true, "root": "~/.claude", "config_dir": "~/.claude",
            "claude_json": "~/.claude.json", "credentials": "~/.claude/.credentials.json" },
  "keys": [ { "key": "sync.settings", "kind": "bool", "default": "true", "value": "true", "group": "sync",
              "help": "off: each machine keeps its own settings.json (cwm still adds its hooks)" } ],
  "hash": "…"
}
```

`keys` has one row per `cwm config` key (`kind` `bool`, `enum` with `choices`, or `list`); `na: true` marks a key with no effect in the current mode (`features.path_mirror` in isolated mode). `hash` fingerprints `config.toml`, like the `settings` field of the [event snapshot](#live-events-sse). `needs_migration` is `true` for a config from before v0.8.

### `GET /api/migrate`

*v0.8.* The state of the dashboard's migration job (one at a time):

```json
{ "mode": "isolated", "needs_migration": false, "running": false, "to": "isolated",
  "lines": ["backup: ~/.cwm/backups/migrate-20261125T100000Z (…)", "…"],
  "record": { "id": "migrate-20261125T100000Z", "…": "…" },
  "started": "2026-11-25T10:00:00Z", "finished": "2026-11-25T10:00:04Z" }
```

`lines` are the progress lines (`~` paths), `record` the entry written to `~/.cwm/state/migrations.json` (it names the rollback id), `error` is set when the run failed.

### `GET /api/conflicts`

*v0.8.* Same data as `cwm conflicts --json`: `{ "conflicts": [ { "path": "CLAUDE.md", "copies": [ … ] } ] }`. Resolve one with [`POST /api/conflicts/resolve`](#post-apiconflictsresolve).

## Action endpoints

All action endpoints are `POST` (except *v0.8* `PUT /api/settings`) with `Content-Type: application/json`, need auth **and** `X-CWM-CSRF`, and accept a single JSON object (≤ 16 KiB, unknown fields rejected). Launch actions open a real terminal window on the machine running the agent (D27).

**Launch result** (account add, resume):

```json
{ "launched": true, "command": "cwm open alpha new --resume 3f2c81a4-…" }
```

*v0.6.1:* when `claude` was found outside `PATH`, the result also has `"claudePath"` and `"pathHint"` (the command that puts its folder on `PATH`). The terminal actually runs `cwm --hold-on-error …`, so a failure stays readable until Enter; `command` is shown without that flag.

**Claude Code missing** (*v0.6.1*, account add and resume): before opening a window the agent resolves `claude` again (uncached). If it can't be found the response is **424** `{"error":"…","command":"<official install command>"}` and no window opens.

When no terminal can be opened (a headless machine with no `DISPLAY`/`WAYLAND_DISPLAY`, or no terminal found), the response is **501** `{"error":"no terminal found","command":"…"}`. Another launch failure is **500** with the same `command` field.

### `POST /api/init`

Runs the same code as `cwm init` in-process: plain, non-interactive, no migration, no account login. Safe to repeat.

Request: `{}`

```json
{ "initialized": true, "checks": [ { "name": "workspace", "status": "ok", "detail": "…" } ] }
```

`checks` are the doctor checks run right afterwards. `200`, `400` (body), `500`.

### `POST /api/accounts`

Opens a terminal running `cwm account add <name>`. The Claude login happens there, and the page polls `/api/state` to see the result.

Request: `{ "name": "work" }`

| Rule | Failure |
|---|---|
| `name` matches `^[a-z0-9][a-z0-9-]{0,31}$` and is not all digits | `400` |
| account does not exist yet | `409` |

Responses: `200` launch result, `400`, `409`, `424` (+ install `command`, v0.6.1), `500` (config error or launch failure + `command`), `501` (+ `command`).

### `POST /api/accounts/add`

*v0.6.2.* Creates an account and starts its login, the dashboard's **Add account** on the Accounts tab.

Request: `{ "name": "work" }`

Checks run in this order:

| Rule | Failure |
|---|---|
| `name` is not empty, at most 32 characters, contains no `/` or `\` | `400` |
| not a cwm command name or a `cwm account` action (`add`, `list`, `use`, `remove`, `rm`, `login`) | `400` |
| matches `^[a-z0-9][a-z0-9_-]*$` and is not all digits | `400` |
| no account with that name yet | `409` (the message names `cwm account login <name>`) |
| the workspace is initialised | `409` |
| Claude Code can be found and verifies | `424` + install `command`; **nothing is created** |

Then the account is created (private folder `accounts/<name>/`, entry in `config.toml`; the first account becomes the default), its login state is set to `in_progress`, and a terminal opens running `cwm account login <name>`.

```json
{ "launched": true, "command": "cwm account login work", "account": "work", "login_status": "in_progress" }
```

plus `claudePath` / `pathHint` when claude is off `PATH`. When no terminal can be opened: **`501`** `{"error":"no terminal found","command":"cwm account login work"}`, the exact command to paste; the account exists with `login_status: "never"` and running the command moves it on. Another launch failure: `500` + `command`, state `failed`.

### `POST /api/accounts/login`

*v0.6.2.* Re-runs the login of an existing account in a fresh terminal: after a failure, a closed window, or to change the login behind the name.

Request: `{ "name": "work" }`. Responses: `200` (same body as add), `404` unknown account, `409` a login for it is still running (its `cwm` process is alive), `424`, `500`, `501` (+ `command`).

### `POST /api/accounts/set-default`

*v0.6.2.* Request: `{ "name": "work" }`. *v0.8:* the save-back-then-swap switch of `cwm account use`. Response `{ "default": "work", "saved_back": true, "warning": "open sessions keep using main until restarted (1 claude process(es) running)", "running": 1 }`; `warning` is `""` when no claude process was found. `404` unknown account, `409` the switch was refused (for example the account has no saved login).

### `POST /api/accounts/run`

*v0.8.* Request: `{ "name": "work" }`. Opens a terminal with `cwm run --account <name>` (the default account: `cwm run`). Launch result, `404` unknown account, `424`/`500`/`501` as for every launch.

### `POST /api/accounts/remove`

*v0.6.2.* The same code as `cwm account remove [--delete-dir]`. The v0.8 dashboard always sends `also_delete_config_dir: true`.

Request: `{ "name": "lab", "also_delete_config_dir": false }`

1. The account folder is backed up to `backups/<timestamp>-account-<name>/`; a failed backup aborts with nothing removed.
2. The account leaves `config.toml`. When it was the default, the first remaining account becomes the default first, through the save-back-then-swap switch (*v0.8*).
3. With `also_delete_config_dir: true`, `accounts/<name>/` (its vault entry and login-only dir) is deleted (only folders inside `~/.cwm/accounts`; an imported folder elsewhere is kept). Shared workspace data is never touched.
4. Its login-state file is removed.

```json
{ "removed": "lab", "backup": "/home/<you>/.cwm/backups/20261119T080000Z-account-lab", "deleted_config_dir": false, "default": "main" }
```

`404` unknown account, `409` it is the **last** account (or its login is still running): nothing is touched.

### `PUT /api/settings`

*v0.8* (D84, D95). Auth and CSRF like every action. Request: `{ "key": "features.autostart", "value": "off", "dry_run": false }`, one key at a time, the same code path and side effects as `cwm config set` (`.stignore` regeneration, service install/uninstall, Syncthing changes, hook merge).

```json
{ "key": "features.autostart", "value": "false", "saved": true, "notes": ["…what changed…"], "hash": "…" }
```

With `dry_run: true` nothing is saved: `saved` is `false` and `notes` say what would change (the Settings tab shows this before applying `features.autostart`, `features.open_dashboard_at_login` and `features.private_sync`). `400` invalid value, `404` unknown key, **`409` for `mode`**: a mode change moves data and goes through `/api/migrate/preview` and `/api/migrate/apply`. `500` when the value was saved but applying it failed (the message says so).

### `POST /api/migrate/preview`

*v0.8.* Request: `{ "to": "capture" | "isolated" }`. The dry-run plan of `cwm migrate --dry-run --to <to>` with `~` paths: sources, session counts, backup size, `counts` per action, conflicts and up to a capped number of per-file actions (`truncated` says how many more). Nothing changes. `400` invalid target.

### `POST /api/migrate/apply`

*v0.8.* Request: `{ "to": "capture" | "isolated" }`. Starts the migration in the background and answers **`202`** `{ "started": true, "to": "isolated" }`; follow it with [`GET /api/migrate`](#get-apimigrate). `400` invalid target, `409` a migration is already running. *v0.8.3:* the agent's upkeep is paused while it runs; `409` also when `cwm migrate` holds the pause.

### `POST /api/doctor/fix`

*v0.9.0* (D110). Runs what `cwm doctor --fix` does, for the named checks only. It never runs a command or text from the client. The dashboard's **Run** buttons on Health and Home use it.

Request: `{ "checks": ["vault"] }`. Gates are the same as [`/api/migrate/apply`](#post-apimigrateapply): auth, the `X-CWM-CSRF` header, a JSON body, and one action at a time.

| Rule | Failure |
|---|---|
| every name is on the allow-list: `stignore`, `mcp-bridge`, `cwm-hooks`, `settings`, `vault` (one unknown name rejects the request, nothing runs) | `400` |
| at least 1 and at most 16 names | `400` |
| auth (cookie or Bearer) | `401` |
| `X-CWM-CSRF` header | `403` |
| the agent's upkeep is not paused (a migration holds it) | `409` (apply only) |

**`?dry_run=1`** returns the plan and changes nothing (no event either):

```json
{ "dry_run": true,
  "results": [ { "name": "vault", "status": "planned", "detail": "would save the live login into the default account's vault entry, or put the saved login live when there is none" },
               { "name": "cwm-hooks", "status": "skipped", "detail": "features.hooks is off, so the fix pass leaves settings.json alone; …" } ] }
```

Each result is `planned` or `skipped` with the reason: a pre-v0.8 config waits for its migration (only `vault` can run), `features.hooks` is off (`cwm-hooks`, `settings`), or there is no default account (`vault`).

**Apply** (no `dry_run`) runs the same pass as the CLI: one maintenance tick, then the vault save and install. It runs under the agent's tick lock, so it never overlaps the minute tick.

```json
{ "dry_run": false,
  "results": [ { "name": "vault", "status": "ok", "detail": "fixed" } ],
  "checks": [ { "name": "workspace", "status": "ok", "detail": "…" }, … ] }
```

Each check comes back `ok`, `failed` with the fresh doctor detail, or `skipped`. `checks` is the full fresh [`/api/doctor`](#get-apidoctor) list, so a page can update its badge at once. An apply also bumps the snapshot's `doctor` counter, so every open page gets a `doctor` change on [`/api/events`](#live-events-sse). `200` on success, `400`, `401`, `403`, `409` as above.

### `POST /api/agent/pause`

*v0.8.3.* Request: `{ "holder": "cli-4242", "why": "cwm migrate", "seconds": 120 }`. Pauses the agent's upkeep tick (path mirror, MCP bridge, conflict watcher, `.stignore`) for a lease of `seconds` (default 120, at most 600) and answers `200` `{ "paused": true, "seconds": 120 }` once no tick is running. The same holder renews the lease by posting again; `cwm migrate` and `cwm migrate rollback` do so every 30 s. `400` without a holder; `409` while another holder (the dashboard's own migration) has it. It does not wait for the action lock, so it answers at once during a dashboard migration.

### `POST /api/agent/resume`

*v0.8.3.* Request: `{ "holder": "cli-4242" }`. Ends that holder's pause (a no-op for any other holder). `200` `{ "paused": false }`.

### `POST /api/conflicts/resolve`

*v0.8.* Request: `{ "path": "CLAUDE.md", "choice": "current" | "merge" | "<copy name>" }`. Same as `cwm conflicts resolve`; the losing version goes to the backups. Response `{ "path", "choice", "backup" }` (`~` path). `400` missing fields or an unknown choice.

### `POST /api/sessions/resume`

Opens a terminal running the D20 passthrough `cwm open <project> new --resume <id>`, the same as `cwm sessions --pick N`, so clone-on-demand and name pinning apply. The session is looked up, never trusted from input.

Request: `{ "project": "alpha", "id": "3f2c81a4-…" }`

| Rule | Failure |
|---|---|
| `project` matches `^[A-Za-z0-9_][A-Za-z0-9._-]{0,99}$` and is not a reserved cwm command name | `400` |
| `id` matches `^[A-Za-z0-9][A-Za-z0-9-]{0,127}$` | `400` |
| workspace exists | `409` |
| project is in `repos.tsv` | `404` (open it once with `cwm open <project>`) |
| session is a discovered session of that project | `404` |

Responses: `200` launch result, `400`, `404`, `409`, `424` (+ install `command`, v0.6.1), `500`, `501` (+ `command`).

*v0.8, capture mode (with `features.path_mirror` on):* `project` is the session's path-derived `projects/` folder (`^[A-Za-z0-9_-][A-Za-z0-9._-]{0,254}$`, no `..`) instead of a manifest name, the `repos.tsv` rule does not apply, and the terminal runs `cwm sessions resume <id>`, which finds or clones the local repo and mirrors the session first ([Sessions & Resume](Sessions-and-Resume)). The folder never reaches the argv.

### `POST /api/pair`

Runs the same pairing code as `cwm pair <id> [name]` in-process (no terminal).

Request: `{ "deviceID": "ABCDEFG…", "name": "laptop" }`. `name` is optional.

| Rule | Failure |
|---|---|
| `deviceID` is 52–60 base32 characters (`A–Z`, `2–7`), **no dashes** (the dashboard strips dashes and spaces before sending) | `400` |
| `name`, if given, matches `^[A-Za-z0-9][A-Za-z0-9 ._-]{0,63}$` | `400` |
| workspace exists | `409` |
| Syncthing configured and reachable | `503` |
| `deviceID` is not this device's own ID | `400` |
| Syncthing accepted the changes | `502` |

```json
{ "deviceID": "<this device>", "peerID": "ABCDEFG…", "peerName": "laptop",
  "changed": true, "addedDevice": true, "sharedFolder": true }
```

`changed` is `false` when everything was already in place. Pairing is idempotent. Data flows once both devices have paired with each other.

## Live events (SSE)

### `GET /api/events`

Server-Sent Events (`Content-Type: text/event-stream`, `X-Accel-Buffering: no`). Auth required, no CSRF. `HEAD` returns the headers only (the dashboard uses this to detect SSE support, D45).

```
retry: 3000

event: hello
data: {"snapshot":{…},"agent":{…}}

event: heartbeat
data: {"time":"2026-11-18T09:00:00Z"}

event: state
data: {"changed":["sessions"],"snapshot":{…}}
```

| Event | When | Data |
|---|---|---|
| `hello` | on connect | `{ "snapshot": Snapshot, "agent": Agent info }` |
| `heartbeat` | immediately, then every 15 s | `{ "time": RFC 3339 }` |
| `state` | a 5-second poll sees a different snapshot | `{ "changed": [...], "snapshot": Snapshot }` |
| `unauthorized` | the token was rotated; the stream then ends | `{ "error": "token rotated — sign in again" }` |

**Snapshot** is cheap by design: one config read and one projects-directory scan, with no network or git. It is cached server-wide.

```json
{ "initialized": true, "accounts": ["main", "work"], "logins": ["main=done", "work=in_progress"],
  "projects": 3, "sessions": 57, "newestSession": "2026-11-18T08:59:12Z", "stats": "190/3712405/1795186600000", "settings": "…", "doctor": 1 }
```

`logins` (*v0.6.2*) is `name=login_status` per account, so a login finishing in its terminal reaches every open dashboard as an `accounts` change. `stats` (*v0.7.1*) is an opaque fingerprint of the stats engine's all-time totals (messages, tokens, last activity), read from its cached index: building the snapshot never scans, it only nudges the 60-second background refresh. It is omitted until the first scan has finished. Compare it for equality only. `settings` (*v0.8*) fingerprints `config.toml`, so a change made with `cwm config set` or in another tab reaches every open page. `doctor` (*v0.9.0*) counts the fixes run with [`POST /api/doctor/fix`](#post-apidoctorfix); it is omitted while zero. `changed` lists the sections that differ, in this order: `initialized`, `accounts`, `projects`, `sessions`, `stats`, `settings`, `doctor`; on `"stats"` the dashboard refetches [`/api/stats`](#get-apistats), on `"settings"` [`/api/settings`](#get-apisettings), on `"doctor"` [`/api/doctor`](#get-apidoctor) (Health and Home). `newestSession` is omitted when there are none. Streams end when the client disconnects, the agent shuts down, or the token is rotated.

## curl examples

Read the token and port from `server.toml` without echoing them:

```sh
CWM=${CWM_HOME:-$HOME/.cwm}
TOKEN=$(sed -n 's/^token *= *"\([0-9a-f]*\)".*/\1/p' "$CWM/server.toml")
PORT=$(sed -n 's/^port *= *\([0-9]*\).*/\1/p' "$CWM/server.toml")
BASE="http://127.0.0.1:${PORT:-47800}"
```

```sh
# liveness (no token)
curl -s "$BASE/healthz"

# read endpoints
curl -s -H "Authorization: Bearer $TOKEN" "$BASE/api/agent"
curl -s -H "Authorization: Bearer $TOKEN" "$BASE/api/sessions?project=alpha&limit=10"
curl -s -H "Authorization: Bearer $TOKEN" "$BASE/api/doctor"
curl -s -H "Authorization: Bearer $TOKEN" "$BASE/api/claude"     # v0.6.1
curl -s -H "Authorization: Bearer $TOKEN" "$BASE/api/debug"      # v0.6.1, plain text
curl -s -H "Authorization: Bearer $TOKEN" "$BASE/api/stats?range=7d&tz=UTC"   # v0.7.1

# an action: Bearer + CSRF header + JSON content type
curl -s -X POST "$BASE/api/pair" \
  -H "Authorization: Bearer $TOKEN" \
  -H "X-CWM-CSRF: $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"deviceID":"ABCDEFG...","name":"laptop"}'

# v0.9.0: what would `cwm doctor --fix` do for the vault check? (changes nothing)
curl -s -X POST "$BASE/api/doctor/fix?dry_run=1" \
  -H "Authorization: Bearer $TOKEN" \
  -H "X-CWM-CSRF: $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"checks":["vault"]}'

# follow the live feed
curl -sN -H "Authorization: Bearer $TOKEN" "$BASE/api/events"
```

Keep the token out of shell history, logs and screenshots. Anyone who has it can drive your dashboard. If it leaks, run `cwm service rotate-token`.

---

**See also:** [Security-Model](Security-Model) · [Architecture](Architecture) · [Dashboard-Tour](Dashboard-Tour)
