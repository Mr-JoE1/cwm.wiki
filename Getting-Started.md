cwm (Claude Workspace Manager) gives your Claude Code setup a home of its own:
one private workspace that every account and every device shares. This page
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
| **Workspace** | Your content: sessions and memory (`projects/`), `skills/`, `agents/`, `commands/`, `rules/`, `plugins/`, `output-styles/`, `scheduled-tasks/`, `CLAUDE.md`, `history.jsonl`, `mcp.json` and the repo list `repos.tsv`. It lives in `~/.cwm/workspace`. |
| **Accounts** | Claude logins, nothing else. Each one lives in `~/.cwm/accounts/<name>/` and stays on the machine. Every account sees the same workspace. |
| **Devices** | Your machines. The workspace folder syncs between them peer-to-peer with Syncthing. Credentials never travel. |

When you launch a project, cwm assembles a launch folder
(`~/.cwm/launch/<account>/`) from the workspace plus that account's login,
points Claude Code at it, and pins the session folder name to the repo name.
Every OS then writes to the same `projects/<repo>/` folder, so a session
started on Linux resumes on Windows or macOS.

## Prerequisites

| Requirement | Needed for |
|---|---|
| Linux, Windows 10/11 or macOS, on amd64 or arm64 | everything |
| [Claude Code](https://docs.claude.com/en/docs/claude-code) **≥ 2.1.234** | launching sessions (older versions can't pin the session folder name) |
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
   and opens the dashboard.

2. **Add an account** in the dashboard's setup wizard ([First-Time Setup](First-Time-Setup)),
   or in a terminal:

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

4. **Optional: pair a second device** so the workspace follows you
   ([Device Sync](Device-Sync)).

> [!NOTE]
> Until **v0.6.0** is tagged, the one-line installer URLs aren't live yet.
> Install from `main` with `go install github.com/Mr-JoE1/cwm/cmd/cwm@main`
> and run `cwm init` yourself. See [Installation](Installation#install-from-source-or-main).

## Where to go next

- Get to know the dashboard: [Dashboard Tour](Dashboard-Tour)
- Find and resume any session: [Sessions & Resume](Sessions-and-Resume)
- All commands at a glance: [CLI Reference](CLI-Reference)
- Already have a Claude setup? Import it: [Accounts](Accounts#import-an-existing-setup)

---

**See also:** [Installation](Installation) · [First-Time Setup](First-Time-Setup) · [FAQ](FAQ) · [Privacy & Data](Privacy-and-Data)
