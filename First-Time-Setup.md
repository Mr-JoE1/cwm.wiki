The first time you open the dashboard on a device that isn't set up yet, cwm
shows a four-step **setup wizard** instead of the tabs. This page walks through
it, and shows the same steps in a terminal.

<p align="center">
  <img alt="Setup wizard, dark theme: the step rail on the left, the current step card with its command, and the setup log below it" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v072-wizard-dark-1440.png" width="100%">
</p>

## When the wizard appears

The dashboard checks `GET /api/state` on load. If the workspace isn't
initialized **or** no account exists yet, the wizard opens at the first step
that's missing. The one-line installer has already run `cwm init`, so after a
normal install the wizard starts at **Add account**.

**Skip setup and open the dashboard** (at the bottom) hides the wizard for the
current browser session. It comes back in a new session for as long as setup
is incomplete.

Opening the dashboard:

```sh
cwm dashboard            # opens it, starting the background agent if needed
```

The installer opens it for you, and with autostart it opens at every login
([Auto-Start & Service](Auto-Start-and-Service)).

## Step 1 · Initialize

**Initialize workspace** runs the same code as `cwm init` (the plain,
non-interactive path: no account login, no migration). *v0.8:* it records
capture mode, so `~/.claude` is the workspace root, and writes its
`.stignore`. If `~/.claude` already exists it is **adopted in place**:
nothing moves, and the current Claude login is saved in the vault as the
account `default`, so the wizard can skip **Add account**. It creates:

```text
~/.claude/             the workspace root (capture mode): projects/, skills/, … , .stignore
~/.cwm/
├── config.toml        mode, [sync], [features], [display], accounts, default account
├── accounts/          the credential vault, one folder per login (mode 0700)
├── backups/           copies made before migrations, switches and removals
├── state/  logs/
```

In isolated mode the workspace root is `~/.cwm/workspace` instead
([Capture vs. Isolated](Capture-vs-Isolated)). A cwm v0.7 layout is not
changed by the wizard; the dashboard shows a migration banner instead
([Migration](Migration)).

It's safe to run again: existing data is kept. Afterwards the wizard shows the
health checks (the same ones as `cwm doctor`, see [Troubleshooting](Troubleshooting)).

## Step 2 · Add account

Type a short name for the login, for example `work` or `main`: lowercase
letters, digits and dashes, 1–32 characters, starting with a letter or digit,
and not all digits.

**Add account** opens a **terminal window** running `cwm account add <name>`.
That runs `claude auth login` with the new account's vault folder as its
config folder; an existing live login is never logged out. Finish the Claude login there. The page checks every two seconds and
moves on by itself when the account appears.

| OS | Terminal that opens |
|---|---|
| Linux | `$TERMINAL`, else the first one found of `x-terminal-emulator`, `gnome-terminal`, `konsole`, `xfce4-terminal`, `alacritty`, `kitty`, `xterm` |
| Windows | Windows Terminal (`wt.exe`) if installed, else a new console window |
| macOS | Terminal.app (driven through `osascript`) |

**No terminal available?** On a headless machine (no `DISPLAY` /
`WAYLAND_DISPLAY`, for example over SSH) the dashboard can't open a window.
It shows the exact command with a **Copy** button instead. Run it in any
terminal, and the wizard still picks up the new account.

> [!NOTE]
> Opening a real terminal window from the dashboard is covered by unit tests
> with a fake launcher, but hasn't yet been confirmed on every desktop
> environment, on Windows or on macOS. If it doesn't work for you, use the
> copied command, and please [report it](Reporting-Issues). In v0.8, logins
> and sessions move into a terminal inside the dashboard.

## Step 3 · Pair (optional)

Pairing syncs your workspace with another device ([Device Sync](Device-Sync)).
The step shows **this device's Syncthing ID** with a **Copy** button, and takes
the **other device's ID** (with or without dashes) plus an optional name.

- It needs Syncthing running on this device. Without it the step reports that
  Syncthing isn't reachable. Skip it and pair later from the Devices tab or
  with `cwm pair`.
- Run the same pairing on the other device, with this device's ID. Data flows
  once both sides have paired.

**Skip** goes straight to the last step.

## Step 4 · Done

<p align="center">
  <img alt="Setup wizard done screen, dark theme: cwm is ready, the next steps with copyable commands, key hints and the open the dashboard button" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v072-wizard-done-dark-1440.png" width="100%">
</p>

*Since v0.7.2* the done screen lists what to do next (open a repo with
`cwm open <name>`, resume a session, pair another device later with
`cwm pair --start`) and the main keys: `1`–`7` to switch section, `Ctrl` `K`
for the command palette, `/` to filter sessions, `?` for all shortcuts.

**open the dashboard** takes you to the tabs. Next, open a repo with
`cwm open <name>` or resume a session from the Sessions tab
([Sessions & Resume](Sessions-and-Resume)).

## The same setup in a terminal

```sh
cwm init                    # step 1 (the installer already did this)
cwm account add main        # step 2: runs `claude auth login` for the new account
cwm pair                    # step 3: prints this device's ID and what to run on the other one
cwm doctor                  # check everything
```

Coming from an existing Claude Code setup or the v0.1 bash kit? Import it
instead of starting empty: [Accounts → Import an existing setup](Accounts#import-an-existing-setup).

---

**See also:** [Dashboard Tour](Dashboard-Tour) · [Accounts](Accounts) · [Device Sync](Device-Sync) · [Troubleshooting](Troubleshooting)
