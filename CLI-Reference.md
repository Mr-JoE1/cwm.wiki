Every `cwm` command and flag. The dashboard covers daily use; the CLI does
everything and is the interface for scripts. `cwm help <command>` prints the
usage line for any command.

**On this page:** [Synopsis](#synopsis) · [Global flags](#global-flags) · [Workspace](#workspace) · [Projects & sessions](#projects--sessions) · [Stats](#stats) · [Accounts](#accounts) · [MCP](#mcp) · [Sync](#sync) · [Dashboard & agent](#dashboard--agent) · [Health & info](#health--info) · [Hooks](#hooks) · [JSON output](#json-output) · [Environment variables](#environment-variables) · [Exit codes](#exit-codes) · [Reserved names](#reserved-names)

## Synopsis

```text
cwm <command> [flags]
cwm <repo> [new|last] [claude args...]      open a repo (clone on demand)
```

| Command | Summary |
|---|---|
| `cwm <repo> [new\|last]` | Short form of `cwm open` |
| [`open`](#cwm-open) | Open a repo (clone on demand) and launch Claude Code |
| [`init`](#cwm-init) | Create the workspace skeleton |
| [`import`](#cwm-import) | Import an existing Claude config folder or ccam profiles |
| [`list`](#cwm-list) | Workspace projects with session counts |
| [`sessions`](#cwm-sessions) | List and resume workspace sessions |
| [`wip`](#cwm-wip) | WIP push, sync branches, dirty repos |
| [`stats`](#cwm-stats) | Usage stats from the local transcripts (*v0.7.1*) |
| [`account`](#cwm-account) | Add, list, switch and remove Claude accounts |
| [`mcp`](#cwm-mcp) | Manage the workspace `mcp.json` |
| [`pair`](#cwm-pair) | Pair this workspace with another device |
| [`devices`](#cwm-devices) | Paired devices and their sync health |
| [`dashboard`](#cwm-dashboard) | Open the dashboard, starting the agent if needed |
| [`agent`](#cwm-agent) | Run the always-on dashboard agent |
| [`gui`](#cwm-gui) | Run the agent in the foreground and open it |
| [`service`](#cwm-service) | Autostart at login (per user, no admin) |
| [`doctor`](#cwm-doctor) | Workspace health checks |
| [`debug`](#cwm-debug) | Redacted debug report for bug reports (*v0.6.1*) |
| [`version`](#cwm-version) | Version information |
| [`hook`](#cwm-hook) | Hook entry points (called by Claude Code) |
| `help [command]` | Help for cwm or a command |

`agent`, `dashboard` and `service` arrived with v0.6.0, `debug` with v0.6.1, `stats` with v0.7.1.

## Global flags

Global flags go **before** the command (`cwm --account work open app`).

| Flag | Meaning |
|---|---|
| `--account <name>` | Use this account for this invocation instead of the default |
| `--dry-run` | Mutating commands print their plan and change nothing |
| `--hold-on-error` | If the command fails, wait for Enter before exiting, so a terminal window opened by the dashboard stays readable (*v0.6.1*; the dashboard adds it to every launch, same as `CWM_HOLD_ON_ERROR=1`) |
| `-v`, `--version` | Print the version |
| `-h`, `--help` | Help |

Single-dash long flags such as `-port 47800` are accepted too, except where the
arguments belong to Claude Code or another program: the direct-launch form,
`open`, `hook`, `mcp`, and anything after `--`.

## Workspace

### `cwm init`

```text
cwm init [--migrate] [--account <name>] [--yes]
```

Creates `~/.cwm` (or `$CWM_HOME`): `workspace/` with its items and `.stignore`,
`accounts/`, `launch/`, `backups/`, `state/`, `logs/` and `config.toml`. Safe to
re-run; existing data is kept.

| Flag | Meaning |
|---|---|
| `--account <name>` | Also add this account right away (runs `claude auth login`) |
| `--migrate` | Import a v0.1 bash-kit workspace from `~/.claude-me` (login becomes account `main`) |
| `--yes` | Skip the migration confirmation (only valid with `--migrate`) |

### `cwm import`

```text
cwm import [--from <dir>] [--ccam] [--account <name>] [--yes]
```

Copies an existing Claude config folder (default `~/.claude`) into the
workspace and registers its login as an account (default name `imported`).
`--ccam` imports every ccam profile as an account plus the shared group items.
Sources are never modified; a receipt goes to `~/.cwm/backups/`. `--from` and
`--ccam` are mutually exclusive, and `--account` isn't valid with `--ccam`.
Needs `cwm init` first. See [Accounts](Accounts#import-an-existing-setup).

## Projects & sessions

### `cwm open`

```text
cwm open <repo> [new|last] [claude args...]
cwm <repo> [new|last] [claude args...]
```

| Mode | Launches |
|---|---|
| *(none)* | `claude --resume` (the session picker) |
| `new` | a fresh session |
| `last` | `claude --continue` (most recent session) |

Looks for `~/repos/<repo>` (`$CWM_REPOS_ROOT`), clones it from `repos.tsv` if
missing, prints sync hints for `sync/*` branches, then starts `claude` with
`CLAUDE_CONFIG_DIR` set to the account's launch folder,
`CLAUDE_CODE_PROJECT_DIR_NAME=<repo>`, and `--mcp-config` when MCP servers are
configured. Extra arguments go to `claude` verbatim, for example
`cwm open app new --resume <id>`. See [Sessions & Resume](Sessions-and-Resume).

### `cwm list`

```text
cwm list [--json]
```

Workspace projects (session folders) with session counts and last change.
JSON: an array of `{"name", "sessions", "modified"}` (`modified` omitted for
projects without sessions).

### `cwm sessions`

```text
cwm sessions [project] [--pick [N]] [--limit K] [--json]
```

Every session in the workspace, newest first, read straight from the session
files. Columns: `N`, `project`, `id`, `first prompt`, `msgs`, `branch`,
`modified`.

| Flag | Meaning |
|---|---|
| `project` | Only this project |
| `--pick` | Print the table and ask which row to resume |
| `--pick N` | Resume row N directly |
| `--limit K` | At most K rows |
| `--json` | JSON Lines: one `{"project","id","firstPrompt","summary","messages","branch","modified"}` object per line |

### `cwm wip`

```text
cwm wip                 push uncommitted work in the current repo to sync/<host> now
cwm wip status          list origin's sync/* branches and their commits ahead of HEAD
cwm wip dirty [--json]  local repos with uncommitted changes
```

`cwm wip` does what the session-end hook does: commit everything on the current
branch as `wip: <host> <time>` and push it, without force, to `sync/<host>`. It
never fails; problems are logged to `~/.cwm/logs/wip.log`. `wip dirty` scans
clones under the repos root only. JSON: an array of
`{"name","changed","lastCommit"}`.

## Stats

### `cwm stats`

```text
cwm stats [--range 7d|30d|90d|365d|all] [--tz ZONE] [--json]
```

*v0.7.1.* Sessions, messages (prompts + replies), tokens (input, output, cache
write, cache read), active days, current and longest streak, top projects,
top models, accounts, a 14-day bar column and the estimated API-equivalent
cost, computed from the session transcripts in the workspace. Nothing is
fetched or sent.

| Flag | Meaning |
|---|---|
| `--range R` | `7d`, `30d` (default), `90d`, `365d` or `all`; `1y` is an alias of `365d` |
| `--tz ZONE` | Count days in this IANA zone (default: the machine's local zone) |
| `--json` | Print exactly the [`GET /api/stats`](Local-API-Reference#get-apistats) body, same encoder; only `scanned_files`, `scan_ms` and `cache_hit_ratio` differ between runs |

```sh
cwm stats --range 7d
cwm stats --range all --tz UTC --json
```

An unknown range or zone is an error (exit 1). The table uses only characters
that have an ASCII fallback (`█` → `#`, `·` → `-`), so legacy consoles stay
readable. The cost is always labelled *"est., list prices — your plan may be
flat-rate"*. What is counted and how: [Statistics](Statistics).

## Accounts

### `cwm account`

```text
cwm account add <name>
cwm account login <name>
cwm account list [--json]
cwm account use <name>
cwm account remove <name> [--delete-config] [--yes]   (alias: rm; --delete-dir = --delete-config)
```

| Subcommand | What it does |
|---|---|
| `add` | Creates `accounts/<name>/`, runs `claude auth login` into it, registers it (first account becomes default) |
| `list` | Name, email, plan, default, last login. JSON: array of `{"name","email","plan","default","last_login"}`, identity fields only |
| `login` | *v0.6.2.* Runs `claude auth login` again for an existing account and refreshes its identity |
| `use` | Sets the default account |
| `remove` | Backs the account folder up to `backups/`, then unregisters it. Asks first; `--yes` is required when not interactive. The folder stays on disk unless `--delete-config` (*v0.7.1*; `--delete-dir` since *v0.6.2* is the same flag) is given, or, in an interactive terminal without `--yes`, you answer `y` to a second prompt, *also delete its config folder …? [y/N]* (*v0.7.1*). Only folders inside the cwm home (`accounts/<name>`, `launch/<name>`) are ever deleted: an imported folder elsewhere is kept and the command says so. The last account is refused; removing the default promotes the first remaining account (*v0.6.2*). |

`add` and `login` record the login state the dashboard shows in
`~/.cwm/state/account-login/<name>.json`. Names: `[a-z0-9][a-z0-9_-]{0,31}`,
not all digits, not a cwm command or `cwm account` action. See [Accounts](Accounts).

## MCP

### `cwm mcp`

```text
usage: cwm mcp add|list|remove

  add <name> [--env K=V]... -- <command> [args...]
                                      register a command (stdio) server in workspace/mcp.json
  add <name> --url <url> [--type http|sse] [--header 'K: V']...
                                      register a remote server (type defaults to http)
  list                                show configured servers
  remove <name>                       drop a server

  Other keys and fields in mcp.json are kept as they are.
```

Manages `workspace/mcp.json`, which is passed to every launch as
`--mcp-config`. Adding an existing name replaces it.

| Flag | Meaning |
|---|---|
| `--env K=V` | *v0.7.1.* An environment variable for a command server; repeatable |
| `--url <url>` | *v0.7.1.* A remote server at this `http://` or `https://` URL instead of a command |
| `--type http\|sse` | *v0.7.1.* The remote server's transport (default `http`); only with `--url` |
| `--header 'K: V'` | *v0.7.1.* An HTTP header for a remote server; repeatable; only with `--url` |

Give either `--url` or `-- <command>`, not both. `--env` applies to command
servers only, `--type` and `--header` to `--url` servers only. Since v0.7.1,
`add` and `remove` keep every other key and field in the file (written with
sorted keys and 2-space indent), and `list` shows a remote server's URL in the
*command / url* column. See [MCP Servers](MCP-Servers).

## Sync

### `cwm pair`

```text
cwm pair [--start]                      print this device's ID and pairing status
cwm pair [--start] <device-id> [name]   pair with another device
```

Sets up the `cwm-workspace` Syncthing folder (send-receive, staggered 30-day
versioning) and shares it with the peer. Both devices must pair with each
other. `--start` launches one detached `syncthing serve --no-browser` if none is
running. See [Device Sync](Device-Sync).

### `cwm devices`

```text
cwm devices [--json]
```

Paired devices: ID, name, connected, address, bytes in/out, completion. JSON:
an array of `{"id","name","connected","address","inBytes","outBytes","completion"}`.

## Dashboard & agent

### `cwm dashboard`

```text
cwm dashboard [--no-open] [--wait SECONDS]
```

Finds the running agent (or starts one in the background) and opens the
dashboard signed in. `--no-open` prints the sign-in link instead. `--wait`
waits up to that many seconds (0–600) for an agent to appear before starting one.

### `cwm agent`

```text
cwm agent [--bind ADDR] [--port N] [--open|--no-open] [--allow-host H]...
```

The always-on dashboard server, one per user. A second launch opens the browser
at the running agent and exits.

| Flag | Meaning |
|---|---|
| `--port N` | Use port N only (default: the saved port, then 47800–47809) |
| `--open` | Open the browser once the agent is up |
| `--no-open` | Never open a browser (also for the "already running" case) |
| `--bind ADDR` | Listen on ADDR instead of `127.0.0.1` (plain HTTP; use a TLS proxy) |
| `--allow-host H` | Also accept this `Host` header (`H` = `H:<port>`, `H:P` exact); repeatable |

### `cwm gui`

```text
cwm gui [--port N] [--no-open]
```

The agent in the foreground with the browser opened; Ctrl-C stops it. Refuses
`--bind`. Prints the sign-in link.

### `cwm service`

```text
cwm service install [--no-open]
cwm service install --open-only --url URL
cwm service uninstall | status | start | stop | rotate-token
```

Per-user autostart: systemd user unit + XDG autostart (Linux), a Task Scheduler
logon task (Windows), LaunchAgents (macOS). `--dry-run` or
`CWM_SERVICE_DRYRUN=1` prints the plan. See
[Auto-Start & Service](Auto-Start-and-Service).

## Health & info

### `cwm doctor`

```text
cwm doctor [--net] [--json]
```

Local health checks with `ok:` / `warn:` / `FAIL:` lines and a summary. `--net`
adds an SSH probe to `git@github.com`. Every check is explained in
[Troubleshooting](Troubleshooting). From v0.6.1 the `claude-binary` check
names the exact `claude` file cwm uses and how it was found
(`$CWM_CLAUDE`, `config.toml claude_path`, `PATH`, or a well-known install
folder), with the command that puts its folder on `PATH` when it isn't.

### `cwm debug`

```text
cwm debug [--copy]
```

*v0.6.1.* Prints one plain-text report for bug reports, the same one the
dashboard's **Copy debug logs** button produces: cwm version and commit, OS,
Go version, the agent (pid, port, bind, uptime), `cwm service status`, where
cwm found `claude` and the `PATH` it searched, `config.toml` keys, workspace
and account names with counts, Syncthing status, `cwm doctor`, about 200 lines
of `~/.cwm/logs/`, and the agent's recent API errors. When an agent is running,
the report also shows the agent's own view of `claude` (its `PATH` can differ
from your shell's) and its error list.

The whole report is **redacted** before it is printed: tokens and anything
under a secret-looking key, 64-character hex strings, e-mail addresses, SSH
and other private keys, your home folder (shown as `~`) and your user name
inside paths. Account folders and `.credentials.json` are never read. Read it
once before you post it anyway.

| Flag | Meaning |
|---|---|
| `--copy` | Put the report on the clipboard instead of printing it: `clip.exe` (Windows), `pbcopy` (macOS), `wl-copy`, `xclip` or `xsel` (Linux, first one installed). If none works, the report is printed and the reason goes to stderr. |

```sh
cwm debug --copy          # then paste into the bug report form
cwm debug > debug.txt     # or save it
```

### `cwm version`

```text
cwm version          # also: cwm -v, cwm --version
cwm 0.5.0 (linux/amd64, 1a2b3c4)
```

Builds from source print `dev` for version and commit.

## Hooks

### `cwm hook`

```text
cwm hook session-start | session-end
```

Called by Claude Code through the generated `settings.json` in each launch
folder, not by hand. `session-start` records the repo in `repos.tsv`;
`session-end` runs the WIP push. Hooks always exit 0.

## JSON output

Views share one data layer with the dashboard API, so the JSON matches the
`/api/*` bodies ([Local API Reference](Local-API-Reference)).

| Command | Output |
|---|---|
| `cwm list --json` | array of projects |
| `cwm sessions --json` | JSON Lines, one session per line |
| `cwm devices --json` | array of devices |
| `cwm wip dirty --json` | array of dirty repos |
| `cwm account list --json` | array of accounts (identity only) |
| `cwm stats --json` | one object, the `/api/stats` body (*v0.7.1*) |
| `cwm doctor --json` | array of `{"name","status","detail","lines"?}`, status `ok`/`warn`/`fail`; exit code still 1 if any check fails |

## Environment variables

| Variable | Effect |
|---|---|
| `CWM_HOME` | cwm home folder (default `~/.cwm`) |
| `CWM_REPOS_ROOT` | Where repos are cloned (default `~/repos`) |
| `CWM_SYNCTHING_URL`, `CWM_SYNCTHING_API_KEY` | Point cwm at a non-default Syncthing endpoint |
| `CWM_SERVICE_DRYRUN=1` | `cwm service` prints plans only |
| `CWM_CLAUDE` | Use this `claude` executable; it must exist (*v0.6.1*) |
| `CWM_CLAUDE_NO_SEARCH=1` | Look for `claude` on `PATH` and in the explicit settings only, not in the usual install folders (*v0.6.1*) |
| `CWM_GLYPHS=ascii\|unicode` | Force ASCII (`ok`, `[x]`, `!`) or Unicode (`✓`, `✗`, `⚠`) in cwm's output; default: ASCII on Windows consoles and pipes that aren't UTF-8 (*v0.6.1*) |
| `CWM_HOLD_ON_ERROR=1` | Same as `--hold-on-error` |
| `NO_COLOR`, `CWM_INSTALL_FANCY=1` | Installer colours off / terminal look forced ([Installation](Installation#what-you-will-see)) |
| `CWM_INSTALL_DIR`, `CWM_VERSION`, `CWM_NO_SERVICE`, `CWM_NO_OPEN`, `CWM_UNINSTALL` | Installer options ([Installation](Installation#installer-options)) |

## Exit codes

`0` on success, `1` on errors. `cwm doctor` exits `1` when at least one check
fails (warnings don't count). `cwm open` replaces itself with `claude` (or, on
Windows, exits with Claude Code's exit code).

## Reserved names

A repo can't be named after a cwm command:

```text
init import open list wip doctor account mcp hook version help statusline gui pair devices sessions agent service dashboard debug stats
```

`debug` is reserved from v0.6.1 and `stats` from v0.7.1: a repo named `debug`
or `stats` opens with `cwm open debug` / `cwm open stats`.

## Legacy: the v0.1 bash kit

The repository still contains the v0.1 bash kit (`bin/`, `hooks/`,
`templates/`, `bootstrap.sh`, `bootstrap.ps1`, with `~/.claude-me` as the
workspace and `cl` as an alias). It is kept working as a fallback and will be
removed in v1.0. Move to the Go binary with `cwm init --migrate`.

---

**See also:** [Sessions & Resume](Sessions-and-Resume) · [Accounts](Accounts) · [Troubleshooting](Troubleshooting) · [Local API Reference](Local-API-Reference)
