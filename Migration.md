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
cwm migrate list                  # past migrations
cwm migrate rollback              # undo the latest; or: cwm migrate rollback <id>
```

The dashboard does the same from **Settings → mode** or the banner's
**review migration** button: a preview modal (sources, sessions, backup size,
plan counts, conflicts, every step), then **apply migration** with a live log
and the rollback id at the end.

## What a migration does

1. **Backup.** `~/.claude`, `~/.claude.json` and `~/.cwm` (without older
   backups) are copied to `~/.cwm/backups/migrate-<timestamp>/` with a
   manifest of every path and its sha256.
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

---

**See also:** [Capture vs. Isolated](Capture-vs-Isolated) · [Accounts](Accounts) · [Troubleshooting](Troubleshooting)
