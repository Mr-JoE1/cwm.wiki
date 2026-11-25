Since v0.6, a small per-user **agent** serves the dashboard in the background,
and `cwm service` makes it start at login and open the dashboard in your
browser. Everything is per user: no admin rights, no system service.

> [!NOTE]
> This page describes v0.6, which is on `main` but not yet in a tagged release
> (v0.5.0 only has the foreground `cwm gui`).

## The agent

```sh
cwm agent                    # run the agent in the foreground (what autostart runs)
cwm dashboard                # open the dashboard; starts the agent in the background if needed
cwm dashboard --no-open      # print the sign-in link instead of opening a browser
cwm dashboard --wait 30      # wait up to 30 s for an agent to appear before starting one
cwm gui                      # foreground agent that also opens the browser (Ctrl-C stops it)
```

- **One per user.** A second `cwm agent` finds the running one, opens the
  browser there (unless `--no-open`) and exits.
- **Stable address.** It binds `127.0.0.1` on the first free port in
  47800–47809 (or `--port N`), and reuses that port next time.
- **Persistent key.** The dashboard key lives in `~/.cwm/server.toml` (mode
  0600) and survives restarts, so a bookmarked dashboard keeps working. The
  agent never writes the key to its log.
- **Log:** `~/.cwm/logs/agent.log` when started in the background.

## Turn on autostart

```sh
cwm service install              # start the agent at login and open the dashboard once per login
cwm service install --no-open    # start the agent at login, but don't open the browser
```

The one-line installer runs `cwm service install` for you (skip it with
`--no-service`). `install` also makes sure an agent is running right away.
On Linux and macOS the unit/plist also records the `PATH` that `install` runs
with (cwm's folder first), so the agent finds `cwm` and your tools; run it
again from your terminal after changing `PATH`. To change the open-at-login choice, run `cwm service install` again with or
without `--no-open`.

## Manage it

| Command | What it does |
|---|---|
| `cwm service status` | Shows each autostart item (installed / missing) and whether the agent is running (pid, address, version) |
| `cwm service start` | Starts the agent through the service manager, or directly if there is none |
| `cwm service stop` | Stops the agent (through the service manager, then the reported pid) |
| `cwm service uninstall` | Removes the autostart entries. A running agent keeps running until `cwm service stop` or logout. |
| `cwm service rotate-token` | Writes a new dashboard key (see below) |
| `cwm service install --open-only --url URL` | Installs only the login opener for a dashboard served somewhere else (waits up to 120 s for the URL, then opens it) |

Add the global `--dry-run` (or set `CWM_SERVICE_DRYRUN=1`) to any of them to
print the plan without changing anything.

## What gets installed, per OS

| OS | Agent at login | Dashboard opener at login |
|---|---|---|
| **Linux** with a systemd user session | `~/.config/systemd/user/cwm-agent.service` (`cwm agent --no-open`, restarts on failure), enabled with `systemctl --user enable --now` | `~/.config/autostart/cwm-dashboard.desktop` (XDG autostart) running `cwm dashboard --wait 30` |
| **Linux** without systemd user sessions | — | The same `.desktop` entry, which starts the agent itself at your next graphical login |
| **Windows** | Task Scheduler task **`cwm agent`** for your user, at logon, running `cwmd.exe agent --open` without a console window. If Task Scheduler refuses, an entry under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` instead. | Part of the task (`--open`) |
| **macOS** | LaunchAgent `~/Library/LaunchAgents/io.github.mr-joe1.cwm.agent.plist` (restarts if it crashes) | LaunchAgent `io.github.mr-joe1.cwm.dashboard.plist` (runs once at login) |

With `--no-open`, the opener is left out (Linux, macOS) or the task runs
without `--open` (Windows).

**Windows extras:** `cwmd.exe` is the same program linked as a GUI app, so
nothing flashes a console. Double-click `cwmd.exe` to start the agent and open
the dashboard. Double-clicking `cwm.exe` in Explorer also opens the dashboard
instead of flashing the help text.

> [!WARNING]
> **Verification status.** The autostart plans for all three OSes are covered by
> unit tests with a fake runner, and the installer harness runs in CI with the
> service step in dry-run mode. Autostart on real **Windows** and **macOS**
> machines hasn't been verified end to end yet (it is part of the v1.0
> real-hardware matrix). If something doesn't work, `cwm service status` and
> `~/.cwm/logs/agent.log` are the first things to check. Please
> [report it](Reporting-Issues).

## Rotate the dashboard key

```sh
cwm service rotate-token
```

This writes a new key to `~/.cwm/server.toml`. A running agent switches to it
within a few seconds, and **every old link, bookmark, cookie and open live
stream stops working at once**. The command prints a fresh sign-in link. Or just
run `cwm dashboard`. Rotate the key if you think it leaked, for example after
pasting a sign-in link somewhere.

## Signing in

The link `cwm dashboard` opens is `http://127.0.0.1:<port>/?t=<key>`. The page
swaps the key for an HttpOnly cookie (valid 30 days) and drops it from the
address bar. If the cookie is gone, run `cwm dashboard` again, or open
`http://127.0.0.1:<port>/login` and paste the `token` value from
`~/.cwm/server.toml`.

## Exposing the dashboard on a network (advanced)

The agent listens on loopback only unless you say otherwise:

```sh
cwm agent --bind 192.168.1.10 --allow-host nas.lan
```

- `--bind` is the only way to change the address (never config or env), and the
  agent warns that the connection is **plain HTTP**. Put a TLS reverse proxy in
  front of it.
- The `Host` allow-list grows by exactly the bind IP and each `--allow-host`
  (`H` means `H:<port>`, `H:P` matches exactly).
- `cwm gui` refuses `--bind`. Autostart always binds loopback.

---

**See also:** [Dashboard Tour](Dashboard-Tour) · [Installation](Installation) · [Security Model](Security-Model) · [Troubleshooting](Troubleshooting)
