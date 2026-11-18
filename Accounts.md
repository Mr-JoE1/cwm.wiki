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
with a letter or digit, and not all digits. (The dashboard's form is slightly
stricter: no `_`.) Names like `main`, `work` or `personal` work well.

In the dashboard, the setup wizard's **Add account** step does the same thing in
a terminal window ([First-Time Setup](First-Time-Setup)).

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
them is undocumented, and cwm never makes up data.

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
cwm account remove work            # asks for confirmation
cwm account remove work --yes      # no prompt (required when not in a terminal)
```

cwm first copies the account folder to `~/.cwm/backups/<timestamp>-account-work/`,
then removes the account from `config.toml`. The account folder itself stays
on disk. Delete `~/.cwm/accounts/work/` (and the backup) yourself if you want
the login gone from this machine. Add `--dry-run` to see the plan first.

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
