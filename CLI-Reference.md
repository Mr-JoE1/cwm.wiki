Every `cwm` command and flag. The dashboard covers daily use; the CLI does
everything and is the interface for scripts. `cwm help <command>` prints the
usage line for any command.

**On this page:** [Synopsis](#synopsis) · [Global flags](#global-flags) · [Workspace](#workspace) · [Projects & sessions](#projects--sessions) · [Stats](#stats) · [Accounts](#accounts) · [MCP](#mcp) · [Sync](#sync) · [Dashboard & agent](#dashboard--agent) · [Settings & migration](#settings--migration) · [Health & info](#health--info) · [Hooks](#hooks) · [JSON output](#json-output) · [Environment variables](#environment-variables) · [Exit codes](#exit-codes) · [Reserved names](#reserved-names)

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
| [`run`](#cwm-run) | Start claude here as an account; others run in parallel (*v0.8*) |
| [`config`](#cwm-config) | Show and change settings (*v0.8*) |
| [`mode`](#cwm-mode) | Show or change the workspace mode (*v0.8*) |
| [`migrate`](#cwm-migrate) | Migrate a v0.7 layout or `~/.claude`; roll back (*v0.8*) |
| [`conflicts`](#cwm-conflicts) | List and resolve sync conflict copies (*v0.8*) |
| [`doctor`](#cwm-doctor) | Workspace health checks |
| [`debug`](#cwm-debug) | Redacted debug report for bug reports (*v0.6.1*) |
| [`version`](#cwm-version) | Version information |
| [`hook`](#cwm-hook) | Hook entry points (called by Claude Code) |
| `help [command]` | Help for cwm or a command |

`agent`, `dashboard` and `service` arrived with v0.6.0, `debug` with v0.6.1, `stats` with v0.7.1, `run`, `config`, `mode`, `migrate` and `conflicts` with v0.8. *v0.8:* `cwm <command> --help` works for every command.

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
`open`, `hook`, `mcp`, `run` (*v0.8*), and anything after `--`.

## Workspace

### `cwm init`

```text
cwm init [--migrate] [--account <name>] [--yes]
```

Creates `~/.cwm` (or `$CWM_HOME`): `accounts/` (the vault), `backups/`,
`state/`, `logs/` and `config.toml`. *v0.8:* it records **capture** mode and
makes `~/.claude` the workspace root, writing its `.stignore`. An existing
`~/.claude` is adopted in place (nothing moves) and its live login is saved in
the vault as the account `default`. A v0.7 layout is left alone until you run
[`cwm migrate`](#cwm-migrate). Safe to re-run; existing data is kept.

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
`CLAUDE_CODE_PROJECT_DIR_NAME=<repo>`. *v0.8:* the default account uses the
workspace root directly; in capture mode `CLAUDE_CONFIG_DIR` is **not** set,
exactly like a plain `claude` (so the pin is ignored there, D86). In isolated
mode `CLAUDE_CONFIG_DIR` is the workspace root. Another account
(`--account <name>`) runs from its login-only dir `~/.cwm/accounts/<name>`.
Before the launch cwm merges the workspace MCP servers into that account's
`.claude.json`; `--mcp-config` is passed only when that merge failed. Extra arguments go to `claude` verbatim, for example
`cwm open app new --resume <id>`. See [Sessions & Resume](Sessions-and-Resume).

### `cwm run`

```text
cwm run [--account <name>] [--with auto|cli|vscode|desktop] [-- claude args]
```

*v0.8.* Starts `claude` in the current directory as an account. The default
account uses the workspace directly; another account runs in parallel from
its login-only dir, sharing every session, memory and setting. Arguments
after `--` go to `claude` verbatim. Every run re-checks the login-only dir's
links first. See [Accounts → Run two accounts at once](Accounts#run-two-accounts-at-once).
*v0.9.1:* `--with` overrides `launch.claude` for this run.

```sh
cwm run --account work
cwm run --account work -- -p "summarise this repo"
```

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
cwm sessions resume <id> [--with auto|cli|vscode|desktop] [--dry-run] [--json]
cwm sessions mirror [--json]
```

Every session in the workspace, newest first, read straight from the session
files. *v0.8:* each session id is listed once, even when copies of it exist
under several project folders (from other devices); the JSON adds `copies`
(how many) and `devices` (the hosts that recorded it). Columns: `N`, `project`, `id`, `first prompt`, `msgs`, `branch`,
`modified`.

| Flag | Meaning |
|---|---|
| `project` | Only this project |
| `--pick` | Print the table and ask which row to resume |
| `--pick N` | Resume row N directly |
| `--limit K` | At most K rows |
| `--json` | JSON Lines: one `{"project","id","firstPrompt","summary","messages","branch","modified"}` object per line, plus `copies` and `devices` (*v0.8*) |

**`cwm sessions resume <id|prefix>`** (*v0.8*) resumes a session from any
device. In capture mode it finds this machine's clone of the session's repo
(same git remote; clones on demand like `cwm open`), copies or extends the
session under the project folder Claude Code uses for that path (rewriting
`cwd`), then starts `claude --resume <id>` in the clone. `--dry-run` prints
the plan; `--json` prints it as JSON. In isolated mode, or with
`features.path_mirror` off, it is `cwm open <project> new --resume <id>`.

**`cwm sessions mirror`** (*v0.8*) runs one mirroring pass now (the agent
does the same on its tick). See [Sessions & Resume](Sessions-and-Resume).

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
cwm account quota [name] [--json] [--force]
```

| Subcommand | What it does |
|---|---|
| `add` | Creates `accounts/<name>/` (its vault entry), runs `claude auth login` into it, registers it. Never logs the default out. The first account becomes the default; if the machine had no live login, its login becomes the live one (*v0.8*) |
| `list` | Name, email, plan, default, last login. JSON: array of `{"name","email","plan","default","last_login"}`, identity fields only |
| `login` | *v0.6.2.* Runs `claude auth login` again for an existing account and refreshes its identity. For the default account the new login also becomes the live one (*v0.8*, old files backed up) |
| `use` | *v0.8: save back, then swap.* Saves the live login into the current default's vault entry, backs up the live files to `backups/<time>-switch-<old>-to-<new>/`, writes the new account's credentials into the live location and merges its identity keys into the live `.claude.json` (other keys untouched). Warns when a claude process is running: open sessions keep the old login until restarted |
| `quota` | *v0.9.4+ (release pending).* Shows plan usage per account (5-hour, weekly, per-model, extra usage), or for one `name`. Checks `api.anthropic.com` with each account's own login, only when you run it (unless `features.quota_check = auto`); never refreshes a login; nothing is synced. `--json` prints the data; `--force` skips the short cache. With `features.quota_check = off` it prints a message instead. See [Accounts → Quota](Accounts#quota-v094) |
| `remove` | Backs the account folder up to `backups/`, then unregisters it. Asks first; `--yes` is required when not interactive. The folder stays on disk unless `--delete-config` (*v0.7.1*; `--delete-dir` since *v0.6.2* is the same flag) is given, or, in an interactive terminal without `--yes`, you answer `y` to a second prompt, *also delete its config folder …? [y/N]* (*v0.7.1*). Only folders inside the cwm home (`accounts/<name>`) are ever deleted: an imported folder elsewhere is kept and the command says so. The last account is refused. Removing the default first makes the first remaining account the default with the same save-back-then-swap as `use` (*v0.8*). Shared workspace data is never touched. |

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

Manages `mcp.json` in the workspace root. *v0.8:* the agent and every cwm
launch merge it into every live `.claude.json` (the default account's and
each login-only dir's), so the servers work in plain `claude` too.
Adding an existing name replaces it.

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
cwm pair [--start] <device-id> [name] [--address tcp://host:22000]...
                                        pair with another device
```

Sets up the `cwm-workspace` Syncthing folder (send-receive, staggered 30-day
versioning) on the workspace root of the mode and shares it with the peer.
`--address` (*v0.8*, repeatable) gives the peer static addresses, needed with
`features.private_sync` on for devices outside the LAN. Both devices must pair with each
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

## Settings & migration

### `cwm config`

```text
cwm config list [--json] | get <key> | set <key> <value>
```

*v0.8.* Every setting: `mode`, `sync.<item>` (one per synced item),
`features.*` (`hooks`, `handoff_push`, `stats`, `autostart`,
`open_dashboard_at_login`, `private_sync`, `update_check`, `path_mirror`, `quota_check` (*v0.9.4+*: `manual`, `auto` or `off`; default `manual`)),
`display.hidden_tabs`, `display.default_tab`, `display.home_activity` (*v0.9*), `launch.claude` (*v0.9.1*: `auto`, `cli`, `vscode` or `desktop`; see [Sessions and Resume](Sessions-and-Resume#which-claude-opens-a-session-v091)) and `link_mode`. Bools take
`on`/`off`; lists are comma-separated. `set` runs the same side effects as the
dashboard's Settings tab (regenerating `.stignore`, installing or removing the
service, Syncthing changes); put the global `--dry-run` before `config` to see them first.
`cwm config set mode …` is `cwm mode set …`.

```sh
cwm config set sync.settings off
cwm --dry-run config set features.private_sync on   # global flags go first
cwm config get display.default_tab
```

### `cwm mode`

```text
cwm mode show [--json] | set capture|isolated [--dry-run] [--yes]
```

*v0.8.* `show` prints the mode and the resolved workspace root,
`.claude.json`, credentials and `CLAUDE_CONFIG_DIR`, with `~`. `set` runs a
migration to the other root: the plan first, then backup, apply, verify,
record. See [Capture vs. Isolated](Capture-vs-Isolated).

### `cwm migrate`

```text
cwm migrate [--dry-run] [--to capture|isolated] [--yes] [--json]
cwm migrate rollback [<id>] [--yes]
cwm migrate list [--json]
cwm migrate clean [--dry-run]
```

*v0.8.* Moves a v0.7.x layout, an existing `~/.claude` or the other mode's
root into the workspace root of the target mode: backup (sha256 manifest),
plan, apply, verify, record. Nothing is deleted; `rollback` restores the
backup byte for byte. *v0.8.3:* a running agent pauses its upkeep while files
move (an agent older than v0.8.3 must be stopped first: `cwm service stop`);
`clean` removes backups a failed run never finished, which are never
rollback targets. See [Migration](Migration).

### `cwm conflicts`

```text
cwm conflicts [--json] | resolve <file> current|merge|<copy>
```

*v0.8.* Lists Syncthing conflict copies of synced text files (`CLAUDE.md`,
`settings.json`, …) and settles one: keep the `current` file, `merge` both
(text only), or take a named conflict copy. The losing version goes to
`~/.cwm/backups/`. `history.jsonl` copies are merged by the agent on its own.

## Health & info

### `cwm doctor`

```text
cwm doctor [--net] [--json] [--fix]
```

Local health checks with `ok:` / `warn:` / `FAIL:` lines and a summary. `--net`
adds an SSH probe to `git@github.com`. `--fix` (*v0.8*) first runs one agent
maintenance pass (`.stignore`, history merge, login-only dir links, MCP
bridge, hooks, session mirroring) and saves or restores the default
account's login between the vault and the live location; then it runs the
checks. The exit code is unchanged: `1` when a check fails. Every check is explained in
[Troubleshooting](Troubleshooting). From v0.6.1 the `claude-binary` check
names the exact `claude` file cwm uses and how it was found
(`$CWM_CLAUDE`, `config.toml claude_path`, `PATH`, or a well-known install
folder), with the command that puts its folder on `PATH` when it isn't.
*v0.8.1:* the `claude` check is the first line, and when only the copy bundled
with the Claude desktop app or the VS Code extension is found, a
`claude-bundled` warning (exit code 0) replaces `claude-binary` and gives the
standalone install command.

### `cwm debug`

```text
cwm debug [--copy] [--show-projects]
```

*v0.6.1.* Prints one plain-text report for bug reports, the same one the
dashboard's **report a bug** and **copy debug logs** buttons produce: cwm version and commit, OS,
Go version, the agent (pid, port, bind, uptime), `cwm service status`, where
cwm found `claude` and the `PATH` it searched, `config.toml` keys, workspace
and account names with counts, Syncthing status, `cwm doctor`, about 200 lines
of `~/.cwm/logs/`, and the agent's recent API errors. When an agent is running,
the report also shows the agent's own view of `claude` (its `PATH` can differ
from your shell's) and its error list.

The whole report is **redacted** before it is printed: tokens and anything
under a secret-looking key, 64-character hex strings, e-mail addresses, SSH
and other private keys, your home folder (shown as `~`) and your user name
inside paths and inside Claude Code's dash-encoded folder names. Session
folder names are shown as `<project-N>` (*v0.8.1*). Account folders and
`.credentials.json` are never read. Glance over it before you post it anyway.

| Flag | Meaning |
|---|---|
| `--copy` | Put the report on the clipboard instead of printing it: `clip.exe` (Windows), `pbcopy` (macOS), `wl-copy`, `xclip` or `xsel` (Linux, first one installed). If none works, the report is printed and the reason goes to stderr. Then paste it into the *Debug logs* field of the [bug form](https://github.com/Mr-JoE1/cwm/issues/new?template=bug_report.yml). |
| `--show-projects` | *v0.8.1.* Print session folder names as they are, for local use. By default each is `<project-N>`: the names are paths, with your user name and repo names in them. |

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

Called by Claude Code through cwm's entries in the workspace `settings.json`
(merged idempotently while `features.hooks` is on), not by hand.
`session-start` records the repo in `repos.tsv` and, *v0.8*, the session's
repo for cross-device resume; `session-end` runs the WIP push unless
`features.handoff_push` is off. Hooks always exit 0.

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
| `cwm config list --json` | array of settings (*v0.8*) |
| `cwm mode show --json` | the mode and resolved paths (*v0.8*) |
| `cwm migrate --dry-run --json` | the migration plan (*v0.8*) |
| `cwm conflicts --json` | conflict copies (*v0.8*) |
| `cwm doctor --json` | array of `{"name","status","detail","lines"?}`, status `ok`/`warn`/`fail`; exit code still 1 if any check fails |

## Environment variables

| Variable | Effect |
|---|---|
| `CWM_HOME` | cwm home folder (default `~/.cwm`) |
| `CWM_REPOS_ROOT` | Where repos are cloned (default `~/repos`) |
| `CWM_SYNCTHING_URL`, `CWM_SYNCTHING_API_KEY` | Point cwm at a non-default Syncthing endpoint |
| `CWM_SERVICE_DRYRUN=1` | `cwm service` prints plans only |
| `CWM_CLAUDE` | Use this `claude` executable; it must exist (*v0.6.1*) |
| `CWM_CLAUDE_NO_SEARCH=1` | Look for `claude` on `PATH` and in the explicit settings only, not in the usual install folders or the copies bundled with the desktop app and the VS Code extension (*v0.6.1*) |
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
init import open list wip doctor account mcp hook version help statusline gui pair devices sessions agent service dashboard debug stats config mode run conflicts migrate
```

`debug` is reserved from v0.6.1 and `stats` from v0.7.1: a repo named `debug`
or `stats` opens with `cwm open debug` / `cwm open stats`. `config`, `mode`,
`run`, `conflicts` and `migrate` are reserved from v0.8.

## Legacy: the v0.1 bash kit

The repository still contains the v0.1 bash kit (`bin/`, `hooks/`,
`templates/`, `bootstrap.sh`, `bootstrap.ps1`, with `~/.claude-me` as the
workspace and `cl` as an alias). It is kept working as a fallback and will be
removed in v1.0. Move to the Go binary with `cwm init --migrate`.

---

**See also:** [Sessions & Resume](Sessions-and-Resume) · [Accounts](Accounts) · [Troubleshooting](Troubleshooting) · [Local API Reference](Local-API-Reference)
