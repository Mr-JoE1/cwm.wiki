How to file a bug report or feature request that gets fixed quickly: which form to use, what to attach, and how to remove personal data first.

**On this page:** [Where does it go?](#where-does-it-go) · [Bug reports](#bug-reports) · [What to attach](#what-to-attach) · [Redact before you paste](#redact-before-you-paste) · [Feature requests](#feature-requests)

## Where does it go?

| You have… | Go to |
|---|---|
| a **security vulnerability** | **private** reporting, as described in [SECURITY.md](https://github.com/Mr-JoE1/cwm/blob/main/SECURITY.md). Never a public issue |
| a question ("how do I…") | [FAQ](FAQ) and [Troubleshooting](Troubleshooting) first, then [Discussions → Q&A](https://github.com/Mr-JoE1/cwm/discussions/categories/q-a). Say hi or share your setup in [Show your setup](https://github.com/Mr-JoE1/cwm/discussions/5) |
| something that doesn't work as documented | a [bug report](https://github.com/Mr-JoE1/cwm/issues/new?template=bug_report.yml) |
| an idea or improvement | a [feature request](https://github.com/Mr-JoE1/cwm/issues/new?template=feature_request.yml) |
| a SmartScreen or Defender warning on Windows | [Windows-SmartScreen](Windows-SmartScreen). For a Defender detection, open a bug with the **detection name, version and architecture** |

Search [existing issues](https://github.com/Mr-JoE1/cwm/issues?q=is%3Aissue) before opening a new one. Blank issues are disabled, so every issue starts from a form.

## Bug reports

*Since v0.8.1* the [bug form](https://github.com/Mr-JoE1/cwm/issues/new?template=bug_report.yml) is short:

| Field | Required | Where to get it |
|---|:---:|---|
| What went wrong? | ✅ | what you did and what you saw, in 2–3 lines |
| Area | ✅ | Sync, Accounts & login, Desktop app, Windows-specific, Dashboard, Install & update or Other (v0.9.4+) |
| Operating system | ✅ | Windows 11, Windows 10, macOS, Linux or WSL (v0.9.4+) |
| Claude Code version | | the output of `claude --version` (v0.9.4+) |
| Debug logs | | the redacted debug bundle: run `cwm debug` and paste it (see below) |
| cwm version | | filled in by the dashboard's **report a bug**; otherwise `cwm version` |

*Since v0.9.4* the form also asks for the **Area** and **Operating system** (both
required) and, optionally, the Claude Code version, so reports can be sorted
quickly. The debug logs still contain all of this. Run `cwm debug` first and
paste it; it is redacted.

**Easiest: in the dashboard click report a bug** (the header's ⋯ menu,
the Health tab, or the About window; before v0.9.0 also the statusline). It copies the debug logs to the
clipboard and opens the form in a new tab with your cwm version filled in. A
toast says *debug logs copied — paste them into the form*; paste them into
*Debug logs*. If the browser blocks the clipboard, the toast offers
**copy debug logs** again. If it blocks the new tab, the toast has a link to
the form.

A good report is short. If you can reproduce it from a clean state, say how;
a throwaway home directory (`HOME=$(mktemp -d) cwm …`) also avoids leaking
your real paths.

## What to attach

**The debug bundle.** Without the dashboard, run:

```sh
cwm debug --copy          # copies the report; prints it if no clipboard tool works
cwm debug > debug.txt     # or save it and paste the contents
```

It already covers items 1, 2 and 4 below: versions, OS, agent and service
state, which `claude` cwm uses and how it found it, config keys, account
names and project counts, Syncthing, doctor, recent logs (agent, terminal
launches, WIP, Syncthing) and the agent's recent API errors. It is redacted
automatically: tokens, secrets, e-mails, private keys, your home folder and
user name (also inside Claude Code's dash-encoded folder names such as
`F--Home-<user>-…`); credentials are never read. Session folder names are
shown as `<project-N>`, so repo names stay out (`cwm debug --show-projects`
shows them, for local use only). Hostnames and anything unusual you typed may
remain, so glance over it before posting. What it contains in detail:
[Troubleshooting](Troubleshooting#the-debug-bundle).

On v0.6.0, or when you can't run it, attach these instead:

**1. Version and health checks**

```sh
cwm version
cwm doctor --json
```

`cwm doctor --json` prints an array of checks. The exit code is 1 when any check fails:

```json
[
  { "name": "workspace", "status": "ok",   "detail": "workspace dir exists (/home/<you>/.cwm/workspace)" },
  { "name": "claude",    "status": "warn", "detail": "claude 2.1.100 < 2.1.234 — project-name pinning unsupported; upgrade to >= 2.1.234" },
  { "name": "syncthing", "status": "warn", "detail": "syncthing not reachable (optional per machine — cwm pair sets it up): …" },
  { "name": "wip-log",   "status": "ok",   "detail": "WIP log tail (last 3 lines of logs/wip.log):", "lines": ["…"] }
]
```

Add `--net` only if the problem involves cloning or pushing. It adds an SSH probe to `git@github.com`.

**2. Dashboard and autostart problems**

```sh
cwm service status                 # autostart entries + whether the agent is running
```

and the end of the agent log:

| OS | Agent log |
|---|---|
| Linux / macOS | `~/.cwm/logs/agent.log` (on Linux with systemd, also `journalctl --user -u cwm-agent.service -n 50`) |
| Windows | `%USERPROFILE%\.cwm\logs\agent.log` |

(`$CWM_HOME/logs/agent.log` if you set `CWM_HOME`.)

**3. Sync problems:** `cwm devices --json`, and which Syncthing version runs on each device.

**4. Hook / WIP problems:** the last lines of `~/.cwm/logs/wip.log`.

**5. UI problems:** a screenshot (it may contain session prompts, so crop or blur them), the theme, the browser and its version, and any errors from the browser console.

> [!CAUTION]
> **Never paste** `~/.cwm/server.toml` (it holds your dashboard token), anything from `~/.cwm/accounts/` (`.credentials.json`, `.claude.json`), a dashboard URL containing `?t=`, or an `Authorization` header. If you did by accident, run `cwm service rotate-token` and log the affected account in again.

## Redact before you paste

Output can contain your username, home path, hostname, account emails, Syncthing device IDs, LAN addresses and repo names. Replace them with placeholders. These `sed` filters cover the usual cases (Linux/macOS with GNU or BSD sed):

```sh
cwm doctor --json 2>&1 \
  | sed -e "s#$HOME#/home/<you>#g" \
        -e "s#$(id -un)#<you>#g" \
        -e "s#$(hostname)#<host>#g" \
        -e 's#[A-Za-z0-9._%+-]*@[A-Za-z0-9.-]*\.[A-Za-z][A-Za-z]*#<email>#g' \
        -e 's#[A-Z2-7]\{7\}\(-[A-Z2-7]\{7\}\)\{7\}#<device-id>#g' \
        -e 's#[A-Z2-7]\{52,60\}#<device-id>#g' \
        -e 's#[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}#<ip>#g'
```

The same filter works on logs: `tail -n 50 ~/.cwm/logs/agent.log | sed …`.

PowerShell equivalent:

```powershell
cwm doctor --json 2>&1 | ForEach-Object {
  $_ -replace [regex]::Escape($env:USERPROFILE), 'C:\Users\<you>' `
     -replace [regex]::Escape($env:USERNAME), '<you>' `
     -replace [regex]::Escape($env:COMPUTERNAME), '<host>' `
     -replace '[\w.%+-]+@[\w.-]+\.[A-Za-z]{2,}', '<email>' `
     -replace '[A-Z2-7]{7}(-[A-Z2-7]{7}){7}', '<device-id>' `
     -replace '\b\d{1,3}(\.\d{1,3}){3}\b', '<ip>'
}
```

Then **read the result once before posting**. Filters miss things: repo names, organisation names and session prompts in particular. Keep the structure (status, check names, error text) intact, since that is what maintainers need.

## Feature requests

The [feature form](https://github.com/Mr-JoE1/cwm/issues/new?template=feature_request.yml) asks one thing, **What would you like cwm to do?** (plus an optional **Area** since v0.9.4): what you are trying to do and what gets in the way today. That matters more than the solution. An optional *Anything else* field takes ideas for how it could work, workarounds and links. To implement it yourself, say so (see [Contributing](Contributing)).

Check the [Roadmap](Roadmap) first. Many ideas, such as the in-browser terminal, full CLI parity in the dashboard and usage stats, are already planned. Proposals that conflict with a recorded decision (for example adding a cloud sync service, D6, or Docker support, D28) need a strong case for superseding it.

---

**See also:** [Troubleshooting](Troubleshooting) · [FAQ](FAQ) · [Contributing](Contributing) · [Security-Model](Security-Model)
