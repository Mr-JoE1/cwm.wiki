Start with **`cwm doctor`**: it runs local health checks and tells you what to
fix. This page explains every check, then covers common problems that doctor
can't see.

## Running doctor

```sh
cwm doctor              # local checks only: fast, works offline
cwm doctor --net        # also probes SSH access to GitHub
cwm doctor --json       # machine-readable, for scripts and bug reports
cwm doctor --fix        # v0.8: one maintenance pass first, then the checks
```

Each line starts with `ok:`, `warn:`, `FAIL:` or `skip:`, followed by a summary such as
`doctor: 12 ok, 0 warn, 0 fail, 1 skipped`. The exit code is `1` only when a check
**fails**. Warnings are advice. The dashboard's **Health** tab shows the same
checks (never with the SSH probe), explained in plain words: see
[The Health tab](#the-health-tab).

### Normal output on a fresh install

A fresh install is quiet: checks for things that don't exist yet (a
`settings.json`, `repos.tsv`, session folders) report `ok`. *Since v0.8* the
old `CLAUDE_CONFIG_DIR not exported in ~/.bashrc` warning is gone: capture
mode needs no shell setup at all, and the new **claude-reads-from** check
does the opposite job (below). What can remain is harmless:

```text
skip: syncthing not reachable (optional per machine — cwm pair sets it up): …
```

The dashboard behaves the same way: on a machine where Syncthing isn't set up
yet, the **Devices** tab shows a three-step setup card instead of an error
([Device Sync → The Devices tab](Device-Sync#the-devices-tab)), and nothing
lands in the debug bundle's *recent API errors*.

### One command for the fixes cwm can do itself

*v0.8.* `cwm doctor --fix` runs one maintenance pass of the agent right now
(the generated `.stignore`, the `history.jsonl` conflict merge, the links of
login-only dirs, the MCP bridge, cwm's hooks in `settings.json`, session
mirroring), saves the live login into an empty vault entry of the default
account, or makes the vault login live when there is no live login, and then
runs the checks. The agent does the same pass on its own every few seconds
to minutes, so most of these warnings clear by themselves. `--fix` never
touches a config from before v0.8: migrate first.

## The Health tab

*Since v0.7.2* the dashboard's Health tab (shortcut `6` since v0.9.0, `5` before; `~/cwm/health`) reads
like a boot log. It runs the same checks as `cwm doctor`; the check ids and
`/api/doctor` are unchanged.

<p align="center">
  <img alt="Health tab, dark theme: the summary bar, failing and warning checks first with a plain title, a one-line reason, the fix command with Copy, and Run or run in terminal" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v090-health-dark.png" width="100%">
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
- **Run** (*v0.9.0*): checks that `cwm doctor --fix` repairs (`stignore`,
  `mcp-bridge`, `cwm-hooks`, `settings`, `vault`) also get a **Run** button,
  here and in Home's **Needs attention**. It shows what the fix will do and
  asks before applying; then the line reads `[  OK  ]` and the check clears,
  or `[FAILED]` with the reason. Every other fix is marked *run in terminal*.
  See [Dashboard Tour → Health](Dashboard-Tour#health).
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
| `cwm-path` | background service can't find cwm | Its PATH has no cwm folder; Claude Code started the same way (desktop app, IDE) could not run cwm's hooks. | `cwm service install` (macOS), `cwm service install && systemctl --user restart cwm-agent` (Linux), the user-Path PowerShell line from the check (Windows) |
| `claude` | claude not found | The desktop app and the VS Code extension do not put claude on PATH; cwm found no standalone CLI. *Since v0.8.1 this is the first row.* | (the install command from the check) |
| `claude-bundled` | claude comes with an app | *v0.8.1.* cwm uses the copy bundled with the Claude desktop app or the VS Code extension, but it updates with the app; a standalone CLI is more stable. **use this** says which copy cwm uses (nothing is saved). | (the install command from the check) |
| `claude` (Windows) | claude not found, with only the Microsoft Store Claude app | *v0.9.1.* The Store build of the desktop app downloads Claude Code the first time its **Code** tab runs a local session, into `%LOCALAPPDATA%\Claude-Data\claude_<id>\claude-code\<version>\<build>\claude.exe`. cwm finds it there ("the Claude desktop app (Microsoft Store)"). Before that first run there is nothing to find, and `cwm debug` notes that the Store app is installed. The app's own `WindowsApps\…\Claude.exe` is the desktop app, not Claude Code, so cwm never runs it. | Open the app's **Code** tab once and start a local session, then `cwm doctor`; or install the standalone CLI |
| `claude-binary` | claude is not on your PATH | cwm finds it, but your own terminals and IDEs will not. | (the PATH command from the check) |
| `claude-reads-from` | claude reads another folder | A persistent CLAUDE_CONFIG_DIR points plain claude and IDEs away from the workspace. Remove the line shown. | (the command from the check) |
| `migration` | cwm now captures all Claude Code activity | This workspace predates v0.8. Review the migration; nothing moves until you apply it. | `cwm migrate --dry-run` |
| `settings` | session hooks are not wired | The workspace settings.json has no SessionStart hook, so the repo list and handoff are not recorded. | `cwm doctor --fix` |
| `cwm-hooks` | cwm's hooks do not match the setting | settings.json and features.hooks disagree. | `cwm doctor --fix` |
| `mcp-bridge` | MCP servers are out of sync | A .claude.json lacks the workspace MCP servers. | `cwm doctor --fix` |
| `conflicts` | two versions of a file | Sync kept both; pick the one to keep. | `cwm conflicts` |
| `vault` | the default login is not in both places | Switching needs a saved copy in the vault; plain claude needs the live one. | `cwm doctor --fix` |
| `hook-scripts` | bash-kit hooks are wired but missing | settings.json calls hook scripts that are not there. | `cwm init` |
| `repos-tsv` | the repo list needs attention | cwm clones repos on other devices from repos.tsv. | `cwm open <name>` when it is not readable |
| `session-folders` | some sessions were started outside cwm | Plain `claude` created these folders; they do not follow you to your other devices. Isolated mode only. | `cwm sessions` |
| `diverged-sessions` | a session was continued on two devices | Both copies are kept; resume picks the newest. | `cwm doctor` |
| `stignore` | the sync ignore file is out of date | It must match the sync switches, or Syncthing shares the wrong files. | `cwm doctor --fix` |
| `syncthing` | sync is not set up | Optional. Syncthing keeps the workspace the same on all your devices. | `cwm pair --start` |
| `ssh` | GitHub SSH login failed | Private repos cannot be cloned until your SSH key works. | `ssh -T git@github.com` |

*v0.8:* the Health tab also has a **conflicts** card when Syncthing kept two
versions of `CLAUDE.md`, `settings.json` or another text file. Pick the
version to keep (or keep both, merged); the other goes to `~/.cwm/backups/`.
`cwm conflicts resolve` does the same ([Device Sync → Conflicts](Device-Sync#conflicts)).

A check without a plain title (for example `hooks-executable`) shows the
first part of its `cwm doctor` text as the title. Passing checks get a short
label instead, such as *workspace folder*, *Claude Code installed*, *claude
on PATH*, *Syncthing reachable* or *handoff log*.

## The checks, one by one

"Workspace" below is the workspace root of the mode: `~/.claude` in capture
mode, `~/.cwm/workspace` in isolated mode ([Capture vs. Isolated](Capture-vs-Isolated)).

| Name (`--json`) | What it checks | If it isn't `ok` |
|---|---|---|
| `home` | cwm can resolve its home folder (`~/.cwm`) | Only appears on a problem. **FAIL.** Run `cwm init`. |
| `workspace` | The workspace root exists | **FAIL.** Run `cwm init`, or on a new device, pair Syncthing so the folder is restored. |
| `claude-reads-from` | *v0.8, replaces `config-dir`.* Where Claude Code reads from: the workspace root, `.claude.json` and the credentials, all with `~`. In capture mode, that no **persistent** `CLAUDE_CONFIG_DIR` is set: an uncommented assignment in `~/.bashrc`, `~/.profile`, `~/.zshrc`, `~/.zprofile`, `~/.bash_profile` or `~/.zshenv` (sh, csh or fish syntax), the Windows user environment (`HKCU\Environment`, read only) or launchd (`launchctl getenv`) | **FAIL** in capture mode: plain `claude` and the IDEs would use another folder. The line names the file and line and gives a command that removes it (`sed -i.cwm-bak` for a profile line, a PowerShell `SetEnvironmentVariable(…, $null, 'User')` on Windows, `launchctl unsetenv` on macOS); open a new terminal afterwards. Warn on a pre-v0.8 config (migrate first). Always `ok` in isolated mode. |
| `migration` | *v0.8.* The config is from v0.8 or later | Warn: run `cwm migrate --dry-run`, then `cwm migrate` ([Migration](Migration)). cwm never migrates on its own. |
| `settings` | The workspace `settings.json` has cwm's `SessionStart` hook | `ok` when the file doesn't exist yet. Warn without the hook: `cwm doctor --fix`. |
| `cwm-hooks` | *v0.8.* cwm's hook entries in `settings.json` agree with `features.hooks` (present when on, absent when off) | Warn: `cwm doctor --fix`. |
| `hook-wired`, `hooks-executable` | Every hook command named in `settings.json` exists and is executable | **FAIL** if a wired hook is missing; warn if it isn't executable (`chmod +x`). A bare `cwm hook …` entry that the checker cannot find on its own `PATH` is the separate `cwm-path` warning. |
| `cwm-path` | The agent (or the shell running `cwm doctor`) finds `cwm` on its `PATH` | warn only; `cwm service install` records the installing `PATH`, cwm's folder first, in the systemd unit / launchd plist (*v0.8*, D97). |
| `hook-scripts` | Bash-kit hook scripts exist in `workspace/hooks` when `settings.json` wires them | Warn only then. |
| `stignore` | *v0.8.* The workspace `.stignore` equals the allow-list generated from the `[sync]` switches | Warn: `cwm doctor --fix` rewrites it. Hand edits are overwritten by design. |
| `mcp-bridge` | *v0.8, once `mcp.json` exists.* Every live `.claude.json` (the default's and each login-only dir's) has the workspace MCP servers | Warn: `cwm doctor --fix`, or wait for the next agent tick. |
| `conflicts` | *v0.8.* No Syncthing conflict copies (`*.sync-conflict-*`) of synced text files | Warn, with the files: pick a version on the Health tab or with `cwm conflicts resolve`. `history.jsonl` copies are merged automatically. |
| `vault` | *v0.8.* The default account's login is saved in the vault, and is also the live login. Checked by existence only (on macOS the Keychain item is looked up without reading the secret, so no prompt) | Warn: `cwm doctor --fix` saves the live login into an empty vault entry, or makes the vault login live when there is none. With neither: `cwm account login <name>`. |
| `desktop-app` | *v0.9.3.* Who the Claude desktop app is signed in to (account name, *an account cwm doesn't know*, signed out, not installed) and its Code-tab entries per account. Never shows a uuid. On Linux only when an app profile exists | Always `ok` (INFO). |
| `unknown-items` | *v0.8, capture mode.* Top-level items in `~/.claude` that cwm doesn't know | Always `ok` (INFO): *"Claude added X; it stays local"*. Unknown items never sync. |
| `claude` | cwm can find `claude` (see [Claude Code not found](#claude-code-not-found)) and its version is **≥ 2.1.234** | Warn. Install or upgrade Claude Code. Older versions can't pin session folder names, which isolated mode and parallel accounts use. |
| `claude-binary` | The exact `claude` file cwm uses, its source (`$CWM_CLAUDE`, `config.toml claude_path`, `PATH`, or *standalone install, found in a well-known install folder*) and what it answered when probed (`verified: 2.1.319 (Claude Code)`) | `ok` when its folder is on `PATH`. Warn when it is verified but its folder isn't on `PATH`. The line ends with the command that fixes it. |
| `claude-bundled` | *v0.8.1.* Only a copy bundled with the Claude desktop app or the VS Code extension was found (replaces `claude-binary`) | Warn, never a failure (exit code 0): it works, but updates with the app. The line ends with the standalone install command. No PATH advice: the folder name carries the app version. |
| `claude-cleared` | A saved `claude_path` stopped being Claude Code and cwm cleared it | Always `ok` (informational). See [A stale or wrong claude binary](#a-stale-or-wrong-claude-binary). |
| `path-duplicates` | Your `PATH` lists some folders more than once | Always `ok` (informational). See [Duplicate PATH entries](#duplicate-path-entries). |
| `repos-tsv` | `workspace/repos.tsv` is readable and every line is `name<TAB>url` | `ok` when it doesn't exist and there are no session folders yet. Warn if unreadable or malformed. |
| `session-folders` | No dash-prefixed (path-named) session folders in `projects/` | Isolated mode: warn, with the names; these came from plain `claude` runs and won't resume on another OS. Capture mode: always `ok`, because such folders are normal there and cwm mirrors them per repo. |
| `diverged-sessions` | *v0.8, once a session has copies from several devices.* No session was continued on two devices before they synced | Warn, with the short ids: both copies are kept, and resume picks the one with the newest entry. |
| `wip-log` | The last 3 lines of `~/.cwm/logs/wip.log` | Always `ok` (the dashboard calls it *handoff log*). |
| `wip-on-branch` | *v0.9.2, only when found.* The HEAD of a clone listed in `repos.tsv` (under the repos root), or of the current folder, is a `wip: <this host> …` commit by claude-sync, which cwm ≤ 0.9.1 left on your branch | Warn: `git reset HEAD~1` on that branch (keeps your files). |
| `ssh` (`--net` only) | `ssh -T git@github.com` authenticates | Warn. Set up an SSH key for GitHub. |
| `syncthing` | The local Syncthing API answers | Skipped (or warn) when not set up: optional per machine. Install and start Syncthing, or run `cwm pair --start`. See [Device Sync](Device-Sync). |

The exit code is unchanged in v0.8: `1` when any check **fails**, `0`
otherwise.

## Claude Code not found

**Symptoms:** the dashboard shows *"Claude Code is needed first"* when you
press **Add account** or **Resume**, or a command prints
`claude (Claude Code) not found. The Claude desktop app and the VS Code extension do not put `claude` on PATH. cwm looked on PATH; in install folders (…); in the desktop app (…); in editor extensions (…) — install it with: …`.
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
   shims; then `npm prefix -g`;
5. *v0.8.1:* the copy bundled with the **Claude desktop app**:
   `%APPDATA%\Claude\claude-code\<version>\claude.exe` on Windows (also inside
   the app package's `LocalCache\Roaming`, where the file really lives when
   the app runs virtualised, and below
   `%LOCALAPPDATA%\AnthropicClaude\app-<version>\` for older installs),
   `~/Library/Application Support/Claude/claude-code/<version>/claude.app/Contents/MacOS/claude`
   on macOS (*v0.8.3*; v0.8.1 looked for `<version>/claude` and missed it).
   *v0.8.3:* cwm also looks one and two folders below `<version>`.
   *v0.9.1:* the **Microsoft Store** build keeps it under
   `%LOCALAPPDATA%\Claude-Data\claude_<id>\claude-code\<version>\<build>\claude.exe`
   (and `%LOCALAPPDATA%\Packages\Claude_<id>\LocalCache\Roaming\Claude\claude-code`);
   when one version has several build folders, the newest by modification time wins;
6. *v0.8.1:* the copy bundled with the **Claude Code extension** for VS Code,
   VS Code Insiders, Cursor, Windsurf, VSCodium and VS Code Server:
   `<editor>/extensions/anthropic.claude-code-<version>[-<platform>]/resources/native-binary/claude`
   (`claude.exe` on Windows) under `~/.vscode`, `~/.vscode-insiders`,
   `~/.cursor`, `~/.windsurf`, `~/.vscode-oss`, `~/.vscode-server`,
   `~/.vscode-server-insiders` (on Windows under `%USERPROFILE%`).

For 5 and 6, cwm takes the highest version in each place (compared as
numbers, so 2.1.319 beats 2.1.99) and checks at most two copies per place.
*v0.8.3:* it checks the newest copy of every place before any second copy,
and the reports (doctor, the debug bundle) always list the newest desktop
copy. When both a desktop and an extension copy work, the newer Claude Code
wins; on a tie the desktop app's copy wins, because it is more stable than
an editor extension's. `cwm doctor`'s `claude-bundled` line says which copy
was chosen and why.

**The desktop app is installed but cwm doesn't list its copy?** Run
`cwm debug`. If a version folder exists with no `claude.exe` in it, the
bundle says so, for example `bundled: desktop app dir found
(~\AppData\Roaming\Claude\claude-code\2.1.328) but no claude.exe inside;
entries: …`. That usually means the app is still downloading its copy, or
(MSIX) the real file is in the app package's `LocalCache`. Open the desktop
app's **Code** tab once, or include that line in your bug report.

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

**Only the Claude desktop app or the VS Code extension installed?** Neither
puts `claude` on `PATH`; each ships its own copy (*v0.8.1*). cwm uses that
copy, so everything works, and `cwm doctor` warns (`claude-bundled`, exit code
0). cwm never saves this path as `claude_path` and never suggests putting it
on `PATH`: the folder carries the app's version and changes with every app
update, so cwm looks it up again each time. For a `claude` in your own
terminals, and one that doesn't change under you, install the standalone CLI
with the command below.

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
`FAIL: claude not found. … 1 candidate(s) found but not Claude Code: <path>: <reason> — install Claude Code: …`,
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
| A session from another device doesn't show up | Check `cwm devices` (connected, 100%) and that `sync.sessions` is on (`cwm config get sync.sessions`). In capture mode, `cwm sessions resume <id> --dry-run` shows where cwm will put it on this machine. |
| Plain `claude` isn't logged in, or logs in as the wrong account | `cwm account list` shows the default; `cwm account use <name>` swaps its login in. `cwm doctor` (check `vault`) says whether the live login is missing. A `CLAUDE_CONFIG_DIR` in your shell sends `claude` elsewhere: check `claude-reads-from`. |
| After `cwm account use`, a running Claude still uses the old account | Expected: open sessions keep their login until restarted. Restart them. |
| A second account (`cwm run --account`) doesn't see a new skill or `CLAUDE.md` (Windows) | Its login-only dir links to the workspace; where Windows refused a file symlink cwm used a hard link, which an atomic save can break. The next `cwm run` or agent tick re-links and merges it back; `cwm doctor --fix` does it now. |
| `git clone` fails during `cwm open` | Check git access on this device: `cwm doctor --net` tests SSH to GitHub. |
| WIP push failed | Read the tail of `~/.cwm/logs/wip.log` (shown by `cwm doctor`). Pushes are never forced, so a diverged `sync/<host>` branch needs a manual fix. *Since v0.9.2* a failed push leaves nothing behind: the snapshot never touches your branch, index or files. |
| Resume in the Claude desktop app fails: `--desktop opens the Claude Desktop app and can't run non-interactively (… or redirected output)` | *Fixed in v0.9.2.* `claude --desktop` needs a terminal on stdin and stdout, and cwm 0.9.1 ran it without one. cwm now opens a terminal window that hands the session to the app and closes itself. If no terminal can be opened, or the hand-off fails, cwm opens the app in the session's folder and shows `claude --resume <id>` for you to copy. From your own terminal, `cwm sessions resume <id> --with desktop` always worked. |
| Desktop app opens the other account | The Claude desktop app has its own sign-in. *Since v0.9.3* cwm reads which account it is on (the plain `lastKnownAccountUuid` in the app's `config.json`, never its encrypted tokens). Start claude for an account, and `cwm run --account <name> --with desktop`, open the app only when it is signed in to that account; otherwise the account opens in a terminal and the toast names who the app is on (*another account* = one cwm doesn't know, *nobody* = signed out). Check with `cwm desktop status` or Health → Desktop app. To use the app as that account, switch accounts in the app (cwm will switch it for you in v0.9.4). |
| Resumed session doesn't show in the desktop app | The app lists Code-tab sessions per account, so a session made under one account is missing while the app is signed in to another (the transcript itself is shared). *Since v0.9.3* cwm adds the session's entry to the app's account before the hand-off, and the window notes when the session ran as another account. Entries added while the app runs appear after it restarts. Share every entry with `cwm desktop sync-sessions` (`--dry-run` first; opt out with `features.desktop_session_share false`). Each hand-off is in `~/.cwm/logs/handoff.log` (the exit code; claude's own messages only show in its window, which stays ~4 s). Also check: the app is ≥ 1.1.9669, the session isn't open in another terminal, and `cwm debug` → `== desktop app ==`. |
| A `wip: <host> <time>` commit by claude-sync is on your branch (`wip-on-branch`) | cwm ≤ 0.9.1's session-end hook committed onto your current branch, and could add nested repos such as `.claude/worktrees/…` as gitlinks. *Since v0.9.2* the snapshot is built in a temporary index and pushed straight to `sync/<host>`, skipping nested repositories. To undo an old commit, run `git reset HEAD~1` on that branch (it keeps your files); if it was already pushed elsewhere, coordinate first. |

### Migration

| Problem | Fix |
|---|---|
| `open …\.cwm\state\agent.lock: The process cannot access the file because it is being used by another process` (v0.8.1 / v0.8.2, Windows) | The backup tried to copy the running agent's lock. Fixed in v0.8.3, which leaves runtime files out and pauses the agent. Upgrade, then run `cwm migrate clean` (or just `cwm migrate`, which cleans up first) and `cwm migrate` again. |
| `the cwm agent is running — stop it first: cwm service stop …` | The agent holds its lock but didn't answer, or it is older than v0.8.3. Run `cwm service stop`, then `cwm migrate`, then `cwm service start`. |
| `another migration is running … wait for it to finish` | The dashboard (or another terminal) is migrating. Follow it in **Settings**, or wait and retry. |
| `… is locked by another process (likely …) and this migration needs it` | A file the migration must read or write is open in another program, usually a running Claude Code. Close every claude session, the desktop app and the editor extension, then retry. Nothing was changed, and the partial backup was removed. |
| `backup: warning: not backed up (locked by …)` | A file outside the migration was locked. It was left where it is, and a rollback won't touch it either. Nothing to do. |
| `cwm migrate list` shows `incomplete backup` | A run that failed while backing up left it. It is never a rollback target: run `cwm migrate clean`. See [Migration → Incomplete backups](Migration#incomplete-backups). |
| The plan imports the live login as a new account `default` although you have one | Fixed in v0.8.3: the login goes to your only (or default) account when it has no saved login. If the plan warns that the live login is a *different* Claude account, it really is; log in to the right one (`claude /login`) first, or rename the new account afterwards. |
| `cwm doctor` says the vault has no saved copy of the default account's login | `cwm doctor --fix` saves it, also before you migrate (v0.8.3). |

### Sync

See the [troubleshooting table in Device Sync](Device-Sync#troubleshooting-sync).

## The debug bundle

*v0.6.1.* One report with everything a maintainer needs, redacted for you:

- **Dashboard:** press **report a bug** (*v0.8.1*: the Health tab, the About
  window, and *since v0.9.0* the header's ⋯ menu instead of the statusline). It copies the report and opens the bug form in a new
  tab with your cwm version filled in; paste the report into *Debug logs*.
  **copy debug logs** (Health tab, the command palette, the header's ⋯ menu,
  the **more** sheet on a phone; shortcut `d`) only copies it. If the browser blocks the
  clipboard, the toast offers **copy debug logs** again, or a window shows the
  text, already selected.
- **Terminal:** `cwm debug --copy`, or `cwm debug > debug.txt`.

It contains: cwm version and commit, OS and Go version, the agent (pid, port,
bind, uptime), `cwm service status`, where cwm found `claude` and the `PATH`
it searched, the `config.toml` keys, workspace and account names with counts,
Syncthing status, `cwm doctor`, about 200 lines of `~/.cwm/logs/` (agent,
terminal launches, WIP, Syncthing), and the agent's last API errors.

It never contains your credentials: tokens and values under secret-looking
keys, 64-character hex strings, e-mail addresses and private keys are
replaced, your home folder becomes `~`, and your user name is removed from
paths, also from Claude Code's dash-encoded folder names (`F--Home-<user>-…`)
and from homes on any drive (`F:\Home\<user>\…`) (*v0.8.1*). Session folder
names are shown as `<project-N>` with their session counts, everywhere in the
report, so repo names stay out of public issues; `cwm debug --show-projects`
prints them for local use. Account folders and `.credentials.json` are not
read at all. Hostnames in log lines and anything unusual you typed can still
be there, so glance over it before posting.

## Still stuck?

1. Check the [FAQ](FAQ).
2. In the dashboard click **report a bug** (*v0.8.1*): it copies the
   [debug bundle](#the-debug-bundle) and opens the
   [bug form](https://github.com/Mr-JoE1/cwm/issues/new?template=bug_report.yml).
   Say what went wrong in 2–3 lines and paste the logs. Without the dashboard:
   `cwm debug --copy`. [Reporting Issues](Reporting-Issues) has the details.

---

**See also:** [FAQ](FAQ) · [Reporting Issues](Reporting-Issues) · [Device Sync](Device-Sync) · [Auto-Start & Service](Auto-Start-and-Service)
