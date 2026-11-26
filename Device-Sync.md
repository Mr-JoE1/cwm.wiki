cwm keeps your workspace identical on all your devices by syncing it
**peer-to-peer** with [Syncthing](https://syncthing.net). There is no cloud
service, no cwm server and no account to create. `cwm pair` does the Syncthing
setup for you, so you never need to open the Syncthing UI.

## How it works

```text
 Linux                                         Windows / macOS
 ~/.claude/        ◀── Syncthing, P2P ──▶      %USERPROFILE%\.claude\
   projects/  skills/  CLAUDE.md  …              projects\  skills\  CLAUDE.md  …
   (allow-list .stignore)                        (allow-list .stignore)
        │                                             │
   claude in ~/repos/alpha                       claude in C:\Users\me\repos\alpha
   (sessions mirrored per repo)                  (sessions mirrored per repo)
        │                                             │
 ~/repos/alpha  ◀────── git (origin) ──────▶    ~\repos\alpha
```

- *Since v0.8* the shared folder is the **workspace root of the mode**:
  `~/.claude` in capture mode (the default), `~/.cwm/workspace` in isolated
  mode ([Capture vs. Isolated](Capture-vs-Isolated)). It is one Syncthing
  folder with the fixed ID `cwm-workspace` on every device; its local path
  can differ per device, and a mode switch re-points it.
- Only the items on the **allow-list** travel. Everything else in the folder
  stays on the machine, including anything a future Claude Code version adds.
- Your **repos are not synced** by Syncthing. They come from git: cwm clones
  them on demand from the synced `repos.tsv`, and hands off uncommitted work
  through `sync/<host>` branches ([Sessions & Resume](Sessions-and-Resume#hand-off-uncommitted-work-wip)).
- Claude Code names session folders after the absolute repo path. In capture
  mode cwm copies each session from another device under the folder name
  *this* machine's path for the same repo (same git remote) produces, so plain
  `claude --resume`, the IDE extensions and `cwm sessions resume` find it.
  In isolated mode session folders are pinned to the repo name instead.

## What syncs

Each item has a switch, `sync.<item>` (`cwm config set sync.skills off`, or
the dashboard's **Settings → sync items**). All are on by default. Off only
stops syncing; nothing is deleted.

| Switch | Path in the workspace root |
|---|---|
| `sync.sessions` | `projects/` (sessions and project memory), `repos.tsv` (repo list), `session-repos/` (which repo each session ran in, one file per device) |
| `sync.history` | `history.jsonl` (prompt history) |
| `sync.memory` | `CLAUDE.md` |
| `sync.skills`, `sync.agents`, `sync.commands`, `sync.rules` | `skills/`, `agents/`, `commands/`, `rules/` |
| `sync.output_styles`, `sync.scheduled_tasks` | `output-styles/`, `scheduled-tasks/` |
| `sync.plugins` | `plugins/`, without `plugins/cache` or any other cache |
| `sync.settings` | `settings.json`. Off: each machine keeps its own; cwm still merges its hooks into it |
| `sync.mcp` | `mcp.json`, cwm's list of MCP servers, which cwm merges into every account's `.claude.json` ([MCP Servers](MCP-Servers)) |

## What never syncs

- **Credentials**: `.credentials.json`, the macOS Keychain, and the vault
  `~/.cwm/accounts/`. Log in (or `cwm account add`) on each device.
- **`.claude.json`**: it holds the login identity and machine state (project
  trust, tips, caches). cwm carries only its MCP servers, through `mcp.json`.
- Caches and machine state: `cache`, `debug`, `telemetry`, `statsig`,
  `shell-snapshots`, `session-env`, `paste-cache`, `file-history`, `backups`,
  `downloads`, `ide`, `chrome`, `todos`, `tasks`, `sessions`, `worktrees`,
  `logs`, `*.lock`, `settings.local.json`.
- Anything not on the list above, including items a future Claude Code
  version adds. The Health check **unknown-items** names them ("Claude added
  X; it stays local").
- cwm's own files: `~/.cwm/config.toml`, `server.toml` (dashboard key),
  `logs/`, `backups/`, `state/`.

**Not cwm's to sync.** claude.ai connectors and other account-level settings
are stored in Anthropic's cloud with your account. They follow the account,
not your devices, and cwm neither sees nor copies them. An MCP server added
with `claude mcp add --scope user` is picked up into `mcp.json` on the next
agent tick; one added with `--scope project` or `local` stays in that project.

### The `.stignore`

cwm writes the `.stignore` in the workspace root from the switches, as an
**allow-list**, and rewrites it whenever a switch changes (edits are lost;
the Health check **stignore** says when it differs). With the defaults:

```text
// managed by cwm: regenerated from [sync] in config.toml …
(?d).DS_Store
(?d)Thumbs.db
(?d)*.lock
/.credentials.json
/.claude.json
(?d)/plugins/cache
(?d)/plugins/**/cache
!/projects
!/repos.tsv
!/session-repos
!/history.jsonl
!/CLAUDE.md
!/skills
…
!/settings.json
!/mcp.json
*
```

The last line, `*`, ignores everything that was not allowed above it. A switch
turned off simply drops its `!/…` line.

## Conflicts

Syncthing keeps both versions when a file changed on two devices at once,
as `<name>.sync-conflict-<date>-<device>.<ext>`.

- **`history.jsonl`**: the agent merges the conflict copy's lines into
  `history.jsonl` (exact duplicates dropped, ordered by timestamp) and moves
  the copy to `~/.cwm/backups/conflicts/`. Nothing to do.
- **`CLAUDE.md`, `settings.json` and other text files**: the Health check
  **conflicts** says *"2 versions of CLAUDE.md — pick one"*. Pick one on the
  Health tab, or:

  ```sh
  cwm conflicts                                     # list them
  cwm conflicts resolve CLAUDE.md current           # keep this device's version
  cwm conflicts resolve CLAUDE.md <conflict file>   # keep the other one
  cwm conflicts resolve CLAUDE.md merge             # keep both, one after the other
  ```

  The losing version goes to `~/.cwm/backups/`.
- **Sessions** are one file per session, so they don't conflict. A session
  continued on two devices before they synced is kept twice, and the Health
  check **diverged-sessions** says *"session <short> was continued on two
  devices"*; resume picks the copy with the newest entry.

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
   folder:   cwm-workspace → /home/me/.claude (sendreceive, staggered versioning 30d)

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

### Private sync: no discovery servers, no relays

By default Syncthing finds your devices through its public discovery servers
and falls back to its public relays when a direct connection fails (the data
is end-to-end encrypted either way). *v0.8:* to keep even that metadata off
the internet:

```sh
cwm config set features.private_sync on
cwm pair <other device id> laptop --address tcp://192.168.1.21:22000
```

Private sync turns off Syncthing's global discovery and relays and keeps LAN
discovery. Devices on the same LAN still find each other; anything else needs
its address given with `--address` (repeatable; a VPN or Tailscale address
works). The dashboard asks before it changes Syncthing.

## The Devices tab

The dashboard's fourth tab (shortcut `4` since v0.9.0, `3` before; `~/cwm/devices`) shows the same data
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
| A session from another device won't resume | Check the folder is fully synced (`COMPLETION 100%`). In capture mode run `cwm sessions resume <id> --dry-run` to see where cwm will put it; the repo needs the same git remote on both machines. `cwm sessions mirror` runs one mirroring pass now. |
| A file in `~/.claude` doesn't reach the other device | It is not on the allow-list ([What never syncs](#what-never-syncs)), or its switch is off (`cwm config list`). |
| Paired over the internet stopped connecting after turning on private sync | Give the other device's address: `cwm pair <id> --address tcp://host:22000`. |

More in [Troubleshooting](Troubleshooting).

---

**See also:** [Sessions & Resume](Sessions-and-Resume) · [Privacy & Data](Privacy-and-Data) · [First-Time Setup](First-Time-Setup) · [CLI Reference](CLI-Reference)
