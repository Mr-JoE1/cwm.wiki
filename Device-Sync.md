cwm keeps your workspace identical on all your devices by syncing it
**peer-to-peer** with [Syncthing](https://syncthing.net). There is no cloud
service, no cwm server and no account to create. `cwm pair` does the Syncthing
setup for you, so you never need to open the Syncthing UI.

## How it works

```text
 Linux                                         Windows / macOS
 ~/.cwm/workspace/   ◀── Syncthing, P2P ──▶    %USERPROFILE%\.cwm\workspace\
   projects/  skills/  repos.tsv  …              projects\  skills\  repos.tsv  …
        │                                             │
   cwm open alpha                                cwm open alpha
   (pins the session folder to "alpha")          (same folder, same sessions)
        │                                             │
 ~/repos/alpha  ◀────── git (origin) ──────▶    ~\repos\alpha
```

- Only the **workspace folder** (`~/.cwm/workspace`) is shared, as one
  Syncthing folder with the fixed ID `cwm-workspace` on every device. Its
  local path can differ per device.
- Your **repos are not synced** by Syncthing. They come from git: cwm clones
  them on demand from the synced `repos.tsv`, and hands off uncommitted work
  through `sync/<host>` branches ([Sessions & Resume](Sessions-and-Resume#hand-off-uncommitted-work-wip)).
- Session folders are pinned to the repo name, so Linux, Windows and macOS
  read and write the same `projects/<repo>/` folder.

## What syncs and what never does

| Synced (inside `~/.cwm/workspace`) | Never synced |
|---|---|
| `projects/`: sessions and memory | `~/.cwm/accounts/`: logins (`.credentials.json`, `.claude.json`) |
| `skills/`, `agents/`, `commands/`, `rules/`, `plugins/`, `output-styles/` | `~/.cwm/launch/`: per-machine launch folders |
| `scheduled-tasks/`, `CLAUDE.md`, `history.jsonl` | `~/.cwm/config.toml`, `~/.cwm/server.toml` (dashboard key) |
| `repos.tsv` (repo list), `mcp.json` (MCP servers) | `~/.cwm/logs/`, `backups/`, `state/` |
| | Machine-local clutter inside the workspace, excluded by `.stignore`: `settings.json`, `settings.local.json`, `cache`, `debug`, `telemetry`, `statsig`, `shell-snapshots`, `session-env`, `paste-cache`, `file-history`, `backups`, `downloads`, `ide`, `chrome`, `todos`, `tasks`, `sessions`, `worktrees`, `logs`, `.DS_Store`, `Thumbs.db` |

Logins are safe by construction: the account folders live **outside** the
shared folder, so Syncthing never sees them. `cwm init` writes the workspace's
`.stignore`. The `(?d)` prefix on each rule lets Syncthing delete those files
when it needs to remove a directory.

## Pair two devices

You need Syncthing installed and running on **both** devices. The recommended
setup runs it as a service:

| OS | Install and start Syncthing |
|---|---|
| Debian / Ubuntu | `sudo apt install syncthing`, then `systemctl --user enable --now syncthing` (the cwm `.deb` recommends it) |
| Windows | `winget install Syncthing.Syncthing`, then start it once (or use a tray app such as SyncTrayzor) |
| macOS | `brew install syncthing`, then `brew services start syncthing` (or the Syncthing macOS app) |

Then pair, in four steps:

1. **Device A:** `cwm pair` prints A's device ID and the exact command to run on B.

   ```text
   device id: AAAAAAA-BBBBBBB-…
   folder:   cwm-workspace → /home/me/.cwm/workspace (sendreceive, staggered versioning 30d)

   on the OTHER device run: cwm pair AAAAAAA-BBBBBBB-… <a-name-for-this-device>
   both devices must run it — each side pairs once.
   ```

2. **Device B:** `cwm pair <A's ID> desktop`
3. **Device B:** `cwm pair` to print B's ID.
4. **Device A:** `cwm pair <B's ID> laptop`

Data starts flowing once both sides have paired. Every step is idempotent, so
running it again is always safe ("already paired — nothing to do").

**From the dashboard:** the setup wizard's *pair* step and the **pair a
device** form on the Devices tab run the same code. See
[The Devices tab](#the-devices-tab) below.

**No Syncthing service?** `cwm pair --start` starts one detached
`syncthing serve --no-browser` for the moment, if none is running. cwm never
installs, supervises or autostarts Syncthing. Set it up as a service for
everyday use.

## The Devices tab

The dashboard's third tab (shortcut `3`, `~/cwm/devices`) shows the same data
as `cwm devices`.

<p align="center">
  <img alt="Devices tab, dark theme: the sync onboarding card with three numbered steps and copyable commands, shown while Syncthing is not set up" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v072-devices-dark-1440.png" width="100%">
</p>

**Syncthing not set up yet.** *Since v0.7.2* the tab shows an onboarding card
instead of an error: *"Keep this workspace in sync across your devices"*,
with the note that sync is optional and goes peer to peer between your own
devices, never through a server. Three numbered steps, each with a command
and a **copy** button:

1. **install Syncthing**: the package command for your system
   (`sudo apt install syncthing`, `brew install syncthing` or
   `winget install Syncthing.Syncthing`, picked from your browser's OS). Any
   install works.
2. **start sync for cwm**: `cwm pair --start`. It sets up the shared
   workspace folder and prints this device's ID.
3. **pair the other device**: `cwm pair <device-id>`. Run steps 1 and 2 on
   the other device too, then pair each device with the other's ID.

The raw error, if there is one, sits behind **details**. The **pair a device**
form only appears once Syncthing answers, so there is no error text inside a
device-ID field any more. Until then the wizard's *pair* step shows `—` for
this device's ID, with a tooltip saying Syncthing is not running on this
device.

**Syncthing running.** The **pair a device** form shows **this device**'s ID
in Syncthing's own grouping (`AAAAAAA-BBBBBBB-…`, groups of seven) with a
**copy** button, a field for the **other device ID** and an optional
**name**. Below it, one row per paired device:

| Column | Shows |
|---|---|
| device | The name you gave it (or the first characters of its ID) |
| state | *online*, *syncing N%* with a small progress bar, or *offline* |
| id | The first seven characters; hover for the full, grouped ID |
| address | Where Syncthing reaches it |
| in / out | Data received and sent |

With no peers yet the tab says *"No paired devices yet. Pair one with the form
above, or run cwm pair on both devices."*

## Versioning and deletions

- **Deletions sync normally.** Delete a session on one device and it goes
  away on the others.
- **The safety net is versioning.** cwm configures the folder with Syncthing's
  *staggered* versioning, keeping old versions for **30 days**. Deleted or
  overwritten files can be recovered from `.stversions/` inside the workspace
  folder on the other devices (or through the Syncthing UI's *Versions*
  button).

(The v0.1 bash kit's advice to turn on "ignore delete" is withdrawn: with
versioning in place, ignoring deletes only leaves orphaned files on peers.)

## Check sync health

```sh
cwm devices
```

```text
ID       NAME              CONNECTED  ADDRESS                   IN         OUT        COMPLETION
7A2FQKX  desktop           yes        192.168.1.20:22000        412.0 MiB  38.0 MiB   100.0%
HX9B3CM  laptop            yes        192.168.1.21:22000        0 B        397.0 MiB  94.0%
```

With no peers yet it prints *(no paired devices yet — run cwm pair on both
devices)*. `cwm devices --json` returns the same data, and the dashboard's
[Devices tab](#the-devices-tab) shows it live. `cwm doctor` reports whether the local Syncthing
API is reachable.

## How cwm finds Syncthing

cwm reads Syncthing's GUI address and API key from its `config.xml`:

| OS | Location |
|---|---|
| Linux | `~/.local/state/syncthing/config.xml`, else `~/.config/syncthing/config.xml` |
| Windows | `%LOCALAPPDATA%\Syncthing\config.xml` |
| macOS | `~/Library/Application Support/Syncthing/config.xml` |

Custom setups (a moved GUI address, TLS, a `--home` directory) can point cwm at
the right endpoint with **`CWM_SYNCTHING_URL`** and **`CWM_SYNCTHING_API_KEY`**.

## Troubleshooting sync

| Symptom | Fix |
|---|---|
| `syncthing not configured` / `config has no API key` | Syncthing has never written its config. Start it once (`systemctl --user start syncthing`, or run `syncthing`), then run `cwm pair` again. |
| Paired, but nothing arrives | Both sides must pair with each other. Run `cwm pair` on each device and check `cwm devices` for `CONNECTED yes`. |
| `that is THIS device's ID` | You pasted your own ID. Use the ID shown on the *other* device. |
| A session from another device won't resume | Check the folder is fully synced (`COMPLETION 100%`) and that the repo is in `repos.tsv` (open it once through cwm on the first device). |

More in [Troubleshooting](Troubleshooting).

---

**See also:** [Sessions & Resume](Sessions-and-Resume) · [Privacy & Data](Privacy-and-Data) · [First-Time Setup](First-Time-Setup) · [CLI Reference](CLI-Reference)
