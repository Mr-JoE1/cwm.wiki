cwm (Claude Workspace Manager) makes your Claude Code setup one workspace
that every account and every device shares, kept local and synced only
between your own machines. This page
explains the ideas behind it and gets you from zero to a running session.

## The problem cwm solves

Out of the box, Claude Code keeps your sessions, memory, skills and MCP setup in
a single config folder on a single machine, mixed in with the login:

- **Switching accounts** means logging out and back in, or keeping a separate
  config folder per account, each with its own history.
- **Moving to another computer** leaves your conversations and memory behind.
- **Resuming on a different OS** fails even if you copy the files over,
  because session folders are named after the absolute project path, which
  differs per OS (`-home-me-repos-app` on Linux, `C--Users-me-repos-app` on
  Windows).

## Three ideas

| Idea | What it means |
|---|---|
| **Workspace** | Your content: sessions (`projects/`), prompt history, `CLAUDE.md`, `skills/`, `agents/`, `commands/`, `rules/`, `output-styles/`, `scheduled-tasks/`, `plugins/`, `settings.json`, cwm's `mcp.json` and the repo list `repos.tsv`. There is one per machine. By default (**capture mode**) it is `~/.claude` itself, so every Claude Code run on the machine lands in it: plain `claude`, the IDE extensions, the desktop app. **Isolated mode** keeps it in `~/.cwm/workspace` instead, for runs started through cwm ([Capture vs. Isolated](Capture-vs-Isolated)). |
| **Accounts** | Claude logins, nothing else. They are kept in a credential vault, `~/.cwm/accounts/<name>/` (on macOS the login itself is in the Keychain), that never leaves the machine. Switching the default account swaps the login; every account sees the same workspace. A second account can run beside the default one ([Accounts](Accounts)). |
| **Devices** | Your machines. An allow-list of workspace items syncs between them peer-to-peer with Syncthing. Credentials and `.claude.json` never travel ([Device Sync](Device-Sync)). |

Claude Code names each session folder after the absolute project path, which
differs per machine and OS. In capture mode cwm therefore **mirrors** each
session under the folder name this machine's path for the same repo produces,
so a session started in `C:\Users\me\repos\app` resumes in
`/home/me/repos/app` ([Sessions & Resume](Sessions-and-Resume)). In isolated
mode cwm pins the folder name to the repo name instead.

## Prerequisites

| Requirement | Needed for |
|---|---|
| Linux, Windows 10/11 or macOS, on amd64 or arm64 | everything |
| [Claude Code](https://docs.claude.com/en/docs/claude-code) **≥ 2.1.234** | launching sessions (older versions can't pin the session folder name, which isolated mode and parallel accounts use) |
| `git`, plus an SSH key with access to your repos | cloning repos on demand and WIP handoff |
| [Syncthing](https://syncthing.net) on each device | device sync only (optional on a single machine) |

`cwm doctor` checks the Claude Code version and Syncthing for you.

## Five minutes to your first session

1. **Install** with one line ([Installation](Installation)):

   ```sh
   curl -fsSL https://mr-joe1.github.io/cwm/install.sh | sh        # Linux / macOS
   ```

   ```powershell
   irm https://mr-joe1.github.io/cwm/install.ps1 | iex             # Windows
   ```

   The installer verifies the download, runs `cwm init`, sets up autostart
   and opens the dashboard. `cwm init` picks capture mode. An existing
   `~/.claude` is adopted in place: nothing moves, and its current login is
   saved in the vault as the account `default`. Coming from cwm v0.7? See
   [Migration](Migration).

2. **Add an account** in the dashboard's setup wizard ([First-Time Setup](First-Time-Setup)),
   or in a terminal (skip this if Claude Code is already logged in; that
   login was imported as `default`):

   ```sh
   cwm account add main
   ```

3. **Open a project.** cwm works with clones under `~/repos` (or
   `$CWM_REPOS_ROOT`). The first time, clone the repo there. From then on it
   is in the workspace's repo list, and any device clones it on demand:

   ```sh
   git clone git@github.com:you/myproject.git ~/repos/myproject   # first time only
   cwm open myproject        # or just: cwm myproject
   ```

   In capture mode a plain `claude` in any folder works just as well: the
   session is in the workspace either way.

4. **Optional: pair a second device** so the workspace follows you
   ([Device Sync](Device-Sync)).

## Where to go next

- Get to know the dashboard: [Dashboard Tour](Dashboard-Tour)
- Find and resume any session: [Sessions & Resume](Sessions-and-Resume)
- All commands at a glance: [CLI Reference](CLI-Reference)
- Capture or isolated, and how to switch: [Capture vs. Isolated](Capture-vs-Isolated)
- Coming from cwm v0.7, or bringing another folder: [Migration](Migration)
- Every setting: `cwm config list`, or the dashboard's Settings tab ([Dashboard Tour](Dashboard-Tour#settings))

---

**See also:** [Installation](Installation) · [First-Time Setup](First-Time-Setup) · [FAQ](FAQ) · [Privacy & Data](Privacy-and-Data)
