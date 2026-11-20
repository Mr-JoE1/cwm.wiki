The dashboard is a local web page served by cwm itself: no extra install, no
Node, nothing loaded from a CDN. It shows the same data as the CLI and runs the
everyday actions (resume, add account, pair) from the browser.

## Opening it

```sh
cwm dashboard               # open it (starts the background agent if needed)
cwm dashboard --no-open     # just print the sign-in link (headless boxes, SSH)
cwm gui                     # run the server in the foreground and open it (Ctrl-C stops it)
```

The address is `http://127.0.0.1:<port>/`. The port is the first free one in
**47800–47809**, and the agent reuses the same port next time. The link that
`cwm dashboard` opens carries a one-time key (`/?t=…`). The page swaps it for a
cookie and removes it from the address bar, so you can **bookmark** the plain
address. The cookie lasts 30 days. If it's gone, `cwm dashboard` signs you in
again, or open `/login` and paste the key from `~/.cwm/server.toml`.

With autostart, the dashboard opens by itself at every login
([Auto-Start & Service](Auto-Start-and-Service)).

## The tabs

<p align="center">
  <img alt="Sessions tab, dark theme" src="https://raw.githubusercontent.com/Mr-JoE1/cwm/main/docs/img/gui-sessions-dark.png" width="100%">
</p>

| # | Tab | Shows | CLI equivalent |
|---|---|---|---|
| 1 | **Sessions** | Every session in the workspace from every device and account, newest first: project, first prompt, message count, git branch, last change. Filter by project or prompt. Each row has a **Resume** button. | `cwm sessions` |
| 2 | **Projects** | The workspace's session folders with session counts and last activity. | `cwm list` |
| 3 | **Devices** | Paired devices: connected or not, address, data in and out, sync completion. Has a **Pair device** form. | `cwm devices`, `cwm pair` |
| 4 | **WIP** | Local repos with uncommitted changes: what to commit or push before you switch devices. | `cwm wip dirty` |
| 5 | **Health** | The `cwm doctor` checks as ok / warn / fail pills (local checks only, no SSH probe), plus **Copy debug logs** and **Report a bug**. | `cwm doctor`, `cwm debug` |
| 6 | **Accounts** | *v0.6.2.* One card per Claude account with its login state (*no login yet*, *login in progress*, *logged in*, *login failed*) and **Log in again / Retry login**, **Make default**, **Remove** (backup first). An **Add account** form, and a banner when the default account has no login yet. See [Accounts → The Accounts tab](Accounts#the-accounts-tab). | `cwm account add/login/use/remove` |
| 7 | **Stats** | *v0.7.1.* Your activity from the local transcripts: KPI cards, a 53-week heatmap, top projects, models and accounts, token kinds and a 30-day trend. See [The Stats tab](#the-stats-tab) below and [Statistics](Statistics). | `cwm stats` |

| Projects (light theme) | Health (light theme) |
|---|---|
| <img alt="Projects tab, light theme" src="https://raw.githubusercontent.com/Mr-JoE1/cwm/main/docs/img/gui-projects-light.png"> | <img alt="Health tab, light theme" src="https://raw.githubusercontent.com/Mr-JoE1/cwm/main/docs/img/gui-health-light.png"> |

### The Stats tab

*v0.7.1.* Everything on this tab is computed on your machine from the session
transcripts already in the workspace, the same numbers as `cwm stats`. What
counts and how is explained in [Statistics](Statistics).

<p align="center">
  <img alt="Stats tab, dark theme: KPI cards, activity heatmap, top projects and models" src="https://raw.githubusercontent.com/Mr-JoE1/cwm/main/docs/img/gui-stats-dark.png" width="100%">
</p>

- **Range:** **7d / 30d / 90d / 1y / all** at the top right. The tab remembers
  your choice. The range applies to the cards and breakdowns; the heatmap
  always shows the last 53 weeks and the trend the last 30 days.
- **KPI cards:** sessions, messages (with the prompts · replies split), total
  tokens (shown compact, like `1.2M`; hover for the exact number), active days,
  current streak (with the longest one), and **Est. cost**, labelled *"est.,
  list prices — your plan may be flat-rate"*. Hover the cost to see the
  price-list date and any unpriced models.
- **Activity heatmap:** 53 weeks, one column per week, GitHub-style. Weeks start
  on Monday, or on Sunday where your browser's locale does. Month labels run
  along the top, Mon / Wed / Fri down the left. The **Sessions / Messages /
  Tokens** toggle picks what the colour shows (remembered too); the five shades
  go from *no activity* to the busiest quarter of your active days. Hover or
  focus a day for a tooltip such as *"1,234 tokens on Tue, 18 Nov 2026"*. The
  heatmap opens on today; on a phone it scrolls sideways inside its card.
- **Keyboard:** the heatmap is one stop in the tab order. Inside it, `↑` `↓`
  move by day, `←` `→` by week, and `Home` / `End` jump to the first and last
  day. Every day is a button with the same text as its tooltip for screen
  readers.
- **Breakdowns:** **Top projects** and **Top models** as bars (models with
  their share of the estimate), **Token kinds** as one stacked bar with a
  legend (input, output, cache write, cache read), **Tokens, last 30 days** as
  a small trend chart, and **Accounts** when there is more than one to show
  (including *unattributed*).
- **Empty state:** with no activity at all the tab says *"No sessions yet —
  start one and your activity appears here."* With activity outside the chosen
  range it suggests a longer range and still shows the heatmap.

The page sends your browser's time zone, so days match your clock. If the
agent doesn't know that zone, it falls back to its own. New activity appears
within about a minute (the agent rescans at most every 60 seconds).

| Stats (light theme) |
|---|
| <img alt="Stats tab, light theme" src="https://raw.githubusercontent.com/Mr-JoE1/cwm/main/docs/img/gui-stats-light.png"> |

### Resume from the browser

**Resume** opens a terminal window running
`cwm open <project> new --resume <session-id>`, which is exactly what
`cwm sessions --pick N` runs. If the repo isn't on this machine it is cloned
first. The project must be in the workspace's repo list, and the session must
be one cwm found in the workspace: the browser can never run an arbitrary
command. With no terminal available (a headless box), a toast shows the
command with a **Copy** button instead.

*v0.6.1:* before opening the window, the dashboard checks that it can find
Claude Code. If it can't, no window opens; a toast says *"Claude Code is
needed first"* and carries the official install command with a **Copy**
button. If Claude Code was found outside your `PATH`, a second toast shows the
command that puts its folder on `PATH`, also with **Copy**. A window whose
command fails now stays open with the error until you press Enter. Details:
[Troubleshooting](Troubleshooting#claude-code-not-found).

### Copy debug logs

*v0.6.1.* When something goes wrong, press **Copy debug logs**: on the Health
tab, the bug icon in the header, or in the footer (shortcut `d`). The
dashboard collects one redacted report (versions, agent and service state,
where it finds `claude`, config keys, workspace and account names with counts,
Syncthing, health checks, recent logs and API errors), copies it to the
clipboard and confirms with *"Debug logs copied (N lines) — paste into a
GitHub issue"*. If the browser blocks clipboard access, a window shows the
report already selected, with a **Select all** button. **Report a bug** opens
the [bug report form](https://github.com/Mr-JoE1/cwm/issues/new?template=bug_report.yml) in a new tab, where the report
goes into the *Debug logs* field.

The report never holds tokens, e-mail addresses, keys or your user name, and
account folders are never read; still give it a quick read before posting.
The same report comes from `cwm debug --copy` in a terminal
([CLI Reference](CLI-Reference#cwm-debug)).

### Pair from the browser

The **Pair device** form on the Devices tab runs the same pairing code as
`cwm pair <device-id> [name]`. See [Device Sync](Device-Sync).

## Look and feel

- **Themes:** a dark "cyber" theme (default) and a light theme. The header
  switch cycles **system → dark → light**, remembers your choice, and doesn't
  flash on load. Both themes meet WCAG AA contrast for text.
- **Animated background:** a subtle particle network behind the content. It
  runs at no more than 30 fps, pauses when the tab is hidden, freezes after
  30 seconds without input, and shows a still frame if your system asks for
  reduced motion. The ✦ button (or `b`) turns it off.
- **Toasts** report the result of every action. A "no terminal" toast stays
  until you close it and carries the command to copy; so do the Claude Code
  install and `PATH` toasts (v0.6.1).
- **Phone layout:** on narrow screens (down to 360 px), tables turn into cards
  with full-width buttons.

<p align="center">
  <img alt="Sessions tab on a phone: each session as a card" src="https://raw.githubusercontent.com/Mr-JoE1/cwm/main/docs/img/gui-sessions-mobile-dark.png" width="260">
</p>

## Live updates

The page keeps itself current. With the v0.6 agent it listens to a live event
stream (`/api/events`), so new sessions, accounts and projects show up within
seconds, and the Stats tab refreshes when the agent's numbers change
(*v0.7.1*). If the stream isn't available, it refreshes every 15 seconds while the
tab is visible. Refreshes skip identical data, so your scroll position, focus
and filter survive.

## Keyboard shortcuts

Press `?` in the dashboard to see them.

| Key | Action |
|---|---|
| `1` – `7` | Switch tab (Sessions, Projects, Devices, WIP, Health, Accounts, Stats) |
| `/` | Filter sessions |
| `t` | Cycle theme (system → dark → light) |
| `b` | Animated background on / off |
| `r` | Refresh the current tab |
| `d` | Copy debug logs (v0.6.1) |
| `?` | Show the shortcuts |
| `Esc` | Close the dialog / leave the filter |
| `←` `→` | Move between tabs when a tab has focus |
| `←` `→` `↑` `↓`, `Home`, `End` | Move between days in the Stats heatmap (*v0.7.1*) |

Shortcuts are ignored while you type in a field.

*v0.7.1:* the tab labels no longer show their digit next to the name, where
it read like a count. Each tab's number now appears as a small key cap in its
corner when you hover the tab, give it keyboard focus, or while the `?` help is
open.

## Security in one paragraph

The dashboard listens on `127.0.0.1` only, needs the per-user key (cookie or
`Authorization: Bearer`), checks a CSRF header on every action, rejects
unexpected `Host` headers (DNS rebinding), validates every input against an
allowlist, and never returns credentials. The page loads nothing from the
internet; the only outside link is **Report a bug**, which opens GitHub in a
new tab when you click it. Details: [Security Model](Security-Model) and
[Privacy & Data](Privacy-and-Data).

---

**See also:** [First-Time Setup](First-Time-Setup) · [Statistics](Statistics) · [Sessions & Resume](Sessions-and-Resume) · [Auto-Start & Service](Auto-Start-and-Service) · [Local API Reference](Local-API-Reference)
