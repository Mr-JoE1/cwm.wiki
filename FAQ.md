Short answers to common questions. For problems, see
[Troubleshooting](Troubleshooting).

## General

**What is cwm, in one sentence?**
A local tool that gives Claude Code one private workspace (sessions, memory,
skills, MCP servers) that all your Claude accounts share and that syncs between
your own devices.

**Is cwm an official Anthropic product?**
No. It's an independent, MIT-licensed community tool, not affiliated with or
endorsed by Anthropic.

**Does cwm replace Claude Code?**
No. You still need Claude Code installed (≥ 2.1.234). *Since v0.8*, in capture
mode (the default) you don't even need cwm to launch it: plain `claude`, the
IDE extensions and the desktop app all work in the workspace, because the
workspace is `~/.claude`. cwm adds the vault, sync, resume across devices and
the dashboard. See [Capture vs. Isolated](Capture-vs-Isolated).

**Which platforms are supported?**
Linux, Windows and macOS on amd64 and arm64. macOS builds start with v0.6.0.
Some parts haven't been verified on real Windows and macOS hardware yet
(autostart, opening a terminal window from the dashboard, and *v0.8*'s
account switching through the macOS Keychain). See the [Roadmap](Roadmap).

**Does it cost anything?**
No. cwm is free and open source. It doesn't change how your Claude accounts are
billed.

## Accounts and data

**Do I need more than one account to use cwm?**
No. With one account you still get the private workspace, device sync,
cross-OS resume, the session browser and the dashboard.

**What happens to my sessions when I switch accounts?**
Nothing. Sessions belong to the workspace, not to an account. Every account sees
the same history. *v0.8:* `cwm account use` saves the current login into the
vault and swaps the other one in; only the login changes. See [Accounts](Accounts).

**Can I use two accounts at the same time?**
Yes, *since v0.8*: `cwm run --account work` starts a second account beside the
default one. It writes its sessions into the same workspace. See
[Accounts → Run two accounts at once](Accounts#run-two-accounts-at-once).

**Do claude.ai connectors sync?**
No. They are set up in your Claude account and live in Anthropic's cloud; they
follow the account, not your devices. cwm syncs only local files, and MCP
servers through `mcp.json` ([MCP Servers](MCP-Servers)).

**Can I manage accounts from the dashboard?**
Yes, since v0.6.2: the **Accounts** tab adds accounts, shows whether each one is
logged in, retries a failed login, switches the default, runs an account in
parallel (*v0.8*) and removes accounts (always with a backup first). The login itself still happens in a terminal
window, because `claude auth login` is interactive. See
[Accounts](Accounts#the-accounts-tab).

**Why did cwm clear my `claude_path`?**
Because the file it pointed at no longer answered `claude --version` like Claude
Code. cwm checks every claude it might use by running it, and drops a saved
path that fails. `cwm doctor` shows what was cleared and why. See
[Troubleshooting](Troubleshooting#a-stale-or-wrong-claude-binary).

**Do my credentials sync to my other devices?**
Never. The sync is an allow-list that never includes `.credentials.json`,
`.claude.json` or the vault in `~/.cwm/accounts`. Log in once per device for
each account you use there.

**Does cwm send any data anywhere?**
No telemetry and no cloud. Sync is peer-to-peer between your devices. Usage
stats (v0.7.1) are computed locally from your transcripts and never leave the
machine. See [Privacy & Data](Privacy-and-Data) for every network connection.

**Can cwm show how much I use Claude Code?**
Yes, since v0.7.1: **Activity** on the dashboard's Home tab (the Stats tab
before v0.9.0) and `cwm stats` count
sessions, messages, tokens, active days and streaks from the transcripts in
your workspace, per project, model and account, with an *estimated*
API-equivalent cost at list prices (your plan may be flat-rate). They don't
show plan limits; for those see the next question. See [Statistics](Statistics).

**How do I see how much of my plan I've used? (v0.9.4+)**
Run `cwm account quota` (or open the Accounts tab and press **Check quota**).
It is manual by default (`features.quota_check = manual`; `auto` and `off` also
exist). Each account is checked with its own login against `api.anthropic.com`,
nothing is synced, and cwm never refreshes a token. See
[Accounts → Quota](Accounts#quota-v094).

**Why is some of my activity "unattributed"?**
cwm only ties a transcript to an account when Claude Code recorded the account
in it and that account is one of your cwm accounts on this machine. Older
transcripts, accounts you only use on another device and removed accounts show
up as *unattributed*; cwm never guesses. See
[Statistics → Accounts](Statistics#accounts).

**Can I keep using my existing `~/.claude` setup?**
Yes. *Since v0.8*, `cwm init` adopts it in place: in capture mode `~/.claude`
is the workspace, nothing moves, and its login is saved as the account
`default`. Sessions from plain `claude` are captured and resume on your other
devices through path mirroring. Prefer to leave `~/.claude` alone? Use
isolated mode ([Capture vs. Isolated](Capture-vs-Isolated)). Coming from cwm
v0.7: [Migration](Migration).

**Can I keep separate workspaces, for example work and personal?**
Locally, yes: point `CWM_HOME` at a different folder for each one (for example
`CWM_HOME=~/.cwm-work cwm …`). Each has its own workspace and accounts. Device
sync, however, uses the fixed Syncthing folder ID `cwm-workspace`, so only one
workspace per device can be synced today.

## Sync

**Do I need Syncthing?**
Only for syncing between devices. On a single machine, cwm works without it.

**Why Syncthing and not a cloud drive?**
It's peer-to-peer and encrypted, with no third-party copy of your sessions. cwm
can also automate it fully through its local API (`cwm pair`).

**Are my repos synced too?**
No. Repos move through git. cwm records each repo's origin in `repos.tsv` and
clones it on demand on other devices. Uncommitted work travels on
`sync/<host>` branches. See [Sessions & Resume](Sessions-and-Resume).

**What if I delete something by accident?**
Deletions sync, but Syncthing keeps old versions for 30 days in `.stversions/`
on the other devices. See [Device Sync](Device-Sync#versioning-and-deletions).

**Can two devices work on the same session at the same time?**
Avoid it. Session files are append-only transcripts. A session continued on two
devices before they synced splits: cwm keeps both copies, the Health tab warns
(*diverged-sessions*), and resume uses the newest. Different sessions on
different devices are fine.

## Dashboard

**Is the dashboard reachable from my network?**
No. It binds to `127.0.0.1` by default. Exposing it takes an explicit
`cwm agent --bind …`, and you should put TLS in front of it. See
[Auto-Start & Service](Auto-Start-and-Service#exposing-the-dashboard-on-a-network-advanced).

**Why does Resume open a separate terminal window?**
Claude Code is an interactive terminal app. Until a terminal inside the
dashboard arrives (planned for v0.10), cwm opens a real terminal for it. On a headless machine you get
the command to copy instead.

**Can I turn off the browser opening at login?**
Yes: `cwm config set features.open_dashboard_at_login off` (or the Settings
tab, *v0.8*), or `cwm service install --no-open`. To remove autostart completely, run
`cwm service uninstall`.

**cwm says Claude Code isn't installed, but it is.**
Its folder probably isn't on the `PATH` the cwm agent started with (common on
Windows right after installing Claude Code). From v0.6.1 cwm also searches the
usual install folders and remembers what it finds. The Claude desktop app and
the VS Code extension don't put `claude` on `PATH` at all; from v0.8.1 cwm
uses the copy bundled with them and recommends the standalone CLI. See
[Claude Code not found](Troubleshooting#claude-code-not-found).

**Is the debug report safe to paste into a public issue?**
It is built to be (v0.6.1): tokens, secrets, e-mail addresses, private keys,
your home folder and your user name are removed, and account folders and
credentials are never read. Project and repo names stay, because they help
with the diagnosis. Read it once before posting and remove anything you'd
rather not share. See [The debug bundle](Troubleshooting#the-debug-bundle).

**Does the animated background waste CPU?**
It is capped at 30 fps, pauses when the tab is hidden, freezes after 30 seconds
without input, and respects reduced-motion settings. Turn it off with `b`.

## Windows

**Windows says "unrecognized app" or Defender deletes `cwm.exe`. Is it safe?**
The binaries aren't code-signed, and each release is a new file. Use the
one-line installer or extract with `tar` to avoid SmartScreen, and check the
SHA-256 against `checksums.txt`. See [Windows SmartScreen](Windows-SmartScreen).

**What is `cwmd.exe`?**
The same program, linked as a Windows GUI app so the logon task never flashes a
console window. Double-click it to open the dashboard.

## Project

**How can I help?**
Report bugs, improve the docs, or pick up an issue. See [Contributing](Contributing)
and [Reporting Issues](Reporting-Issues). A ⭐ on the repo helps others find it.

**Where do I report a security problem?**
Privately, as described in [SECURITY.md](https://github.com/Mr-JoE1/cwm/blob/main/SECURITY.md).
Never in a public issue.

---

**See also:** [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Privacy & Data](Privacy-and-Data)
