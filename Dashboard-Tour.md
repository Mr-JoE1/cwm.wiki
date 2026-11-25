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

## The frame

*Since v0.7.2* the dashboard borrows its layout from the terminal: a tmux
window list on top, shell paths as page titles, and a statusline at the
bottom.

<p align="center">
  <img alt="Sessions tab, dark theme: the tmux-style tab bar, the ~/cwm/sessions title, sessions grouped by day and the statusline at the bottom" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v072-sessions-dark-1440.png" width="100%">
</p>

- **Tab bar:** `[cwm] 1:sessions 2:projects 3:devices 4:handoff 5:health
  6:accounts 7:stats 8:settings` (*settings since v0.8*). The active tab is
  marked with a `*`. Press the number keys `1`–`8` to switch, or the `←` `→` arrow keys while a tab has focus. On a
  narrow window the bar scrolls sideways and keeps the active tab in view. The
  `❯ ctrl k` button at the right opens the [command palette](#command-palette).
- **Hidden tabs** (*v0.8*): tabs listed in `display.hidden_tabs` are left
  out of the bar, the number keys, the palette and the phone's "more" sheet;
  the Stats tab is also hidden while `features.stats` is off. The dashboard
  opens on `display.default_tab`. Settings can't be hidden.
- **Migration banner** (*v0.8*): while the config predates v0.8, every tab
  shows *"cwm now captures all Claude Code activity — review migration.
  Nothing moves until you apply it."* with a **review migration** button
  that opens the [migration preview](#settings).
- **Badges** appear only when something needs you: on **health**, the number
  of warnings and failures; on **accounts**, a `!` when there is no account yet
  or the default account has no login.
- **Page titles** are shell paths: `~/cwm/sessions`, `~/cwm/health`, and so on.
- **Connection pill** (top right): `live 2s ago` while updates arrive,
  `connecting…` on load, and `offline – retry` when the agent stops answering.
  Click it to retry. While offline a banner says *"cwm is not reachable. The
  agent may have stopped; start it with `cwm dashboard`."* with a **retry**
  button.
- **Theme and motion:** a three-way control labelled **auto / dark / light**
  (auto follows the system) and a labelled **motion** toggle for the animated
  background. Next to them, **refresh**.
- **Statusline** (bottom, always visible): on the left the version segment
  (`[cwm v0.8.0]`, or `dev build <commit>` for a build without release
  information; click it to open [About](#about-cwm)), the OS and architecture
  (`linux/amd64`), the agent uptime (`agent up 3h12m`) and the listen address
  (`127.0.0.1:47800, localhost only`; it warns with *reachable from the
  network* when the agent is bound elsewhere). On the right: **report a
  bug** (*v0.8.1*; **copy debug logs** before), **? keys** and **by maher** (also opens About). Less important
  segments hide on narrow windows.

## The tabs

| # | Tab | Shows | CLI equivalent |
|---|---|---|---|
| 1 | **sessions** | Every session in the workspace from every device and account, newest first, each session once even when it has copies from several devices (*v0.8*): first prompt, project, git branch, message count, id, last change. *Since v0.7.2* grouped by day (*today*, *yesterday*, *this week*, then the date). Filter by project or prompt (`/`). Each row has a **resume** button; Enter on a focused row resumes it too. | `cwm sessions` |
| 2 | **projects** | The workspace's session folders with session counts and last activity. | `cwm list` |
| 3 | **devices** | Paired devices with their state (*online*, *syncing N%*, *offline*), address and data in and out, plus a **pair a device** form. When Syncthing is not set up, a three-step setup card instead. See [Device Sync](Device-Sync#the-devices-tab). | `cwm devices`, `cwm pair` |
| 4 | **handoff** | *Renamed from WIP in v0.7.2.* "Work you left on another machine that is not pushed yet. Open it here to continue." Local clones with uncommitted changes: repo, number of changed files, last commit. | `cwm wip dirty` |
| 5 | **health** | The `cwm doctor` checks as a boot log, problems first, each with a plain explanation and the command that fixes it (local checks only, no SSH probe), plus **copy debug logs** and **report a bug**. See [Troubleshooting](Troubleshooting#the-health-tab). | `cwm doctor`, `cwm debug` |
| 6 | **accounts** | *v0.6.2.* A grid of account cards (logins in the vault) with their login state, **running now** where it can be known, **run in parallel**, **make default**, **log in again**, **remove** and a dashed **+ add account** card. See [Accounts → The Accounts tab](Accounts#the-accounts-tab). | `cwm account …`, `cwm run --account` |
| 7 | **stats** | *v0.7.1.* Your activity from the local transcripts: KPI cards, a 12-month heatmap, top projects, models and accounts, token kinds and a 30-day trend. See [The Stats tab](#the-stats-tab) below and [Statistics](Statistics). | `cwm stats` |
| 8 | **settings** | *v0.8.* The workspace mode, one switch per synced item, the feature switches and the display options. See [Settings](#settings) below. | `cwm config`, `cwm mode` |

Old `#wip` links and bookmarks open the **handoff** tab. The API (`/api/wip`)
and the CLI (`cwm wip`) keep their names.

| Projects (light theme) | Health (light theme) |
|---|---|
| <img alt="Projects tab, light theme: session folders with session counts, bars and last activity" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v072-projects-light-1440.png"> | <img alt="Health tab, light theme: a boot log with the summary bar, problems first and passing checks collapsed" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v072-health-light-1440.png"> |

| Handoff (dark theme) | Devices (dark theme) |
|---|---|
| <img alt="Handoff tab, dark theme: local clones with uncommitted changes and their last commit" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v072-handoff-dark-1440.png"> | <img alt="Devices tab, dark theme: the sync onboarding card with three numbered steps and copyable commands, shown while Syncthing is not set up" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v072-devices-dark-1440.png"> |

### Sessions

The table reads *prompt · project · branch · msgs · id · when · resume*.
Sessions from today and yesterday show the clock time, older ones a relative
time. **resume** appears when you hover or focus a row (always on touch
screens). Rows are keyboard stops: `↑` `↓` move between them and Enter
resumes. A filter with no hits says *no sessions match "foo"* with a **clear
filter** button.

### Accounts

<p align="center">
  <img alt="Accounts tab, dark theme: account cards in a grid, the default card with an accent border and tag, run in parallel and make default buttons, and the dashed add account card" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v080-accounts-dark-1440.png" width="100%">
</p>

One card per Claude login, the default one marked with a **default** tag and
an accent border; *since v0.8* a **running now** tag shows on Linux when a
Claude process uses that login. The default card has **start claude**, the
others **run in parallel** (a terminal with `cwm run --account <name>`) and
**make default**. The ⋯ menu holds **log in again** and **remove**.

**make default** asks first, and says what happens: cwm saves the current
login back into the vault, then swaps in the new one; sessions and settings
are shared and stay; open Claude sessions keep the old login until they are
restarted.

<p align="center">
  <img alt="Make default confirmation, dark theme: cwm saves the current login first, sessions and settings are shared, open sessions keep the old login until restarted" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v080-accounts-switch-dark-1440.png" width="100%">
</p>

**Remove** opens a dialog that explains the backup and asks you to type the
account name before **remove account** is enabled. Details:
[Accounts → The Accounts tab](Accounts#the-accounts-tab).

### Settings

*v0.8.* Every switch here is also a command (`cwm config list`,
`cwm config set <key> <value>`, `cwm mode set`), and both go through the same
code, so a switch has the same effects in both places. Changes save at once,
show a **saved** toast, and reach every open dashboard tab live, including
changes made with `cwm config set` in a terminal.

<p align="center">
  <img alt="Settings tab, dark theme: the full-width mode card with capture selected and the resolved paths, then the sync items and features cards side by side, one switch per row" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v080-settings-dark-1440.png" width="100%">
</p>

- **mode**: capture or isolated, with what it means and the resolved paths
  (workspace root, `.claude.json`, credentials, `CLAUDE_CONFIG_DIR`).
  Choosing the other mode never switches at once: it opens the **migration
  preview** (sources, sessions, backup size, what is copied, merged or
  skipped, conflicts, every step). **apply migration** runs it in the
  background and shows the progress in a log, ending with the rollback id.
  See [Capture vs. Isolated](Capture-vs-Isolated) and [Migration](Migration).
- **sync items**: one switch per item of the allow-list, each with a one-line
  consequence. Off only stops syncing (the item goes into the `.stignore`);
  nothing is deleted. See [Device Sync](Device-Sync#what-syncs).
- **features**: hooks, handoff push, stats, autostart, opening the dashboard
  at login, private sync, the update check and path mirroring. **autostart**,
  **open_dashboard_at_login** and **private_sync** change things outside cwm
  (the per-user service, Syncthing), so the page shows what will change and
  asks first.
- **display**: which tabs are visible, and the tab the dashboard opens on.

<p align="center">
  <img alt="Migration preview, dark theme: the plan to switch to isolated mode with sources, session counts, backup size, plan counts and the apply migration button" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v080-settings-migrate-dark-1440.png" width="100%">
</p>

### The Stats tab

*v0.7.1.* Everything on this tab is computed on your machine from the session
transcripts already in the workspace, the same numbers as `cwm stats`. What
counts and how is explained in [Statistics](Statistics).

<p align="center">
  <img alt="Stats tab, dark theme: KPI cards with the ≈ cost estimate, the activity heatmap for the last 12 months, top projects and models, billed and cache token bars" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v072-stats-dark-1440.png" width="100%">
</p>

- **Range:** **7d / 30d / 90d / 1y / all** at the top right. The tab remembers
  your choice. The range applies to the cards and breakdowns only; the heatmap
  always shows the last 12 months and the trend the last 30 days. On a phone
  the range control gets its own row.
- **KPI cards:** sessions, messages (with the prompts · replies split), total
  tokens (shown compact, like `1.2M`; hover for the exact number), active days,
  current streak (with the longest one), and **est. cost**, labelled *"est.,
  list prices — your plan may be flat-rate"*. *Since v0.7.2* the cost reads
  `≈ $3.61` in plain strong text, never a status colour. Hover it to see the
  price-list date and any unpriced models.
- **Activity heatmap:** titled *activity, last 12 months* and independent of
  the range (*since v0.7.2*). One column per week, GitHub-style; the cells
  size themselves to fill the card. Weeks start
  on Monday, or on Sunday where your browser's locale does. Month labels run
  along the top, Mon / Wed / Fri down the left. The **sessions / messages /
  tokens** toggle picks what the colour shows (remembered too); the five shades
  go from *no activity* to the busiest quarter of your active days. Hover or
  focus a day for a tooltip such as *"1,234 tokens on Tue, 18 Nov 2026"*. The
  heatmap opens on today; on a phone it scrolls sideways inside its card.
- **Keyboard:** the heatmap is one stop in the tab order. Inside it, `↑` `↓`
  move by day, `←` `→` by week, and `Home` / `End` jump to the first and last
  day. Every day is a button with the same text as its tooltip for screen
  readers.
- **Breakdowns:** **top projects** and **top models** as solid bars (models with
  their `≈` share of the estimate), **token kinds** as two bars (*since
  v0.7.2*): **billed** (input + output) and **cache** (write + read), each with
  its split and share of the total, **tokens, last 30 days** as
  a small trend chart, and **accounts** when there is more than one to show
  (including *unattributed*).
- **Empty state:** with no activity at all the tab says *"No sessions yet —
  start one and your activity appears here."* With activity outside the chosen
  range it suggests a longer range and still shows the heatmap.

The page sends your browser's time zone, so days match your clock. If the
agent doesn't know that zone, it falls back to its own. New activity appears
within about a minute (the agent rescans at most every 60 seconds).

| Stats (light theme) |
|---|
| <img alt="Stats tab, light theme: KPI cards, the 12-month activity heatmap and the breakdown cards" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v072-stats-light-1440.png"> |

### Resume from the browser

**resume** opens a terminal window running
`cwm open <project> new --resume <session-id>`, which is exactly what
`cwm sessions --pick N` runs. *Since v0.8*, in capture mode it runs
`cwm sessions resume <session-id>` instead, which first copies a session from
another device under this machine's folder for the repo
([Sessions & Resume](Sessions-and-Resume)). If the repo isn't on this machine it is cloned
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

### Command palette

*Since v0.7.2.* Press `Ctrl-K` (`Cmd-K` on a Mac), or the `❯ ctrl k` button at
the end of the tab bar, for a shell prompt: `cwm ❯`. Type a few letters; the
matches are fuzzy and each one is labelled with its kind:

- **section:** jump to any of the eight tabs (hidden ones are left out);
  *v0.8* adds *settings: mode*, *settings: sync items*, *settings: features*
  and *settings: display*;
- **action:** theme auto / dark / light, motion on/off, refresh, copy debug
  logs, filter sessions, keyboard shortcuts, about cwm (each with its shortcut
  key, where it has one);
- **session:** *resume &lt;project&gt;* with the session's first prompt, which
  resumes it like the **resume** button.

`↑` `↓` move, Enter runs the highlighted entry, Esc closes, and focus goes back
to where it was.

<p align="center">
  <img alt="Command palette, dark theme: the cwm ❯ prompt above matching sections, actions and sessions to resume" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v072-sessions-palette-dark-1440.png" width="100%">
</p>

### About cwm

*Since v0.7.2.* A neofetch-style window, not a tab. Open it from the version
segment of the statusline, **by maher**, the **About cwm** button in the `?`
dialog, the palette, or the ⋯ / **more** menus on small screens.

<p align="center">
  <img alt="About cwm, dark theme: the hex mark next to maher@cwm with version, commit, runtime, agent, workspace, author, github and license lines, nine theme swatches, the action buttons and the release timeline" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v072-sessions-about-dark-1440.png" width="100%">
</p>

- **The facts:** version (with its *beta* tag), commit and build time,
  runtime (Go version, OS/architecture), agent (pid, listen address,
  uptime), workspace (path with `~` for your home folder, number of repos,
  devices or *sync not set up*, accounts), author (Maher), GitHub and license.
- **Nine swatches** with the current theme's colours.
- **copy version info** copies a one-line summary plus the full details as
  JSON, handy for a bug report. **release notes** and **report a bug** open
  GitHub in a new tab.
- **check for updates** is manual. Only when you press it does the cwm agent
  (never the browser) ask GitHub for the latest release, with a 5-second
  timeout, and the answer appears inline: *vX is available*, or *You have the
  latest release*. Nothing is checked automatically.
- **releases:** a `git log --graph`-style timeline, with this build tagged
  *HEAD → this build* and the next planned release tagged *next*.

### Report a bug and copy debug logs

*v0.8.1.* When something goes wrong, press **report a bug**: in the
statusline, at the top of the Health tab, or in the About window. The
dashboard collects one redacted report (versions, agent and service state,
where it finds `claude`, config keys, workspace and account names with counts,
Syncthing, health checks, recent logs and API errors), copies it to the
clipboard and opens the
[bug report form](https://github.com/Mr-JoE1/cwm/issues/new?template=bug_report.yml)
in a new tab with your cwm version filled in. A toast says *"debug logs
copied — paste them into the form"*. The form asks one thing, *What went
wrong?*; the report goes into *Debug logs*. If the browser blocks the
clipboard, the toast offers **copy debug logs** again; if it blocks the new
tab, the toast links to the form.

**copy debug logs** (*v0.6.1*: Health tab, command palette, the ⋯ or **more**
menu on small screens, shortcut `d`) only copies the report. If the browser
blocks clipboard access, a window shows the report already selected, with a
**Select all** button.

The report never holds tokens, e-mail addresses, keys or your user name, and
account folders are never read. Session folders appear as `<project-N>`
(*v0.8.1*). Still glance over it before posting.
The same report comes from `cwm debug --copy` in a terminal
([CLI Reference](CLI-Reference#cwm-debug)).

### Pair from the browser

The **pair a device** form on the Devices tab runs the same pairing code as
`cwm pair <device-id> [name]`. See [Device Sync](Device-Sync).

## Look and feel

- **Themes:** a dark "phosphor terminal" theme (default) and a light
  "green-bar printout" theme. Pick **auto** (follow the system), **dark** or
  **light** in the header, or cycle them with `t`. The choice is remembered
  and doesn't flash on load. Both themes meet WCAG AA contrast for text, and
  *since v0.7.2* a script checks every colour pair in CI.
- **Animated background:** a subtle particle network behind the content. It
  runs at no more than 30 fps, pauses when the tab is hidden, freezes after
  30 seconds without input, and shows a still frame if your system asks for
  reduced motion. The **motion** toggle (or `b`) turns it off; with reduced
  motion the dashboard plays no animations at all.
- **Toasts** report the result of every action. A "no terminal" toast stays
  until you close it and carries the command to copy; so do the Claude Code
  install and `PATH` toasts (v0.6.1).
- **Phone layout:** on narrow screens tables turn into cards with one meta
  line. *Since v0.7.2*, under 720 px a bottom bar replaces the tab bar:
  **sessions, projects, health, accounts, more**. **more** opens a sheet with
  the other sections (devices, handoff, stats), the theme and motion
  controls, **about cwm** and **copy debug logs**. Under 520 px the header
  shrinks to the logo, the connection dot, refresh and a ⋯ menu.

| Phone | The more sheet |
|---|---|
| <img alt="Sessions tab on a phone, dark theme: sessions as cards above the bottom bar with sessions, projects, health, accounts and more" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v072-sessions-dark-390.png" width="260"> | <img alt="The more sheet on a phone, dark theme: devices, handoff and stats, the theme control, motion, about cwm and copy debug logs" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v072-sessions-more-dark-390.png" width="260"> |

## Live updates

The page keeps itself current. With the v0.6 agent it listens to a live event
stream (`/api/events`), so new sessions, accounts and projects show up within
seconds, and the Stats tab refreshes when the agent's numbers change
(*v0.7.1*). If the stream isn't available, it refreshes every 15 seconds while the
tab is visible. Refreshes skip identical data, so your scroll position, focus
and filter survive. The [connection pill](#the-frame) shows which of these is
happening and when data last arrived.

## Keyboard shortcuts

Press `?` (or **? keys** in the statusline) to see them.

| Key | Action |
|---|---|
| `1` – `8` | Switch tab (sessions, projects, devices, handoff, health, accounts, stats, settings) |
| `Ctrl` `K` | Command palette: jump to a section, run an action, resume a session (*v0.7.2*) |
| `←` `→` `↑` `↓` | Move between days in the Stats heatmap (*v0.7.1*) |
| `/` | Filter sessions |
| `t` | Cycle theme (system → dark → light) |
| `b` | Motion (animated background) on / off |
| `r` | Refresh the current tab |
| `d` | Copy debug logs (v0.6.1) |
| `?` | This help |
| `Esc` | Close / leave the filter |

Not listed in the dialog, but there too: `←` `→` move between tabs when a tab
has focus; `↑` `↓` move between session rows and Enter resumes the focused
one; in the heatmap `↑` `↓` move by day, `←` `→` by week and `Home` / `End`
jump to the first and last day. Shortcuts are ignored while you type in a
field or while a dialog is open.

*Since v0.7.2* every tab shows its number again, in the tmux form `1:sessions`,
dimmed so it doesn't read like a count.

## Security in one paragraph

The dashboard listens on `127.0.0.1` only, needs the per-user key (cookie or
`Authorization: Bearer`), checks a CSRF header on every action, rejects
unexpected `Host` headers (DNS rebinding), validates every input against an
allowlist, and never returns credentials. The page loads nothing from the
internet. The only outside links (**report a bug**, **release notes**, the
GitHub link in About) open GitHub in a new tab when you click them, and the
only network call made for the dashboard is the manual **check for updates**
in About, made by the agent, not the browser. Details: [Security Model](Security-Model) and
[Privacy & Data](Privacy-and-Data).

---

**See also:** [First-Time Setup](First-Time-Setup) · [Statistics](Statistics) · [Sessions & Resume](Sessions-and-Resume) · [Auto-Start & Service](Auto-Start-and-Service) · [Local API Reference](Local-API-Reference)
