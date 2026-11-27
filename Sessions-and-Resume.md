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
4. It merges the workspace [MCP servers](MCP-Servers) into the account's
   `.claude.json`, sets `CLAUDE_CODE_PROJECT_DIR_NAME=myproject` and starts
   `claude`. *v0.8:* the default account runs on the workspace root directly.
   In capture mode `CLAUDE_CONFIG_DIR` is not set, so the launch is exactly a
   plain `claude` (and Claude Code ignores the name pin, see below). In
   isolated mode `CLAUDE_CONFIG_DIR` is the workspace root, and another
   account runs from its login-only dir.

Anything after the mode word goes to `claude` unchanged, for example
`cwm open myproject new --model opus`. To launch under another account, put
`--account <name>` before the command: `cwm --account work myproject`. To
start `claude` in the folder you are in, use `cwm run [--account <name>]`.
In capture mode a plain `claude` works just as well: every session lands in
the workspace.

> [!NOTE]
> A repo name can't be one of cwm's own command names: `init import open list
> wip doctor account mcp hook version help statusline gui pair devices
> sessions agent service dashboard debug stats config mode run conflicts migrate`.

### Session folders on different machines

Claude Code names a session folder after the project's absolute path, and that
path differs per machine and OS (`-home-me-repos-app` on Linux,
`C--Users-me-repos-app` on Windows). A session copied to another machine is
only found there by a Claude running in a folder with the same path. cwm
handles this in two ways, one per mode.

**Capture mode: path mirroring** (*v0.8*). Claude Code ignores the name pin
when `CLAUDE_CONFIG_DIR` is unset, so sessions keep their path-named folders.
cwm records which repo (normalised git remote) each session ran in, in the
synced `session-repos/<host>.tsv`, and where that repo lives on this machine
(`~/.cwm/state/repo-paths.json`, never synced). It then keeps a copy of each
session from another device under the folder name *this* machine's path for
the same repo produces, with every `cwd` in it rewritten to the local path.
The agent does this on its tick (at most every 30 s, only for files whose
size or modification time changed), and `cwm sessions resume` does it on
demand. Plain `claude --resume`, the IDE extensions and the desktop app on
this machine then see sessions from your other devices without cwm.

- Copies are compared by content: if one copy's lines are the start of the
  other, the longer one is newer and the shorter copy is extended. Source
  copies are never modified.
- If both sides went on separately (a session continued on two devices
  before they synced), both copies are kept, nothing is overwritten, and the
  Health check **diverged-sessions** warns; resume uses the copy with the
  newest entry.
- The switch is `features.path_mirror` (on by default; capture mode only).

**Isolated mode: pinning.** cwm sets `CLAUDE_CONFIG_DIR`, so the pin works:
every device writes to the same `projects/myproject/` folder. That needs
**Claude Code ≥ 2.1.234**. Sessions started with plain `claude` are not in
the isolated workspace at all, and `cwm doctor` lists any dash-prefixed
folders that got there as *unpinned session folders*. Parallel accounts
(`cwm run --account`) are pinned in both modes.

### How a repo gets into the list

The first time you start a session in a repo, the session-start hook records
`name → origin URL` in `repos.tsv` (in capture mode the hook runs for every
Claude Code session, not only the ones cwm started). That file syncs with the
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
(`projects/*/<uuid>.jsonl` in the workspace root), so it works on a fresh
device before anything is cloned. A missing or stale session index never
hides a session. Subagent transcripts are left out. *v0.8:* a session with
copies in several folders (mirrored from other devices) is listed **once**:
the copy with the most messages, then the newest. Stats count its messages
once too.

Each JSON line has this shape (the dashboard's `/api/sessions` returns an array of the same objects):

```json
{
  "project": "alpha",
  "id": "3f2c81a4-…",
  "firstPrompt": "fix the flaky e2e test on resume",
  "summary": "",
  "messages": 42,
  "branch": "feat/resume",
  "modified": "2026-11-18T08:04:11Z",
  "copies": 2,
  "devices": ["desktop", "laptop"]
}
```

`copies` and `devices` (*v0.8*) say how many folders hold the session and
which hosts recorded it.

## Resume a session

```sh
cwm sessions --pick          # show the table, then choose a row
cwm sessions --pick 1        # resume row 1 directly
```

The picked row goes through the same launcher as `cwm open`: clone on demand,
name pinning and sync hints all apply, then `claude --resume <id>` starts with
the full conversation. The equivalent explicit command is
`cwm open <project> new --resume <id>`.

### `cwm sessions resume` (*v0.8*)

```sh
cwm sessions resume 3f2c81a4             # an id or a unique prefix
cwm sessions resume 3f2c81a4 --dry-run   # the plan only: clone, copy, launch
cwm sessions mirror                      # one mirroring pass now
```

In capture mode this is the way to resume a session from another device:

1. find this machine's clone of the session's repo (the recorded path, then
   `~/repos/<name>` with the same origin, then the original path if it exists
   here with the same origin); clone it from `repos.tsv` if there is none;
2. copy or extend the session under the folder Claude Code uses for that
   clone, rewriting `cwd` (sidecar folders too);
3. start `claude --resume <id>` in the clone.

In isolated mode, with `features.path_mirror` off, or on a config from
before v0.8, it runs `cwm open <project> new --resume <id>` instead.

### Which Claude opens a session (*v0.9.1*)

The `launch.claude` setting decides what **Resume** and **Start claude** open,
in the dashboard and in `cwm sessions resume` / `cwm run`:

| Value | Opens |
|---|---|
| `auto` (default) | A terminal running the claude `cwm doctor` shows, by full path: the newest working copy, standalone or bundled with an app. No `claude` on `PATH` needed. |
| `cli` | A terminal running a standalone Claude Code CLI only. Without one it stops and prints the install command. |
| `vscode` | The session's folder in VS Code (or Cursor, Windsurf, VSCodium: the first editor with the Claude Code extension), then resumes the session in a Claude Code tab through the extension's `vscode://anthropic.claude-code/open?session=<id>` link. Needs capture mode. The toast also offers `claude --resume <id>` to copy. |
| `desktop` | The Claude desktop app, via `claude --desktop --resume <id>` (Claude Code 2.1.285 or later; macOS and x64 Windows). Elsewhere it opens the app in the session's folder and says it can't resume the session directly. |

```sh
cwm config set launch.claude vscode
cwm sessions resume 3f2c81a4 --with desktop   # one launch only
cwm run --with cli
```

An option that can't work on this machine is shown disabled in Settings →
**Opening sessions**, with the reason (not installed, needs capture mode, no
graphical session, only bundled copies). The ▾ next to a Resume or Start
claude button picks another option for that click; on a phone, long-press
the row.

<p align="center">
  <img alt="Sessions tab, light theme: the ▾ menu next to Resume lists Auto, Claude Code CLI, VS Code and Claude desktop app, each disabled here with its reason" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v091-open-with-light.png" width="100%">
</p>

In the dashboard, every row on the **Sessions** tab has a **Resume** button that
opens a terminal window running that same command; in capture mode it runs
`cwm sessions resume <id>` ([Dashboard Tour](Dashboard-Tour#resume-from-the-browser)).

**On another device:** once the workspace has synced ([Device Sync](Device-Sync)),
the session appears in `cwm sessions` there too. Resume it the same way. The
repo is cloned if needed, and may sit at a different path than on the first
device as long as it has the same git remote.

## Hand off uncommitted work (WIP)

When a Claude Code session ends (in capture mode any session; in isolated
mode one launched through cwm), the **session-end hook** checks the repo.
`features.handoff_push off` turns this off (*v0.8*). If the working tree has changes, it:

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
