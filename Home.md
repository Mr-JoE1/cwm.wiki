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

- **Workspace first.** Your sessions, memory, skills, agents, commands and MCP
  servers live in one folder (`~/.cwm/workspace`), separate from any login.
- **Accounts plug in.** Claude logins are attached to the workspace. Add or
  switch accounts and your history stays the same.
- **Devices stay in sync.** The workspace syncs peer-to-peer between your own
  machines through [Syncthing](https://syncthing.net), with no cloud service
  in between. Sessions resume on another OS, and repos clone on demand.
- **A dashboard that is always there.** A small per-user agent serves a local
  web dashboard (sessions, projects, devices, WIP, health) on `127.0.0.1`.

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

> [!IMPORTANT]
> The one-line installers ship with **v0.6.0**, which is merged on `main` but
> not tagged yet. Until then, use `go install github.com/Mr-JoE1/cwm/cmd/cwm@main`
> (Go ≥ 1.25) or a [v0.5.0 download](https://github.com/Mr-JoE1/cwm/releases/tag/v0.5.0).
> See [Installation](Installation) for both.

<p align="center">
  <img alt="The cwm dashboard, sessions tab (dark theme): the tmux-style tab bar, sessions grouped by day with resume buttons, and the statusline" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v072-sessions-dark-1440.png" width="100%">
</p>

## Version status

| Version | Status |
|---|---|
| v0.5 | Released: web dashboard, setup wizard, `.deb` packages |
| **v0.6.x** | Released (`v0.6.0` – `v0.6.2`): one-line install, always-on agent, autostart, macOS builds, the v0.7 cyber UI, the Accounts tab |
| **v0.7.1** | Done: stats and an activity heatmap ([Statistics](Statistics)) |
| v0.8 | Next: everything in the browser, with an in-dashboard terminal |
| v1.0 | Planned: launch |

Full details: [Roadmap](Roadmap).

## Get help

- Something not working? Start with [Troubleshooting](Troubleshooting) and run `cwm doctor`.
- Common questions: [FAQ](FAQ).
- Found a bug? Use the [bug report form](https://github.com/Mr-JoE1/cwm/issues/new?template=bug_report.yml) ([how to report](Reporting-Issues)).
- Security problem? Report it privately, as described in [SECURITY.md](https://github.com/Mr-JoE1/cwm/blob/main/SECURITY.md).
