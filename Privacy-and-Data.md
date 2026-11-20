cwm is **local-only**. It has no server, no account system, no analytics and no
telemetry. This page lists what cwm stores, where, and every network connection
it makes.

## The short version

- **No telemetry, no phoning home.** The cwm binary makes no requests to any
  cwm, Anthropic or analytics service. Its only HTTP client calls go to the
  Syncthing API on your machine and to its own dashboard agent.
- **Your data stays on your devices.** The workspace syncs **directly** between
  your own devices with Syncthing. There is no cloud copy.
- **Logins never leave the machine.** Account credentials live outside the
  synced folder and are never returned by the dashboard API or `--json` output.
- **The dashboard is local.** It listens on `127.0.0.1` behind a per-user key
  and loads nothing from the internet.
- **Stats are local.** *v0.7.1.* The Stats tab and `cwm stats` are computed on
  your machine from the transcripts already in the workspace. No Anthropic API
  is called and the numbers are sent nowhere. See [Statistics](Statistics#privacy).

## What is stored where

Everything lives under the cwm home, `~/.cwm` (`%USERPROFILE%\.cwm` on
Windows, or `$CWM_HOME`):

| Path | Contents | Synced? |
|---|---|---|
| `workspace/projects/` | Claude Code session transcripts (`<uuid>.jsonl`) and memory, per project | ✅ yes |
| `workspace/skills/`, `agents/`, `commands/`, `rules/`, `plugins/`, `output-styles/`, `scheduled-tasks/` | Your Claude Code customizations | ✅ yes |
| `workspace/CLAUDE.md`, `history.jsonl` | Global instructions, prompt history | ✅ yes |
| `workspace/repos.tsv` | Repo names and their git origin URLs | ✅ yes |
| `workspace/mcp.json` | MCP server commands and arguments | ✅ yes |
| `workspace/.stversions/` | Syncthing's 30-day file versions (on peers) | managed by Syncthing |
| `accounts/<name>/` | That account's `.credentials.json` and `.claude.json` (mode 0700 folder) | ❌ never |
| `launch/<name>/` | Assembled launch folder: links to the workspace + that account's login, plus a generated `settings.json` | ❌ never |
| `config.toml` | Account list (name, folder, login identity: email, account and organization ID/name, plan), default account, link mode | ❌ never |
| `server.toml` | The dashboard key, last port and bind address, agent pid and start time (mode 0600) | ❌ never |
| `logs/` | `agent.log` (no keys), `wip.log` (WIP pushes), hook logs | ❌ never |
| `backups/` | Copies made before imports and account removals, with receipts | ❌ never |
| `state/` | Small machine-local state (for example the Windows task definition) | ❌ never |
| `cache/stats.json` | *v0.7.1.* The stats cache: per transcript its size, mtime, read offset and the counted events (session ids, models, the `session-owner` account uuids Claude Code wrote, times and token counts; no message text). Derived from `workspace/projects/`, mode 0600, safe to delete | ❌ never |

Outside the cwm home:

| Path | Contents |
|---|---|
| `~/repos/<name>/` (`$CWM_REPOS_ROOT`) | Your git clones. Not synced by cwm; they move through git. |
| Autostart files | systemd user unit and XDG autostart entry (Linux), Task Scheduler task or HKCU Run entry (Windows), LaunchAgents (macOS). See [Auto-Start & Service](Auto-Start-and-Service). |
| Shell profiles | One `PATH` line marked `# added by cwm installer` (installer only). |

**Sensitive items:** the account folders (credentials) and `server.toml` (the
dashboard key). Don't share them, back them up only to places you trust, and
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
| Claude sessions and logins | Claude Code talks to Anthropic as usual | Claude Code, not cwm |

Syncthing itself, by default, uses public global discovery and relay servers to
find and reach your devices. Traffic stays end-to-end encrypted between your
devices. You can turn discovery and relays off, or use your own, in Syncthing's
settings. That is Syncthing's behaviour and configuration, not cwm's.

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
  On paired devices, deletions sync, so deleting the workspace content on one
  device deletes it on all of them, with 30 days of versions kept by Syncthing.
  To stop syncing a device instead, remove the device or the `cwm-workspace`
  folder in Syncthing.
- Remove one login: `cwm account remove <name>`, then delete
  `~/.cwm/accounts/<name>/` and its backup in `~/.cwm/backups/`.

---

**See also:** [Device Sync](Device-Sync) · [Accounts](Accounts) · [Security Model](Security-Model) · [FAQ](FAQ)
