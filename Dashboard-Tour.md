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
bottom. *v0.9.0* adds a live, powerline-style status line and slims the
header down.

<p align="center">
  <img alt="Home tab, dark theme: the slim header, the tab bar with key caps 1 to 8, the status strip, Continue where you left off, Needs attention with Copy and Run, and the powerline status line at the bottom" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v090-home-dark.png" width="100%">
</p>

- **Tab bar:** `1 Home 2 Sessions 3 Projects 4 Devices 5 Handoff 6 Health
  7 Accounts 8 Settings`, each number in a key cap (*v0.9.0*: Home is new and
  first, Stats moved into Home, and every key from Sessions on moved up by
  one; *settings since v0.8*). The active tab is underlined. Press the number
  keys `1`–`8` to switch, or the `←` `→` arrow keys while a tab has focus. On a
  narrow window the bar scrolls sideways and keeps the active tab in view. The
  `❯ ctrl k` button at the right opens the [command palette](#command-palette).
  After the upgrade a one-time toast says *"Tabs renumbered: Sessions is now 2
  · Stats moved into Home"*.
- **Hidden tabs** (*v0.8*): tabs listed in `display.hidden_tabs` are left
  out of the bar, the number keys, the palette and the phone's "more" sheet.
  The dashboard opens on `display.default_tab` (*v0.9.0*: `home` by default).
  Settings can't be hidden. *v0.9.0:* Home's [Activity](#activity) section is
  hidden while `features.stats` is off or `display.home_activity` is `false`.
  The agent carries old settings over once when it starts: `default_tab =
  "stats"` becomes `home` (so does `"sessions"`, the value every v0.8 setup
  wrote; pick Sessions again and it sticks), and `"stats"` in `hidden_tabs`
  becomes `display.home_activity = false`.
- **Migration notice** (*v0.8*): while the config predates v0.8, the dashboard
  says *"cwm now captures all Claude Code activity — review the migration"*
  with a **Review migration** button that opens the
  [migration preview](#settings). *Since v0.9.0* it shows in one place, Home's
  **Needs attention**, plus a *migration due* segment in the status line; the
  banner on every tab only appears when Home is hidden.
- **Badges** appear only when something needs you: on **Health**, the number
  of warnings and failures; on **Accounts**, a `!` when there is no account yet
  or the default account has no login.
- **Page titles** are shell paths: `~/cwm/home`, `~/cwm/health`, and so on.
- **Header** (*v0.9.0*): the logo, **Refresh** and a ⋯ menu. The menu holds
  the theme control (**Auto / Dark / Light**, auto follows the system), the
  **Effects** control (*v0.9.1*: **Off / Subtle / Full**; the motion toggle
  before), **Copy debug logs**, **Report
  a bug**, the command palette, the keyboard shortcuts and **About cwm**. The
  keys `t` and `b` cycle the theme and switch Effects between Full and Off.
- **Status line** (bottom, *v0.9.0*): one live line styled like a powerline.
  On the left: the version (`cwm v0.9.0`, or `dev build <commit>`; click it to
  open [About](#about-cwm)), the current section (`~/cwm/home`), health
  (`[FAILED] 3 checks`, or *healthy*), sync (`sync 1/2`, *sync off*), the
  default account and, when due, *migration due*. On the right: live updates
  (`live 5s`, `connecting…`, `offline – retry`; click it to retry), the agent
  uptime (`up 3h12m`), the listen address with a lock when it is localhost
  only (it warns when the agent is reachable from the network), a clock and
  **? keys**. Health, sync, the account and *migration due* open their tab
  or dialog. Less important segments hide on narrow
  windows, and the whole line is hidden on phones, where Home's status strip
  shows the same.
- **Offline:** while the agent stops answering, a banner says *"cwm is not
  reachable. The agent may have stopped; start it with `cwm dashboard`."*
  with a **retry** button.
- **Font** (*v0.9.0*): terminal text is set in
  [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) (SIL OFL 1.1),
  a 32 KB subset served by the dashboard itself, so it looks the same
  everywhere and nothing is loaded from the internet.

## The tabs

| # | Tab | Shows | CLI equivalent |
|---|---|---|---|
| 1 | **Home** | *v0.9.0, replaces Stats.* Is the workspace healthy, and what were you doing? A status strip (health, sync, default account, agent), **Continue where you left off**, **Needs attention** (with **Run** for the fixes `cwm doctor --fix` performs), **Uncommitted work** and **Activity**, everything the Stats tab had. See [Home](#home) below. | `cwm doctor`, `cwm sessions`, `cwm stats` |
| 2 | **Sessions** | Every session in the workspace from every device and account, newest first, each session once even when it has copies from several devices (*v0.8*): first prompt, project, git branch, message count, id, last change. *Since v0.7.2* grouped by day (*today*, *yesterday*, *this week*, then the date). Filter by project or prompt (`/`). Each row has a **Resume** button; Enter on a focused row resumes it too. | `cwm sessions` |
| 3 | **Projects** | The workspace's session folders with session counts and last activity. | `cwm list` |
| 4 | **Devices** | Paired devices with their state (*online*, *syncing N%*, *offline*), address and data in and out, plus a **Pair a device** form. When Syncthing is not set up, a three-step setup card instead. See [Device Sync](Device-Sync#the-devices-tab). | `cwm devices`, `cwm pair` |
| 5 | **Handoff** | *Renamed from WIP in v0.7.2.* "Work you left on another machine that is not pushed yet. Open it here to continue." Local clones with uncommitted changes: repo, number of changed files, last commit. | `cwm wip dirty` |
| 6 | **Health** | The `cwm doctor` checks, problems first, each with a plain explanation and the command that fixes it (local checks only, no SSH probe), plus **Copy debug logs** and **Report a bug**. *v0.9.0:* **Run** for the fixes the dashboard can do. See [Health](#health) below and [Troubleshooting](Troubleshooting#the-health-tab). | `cwm doctor`, `cwm debug` |
| 7 | **Accounts** | *v0.6.2.* A grid of account cards (logins in the vault) with their login state, **running now** where it can be known, **run in parallel**, **make default**, **log in again**, **remove** and a dashed **+ Add account** card. See [Accounts → The Accounts tab](Accounts#the-accounts-tab). | `cwm account …`, `cwm run --account` |
| 8 | **Settings** | *v0.8.* The workspace mode, one switch per synced item, the feature switches and the display options. See [Settings](#settings) below. | `cwm config`, `cwm mode` |

Old `#wip` links and bookmarks open the **Handoff** tab. The API (`/api/wip`)
and the CLI (`cwm wip`) keep their names. *v0.9.0:* old `#stats` links open
**Home**, scrolled to Activity.

| Home (light theme) | Health (light theme) |
|---|---|
| <img alt="Home tab, light theme: the status strip, Continue where you left off with Resume on each session, Needs attention and Uncommitted work" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v090-home-light.png"> | <img alt="Health tab, light theme: the summary bar, problems first, each with a plain reason, its command with Copy, and Run or run in terminal" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v090-health-light.png"> |

| Projects (light theme) | Sessions (dark theme) |
|---|---|
| <img alt="Projects tab, light theme: session folders with session counts, bars and last activity" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v072-projects-light-1440.png"> | <img alt="Sessions tab, dark theme: sessions grouped by day in fixed-width columns, one-line prompts with an ellipsis, short project names and Resume with a ▾ on every row" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v091-sessions-dark.png"> |

| Handoff (dark theme) | Devices (dark theme) |
|---|---|
| <img alt="Handoff tab, dark theme: local clones with uncommitted changes and their last commit" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v072-handoff-dark-1440.png"> | <img alt="Devices tab, dark theme: the sync onboarding card with three numbered steps and copyable commands, shown while Syncthing is not set up" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v072-devices-dark-1440.png"> |

### Sessions

The table reads *prompt · project · branch · msgs · id · when · resume*.
Sessions from today and yesterday show the clock time, older ones a relative
time. *Since v0.9.0* **Resume** is visible on every row without hovering,
columns with nothing in them are hidden, and each session shows its real first
prompt (current Claude Code transcripts used to read *(no prompt)*; slash
commands read `/name args`). Project names are shortened (`~/…`, `WSL/…`,
`…/OneDrive/…`), with the full path on hover; `cwm sessions` does the same.
*v0.9.1:* columns have fixed widths, so rows and day groups line up. A long
prompt is one line with an ellipsis and the full text on hover (two lines
on phone cards). The ▾ next to **Resume** picks which Claude opens that
session (see [Sessions and Resume](Sessions-and-Resume#which-claude-opens-a-session-v091)).
Rows are keyboard stops: `↑` `↓` move between them and Enter resumes. A filter
with no hits says *no sessions match "foo"* with a **clear filter** button.

### Home

*v0.9.0.* The first tab and the default. It answers two questions: is the
workspace healthy, and what were you doing? Each part loads on its own, with
its own placeholder and its own error, so a slow part never holds up the rest.

- **Status strip:** four tiles, **Health** (*3 things to fix*, *11 of 14
  passed*), **Sync**, **Account** (the default account and its login) and
  **Agent** (uptime and the listen address). Each tile opens its tab.
- **Continue where you left off:** the newest five sessions with their first
  prompt, short project name and age, and **Resume** on each. **All
  sessions →** opens Sessions.
- **Needs attention:** the checks that are not OK, failures first, then
  warnings, then skips. Checks that share a command are grouped (*Fixes 3
  issues*). Each shows its command with **Copy**, and **Run** when the
  dashboard can do the fix itself, or *run in terminal* when it can't (see
  [Health](#health)). The migration notice shows here too. Up to three items;
  the rest is a link to Health. With nothing to do it says *"Nothing needs
  attention"*.
- **Uncommitted work:** repos with changes that are not committed, as on
  [Handoff](#the-tabs).
- **Activity:** everything the Stats tab had. See [Activity](#activity) below.

<a id="activity"></a>
<a id="the-stats-tab"></a>
### Activity (formerly the Stats tab)

*v0.7.1; on Home since v0.9.0.* The Stats tab is gone: its content is the
**Activity** section at the bottom of Home (`~/cwm/activity`). Old `#stats`
links open Home scrolled to it, and the palette's *Activity (stats)* entry
jumps there. Activity loads after the other Home widgets, once it scrolls near
the screen or the rest has settled, so a slow scan never delays the first
paint. It is hidden while `features.stats` is off (nothing is scanned) or
`display.home_activity` is `false`.

Everything here is computed on your machine from the session transcripts
already in the workspace, the same numbers as `cwm stats`. What counts and how
is explained in [Statistics](Statistics).

<p align="center">
  <img alt="Activity on Home, dark theme: the range selector on the KPI row, KPI cards with the ≈ cost estimate and the price date, and the activity heatmap for the last 12 months" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v090-activity-dark.png" width="100%">
</p>

- **Range:** **7d / 30d / 90d / 1y / All**, labelled *Totals for* (*since
  v0.9.0* on the KPI row). The dashboard remembers your choice. The range
  applies to the cards and breakdowns only; the heatmap always shows the last
  12 months and the trend the last 30 days.
- **KPI cards:** sessions, messages (with the prompts · replies split), total
  tokens (shown compact, like `1.2M`; hover for the exact number), active days,
  current streak (with the longest one), and **est. cost**, labelled *"est.,
  list prices — your plan may be flat-rate"*. *Since v0.7.2* the cost reads
  `≈ $3.61` in plain strong text, never a status colour. *Since v0.9.0* the
  price date (*prices as of …*) and any unpriced models are spelled out under
  the cards.
- **Activity heatmap:** titled *Activity, last 12 months* and independent of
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
  their `≈` share of the estimate; *since v0.9.0* models read like *Opus 5.5*),
  **token kinds** (**billed**, input + output, and **cache**, write + read;
  *since v0.9.0* one 100% bar, each part with its split), **tokens, last 30
  days** as a small trend chart with an axis, and **accounts** when there is
  more than one to show (including *unattributed*).
- **Empty state:** with no activity at all Activity says *"No sessions yet —
  start one and your activity appears here."* With activity outside the chosen
  range it suggests a longer range and still shows the heatmap.

The page sends your browser's time zone, so days match your clock. If the
agent doesn't know that zone, it falls back to its own. New activity appears
within about a minute (the agent rescans at most every 60 seconds).

| Activity (light theme) |
|---|
| <img alt="Activity on Home, light theme: KPI cards, the 12-month activity heatmap and the breakdown cards" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v090-activity-light.png"> |

### Health

The `cwm doctor` checks, problems first, each with a plain title, one line on
why it matters and the command that fixes it with **Copy**. Passing checks
are collapsed. **Details** opens the raw check output. More in
[Troubleshooting](Troubleshooting#the-health-tab).

<p align="center">
  <img alt="Health tab, dark theme: 3 things to fix, a failed and two warning checks with their commands, Copy, run in terminal on two of them and Run on cwm doctor --fix" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v090-health-dark.png" width="100%">
</p>

*v0.9.0:* checks that `cwm doctor --fix` repairs get a **Run** button next to
**Copy**, here and in Home's Needs attention. These are `stignore`,
`mcp-bridge`, `cwm-hooks`, `settings` and `vault`.

- **Run** first asks the agent what the fix would do, shows that plan in a
  dialog and applies nothing until you confirm.
- While it runs the button shows a spinner. On success the line reads
  `[  OK  ]`, the check clears and the badge drops without a reload. On
  failure it reads `[FAILED]` with the reason, and the command stays there to
  copy.
- Run is disabled while the agent is offline.
- Every other fix (installs, service restarts, logins, pairing) is marked
  *run in terminal*: copy the command and run it yourself.

The agent runs the same maintenance every minute, so `stignore`, `mcp-bridge`
and `cwm-hooks` usually heal on their own; Run mostly helps with `vault`,
`settings` and checks that fail while the agent is paused. The API behind it
is [`POST /api/doctor/fix`](Local-API-Reference#post-apidoctorfix).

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
  <img alt="Settings tab, dark theme: the full-width mode card with capture selected and the resolved paths, then the sync items and features cards side by side, one switch per row, then Opening sessions with the four launch.claude options" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v091-settings-dark.png" width="100%">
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
- **display**: which tabs are visible, the tab the dashboard opens on and,
  *since v0.9.0*, whether Home shows Activity (`display.home_activity`).

<p align="center">
  <img alt="Migration preview, dark theme: the plan to switch to isolated mode with sources, session counts, backup size, plan counts and the apply migration button" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v080-settings-migrate-dark-1440.png" width="100%">
</p>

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
  and *settings: display*; *v0.9.0* adds *Activity (stats)*, which opens Home
  at Activity;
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
segment of the status line, the **About cwm** button in the `?` dialog, the
palette, the header's ⋯ menu (*v0.9.0*) or the **more** sheet on a phone.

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

*v0.8.1.* When something goes wrong, press **report a bug**: in the header's
⋯ menu (*v0.9.0*; in the statusline before), at the top of the Health tab, or
in the About window. The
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

**copy debug logs** (*v0.6.1*: Health tab, command palette, the header's ⋯
menu, the **more** sheet on a phone, shortcut `d`) only copies the report. If the browser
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
  "green-bar printout" theme. Pick **Auto** (follow the system), **Dark** or
  **Light** in the header's ⋯ menu (*v0.9.0*; next to the logo before), or
  cycle them with `t`. The choice is remembered
  and doesn't flash on load. Both themes meet WCAG AA contrast for text, and
  *since v0.7.2* a script checks every colour pair in CI.
- **Animated background:** a subtle particle network behind the content. It
  runs at no more than 30 fps, pauses when the tab is hidden, freezes after
  30 seconds without input, and shows a still frame if your system asks for
  reduced motion. *v0.9.1:* **Effects** in the ⋯ menu sets the level. **Off** has no
  background, and **Subtle** shows a still frame. **Full** adds the animation, HUD corners on
  Home and Activity cards, segmented meters, KPIs that count up, and a short boot log
  (only what the agent really answered) on the first load of a browser session. The old
  on/off choice carries over as Full/Off. With reduced motion, Effects stops at Subtle.
- **Toasts** report the result of every action. A "no terminal" toast stays
  until you close it and carries the command to copy; so do the Claude Code
  install and `PATH` toasts (v0.6.1).
- **Phone layout:** on narrow screens tables turn into cards with one meta
  line. *Since v0.7.2*, under 720 px a bottom bar replaces the tab bar. *Since
  v0.9.0* it reads **Home, Sessions, Projects, Health, More**. **More** opens
  a sheet with the other sections (Devices, Handoff, Accounts, Settings), the
  theme and motion controls, **About cwm** and **Copy debug logs**; it shows a
  dot when a section behind it has a badge. The status line is hidden on
  phones; Home's status strip shows the same. *v0.9.0* also fixes the phone
  width: pages now fit 390 px and 320 px screens instead of running 427 px
  wide.

| Phone (*v0.9.0*) |
|---|
| <img alt="Sessions tab on a phone, dark theme: sessions as cards with Resume, above the bottom bar with Home, Sessions, Projects, Health and More" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v091-sessions-mobile-dark.png" width="260"> |

## Live updates

The page keeps itself current. With the v0.6 agent it listens to a live event
stream (`/api/events`), so new sessions, accounts and projects show up within
seconds, and Home's Activity refreshes when the agent's numbers change
(*v0.7.1*). *v0.9.0:* a fix run from the dashboard reaches every open page,
so Health and Home refetch the checks. If the stream isn't available, it refreshes every 15 seconds while the
tab is visible. Refreshes skip identical data, so your scroll position, focus
and filter survive. The live segment of the [status line](#the-frame) shows
which of these is happening and when data last arrived.

## Keyboard shortcuts

Press `?` (or **? keys** in the status line) to see them.

| Key | Action |
|---|---|
| `1` – `8` | Switch tab (Home, Sessions, Projects, Devices, Handoff, Health, Accounts, Settings; *v0.9.0*: renumbered, Home is `1`) |
| `Ctrl` `K` | Command palette: jump to a section, run an action, resume a session (*v0.7.2*) |
| `←` `→` `↑` `↓` | Move between days in the Activity heatmap on Home (*v0.7.1*) |
| `/` | Filter sessions |
| `t` | Cycle theme (system → dark → light) |
| `b` | Effects Full / Off (*v0.9.1*; motion on/off before) |
| `r` | Refresh the current tab |
| `d` | Copy debug logs (v0.6.1) |
| `?` | This help |
| `Esc` | Close / leave the filter |

Not listed in the dialog, but there too: `←` `→` move between tabs when a tab
has focus; `↑` `↓` move between session rows and Enter resumes the focused
one; in Home's Activity heatmap `↑` `↓` move by day, `←` `→` by week and `Home` / `End`
jump to the first and last day. Shortcuts are ignored while you type in a
field or while a dialog is open.

*Since v0.7.2* every tab shows its number again (in the tmux form
`1:sessions` until v0.8), dimmed so it doesn't read like a count. *v0.9.0:*
the number sits in a key cap, `1 Home`, and the keys follow the new order:
anyone used to v0.8 should know that from Sessions on every key moved up by
one (Sessions is now `2`, Accounts `7`), and Stats has no key, because it is
Home's Activity.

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
