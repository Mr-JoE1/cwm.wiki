`cwm migrate` moves a workspace from one layout to another: a v0.7 install,
an existing `~/.claude`, or the other mode's root. It always shows the plan
first, backs up before it changes anything, and can be undone exactly.
**Nothing is deleted**: files that would be replaced go into the backup.

## When you need it

| You have | What happens |
|---|---|
| A fresh machine | Nothing to migrate. `cwm init` (run by the installer) sets capture mode and writes the `.stignore`. |
| A fresh install with an existing `~/.claude` | **Adopt in place**: capture mode uses `~/.claude` as it is. Nothing moves; the `.stignore` is written and the current login is saved in the vault as the account `default`. |
| cwm v0.7.x (`~/.cwm/workspace`, `~/.cwm/launch/…`) | The dashboard shows a banner, *"cwm now captures all Claude Code activity — review migration"*, and `cwm doctor` warns. cwm never migrates on its own. |
| A mode switch | `cwm mode set capture\|isolated` runs the same migration ([Capture vs. Isolated](Capture-vs-Isolated)). |

## Preview, apply, undo

```sh
cwm migrate --dry-run             # the plan only
cwm migrate                       # to the recorded mode (capture for a v0.7 config); asks first
cwm migrate --to isolated --yes   # explicit target, no prompt
cwm migrate list                  # past migrations (and incomplete backups, v0.8.3)
cwm migrate rollback              # undo the latest; or: cwm migrate rollback <id>
cwm migrate clean                 # remove backups a failed run left unfinished (v0.8.3)
```

The dashboard does the same from **Settings → mode** or the banner's
**review migration** button: a preview modal (sources, sessions, backup size,
plan counts, conflicts, every step), then **apply migration** with a live log
and the rollback id at the end.

## Running it while the agent runs

*v0.8.3.* You don't have to stop anything. The dashboard's **apply
migration** runs inside the agent. `cwm migrate` and `cwm migrate rollback`
ask the running agent to pause its upkeep (path mirror, MCP bridge,
conflict watcher, `.stignore`) while files move, and print:

```text
agent: maintenance paused while files move (it resumes afterwards)
```

The pause is a lease that `cwm migrate` renews every 30 seconds. If the
command is killed, the agent resumes by itself within two minutes. Only one
migration runs at a time: a second one, from the CLI or the dashboard, is
refused with *"another migration is running"*.

If the agent holds its lock but doesn't answer, or it is older than v0.8.3
(it can't pause), cwm refuses instead:

```text
the cwm agent is running — stop it first: cwm service stop (start it again afterwards: cwm service start)
```

## Which account gets the live login

*v0.8.3.* If no account's recorded identity (accountUuid, else email) matches
the login that is live in `~/.claude`, the migration does not invent a new
account `default` next to the one you have:

| Your config | The live login goes to |
|---|---|
| no accounts | a new account `default` (or the name from `--account`) |
| one account with no saved login | **that account**, which stays the default |
| several accounts; the default has no saved login | **the default account** |
| an account whose saved login is a *different* Claude account | a new account, with a warning in the plan |

The plan says who receives the login and why, for example:

```text
import      tat (~\.claude\.credentials.json -> ~\.cwm\accounts\tat\.credentials.json) — the live login is tat's (the only account, no saved login yet)
```

You can also save the login before migrating: `cwm doctor --fix` copies the
live login into the default account's empty vault entry, on a pre-v0.8
config too, and changes nothing else. Plans never show token values.

## What a migration does

1. **Backup.** `~/.claude`, `~/.claude.json` and `~/.cwm` (without older
   backups) are copied to `~/.cwm/backups/migrate-<timestamp>/` with a
   manifest of every path and its sha256. *v0.8.3:* files that only exist
   while something runs, or that cwm rebuilds, are left out: every `*.lock`,
   `~/.cwm/state/agent.lock`, `state/*.pid`, `server.toml` (your dashboard
   key), `~/.cwm/cache/` (the stats cache) and Claude Code's `session-env` and
   `shell-snapshots`. A rollback leaves them alone too. The size shown before
   you confirm is the size of the backup without them. If another program
   keeps a file locked (Windows), cwm retries for about two seconds. If it
   stays locked, the manifest records it as `skipped: locked`, the run warns
   and continues, and a rollback leaves that file where it is. The exception
   is a file the migration itself has to read or change. Then it stops before
   changing anything, names the file and the program most likely holding it,
   and removes the partial backup.
2. **Plan.** Every file to copy, merge or skip, and every conflict.
3. **Apply.**
   - Session files are copied when absent. The same name with different
     content is kept side by side as `<name>.conflict-<host>.jsonl` and
     reported; neither copy is lost.
   - `history.jsonl` is merged line by line.
   - `settings.json` is deep-merged (the target wins on a conflicting value;
     hooks are combined). `CLAUDE.md` conflicts are kept side by side.
   - Credentials go into the vault; v0.7 launch dirs move into the backup.
4. **Verify.** Every session from every source must be present afterwards,
   and the Syncthing folder must point at the new root.
5. **Record.** `~/.cwm/state/migrations.json` gets an entry with the id, the
   backup and the session counts.

If any step fails, the error names the rollback command.

## Rollback

`cwm migrate rollback [<id>]` restores every path in the manifest to the
exact bytes it had (checked against the sha256); anything the migration
added is moved aside into the backup, not deleted. It is tested to give
byte-identical trees. Only the newest migration still in effect can be rolled
back, so roll back newer ones first.

Backups are not pruned automatically. Once you are happy, you may delete old
`~/.cwm/backups/migrate-*` folders yourself; a rollback needs its backup.

### Incomplete backups

*v0.8.3.* A run that fails while it is still backing up leaves a folder that
was never finished. Up to v0.8.2 that happened on Windows when the agent was
running. Such a folder is **never** used for a rollback:

- `cwm migrate list` shows it as `incomplete backup (… not a rollback target)`;
- the next `cwm migrate` removes it before it starts (the plan says
  `leftover: … removed when this migration starts`);
- `cwm migrate clean` removes it now (`--dry-run` lists it only).

It holds only partial copies of files that are still in place, so removing it
loses nothing. A backup counts as incomplete when it has no `manifest.json`
and is older than ten minutes, or when its manifest says `"incomplete": true`
and the process that wrote it has exited.

---

**See also:** [Capture vs. Isolated](Capture-vs-Isolated) · [Accounts](Accounts) · [Troubleshooting](Troubleshooting)
