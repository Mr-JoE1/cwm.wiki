cwm is **local-only**. It has no server, no account system, no analytics and no
telemetry. This page lists what cwm stores, where, and every network connection
it makes.

## The short version

- **No telemetry, no phoning home.** The cwm binary makes no requests to any
  cwm, Anthropic or analytics service. Its only HTTP client calls go to the
  Syncthing API on your machine, to its own dashboard agent, and to GitHub's
  release API when you press **check for updates** yourself.
- **Your data stays on your devices.** The workspace syncs **directly** between
  your own devices with Syncthing. There is no cloud copy.
- **Logins never leave the machine.** The live login and the credential vault
  are never synced (the sync is an allow-list that never includes them), and
  they are never returned by the dashboard API or `--json` output. The debug
  report redacts them.
- **The dashboard is local.** It listens on `127.0.0.1` behind a per-user key
  and loads nothing from the internet. *v0.9.0:* even its font (JetBrains
  Mono) is bundled and served by the dashboard itself.
- **Stats are local.** *v0.7.1.* Activity on Home (the Stats tab before
  v0.9.0) and `cwm stats` are computed on
  your machine from the transcripts already in the workspace. No Anthropic API
  is called and the numbers are sent nowhere. See [Statistics](Statistics#privacy).

## What is stored where

*v0.8:* the **workspace root** depends on the mode: `~/.claude` in capture
mode (the default), `~/.cwm/workspace` in isolated mode
([Capture vs. Isolated](Capture-vs-Isolated)). Only the items on the
allow-list sync; each has a switch, `sync.<item>`
([Device Sync](Device-Sync#what-syncs)).

| Path (in the workspace root) | Contents | Synced? |
|---|---|---|
| `projects/` | Claude Code session transcripts (`<uuid>.jsonl`) and memory, per project | ✅ by default |
| `repos.tsv`, `session-repos/` | Repo names and their git origin URLs; which repo each session ran in, per device | ✅ by default (with sessions) |
| `skills/`, `agents/`, `commands/`, `rules/`, `plugins/` (not its caches), `output-styles/`, `scheduled-tasks/` | Your Claude Code customizations | ✅ by default |
| `CLAUDE.md`, `history.jsonl` | Global instructions, prompt history | ✅ by default |
| `settings.json` | Claude Code settings plus cwm's hook entries | ✅ by default (`sync.settings`) |
| `mcp.json` | MCP server commands, arguments, URLs and headers | ✅ by default |
| `.credentials.json` | The live login of the default account (capture: `~/.claude/.credentials.json`; macOS keeps it in the Keychain) | ❌ never |
| `.claude.json` | Claude Code's state and login identity (capture mode: `~/.claude.json` in your home folder) | ❌ never |
| everything else (caches, logs, todos, file history, IDE state, new items) | Machine-local Claude Code state | ❌ never |
| `.stversions/` | Syncthing's 30-day file versions (on peers) | managed by Syncthing |

In the cwm home, `~/.cwm` (`%USERPROFILE%\.cwm` on Windows, or `$CWM_HOME`):

| Path | Contents | Synced? |
|---|---|---|
| `workspace/` | The workspace root in isolated mode (see above) | allow-list only |
| `accounts/<name>/` | The credential vault: that account's saved `.credentials.json` and the identity keys of its `.claude.json` (mode 0700). For an account running in parallel it is also its login-only dir: links to the workspace items, no data of its own. On macOS the saved login is a Keychain item (untested on Mac hardware) | ❌ never |
| `config.toml` | Mode, `[sync]`, `[features]`, `[display]`, account list (name, folder, login identity: email, account and organization ID/name, plan), default account, link mode | ❌ never |
| `server.toml` | The dashboard key, last port and bind address, agent pid and start time (mode 0600) | ❌ never |
| `logs/` | `agent.log` (no keys), `wip.log` (WIP pushes), hook logs | ❌ never |
| `backups/` | Copies made before migrations (with a sha256 manifest), account switches and removals, imports and conflict resolutions | ❌ never |
| `state/` | Machine-local state: login progress, `migrations.json`, `repo-paths.json` (where each repo is cloned here), MCP bridge snapshots | ❌ never |
| `cache/stats.json` | *v0.7.1.* The stats cache: per transcript its size, mtime, read offset and the counted events (session ids, models, the `session-owner` account uuids Claude Code wrote, times and token counts; no message text). Derived from `projects/`, mode 0600, safe to delete | ❌ never |

**Not cwm's to sync.** claude.ai connectors and other account-level settings
are stored in Anthropic's cloud with your account; they follow the account,
not your devices, and cwm never sees them.

Outside the cwm home:

| Path | Contents |
|---|---|
| `~/repos/<name>/` (`$CWM_REPOS_ROOT`) | Your git clones. Not synced by cwm; they move through git. |
| Autostart files | systemd user unit and XDG autostart entry (Linux), Task Scheduler task or HKCU Run entry (Windows), LaunchAgents (macOS). See [Auto-Start & Service](Auto-Start-and-Service). |
| Shell profiles | One `PATH` line marked `# added by cwm installer` (installer only). |

**Sensitive items:** the live login, the vault (`~/.cwm/accounts/`),
`backups/` (which holds copies of replaced login files) and `server.toml`
(the dashboard key). Don't share them, back them up only to places you trust, and
never paste them into issues. If the dashboard key leaks, run
`cwm service rotate-token`.

## Network connections

| When | Connection | Initiated by |
|---|---|---|
| One-line install | `api.github.com` (latest release tag) and `github.com` release downloads | the installer script |
| `cwm open` / clone on demand | `git clone` and `git fetch` to the repo's origin | git, with your credentials |
| Session end / `cwm wip` | `git push` to `sync/<host>` on the repo's origin | git |
| `cwm doctor --net` | `ssh -T git@github.com` | ssh |
| Pairing, devices, doctor, dashboard | Syncthing REST API on your machine (from its `config.xml`, by default `127.0.0.1:8384`) | cwm |
| Device sync | Syncthing connects to your paired devices | Syncthing |
| Dashboard | Your browser to `127.0.0.1:<port>` | your browser |
| **check for updates** in About (manual, never automatic; hidden with `features.update_check = off`) | `api.github.com` (latest release) | the cwm agent |
| Claude sessions and logins | Claude Code talks to Anthropic as usual | Claude Code, not cwm |

Syncthing itself, by default, uses public global discovery and relay servers to
find and reach your devices. Traffic stays end-to-end encrypted between your
devices. *v0.8:* `cwm config set features.private_sync on` turns global
discovery and relays off (LAN discovery stays on); pair remote devices with
`cwm pair <id> --address tcp://host:22000` ([Device Sync](Device-Sync)).

## What the dashboard API exposes

The local API returns the same data as the CLI views: projects, sessions (first
prompt, message count, branch), devices, dirty repos, health checks, account
**identity** (name, email, plan, default, last login) and, since v0.7.1, usage
stats (counts per day, project, model and account name; never account uuids or
message text). It never returns
credentials, and the key itself never appears in a response. Every request
needs the key, and every action also needs a CSRF header. Details:
[Security Model](Security-Model) and [Local API Reference](Local-API-Reference).

## Removing your data

- Uninstall cwm: [Installation → Uninstall](Installation#uninstall). The
  workspace is kept on purpose.
- Delete everything: remove `~/.cwm` (and the clones in `~/repos` if you want).
  In capture mode the workspace is `~/.claude`, which is Claude Code's own
  folder: removing cwm leaves it in place.
  On paired devices, deletions sync, so deleting the workspace content on one
  device deletes it on all of them, with 30 days of versions kept by Syncthing.
  To stop syncing a device instead, remove the device or the `cwm-workspace`
  folder in Syncthing.
- Remove one login: `cwm account remove <name> --delete-config`, then
  delete its backup in `~/.cwm/backups/`.

---

**See also:** [Device Sync](Device-Sync) · [Accounts](Accounts) · [Security Model](Security-Model) · [FAQ](FAQ)
