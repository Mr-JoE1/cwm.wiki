<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Mr-JoE1/cwm/main/docs/brand/cwm-logo-on-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mr-JoE1/cwm/main/docs/brand/cwm-logo-on-light.svg">
  <img alt="cwm" src="https://raw.githubusercontent.com/Mr-JoE1/cwm/main/docs/brand/cwm-logo-on-light.svg" width="260">
</picture>

### Claude Workspace Manager

**Your Claude Code workspace on every device, under any account.**

[Repository](https://github.com/Mr-JoE1/cwm) · [Releases](https://github.com/Mr-JoE1/cwm/releases) · [Issues](https://github.com/Mr-JoE1/cwm/issues) · [Security](https://github.com/Mr-JoE1/cwm/blob/main/SECURITY.md)

</div>

## What is cwm?

cwm is a single, dependency-free binary for Linux, Windows and macOS. It turns
your Claude Code setup into a **private workspace** that you own:

- **One workspace.** Your sessions, memory, skills, agents, commands and MCP
  servers live in one folder per machine, shared by every login. By default
  (capture mode, *v0.8*) that folder is `~/.claude` itself, so every Claude
  Code run on the machine is in it: plain `claude`, the IDE extensions, the
  desktop app. Isolated mode keeps it in `~/.cwm/workspace` instead
  ([Capture vs. Isolated](Capture-vs-Isolated)).
- **Accounts are logins.** Claude logins are kept in a local credential
  vault. Switching the default account swaps the login and nothing else; a
  second account can run beside it on the same sessions.
- **Devices stay in sync.** The workspace syncs peer-to-peer between your own
  machines through [Syncthing](https://syncthing.net), with no cloud service
  in between, from an allow-list of items. Credentials never sync. Sessions
  resume on another OS or path, and repos clone on demand.
- **A dashboard that is always there.** A small per-user agent serves a local
  web dashboard (home with activity, sessions, projects, devices, handoff,
  health, accounts, settings) on `127.0.0.1`.

cwm is local-only and sends no telemetry. It is an unofficial community tool,
and is not affiliated with Anthropic.

## Choose your guide

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>👤 <a href="https://github.com/Mr-JoE1/cwm/wiki/User-Guide">User Guide</a></h3>
      <p>Install cwm, run the setup wizard, add accounts, resume sessions,
      pair your devices and get to know the dashboard and the CLI.</p>
      <p>
        <a href="https://github.com/Mr-JoE1/cwm/wiki/Getting-Started">Getting Started</a> ·
        <a href="https://github.com/Mr-JoE1/cwm/wiki/Installation">Installation</a> ·
        <a href="https://github.com/Mr-JoE1/cwm/wiki/First-Time-Setup">First-Time Setup</a> ·
        <a href="https://github.com/Mr-JoE1/cwm/wiki/Dashboard-Tour">Dashboard Tour</a> ·
        <a href="https://github.com/Mr-JoE1/cwm/wiki/CLI-Reference">CLI Reference</a> ·
        <a href="https://github.com/Mr-JoE1/cwm/wiki/Troubleshooting">Troubleshooting</a> ·
        <a href="https://github.com/Mr-JoE1/cwm/wiki/FAQ">FAQ</a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🛠 <a href="https://github.com/Mr-JoE1/cwm/wiki/Developer-Guide">Developer Guide</a></h3>
      <p>How cwm is built: the architecture, the codebase, the test matrix,
      the local HTTP API, the security model and how releases ship.</p>
      <p>
        <a href="https://github.com/Mr-JoE1/cwm/wiki/Architecture">Architecture</a> ·
        <a href="https://github.com/Mr-JoE1/cwm/wiki/Project-Layout">Project Layout</a> ·
        <a href="https://github.com/Mr-JoE1/cwm/wiki/Building-and-Testing">Building &amp; Testing</a> ·
        <a href="https://github.com/Mr-JoE1/cwm/wiki/Local-API-Reference">Local API</a> ·
        <a href="https://github.com/Mr-JoE1/cwm/wiki/Security-Model">Security Model</a> ·
        <a href="https://github.com/Mr-JoE1/cwm/wiki/Contributing">Contributing</a> ·
        <a href="https://github.com/Mr-JoE1/cwm/wiki/Roadmap">Roadmap</a>
      </p>
    </td>
  </tr>
</table>

## Quick install

**Linux / macOS**

```sh
curl -fsSL https://mr-joe1.github.io/cwm/install.sh | sh
```

**Windows (PowerShell)**

```powershell
irm https://mr-joe1.github.io/cwm/install.ps1 | iex
```

Per user, with no sudo and no admin rights. Every download is checked against
the release's `checksums.txt`. Details, options and manual downloads:
[Installation](Installation).

<p align="center">
  <img alt="The cwm dashboard, Home tab (dark theme): the tab bar, the status strip, Continue where you left off with Resume buttons, Needs attention with Copy and Run, and the live status line" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v090-home-dark.png" width="100%">
</p>

## Version status

| Version | Status |
|---|---|
| v0.5 | Released: web dashboard, setup wizard, `.deb` packages |
| **v0.6.x** | Released (`v0.6.0` – `v0.6.2`): one-line install, always-on agent, autostart, macOS builds, the v0.7 cyber UI, the Accounts tab |
| **v0.7.x** | Released (`v0.7.1`, `v0.7.2`): stats and an activity heatmap ([Statistics](Statistics)), the tmux-style UI refresh |
| **v0.8.x** | Released (`v0.8.0` – `v0.8.4`): one workspace. Capture mode, the credential vault, parallel accounts, the allow-list sync, cross-device resume, `cwm migrate`, the Settings tab |
| v0.9.0 | Released: the dashboard UX release. Home replaces the Stats tab, a live status line, Run for `cwm doctor --fix` fixes, phone and accessibility fixes ([Dashboard Tour](Dashboard-Tour)) |
| **v0.9.1** | Release pending: Microsoft Store app support, `launch.claude` (which Claude opens a session, #3), the sessions table fix (#2), Effects off/subtle/full ([Roadmap](Roadmap#v091--polish)) |
| v0.10 | Planned: the in-dashboard terminal |
| v1.0 | Planned: launch |

Full details: [Roadmap](Roadmap).

## Get help

- Something not working? Start with [Troubleshooting](Troubleshooting) and run `cwm doctor`.
- Common questions: [FAQ](FAQ).
- Found a bug? Use the [bug report form](https://github.com/Mr-JoE1/cwm/issues/new?template=bug_report.yml) ([how to report](Reporting-Issues)).
- Security problem? Report it privately, as described in [SECURITY.md](https://github.com/Mr-JoE1/cwm/blob/main/SECURITY.md).
