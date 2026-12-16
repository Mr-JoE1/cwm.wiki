In cwm an **account** is a Claude login and nothing else. *Since v0.8* there
are no per-account folders of data: sessions, history, memory, skills,
agents, commands, rules, output styles, scheduled tasks, plugins, MCP servers
and settings live in the one workspace and every account uses them.
Switching accounts swaps the login and changes nothing else.

## How accounts work

```text
~/.claude/                 the workspace (capture mode; isolated: ~/.cwm/workspace)
  .credentials.json        the LIVE login of the default account (macOS: the Keychain)
~/.claude.json             its identity keys (oauthAccount …) plus machine state
~/.cwm/accounts/<name>/    the vault entry of each account (this machine only):
  .credentials.json        its saved login
  .claude.json             its identity block; for a parallel run also its MCP servers
  projects → …, skills → … links to the workspace, created for a parallel run
```

- **The default account** is the login in the live location, the one plain
  `claude`, the IDE extensions, `cwm open` and the dashboard's Resume use. In
  capture mode cwm launches it with no `CLAUDE_CONFIG_DIR` at all.
- **The vault** (`~/.cwm/accounts/`) keeps a copy of every account's login.
  It sits outside the synced folder, so logins never leave the machine. Add
  the account on each device where you want to use it.
- **A second account at the same time** runs from its vault entry as a
  *login-only dir*: its own credentials and `.claude.json`, plus links to
  every shared workspace item (symlinks, or junctions on Windows), so its
  sessions land in the same `projects/` folder. See
  [Run two accounts at once](#run-two-accounts-at-once).

On macOS Claude Code keeps the login in the login Keychain, not in
`.credentials.json`; cwm reads and writes the same Keychain items with the
`security` tool. This path is **untested on Mac hardware** so far; please
[report](Reporting-Issues) what you see.

## Add an account

```sh
cwm account add work
```

This creates `~/.cwm/accounts/work/`, runs `claude auth login` with that folder
as the config folder, and registers the account in `~/.cwm/config.toml`.
**Adding an account never logs the default account out**: the live login is
not touched. The first account you add becomes the default; when the machine
had no Claude login yet, its login also becomes the live one (*v0.8*).

An existing Claude Code login is picked up by `cwm init` (the installer runs
it): it is saved in the vault as the account `default`.

Names: lowercase letters, digits, `-` and `_`, up to 32 characters, starting
with a letter or digit, and not all digits. Names that are cwm commands
(`doctor`, `list`, `debug`, …) or `cwm account` actions (`add`, `login`,
`use`, `remove`, `rm`) are refused (*v0.6.2*). Names like `main`, `work` or
`personal` work well.

In the dashboard, the **Accounts** tab (below) and the setup wizard's **Add
account** step do the same thing in a terminal window
([First-Time Setup](First-Time-Setup)).

## Log in again

```sh
cwm account login work
```

*v0.6.2.* Runs `claude auth login` again for an existing account, into its own
folder (recreated if it was deleted), and refreshes the e-mail and plan in
`config.toml`. For the default account the new login also becomes the live
one (*v0.8*; the replaced files are backed up in `~/.cwm/backups/`). Use it when a login failed or its window was closed, when the
login expired, or to put a different Claude login behind the same name.
`cwm account add` on a name that already exists points you here.

## The Accounts tab

*v0.6.2.* The dashboard's seventh tab (shortcut `7` since v0.9.0, `6` before; `~/cwm/accounts`) manages
accounts without a terminal of your own. *Since v0.7.2* it is a grid of cards.

<p align="center">
  <img alt="Accounts tab, dark theme: account cards in a grid, the default card with a default tag and an accent left border, each card with a ⋯ menu, and a dashed + add account card" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v072-accounts-dark-1440.png" width="100%">
</p>

- **One card per account**: name, status pill, the recorded e-mail and plan
  (*login*), the **last login** (when its credentials last changed) and the
  **last used** time (when it last ran in parallel, or *not launched yet*;
  the default account says it runs in the workspace root). The default
  account has a **default** tag and an accent border on the left.
- **running now** (*v0.8*) tags an account whose login a running Claude
  process uses. It is shown on Linux, where cwm can tell without extra
  rights; elsewhere the tag is simply absent.
- **Buttons**: the default card has **start claude**; every other logged-in
  card has **run in parallel** (opens a terminal with
  `cwm run --account <name>`) and **make default**.
- **make default** asks first: *"Plain claude, cwm open and Resume log in as
  “work” from now on. cwm saves “main”’s login first, so nothing is lost;
  sessions and settings are shared and stay."*, plus *"Claude is running now:
  open sessions keep using “main” until restarted"* when a Claude process is
  running (on Linux; elsewhere it says that any open session keeps the old
  login until restarted).
- **The ⋯ menu** holds **log in again** (just **log in** if it never logged
  in; hidden while a login runs) and **remove**. A failed login shows the
  reason and **retry login**.
- **+ add account**: the dashed card at the end of the grid. Type a name and
  press **add account**. cwm checks the name (same rules as the CLI), creates
  the account with status *no login yet*, and opens a terminal window running
  `cwm account login <name>`. If no terminal window can be opened (a headless
  server), the page shows the exact command with a **copy** button. If Claude
  Code itself is missing, nothing is created and the page shows the install
  command instead.
- When there is **no account yet** or the **default account has no recorded
  login**, a banner says so, with **Add your first account** or **Log in
  "<name>"**, and the **accounts** tab shows a `!` badge.

### The remove dialog

- It explains what happens: cwm stops using this login, and its vault entry
  is first copied to `~/.cwm/backups/`, so nothing is lost. Sessions and
  everything else in the workspace are not touched. For the default account
  it adds that the next remaining account becomes the default.
- *Since v0.8* the dashboard always deletes the account's vault entry
  (login-only dir) after the backup; there is no checkbox any more.
- **Type the account name** in the field to enable **remove account**.
- For the only account the dialog explains that cwm needs one account to
  start Claude Code, so it can't be removed: add another account first.

## Quota (v0.9.4+)

*v0.9.4, release pending.* See how much of each account's plan is used (5-hour,
weekly, per-model and extra-usage windows):

```sh
cwm account quota [name] [--json] [--force]
```

Or press **Check quota** / **Check all** on the Accounts tab. If the default
account is nearly out, cwm suggests another of your accounts.

- **Manual by default.** `features.quota_check` is `manual`, `auto` or `off`.
- **Your own login.** Each account is checked with its own login against
  `api.anthropic.com`, the same server Claude Code uses.
- **Nothing is synced.** Results are cached locally and are never part of the
  synced workspace.
- **Never refreshes tokens.** An expired login is reported, not renewed; log in
  again with `cwm account login <name>`.

## Login states

Each account shows one of four states. The `cwm` process that runs the login
reports them itself, so they are right even though the login happens in a
separate window. The dashboard agent adds what only it can see: a closed
window, or a timeout.

| State | Pill | Means | What to do |
|---|---|---|---|
| `never` | *no login yet* | The account exists but has never logged in on this machine | **log in** |
| `in_progress` | *login in progress* | A login window is open (the tab checks every 2 s) | Finish the login in that window |
| `done` | *logged in* | The login finished and cwm recorded the account's e-mail | Nothing |
| `failed` | *login failed* | `claude auth login` failed, its window was closed before it finished, the terminal never started it (90 s), or nobody finished it within 15 minutes. The card shows the reason | **retry login** |

The state lives in `~/.cwm/state/account-login/<name>.json` (private to your
user, never synced). An account that logged in with an older cwm counts as
`done` when its login is recorded in `config.toml`.

## List accounts

```sh
cwm account list
```

```text
#  name  email          plan  default*  last-login
1  main  <your email>   max   *         2026-11-18 09:12
2  work  <work email>   pro   -         2026-11-17 18:40
```

`last-login` is when the account's credentials file last changed, a simple
freshness signal. cwm doesn't show live usage numbers: the endpoint behind
them is undocumented, and cwm never makes up data. What it does show, since
v0.7.1, is how much each account has done according to your own transcripts:
see [Statistics → Accounts](Statistics#accounts).

*v0.7.1:* cwm reads the login identity (e-mail, account uuid, organization)
from the `oauthAccount` block of the account's `.claude.json` in both
spellings: Claude Code's own camelCase keys (`emailAddress`, `accountUuid`,
`organizationName`) and the snake_case ones older cwm versions expected.
Before, real `.claude.json` files yielded no account uuid, so activity could
not be tied to an account. The uuid is only used to attribute stats and is
never shown.

For scripts:

```sh
cwm account list --json
```

```json
[
  { "name": "main", "email": "<your email>", "plan": "max", "default": true, "last_login": "2026-11-18T09:12:00Z" }
]
```

The JSON (and the dashboard's `/api/accounts`) carries identity fields only:
never the account folder or any credential.

## Switch the default account

```sh
cwm account use work
```

*v0.8: save back, then swap.*

1. The **current** live login (credentials and the identity keys of the live
   `.claude.json`) is saved back into the current default's vault entry.
   Claude Code refreshes its tokens in place, so the live copy is the freshest.
2. The live files are backed up to
   `~/.cwm/backups/<timestamp>-switch-<old>-to-<new>/`.
3. `work`'s credentials go into the live location and its identity keys are
   merged into the live `.claude.json`. Every other key of `.claude.json`
   (projects, MCP servers, settings, caches) stays as it is.
4. If a Claude process is running, cwm warns: *"open sessions keep using main
   until restarted"*. Restart them to pick up the new login.

The identity keys are `oauthAccount` and the account-scoped caches next to it
(model access, organisation defaults and similar); the list was taken from
Claude Code's own `.claude.json` key names.

## Run two accounts at once

```sh
cwm run                          # claude here, as the default account
cwm run --account work           # claude here, as "work", beside the default
cwm run --account work -- -p "summarise this repo"   # arguments after -- go to claude
cwm --account work open myproject                    # cwm open as "work"
```

The default account always uses the workspace directly. Any other account
runs from its login-only dir, `~/.cwm/accounts/<name>/`, with
`CLAUDE_CONFIG_DIR` pointing there for that one process. The dir holds only
the login, its own `.claude.json` (cwm keeps its MCP servers equal to the
workspace's) and links to every shared item, so a session made as `work` is in
the same `projects/` folder and shows up in `cwm sessions` like any other.
The dir stores no data of its own.

Links are directory symlinks on Linux and macOS and junctions on Windows (no
admin rights needed). Files (`history.jsonl`, `CLAUDE.md`, `settings.json`,
`mcp.json`) are symlinked; where Windows doesn't allow a file symlink, cwm
uses a **hard link**, because a copy would split the data. An atomic save can
break a hard link, so every `cwm run` and every agent tick re-checks the
links, merges a diverged file back (history line by line; otherwise the newer
file wins and the other goes to the backups) and links it again. This is a
known limitation of Windows without Developer Mode.

The dashboard's **run in parallel** and **Resume** pass `--account` through
the same way.

## Remove an account

```sh
cwm account remove work                         # asks for confirmation, then whether to delete its vault entry
cwm account remove work --yes                   # no prompt (required when not in a terminal); vault entry kept
cwm account remove work --delete-config         # also delete its vault entry after the backup
cwm account remove work --delete-config --yes   # the same, no prompt
```

1. **Back up first.** The vault entry is copied to
   `~/.cwm/backups/<timestamp>-account-work/`. If the backup fails, nothing is
   removed.
2. **Removing the default account switches first**: the first remaining
   account becomes the default through the same save-back-then-swap as
   `cwm account use`, so plain `claude` is never left without a login. On
   macOS the account's Keychain item is removed too.
3. Remove the account from `config.toml`.
4. With `--delete-config` (always, from the dashboard), delete
   `~/.cwm/accounts/work/`.

Removing an account **never touches shared data**: sessions, memory, skills
and everything else in the workspace stay.

Rules:

- **The last account can't be removed.** cwm needs one account to launch
  Claude Code. Add another account first.
- Only folders inside the cwm home are ever deleted. An account registered by
  an import from elsewhere keeps its folder, and cwm says so.
- Add `--dry-run` to see the plan first. Delete the backup yourself if you
  want the login completely gone from this machine.

## Import an existing setup

Already using Claude Code? Bring your content and login along. Imports **copy**:
sources are never modified, folders merge file by file, existing workspace
content wins over imported content on a conflict (conflicts are logged), and a
receipt lands in `~/.cwm/backups/<timestamp>-import/RECEIPT.md`. Add the global
`--dry-run` flag to any of these to print the plan without touching anything.

| From | Command | Result |
|---|---|---|
| Any Claude config folder (default `~/.claude`) | `cwm import` or `cwm import --from <dir>` | Workspace items are copied in; the login becomes account `imported` (or `--account <name>`) |
| ccam profiles | `cwm import --ccam` | Each profile under `~/.local/share/ccam/profiles/` becomes an account named after it; shared items under `~/.local/share/ccam/groups/` are copied into the workspace |
| cwm v0.1 bash kit (`~/.claude-me`) | `cwm init --migrate` | Workspace items are copied in; the login becomes the default account `main`; `~/.claude-me` stays as a backup |

`--yes` skips the confirmation prompt. `cwm import` needs an initialized
workspace (`cwm init`) first.

## A note on terms

Each Claude account is subject to Anthropic's terms for that account. cwm
manages logins on your machine. It doesn't merge accounts, hide usage limits or
change how any account is billed.

---

**See also:** [Sessions & Resume](Sessions-and-Resume) · [Privacy & Data](Privacy-and-Data) · [CLI Reference](CLI-Reference) · [FAQ](FAQ)
