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
checks (never with the SSH probe).

### Normal warnings on a fresh install

On a new Go install, before your first launch, these warnings are expected and
harmless:

```text
warn: settings.json missing — hooks not wired (generated when a launch dir is assembled; run `cwm init`)
warn: no hook scripts in ~/.cwm/workspace/hooks — the Go kit wires hooks via settings.json; …
warn: CLAUDE_CONFIG_DIR not exported in ~/.bashrc or ~/.profile — run `cwm init` or the cwm bootstrap
warn: syncthing not reachable (optional per machine — cwm pair sets it up): …
```

Several checks date from the v0.1 bash kit. The Go binary sets
`CLAUDE_CONFIG_DIR` and wires its hooks per launch, so the `config-dir` and
`hook-scripts` warnings don't affect it.

## The checks, one by one

| # | Name (`--json`) | What it checks | If it isn't `ok` |
|---|---|---|---|
| 1 | `workspace` | `~/.cwm/workspace` exists | **FAIL.** Run `cwm init`, or on a new device, pair Syncthing so the folder is restored. |
| 2 | `settings` | `workspace/settings.json` exists and wires hooks (`"hooks"` and `"SessionStart"` keys) | Warn. Expected with the Go binary, whose hooks live in each launch folder's generated `settings.json`. Only the bash kit needs this file. |
| 3 | `hook-wired` | Every hook command named in that `settings.json` exists and is executable | Only appears on a problem. **FAIL** if a wired hook is missing (re-run `cwm init` or the bash-kit bootstrap); warn if it isn't executable (`chmod +x`). |
| 4 | `hooks-executable` | Summary: all wired hook commands are fine | Only appears when hooks are wired. |
| 5 | `hook-scripts` | Bash-kit hook scripts exist in `workspace/hooks` | Warn. Harmless with the Go binary. |
| 6 | `stignore` | `workspace/.stignore` (the sync ignore rules) exists | Warn. Run `cwm init` to write it. Without it, machine-local files could sync. |
| 7 | `claude` | `claude` is on `PATH` and its version is **≥ 2.1.234** | Warn. Install or upgrade Claude Code. Older versions can't pin session folder names, so cross-device resume breaks. |
| 8 | `config-dir` | `CLAUDE_CONFIG_DIR` is exported in `~/.bashrc` or `~/.profile` | Warn. Bash-kit check; the Go binary sets it per launch. Harmless unless you use the bash kit. |
| 9 | `repos-tsv` | `workspace/repos.tsv` is readable and every line is `name<TAB>url` | Warn if unreadable (no repos recorded yet: open one through cwm) or if lines are malformed (fix or delete them). |
| 10 | `session-folders` | No dash-prefixed (path-named) session folders in `projects/` | Warn, with the folder names. These came from plain `claude` launches and won't resume on another OS. Launch through `cwm open` from now on. |
| 11 | `wip-log` | Shows the last 3 lines of `~/.cwm/logs/wip.log` | Always `ok`. Read the lines for failed WIP pushes. |
| 12 | `ssh` (`--net` only) | `ssh -T git@github.com` authenticates | Warn. Set up an SSH key for GitHub, or clone-on-demand and WIP pushes over SSH will fail. |
| 13 | `syncthing` | The local Syncthing API answers | Warn. Optional per machine. Install and start Syncthing, or run `cwm pair --start`. See [Device Sync](Device-Sync). |

## Common problems

### Installing

| Problem | Fix |
|---|---|
| `curl: (22) … 404` on the one-line installer | The installer URLs go live with v0.6.0. Until then, see [Installation](Installation#install-from-source-or-main). |
| `checksum mismatch … nothing was installed` | The download was corrupted or tampered with. Try again. If it repeats, [open an issue](Reporting-Issues). Never bypass the check. |
| `cwm: command not found` after installing | Open a new terminal (the `PATH` change applies to new shells), or run `export PATH="$HOME/.local/bin:$PATH"`. |
| `autostart could not be installed` / `could not open the dashboard` during install | The installer fetched a release without v0.6 features (v0.5.0), or your session has no service manager. Run `cwm version`, then `cwm service install` or `cwm dashboard` by hand. |
| Windows SmartScreen or Defender blocks `cwm.exe` | See [Windows SmartScreen](Windows-SmartScreen). |

### Dashboard

| Problem | Fix |
|---|---|
| `unauthorized — run cwm dashboard, or sign in at /login` | Your cookie expired or the key was rotated. Run `cwm dashboard`, or open `/login` and paste the `token` from `~/.cwm/server.toml`. |
| `forbidden: unexpected Host header` | You opened the dashboard under a name it doesn't accept. Use `http://127.0.0.1:<port>` or `http://localhost:<port>`. For other names, see `--allow-host` in [Auto-Start & Service](Auto-Start-and-Service#exposing-the-dashboard-on-a-network-advanced). |
| `no free port in 47800-47809` | Ten other things hold those ports. Start with `cwm agent --port N` (or `cwm gui --port N`). |
| `the agent did not answer within …` | Read `~/.cwm/logs/agent.log`. Check `cwm service status`, and stop a stuck agent with `cwm service stop`. |
| Resume or Add account shows a command to copy instead of opening a window | No terminal was found (headless machine, no `DISPLAY`/`WAYLAND_DISPLAY`, or no supported terminal installed). Run the command in any terminal, or set `$TERMINAL` (Linux). |
| `unknown project … not in the workspace manifest` | Open the repo once with `cwm open <name>` in a terminal, so it is recorded in `repos.tsv`. |
| Devices tab says Syncthing isn't configured | Install and start Syncthing ([Device Sync](Device-Sync)). |
| The page doesn't update by itself | It falls back to refreshing every 15 seconds while visible. Press `r` to refresh now. |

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

## Still stuck?

1. Run `cwm version` and `cwm doctor --json`.
2. Check the [FAQ](FAQ).
3. Open a [bug report](https://github.com/Mr-JoE1/cwm/issues/new?template=bug_report.yml),
   after reading [Reporting Issues](Reporting-Issues) on what to attach and how
   to redact personal data.

---

**See also:** [FAQ](FAQ) · [Reporting Issues](Reporting-Issues) · [Device Sync](Device-Sync) · [Auto-Start & Service](Auto-Start-and-Service)
