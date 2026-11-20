cwm makes every Claude Code session in your workspace findable and resumable
from any device, on any OS. This page covers opening projects, the session
browser, resuming, and handing off uncommitted work between machines.

## Open a project

```sh
cwm open myproject          # resume picker for this project (claude --resume)
cwm open myproject new      # a fresh session
cwm open myproject last     # continue the most recent session (claude --continue)
cwm myproject               # short form of `cwm open myproject` (also takes new|last)
```

What happens:

1. cwm looks for the clone at `~/repos/myproject` (or `$CWM_REPOS_ROOT/myproject`).
2. **Clone on demand:** if it's missing, cwm looks the name up in the
   workspace's repo list (`repos.tsv`) and runs `git clone` first. A name that
   is neither cloned nor in the list is an error, and cwm prints the known
   projects.
3. **Sync hints:** cwm fetches `origin` and tells you if another device pushed
   work-in-progress to a `sync/<host>` branch that you don't have yet.
4. It points `CLAUDE_CONFIG_DIR` at the account's launch folder, pins the
   session folder name with `CLAUDE_CODE_PROJECT_DIR_NAME=myproject`, adds
   `--mcp-config` if you have [MCP servers](MCP-Servers), and starts `claude`.

Anything after the mode word goes to `claude` unchanged, for example
`cwm open myproject new --model opus`. To launch under another account, put
`--account <name>` before the command: `cwm --account work myproject`.

> [!NOTE]
> A repo name can't be one of cwm's own command names: `init import open list
> wip doctor account mcp hook version help statusline gui pair devices
> sessions agent service dashboard`.

### Why session folders are pinned

Claude Code names a session folder after the project's absolute path, and that
path differs per OS (`-home-me-repos-app` on Linux, `C--Users-me-repos-app` on
Windows). cwm pins the folder name to the repo name, so every device writes to
the same `projects/myproject/` folder in the workspace. That needs
**Claude Code ≥ 2.1.234**.

Sessions you start with plain `claude` (not through cwm) still land in
dash-prefixed, path-named folders. `cwm doctor` lists them as *unpinned session
folders*. They work on the machine that made them, but won't resume elsewhere.

### How a repo gets into the list

The first time you start a session in a repo through cwm, the session-start
hook records `name → origin URL` in `repos.tsv`. That file syncs with the
workspace, so every paired device can clone the repo on demand from then on.
Each device needs its own git access (for example an SSH key) to the repo.

## Browse sessions

```sh
cwm sessions                 # every session, newest first
cwm sessions myproject       # only one project
cwm sessions --limit 20      # cap the rows
cwm sessions --json          # JSON Lines: one object per line
```

```text
N  project  id        first prompt                      msgs  branch       modified
1  alpha    3f2c81a4  fix the flaky e2e test on resume  42    feat/resume  4h ago
2  alpha    9b41c0de  refactor launcher pin logic       17    main         2d ago
3  beta     c07d52bb  draft API notes for sync hints    0                  2026-11-01
```

The list is built from the session files themselves
(`workspace/projects/*/<uuid>.jsonl`), so it works on a fresh device before
anything is cloned. A missing or stale session index never hides a session.
Subagent transcripts are left out.

Each JSON line has this shape (the dashboard's `/api/sessions` returns an array of the same objects):

```json
{
  "project": "alpha",
  "id": "3f2c81a4-…",
  "firstPrompt": "fix the flaky e2e test on resume",
  "summary": "",
  "messages": 42,
  "branch": "feat/resume",
  "modified": "2026-11-18T08:04:11Z"
}
```

## Resume a session

```sh
cwm sessions --pick          # show the table, then choose a row
cwm sessions --pick 1        # resume row 1 directly
```

The picked row goes through the same launcher as `cwm open`: clone on demand,
name pinning and sync hints all apply, then `claude --resume <id>` starts with
the full conversation. The equivalent explicit command is
`cwm open <project> new --resume <id>`.

In the dashboard, every row on the **Sessions** tab has a **Resume** button that
opens a terminal window running that same command ([Dashboard Tour](Dashboard-Tour#resume-from-the-browser)).

**On another device:** once the workspace has synced ([Device Sync](Device-Sync)),
the session appears in `cwm sessions` there too. Resume it the same way. The
repo is cloned if needed.

## Hand off uncommitted work (WIP)

When a Claude Code session launched through cwm ends, the **session-end hook**
checks the repo. If the working tree has changes, it:

1. stages everything (`git add -A`),
2. commits it **on your current local branch** as `wip: <host> <UTC time>`
   (author `claude-sync`, hooks skipped),
3. pushes that commit, without force, to `sync/<host>` on `origin`.

On the next device, `cwm open` shows a sync hint for that branch, and you can
merge or cherry-pick it. If the push fails (offline, or the branch moved), the
WIP commit stays local, and the failure is logged in `~/.cwm/logs/wip.log`.
Hooks never fail or block your session.

> [!TIP]
> Don't want the WIP commit on your branch after all? `git reset --soft HEAD~1`
> turns it back into uncommitted changes. Commit your work yourself before you
> end the session, and the hook has nothing to do.

Manual control:

```sh
cwm wip                 # run the WIP push now, for the repo you're in
cwm wip status          # list origin's sync/* branches and how far ahead they are
cwm wip dirty           # local repos with uncommitted work, before you walk away
cwm wip dirty --json
```

```text
repo   changed            last commit
gamma  1 changed file(s)  fix: guard nil account in launch
```

`cwm wip dirty` only looks at clones under the repos root on this machine. A
repo that isn't cloned here counts as clean. No rows means everything is
committed. The dashboard's **handoff** tab (called WIP before v0.7.2) shows the same list.

---

**See also:** [Device Sync](Device-Sync) · [Accounts](Accounts) · [CLI Reference](CLI-Reference) · [Troubleshooting](Troubleshooting)
