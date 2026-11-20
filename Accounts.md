In cwm an **account** is just a Claude login. It plugs into your workspace and
holds nothing but credentials, so every account you add sees the same sessions,
memory, skills and MCP servers.

## How accounts work

```text
~/.cwm/
├── workspace/            your content, shared by every account (synced)
├── accounts/<name>/      one login: .credentials.json + .claude.json (this machine only)
└── launch/<name>/        assembled at launch: workspace items + that account's login
```

When you launch a project, cwm points Claude Code's `CLAUDE_CONFIG_DIR` at
`launch/<account>/`. That folder links the workspace items (symlinks, Windows
junctions or copies, whichever works on your system; probed by `cwm init`) next
to the account's own login files. Switching accounts changes the login and
nothing else.

Account folders sit **outside** the synced workspace folder, so logins never
leave the machine. Add the account on each device where you want to use it.

## Add an account

```sh
cwm account add work
```

This creates `~/.cwm/accounts/work/`, runs `claude auth login` with that folder
as the config folder, and registers the account in `~/.cwm/config.toml`. The
first account you add becomes the default.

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
`config.toml`. Use it when a login failed or its window was closed, when the
login expired, or to put a different Claude login behind the same name.
`cwm account add` on a name that already exists points you here.

## The Accounts tab

*v0.6.2.* The dashboard's sixth tab (shortcut `6`, `~/cwm/accounts`) manages
accounts without a terminal of your own. *Since v0.7.2* it is a grid of cards.

<p align="center">
  <img alt="Accounts tab, dark theme: account cards in a grid, the default card with a default tag and an accent left border, each card with a ⋯ menu, and a dashed + add account card" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v072-accounts-dark-1440.png" width="100%">
</p>

- **One card per account**: name, status pill, the recorded e-mail and plan
  (*login*), the **last login** (when its credentials last changed) and the
  **last used** time (when cwm last assembled its launch folder, or *not
  launched yet*). The default account has a **default** tag and an accent
  border on the left. The cards fill the width in columns and stack on a
  phone.
- **Last login** *since v0.7.2* never contradicts the pill: an account that
  is logged in but has no recorded time says *logged in, time unknown*
  (before, it said *never*).
- **The ⋯ menu** on each card holds **log in again** (just **log in** if it
  never logged in; hidden while a login runs), **make default** (not shown on
  the default account) and **remove**. An account with no login also has a
  **log in** button on the card; a failed login shows the reason and **retry
  login**.
- **+ add account**: the dashed card at the end of the grid. Click it, type
  a name and press **add account**. cwm checks the name (same rules as the
  CLI), creates the account right away, with status *no login yet*, and opens
  a terminal window running `cwm account login <name>`. Finish the Claude
  login there; the card follows it, and once it is done the page offers
  **make default** if it isn't the default already. If no terminal window can
  be opened on this machine (a headless server, no terminal emulator), the
  page shows the exact command to paste into a terminal yourself, with a
  **copy** button. If Claude Code itself is missing, nothing is created and
  the page shows the install command instead.
- **make default** switches the default account (`cwm account use`).
- **remove** opens a confirmation dialog (below).
- When there is **no account yet** or the **default account has no recorded
  login**, a banner at the top of the tab says so, with **Add your first
  account** or **Log in "<name>"**, and the **accounts** tab shows a `!`
  badge.

### The remove dialog

*Since v0.7.2.*

<p align="center">
  <img alt="Remove account dialog, dark theme: the backup explanation, the also delete the folder checkbox, the account name typed to confirm and the remove account button" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v072-accounts-remove-dark-1440.png" width="100%">
</p>

- It explains what happens: *"cwm stops using this login. Its folder is first
  copied to `~/.cwm/backups/`, so nothing is lost."* For the default account
  it adds that the next remaining account becomes the default.
- **also delete the folder** (off by default) also deletes the account's
  folder, its credentials and settings; the backup keeps a copy. This is the
  CLI's `--delete-config`.
- **Type the account name** in the field to enable **remove account**.
  **cancel** closes the dialog without changing anything.
- For the only account the dialog just explains that cwm needs one account to
  start Claude Code, so it can't be removed: add another account first.

The steps are the same as on the command line: see
[Remove an account](#remove-an-account).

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

## Switch accounts

```sh
cwm account use work               # make "work" the default from now on
cwm --account work open myproject  # one launch under "work", default unchanged
cwm --account work myproject       # same, short form
```

## Remove an account

```sh
cwm account remove work                         # asks for confirmation, then whether to delete its folder
cwm account remove work --yes                   # no prompt (required when not in a terminal); folder kept
cwm account remove work --delete-config         # also delete its folders after the backup
cwm account remove work --delete-config --yes   # the same, no prompt
```

`--delete-config` arrived in v0.7.1; `--delete-dir` (v0.6.2) still works and
means the same.

The command line and the dashboard's **remove** dialog do exactly the same
thing:

1. **Back up first.** The account folder is copied to
   `~/.cwm/backups/<timestamp>-account-work/`. If the backup fails, nothing is
   removed.
2. Remove the account from `config.toml`.
3. With `--delete-config` (the dashboard's *also delete the folder*
   box), delete `~/.cwm/accounts/work/` and `~/.cwm/launch/work/`. Without
   it, the folder stays on disk, as before v0.6.2.

*v0.7.1:* without either flag and without `--yes`, in an interactive terminal,
cwm asks a second question after the confirmation:

```text
cwm: back up and remove this account? [y/N]: y
cwm: also delete its config folder /home/<you>/.cwm/accounts/work? [y/N]: n
✓ account work removed (backup in /home/<you>/.cwm/backups/<timestamp>-account-work)
```

Both questions come before anything is touched. Anything but `y` / `yes`
keeps the folder. Scripts and other non-interactive runs never delete a folder
unless `--delete-config` is given.

**Only folders inside the cwm home are ever deleted** (`~/.cwm/accounts/<name>`
and `~/.cwm/launch/<name>`). An account folder that lives elsewhere (for
example one registered by an import) is kept, the second question isn't asked
for it, and with `--delete-config` cwm deletes the launch folder only and
says so:

```text
kept its config folder <dir> (outside the cwm home; delete it yourself if you no longer need it)
```

Two rules (*v0.6.2*):

- **The last account can't be removed.** cwm needs one account to launch
  Claude Code. Add another account first.
- **Removing the default account makes the first remaining account the
  default**, and cwm says which. Before v0.6.2 the default was left empty, and
  every launch then failed with "no default account".

Add `--dry-run` to see the plan first. Delete the backup yourself if you want
the login completely gone from this machine.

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
