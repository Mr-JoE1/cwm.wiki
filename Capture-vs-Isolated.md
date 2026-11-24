cwm v0.8 has one workspace per machine, and two places it can live. The
**mode** decides which. You pick it once; switching later is a reviewed
migration, never a silent move.

## The two modes

| | **capture** (default) | **isolated** |
|---|---|---|
| Workspace root | `~/.claude` | `~/.cwm/workspace` |
| Which Claude Code runs land in it | every run on this machine: plain `claude`, the IDE extensions, the desktop app, `cwm open` | only runs started through cwm (`cwm open`, `cwm run`, the dashboard's Resume) |
| `CLAUDE_CONFIG_DIR` for the default account | not set; Claude Code uses its normal folder | set by cwm for each launch |
| `.claude.json` / credentials of the default account | `~/.claude.json`, `~/.claude/.credentials.json` (macOS: the Keychain) | `~/.cwm/workspace/.claude.json`, `~/.cwm/workspace/.credentials.json` (macOS: the Keychain entry for that folder); never synced |
| A second account running in parallel | `~/.cwm/accounts/<name>/` (login-only dir) | the same |
| `~/.claude` | is the workspace | left alone |
| Resume on another device at a different path | cwm mirrors the session under this machine's folder name ([Sessions & Resume](Sessions-and-Resume)) | session folders are pinned to the repo name |

`cwm mode show` (or the Settings tab) prints the resolved paths, with `~`:

```text
mode: capture
  workspace root:  ~/.claude
  .claude.json:    ~/.claude.json
  credentials:     ~/.claude/.credentials.json
  CLAUDE_CONFIG_DIR: not set (every claude on this machine uses the workspace)
```

## Which one should I use?

- **Capture**, if you want everything you do with Claude Code on this machine
  to be in the workspace and on your other devices, whatever started it. This
  is what most people want, and it needs no wrapper and no shell setup.
- **Isolated**, if `~/.claude` must stay exactly as it is: a work machine
  whose `~/.claude` is managed by someone else, or a setup where only some
  projects should sync.

Both modes sync the same allow-list ([Device Sync](Device-Sync)) and keep
credentials and `.claude.json` on the machine.

## Capture mode and `CLAUDE_CONFIG_DIR`

In capture mode a persistent `CLAUDE_CONFIG_DIR` (exported from a shell
profile, the Windows user environment or launchd) would send plain `claude`
somewhere else, so the Health check **claude reads from** fails and shows the
line to remove ([Troubleshooting](Troubleshooting#the-checks-one-by-one)).
cwm itself only sets the variable for a second account running in parallel
(`cwm run --account <name>`), for that one process.

## Switching modes

```sh
cwm mode set isolated --dry-run   # the plan: what moves, what merges, conflicts
cwm mode set isolated             # backup, apply, verify, record (asks first)
cwm migrate rollback              # undo the last migration, byte for byte
```

In the dashboard: **Settings → mode**, which opens the same preview and shows
the progress in a log. A switch copies or merges the synced items into the
other root, re-points the Syncthing folder (its ID stays `cwm-workspace`), and
keeps every session; the old root is not deleted. See [Migration](Migration).

`cwm config set mode …` works too, but asks for `--yes` when it can't prompt.

---

**See also:** [Migration](Migration) · [Accounts](Accounts) · [Device Sync](Device-Sync) · [Getting Started](Getting-Started)
