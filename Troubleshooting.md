Start with **`cwm doctor`**: it runs local health checks and tells you what to
fix. This page explains every check, then covers common problems that doctor
can't see.

## Running doctor

```sh
cwm doctor              # local checks only: fast, works offline
cwm doctor --net        # also probes SSH access to GitHub
cwm doctor --json       # machine-readable, for scripts and bug reports
```

Each line starts with `ok:`, `warn:` or `FAIL:`, followed by a summary such as
`doctor: 6 ok, 4 warn, 0 fail`. The exit code is `1` only when a check
**fails**. Warnings are advice. The dashboard's **Health** tab shows the same
checks (never with the SSH probe), explained in plain words: see
[The Health tab](#the-health-tab).

### Normal warnings on a fresh install

Since *v0.6.2* a fresh install is quiet. The checks for `workspace/settings.json`
and `workspace/hooks/` report `ok` when those don't exist, because the Go binary
never uses them: it writes a `settings.json` into each launch folder when it
assembles one, and runs hooks as `cwm hook …`. The `CLAUDE_CONFIG_DIR`
shell-profile check no longer runs on Windows. Since *v0.7.1* a missing
`repos.tsv` is `ok` too while the workspace has no session folders yet
(`ok: no repos.tsv yet (created on first launch)`). What can remain, all
harmless:

```text
warn: CLAUDE_CONFIG_DIR not exported in ~/.bashrc or ~/.profile — …   (Linux/macOS only; a bash-kit check)
warn: syncthing not reachable (optional per machine — cwm pair sets it up): …
```

The dashboard behaves the same way: on a machine where Syncthing isn't set up
yet, the **Devices** tab shows a three-step setup card instead of an error
([Device Sync → The Devices tab](Device-Sync#the-devices-tab)), and nothing
lands in the debug bundle's *recent API errors*.

## The Health tab

*Since v0.7.2* the dashboard's Health tab (shortcut `5`, `~/cwm/health`) reads
like a boot log. It runs the same checks as `cwm doctor`; the check ids and
`/api/doctor` are unchanged.

<p align="center">
  <img alt="Health tab, dark theme: the summary bar, failing and warning checks first with a plain title, a one-line reason and a copyable fix command, passing checks collapsed" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v072-health-dark-1440.png" width="100%">
</p>

- **Summary first:** *N things to fix* (with *M of N checks passed*) when
  something is wrong, or *all N checks passed*.
- **Problems first:** failures, then warnings, then passing checks. Passing
  checks are collapsed behind *N checks passed (show)*; when nothing is wrong
  they are open.
- **Each check** has a status column `[  OK  ]`, `[ WARN ]` or `[FAILED]`, a
  plain title, a one-line reason why it matters, the command that fixes it
  with a **copy** button (copy → copied), and the raw `cwm doctor` text behind
  **details**.
- The **health** tab badge shows the number of warnings and failures; there is
  no badge when everything passes.
- **copy debug logs** and **report a bug** sit at the top of the tab.

### Plain titles and fix commands

What the Health tab says for each check that is not ok. When the check's own
text names a fix (for example *install Claude Code: …*, or a `` fix: `…` ``
hint), the dashboard shows that command instead of the one below; a hook that
isn't executable gets `chmod +x <hook>`. An empty fix cell means the command
comes from the check's own text, or there is none.

| Check id | Title | Why | Fix command |
|---|---|---|---|
| `home` | cwm home cannot be found | cwm cannot read or create its home folder. | `cwm init` |
| `workspace` | the workspace folder is missing | Sessions and memory live there; nothing can be resumed without it. | `cwm init` |
| `hook-wired` | a session hook is broken | Claude Code runs it when a session starts or ends; it fails until it is fixed. | `cwm init` |
| `claude` | claude not found | Claude Code is not on PATH or in the usual install folders. | (the install command from the check) |
| `claude-binary` | claude is not on your PATH | cwm finds it, but your own terminals and IDEs will not. | (the PATH command from the check) |
| `config-dir` | your shell does not point claude at the workspace | CLAUDE_CONFIG_DIR is not exported, so a plain `claude` uses its own folder instead of the synced one. | `cwm init` |
| `settings` | session hooks are not wired | The workspace settings.json has no SessionStart hook, so the repo list and handoff are not recorded. | `cwm init` |
| `hook-scripts` | bash-kit hooks are wired but missing | settings.json calls hook scripts that are not there. | `cwm init` |
| `repos-tsv` | the repo list needs attention | cwm clones repos on other devices from repos.tsv. | `cwm open <name>` when it is not readable |
| `session-folders` | some sessions were started outside cwm | Plain `claude` created these folders; they do not follow you to your other devices. | `cwm sessions` |
| `stignore` | the sync ignore file is missing | Without .stignore, Syncthing would copy caches and machine-only files. | `cwm init` |
| `syncthing` | sync is not set up | Optional. Syncthing keeps the workspace the same on all your devices. | `cwm pair --start` |
| `ssh` | GitHub SSH login failed | Private repos cannot be cloned until your SSH key works. | `ssh -T git@github.com` |

A check without a plain title (for example `hooks-executable`) shows the
first part of its `cwm doctor` text as the title. Passing checks get a short
label instead, such as *workspace folder*, *Claude Code installed*, *claude
on PATH*, *Syncthing reachable* or *handoff log*.

## The checks, one by one

| # | Name (`--json`) | What it checks | If it isn't `ok` |
|---|---|---|---|
| 0 | `home` | cwm can resolve its home folder (`~/.cwm`) | Only appears on a problem. **FAIL.** Run `cwm init`. |
| 1 | `workspace` | `~/.cwm/workspace` exists | **FAIL.** Run `cwm init`, or on a new device, pair Syncthing so the folder is restored. |
| 2 | `settings` | If `workspace/settings.json` exists, it wires hooks (`"hooks"` and `"SessionStart"` keys) | `ok` when the file doesn't exist (*v0.6.2*: the Go binary writes `settings.json` into each launch folder instead). Warn when it exists without the hook keys. |
| 3 | `hook-wired` | Every hook command named in that `settings.json` exists and is executable | Only appears on a problem. **FAIL** if a wired hook is missing (re-run `cwm init` or the bash-kit bootstrap); warn if it isn't executable (`chmod +x`). |
| 4 | `hooks-executable` | Summary: all wired hook commands are fine | Only appears when hooks are wired. |
| 5 | `hook-scripts` | Bash-kit hook scripts exist in `workspace/hooks` | `ok` when there are none and nothing needs them (*v0.6.2*). Warn only when `workspace/settings.json` wires bash-kit `hooks/*.sh` scripts and the folder is empty. |
| 6 | `stignore` | `workspace/.stignore` (the sync ignore rules) exists | Warn. Run `cwm init` to write it. Without it, machine-local files could sync. |
| 7 | `claude` | cwm can find `claude` (see [Claude Code not found](#claude-code-not-found)) and its version is **≥ 2.1.234** | Warn. Install or upgrade Claude Code. Older versions can't pin session folder names, so cross-device resume breaks. |
| 8 | `claude-binary` | *v0.6.1.* The exact `claude` file cwm uses, its source (`$CWM_CLAUDE`, `config.toml claude_path`, `PATH`, or *found in a well-known install folder*) and, since *v0.6.2*, what it answered when probed (`verified: 2.1.319 (Claude Code)`) | `ok` when its folder is on `PATH`. Warn when it is verified but its folder isn't on `PATH`: cwm still works, but `claude` in your own terminals won't. The line ends with the command that fixes it. |
| 8a | `claude-cleared` | *v0.6.2.* A saved `claude_path` stopped being Claude Code and cwm cleared it | Always `ok` (informational): says which file was dropped and why. See [A stale or wrong claude binary](#a-stale-or-wrong-claude-binary). |
| 9 | `config-dir` | `CLAUDE_CONFIG_DIR` is exported in `~/.bashrc` or `~/.profile` | Warn. Bash-kit check; the Go binary sets it per launch. Harmless unless you use the bash kit. Not run on Windows (*v0.6.2*). |
| 9a | `path-duplicates` | *v0.6.2.* Your `PATH` lists some folders more than once | Always `ok` (informational), with the count only. See [Duplicate PATH entries](#duplicate-path-entries). |
| 10 | `repos-tsv` | `workspace/repos.tsv` is readable and every line is `name<TAB>url` | `ok` when it doesn't exist and `projects/` has no session folders yet: the first launch creates both (*v0.7.1*). Warn if it is missing next to existing session folders or unreadable (open a repo through cwm once), or if lines are malformed (fix or delete them). |
| 11 | `session-folders` | No dash-prefixed (path-named) session folders in `projects/` | Warn, with the folder names. These came from plain `claude` launches and won't resume on another OS. Launch through `cwm open` from now on. |
| 12 | `wip-log` | Shows the last 3 lines of `~/.cwm/logs/wip.log` | Always `ok` (the dashboard calls it *handoff log*). Read the lines for failed WIP pushes. |
| 13 | `ssh` (`--net` only) | `ssh -T git@github.com` authenticates | Warn. Set up an SSH key for GitHub, or clone-on-demand and WIP pushes over SSH will fail. |
| 14 | `syncthing` | The local Syncthing API answers | Warn. Optional per machine. Install and start Syncthing, or run `cwm pair --start`. See [Device Sync](Device-Sync). |

## Claude Code not found

**Symptoms:** the dashboard shows *"Claude Code is needed first"* when you
press **Add account** or **Resume**, or a command prints
`claude (Claude Code) not found on PATH or in … — install it with: …`.
In v0.6.0 the terminal window opened by the dashboard closed before you could
read this.

**How cwm looks for `claude`** (v0.6.1, verified since v0.6.2), in this order:

1. `$CWM_CLAUDE`, if set (it must point at Claude Code);
2. `claude_path` in `~/.cwm/config.toml`, unless that file is gone or no
   longer Claude Code;
3. every `claude` on your `PATH`, in `PATH` order;
4. the usual install folders: `~/.local/bin` (the official installer),
   `~/.claude/local`, `~/.npm-global/bin`, `/usr/local/bin`,
   `/opt/homebrew/bin`, `~/.bun/bin`, `~/.volta/bin`, nvm's node versions;
   on Windows `%USERPROFILE%\.local\bin`, `%LOCALAPPDATA%\Programs\claude`,
   `%LOCALAPPDATA%\AnthropicClaude`, `%APPDATA%\npm`, WinGet links and scoop
   shims; then `npm prefix -g`.

**Every candidate is checked by what it does, not where it is** (*v0.6.2*).
cwm runs it with `--version` (5 seconds at most, no input) and only uses it
when it exits successfully and prints a Claude Code version line, today
`2.1.319 (Claude Code)`. A file named `claude` that is something else (another
tool, a broken install, a leftover wrapper) is skipped and the search goes on.
No folder is trusted or distrusted by name: a Claude Code that lives somewhere
unusual works as long as it answers like Claude Code.

When it finds `claude` outside `PATH`, cwm uses it right away, remembers it as
`claude_path` in `config.toml`, and shows the command that puts its folder on
`PATH` (dashboard toast with a **Copy** button, `cwm doctor`'s `claude-binary`
line, and a note from `cwm account add`).

**Not installed?** Use the official installer from the
[Claude Code setup docs](https://code.claude.com/docs/en/setup):

```sh
curl -fsSL https://claude.ai/install.sh | bash      # macOS, Linux, WSL
```

```powershell
irm https://claude.ai/install.ps1 | iex             # Windows PowerShell
```

(also `brew install --cask claude-code`, `winget install Anthropic.ClaudeCode`,
or `npm install -g @anthropic-ai/claude-code`). Then press the button again;
the dashboard re-checks on every press.

**Installed, but `claude` isn't found in your terminals?** Its folder isn't on
your `PATH`. Run the command cwm shows, once, then open a **new** terminal:

```powershell
# Windows (PowerShell), with the folder cwm reported:
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path","User") + ";C:\Users\<you>\.local\bin", "User")
```

```sh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.profile     # Linux
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zprofile    # macOS (zsh)
```

**Services have a different `PATH`.** The cwm agent started at login (systemd
user unit, Task Scheduler logon task, LaunchAgent) and every terminal it opens
keep the `PATH` they started with. A program that edits your `PATH` later,
such as the Claude Code installer, does not reach them until they restart, and
systemd user services don't read `~/.profile` at all. That is why v0.6.1
searches the install folders and remembers `claude_path`. To make the agent
pick up a new `PATH`, run `cwm service stop` and then `cwm dashboard`, or log
out and back in. To pin a binary yourself, set `CWM_CLAUDE` or `claude_path`.

To see which `claude` the **agent** uses (it can differ from your shell's),
run `cwm debug`: the report has a *claude (as the agent sees it)* section with
the agent's `PATH`.

### cwm says a claude is "not Claude Code" (unverified candidate)

**Symptoms:** `cwm doctor` prints
`warn: claude not found (1 candidate(s) found but not Claude Code: <path>: <reason>)`,
or the dashboard's claude check lists a candidate with `verified: false`.

cwm found a file called `claude` but it did not answer `--version` like Claude
Code. The reason says what happened:

| Reason | Usually means |
|---|---|
| `exit status N` | The program ran and failed: a broken or half-finished install, or a wrapper script pointing at something that's gone |
| `timed out after 5s` | It waited for something (a GUI app, a prompt, a network call) instead of printing its version |
| `no Claude Code version line in its --version output` | A different program with the same name |
| `no output from --version` | A stub or an empty script |
| `could not run: …` | Not runnable on this system (wrong architecture, missing interpreter) |

Run the file yourself with `--version` to see what it prints. Then reinstall
Claude Code with the official installer, or point cwm at the right file with
`CWM_CLAUDE` or `claude_path`. `GET /api/claude` (and `cwm debug`) list up to
five probed candidates with their results.

### A stale or wrong claude binary

**Symptoms:** `cwm doctor` shows
`ok: <time> cleared claude_path <path>: <reason> (it no longer verified as Claude Code; …)`.

cwm remembers an off-`PATH` claude as `claude_path` in `config.toml` (v0.6.1).
If that file later stops being Claude Code (it was uninstalled and something
else took its place, an update broke it, or you set `claude_path` by hand to the
wrong file), cwm clears `claude_path`, notes what it dropped and why in
`~/.cwm/state/claude-cleared.txt`, and looks for claude again. Nothing to do
unless the search then finds nothing. In that case, install or repair Claude
Code. A file that is merely missing is skipped without clearing, as before.

`$CWM_CLAUDE` is different: an explicit setting is never second-guessed. If
it points at something that is not Claude Code, commands fail with
`CWM_CLAUDE=<path> is not Claude Code (<reason>)` until you fix or unset it.

### Duplicate PATH entries

**Symptoms:** `cwm doctor` shows
`ok: PATH has N duplicate entries (harmless; cwm does not change PATH)`, and
`cwm debug` marks the repeated lines with `(duplicate)`.

Some folders appear more than once in the `PATH` the process started with. On
Windows that usually comes from installers that append to the user `Path` on
every run, or from the same folder in both the system and the user `Path`.
It's harmless: the first entry wins and the repeats are skipped. cwm only
reports it and **never rewrites your PATH**. To tidy it up yourself on Windows,
edit *Environment Variables* → *Path* (user and system) and remove the repeats,
then open a new terminal.

## Common problems

### Installing

| Problem | Fix |
|---|---|
| `curl: (22) … 404` on the one-line installer | Check the URL. With `--version` / `CWM_VERSION`, the tag must exist on [Releases](https://github.com/Mr-JoE1/cwm/releases) (v0.6.0 or later have installers). |
| `checksum mismatch … nothing was installed` | The download was corrupted or tampered with. Try again. If it repeats, [open an issue](Reporting-Issues). Never bypass the check. |
| `cwm: command not found` after installing | Open a new terminal (the `PATH` change applies to new shells), or run `export PATH="$HOME/.local/bin:$PATH"`. |
| `autostart could not be installed` / `could not open the dashboard` during install | The installer fetched a release without v0.6 features (v0.5.0), or your session has no service manager. Run `cwm version`, then `cwm service install` or `cwm dashboard` by hand. |
| Windows SmartScreen or Defender blocks `cwm.exe` | See [Windows SmartScreen](Windows-SmartScreen). |
| Garbled characters such as `Γ£ô` instead of `✓` (Windows) | v0.6.0 on a console that isn't UTF-8. Upgrade to v0.6.1, which prints ASCII there; or set `CWM_GLYPHS=ascii`. See [Installation](Installation#what-you-will-see). |
| Want logs without colours | Set `NO_COLOR=1`. Piped or redirected output is already plain ASCII. |

### Dashboard

| Problem | Fix |
|---|---|
| `unauthorized — run cwm dashboard, or sign in at /login` | Your cookie expired or the key was rotated. Run `cwm dashboard`, or open `/login` and paste the `token` from `~/.cwm/server.toml`. |
| `forbidden: unexpected Host header` | You opened the dashboard under a name it doesn't accept. Use `http://127.0.0.1:<port>` or `http://localhost:<port>`. For other names, see `--allow-host` in [Auto-Start & Service](Auto-Start-and-Service#exposing-the-dashboard-on-a-network-advanced). |
| `no free port in 47800-47809` | Ten other things hold those ports. Start with `cwm agent --port N` (or `cwm gui --port N`). |
| `the agent did not answer within …` | Read `~/.cwm/logs/agent.log`. Check `cwm service status`, and stop a stuck agent with `cwm service stop`. |
| *"Claude Code is needed first"* toast, or *"claude is not on your PATH"* | See [Claude Code not found](#claude-code-not-found). |
| The terminal window opened by Resume or Add account closes immediately | Fixed in v0.6.1: the window now stays open on failure and waits for Enter. On v0.6.0, run the command from the toast in your own terminal to read the error. A window that never appears is logged in `~/.cwm/logs/terminal.log` (v0.6.1). |
| Resume or Add account shows a command to copy instead of opening a window | No terminal was found (headless machine, no `DISPLAY`/`WAYLAND_DISPLAY`, or no supported terminal installed). Run the command in any terminal, or set `$TERMINAL` (Linux). |
| `unknown project … not in the workspace manifest` | Open the repo once with `cwm open <name>` in a terminal, so it is recorded in `repos.tsv`. |
| Devices tab shows *Keep this workspace in sync across your devices* | Syncthing isn't set up on this machine. Follow the three steps on the card ([Device Sync → The Devices tab](Device-Sync#the-devices-tab)); it is optional. |
| The connection pill says `offline – retry` and a banner says *"cwm is not reachable"* | The agent stopped answering. Start it with `cwm dashboard`, then press **retry** (or click the pill). |
| The page doesn't update by itself | It falls back to refreshing every 15 seconds while visible; the connection pill shows when data last arrived (`live 12s ago`). Press `r` to refresh now. |
| An old `#wip` bookmark | Still works: it opens the **handoff** tab (renamed in v0.7.2). |

### Sessions and launching

| Problem | Fix |
|---|---|
| `unknown project "x" — no ~/repos/x and no entry in …/repos.tsv` | Clone the repo into `~/repos/x` once, or open it through cwm on a device where it exists, and let `repos.tsv` sync. |
| `workspace … does not exist` | Run `cwm init`, or wait for Syncthing to restore the folder on a new device. |
| A session from another device doesn't show up | Check `cwm devices` (connected, 100%) and that the session was started through cwm (pinned folder), not plain `claude`. |
| `git clone` fails during `cwm open` | Check git access on this device: `cwm doctor --net` tests SSH to GitHub. |
| WIP push failed | Read the tail of `~/.cwm/logs/wip.log` (shown by `cwm doctor`). Pushes are never forced, so a diverged `sync/<host>` branch needs a manual fix. |

### Sync

See the [troubleshooting table in Device Sync](Device-Sync#troubleshooting-sync).

## The debug bundle

*v0.6.1.* One report with everything a maintainer needs, redacted for you:

- **Dashboard:** press **copy debug logs** (Health tab, the statusline, the
  command palette, or the ⋯ / **more** menu on small screens; shortcut `d`). It is copied to the clipboard; if the
  browser blocks that, a window shows the text, already selected.
- **Terminal:** `cwm debug --copy`, or `cwm debug > debug.txt`.

It contains: cwm version and commit, OS and Go version, the agent (pid, port,
bind, uptime), `cwm service status`, where cwm found `claude` and the `PATH`
it searched, the `config.toml` keys, workspace and account names with counts,
Syncthing status, `cwm doctor`, about 200 lines of `~/.cwm/logs/` (agent,
terminal launches, WIP, Syncthing), and the agent's last API errors.

It never contains your credentials: tokens and values under secret-looking
keys, 64-character hex strings, e-mail addresses and private keys are
replaced, your home folder becomes `~`, and your user name is removed from
paths. Account folders and `.credentials.json` are not read at all. Repo and
project names, hostnames in log lines and anything unusual you typed can
still be there, so read it once before posting.

## Still stuck?

1. Copy the [debug bundle](#the-debug-bundle) (or run `cwm version` and
   `cwm doctor --json` on v0.6.0). *Since v0.7.2*, **copy version info** in
   the dashboard's About window gives the exact build in one line.
2. Check the [FAQ](FAQ).
3. Open a [bug report](https://github.com/Mr-JoE1/cwm/issues/new?template=bug_report.yml)
   and paste it. [Reporting Issues](Reporting-Issues) explains what else to
   attach and how to redact by hand.

---

**See also:** [FAQ](FAQ) · [Reporting Issues](Reporting-Issues) · [Device Sync](Device-Sync) · [Auto-Start & Service](Auto-Start-and-Service)
