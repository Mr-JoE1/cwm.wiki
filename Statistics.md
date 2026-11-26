*v0.7.1.* cwm counts your Claude Code activity: sessions, messages, tokens,
active days and streaks, per project, per model and per account. It reads the
session transcripts already in your workspace and works everything out on
your own machine. Nothing is fetched from Anthropic and nothing is sent
anywhere.

**On this page:** [Where to find them](#where-to-find-them) · [`cwm stats`](#cwm-stats) · [What is counted](#what-is-counted) · [How duplicates are handled](#how-duplicates-are-handled) · [Days, time zones and streaks](#days-time-zones-and-streaks) · [Accounts](#accounts) · [The cost estimate](#the-cost-estimate) · [The cache and how fresh the numbers are](#the-cache-and-how-fresh-the-numbers-are) · [Privacy](#privacy)

## Where to find them

The same numbers appear in three places:

| Where | What |
|---|---|
| **Activity**, at the bottom of the dashboard's **Home** tab (*v0.9.0*; the Stats tab before) | KPI cards, an activity heatmap for the last 12 months, top projects / models / accounts, token kinds, a 30-day trend. See [Dashboard Tour → Activity](Dashboard-Tour#activity). |
| `cwm stats` | A table in the terminal, or `--json` for scripts. See [below](#cwm-stats). |
| `GET /api/stats` | The JSON behind both. See [Local API Reference](Local-API-Reference#get-apistats). |

*v0.9.0:* the Stats tab and its shortcut `7` are gone. Its content is the
Activity section on Home (`1`), and old `#stats` links open Home scrolled to
it. Activity loads after the rest of Home, and is hidden while
`features.stats` is off (nothing is scanned) or `display.home_activity` is
`false`. A config that hid the Stats tab (`"stats"` in `display.hidden_tabs`)
gets `display.home_activity = false` instead, once, when the agent starts.

<p align="center">
  <img alt="Activity on Home, dark theme: the range selector on the KPI row, KPI cards with the ≈ cost estimate and the price date, and the activity heatmap for the last 12 months" src="https://raw.githubusercontent.com/wiki/Mr-JoE1/cwm/img/v090-activity-dark.png" width="100%">
</p>

### What the range changes in the dashboard

*Since v0.7.2:*

- The **range** selector (7d / 30d / 90d / 1y / All) drives the KPI cards and
  the breakdowns (top projects, top models, token kinds, accounts) only.
  *Since v0.9.0* it sits on the KPI row, labelled *Totals for*.
- The **heatmap** is always titled *Activity, last 12 months* and always
  shows the last 12 months, whatever range you pick. The **tokens, last 30
  days** trend always shows 30 days (*since v0.9.0* with an axis).
- **Token kinds** are two bars: **billed** (input + output) and **cache**
  (cache write + cache read). Each bar shows its split, for example *input
  2.7k · output 105k*, and its share of all tokens. *Since v0.9.0* the two are
  segments of one 100% bar, with the split listed below it.
- *Since v0.9.0* models read like *Opus 5.5*, and the price date and any
  unpriced models are spelled out under the KPI cards.
- **est. cost** is shown as `≈ $3.61` in neutral strong text, never in a
  warning or success colour; per-model shares read `≈ $1.20 est.`.
- Bars are solid, in one colour, with a rounded end.

The workspace is shared by every account and syncs between your devices
([Device Sync](Device-Sync)), so the stats cover every device and account
that wrote transcripts into it, not just this machine.

## `cwm stats`

```text
cwm stats [--range 7d|30d|90d|365d|all] [--tz ZONE] [--json]
```

| Flag | Meaning |
|---|---|
| `--range R` | `7d`, `30d` (default), `90d`, `365d` (also `1y`) or `all` |
| `--tz ZONE` | Count days in this IANA time zone (`UTC`, `America/New_York`, …) instead of the machine's |
| `--json` | Print exactly the [`/api/stats`](Local-API-Reference#get-apistats) body |

```sh
cwm stats                       # last 30 days, local time zone
cwm stats --range 1y            # last 365 days
cwm stats --range all --tz UTC  # everything, with days counted in UTC
cwm stats --json | jq '.totals.tokens'
```

The default output (generated example data):

```text
cwm stats — last 30 days (2026-10-22 to 2026-11-20, UTC)

  sessions         18
  messages         190 (95 prompts · 95 replies)
  tokens           3.7M (in 2.7k · out 105k · cache write 238k · cache read 3.4M)
  active days      10
  streak (days)    4 current · 4 longest (2026-11-17 to 2026-11-20)
  est. cost        $3.61 (est., list prices — your plan may be flat-rate)

top projects
  alpha     1.4M tokens     76 msgs     6 sessions
  beta      1.3M tokens     64 msgs     6 sessions
  notes     996k tokens     50 msgs     6 sessions

top models
  claude-sonnet-4-5-20250929     1.4M tokens     38 msgs     6 sessions
  claude-opus-4-5-20251101       1.3M tokens     32 msgs     6 sessions
  claude-haiku-4-5-20251001      996k tokens     25 msgs     6 sessions

accounts
  unattributed     3.7M tokens    190 msgs    18 sessions

last 14 days (tokens)
  2026-11-07  █████████████                  327k
  2026-11-08  ██████                         141k
  2026-11-09  ·                              0
  …
  2026-11-19  ██████████████████████████████ 807k
  2026-11-20  █████████████                  340k

prices as of 2026-11-20 · local data only, nothing is sent anywhere
```

On consoles that can't show Unicode, the bars come out as `#` and `-`
(`CWM_GLYPHS`, [CLI Reference](CLI-Reference#environment-variables)). With no
activity at all, `cwm stats` prints *"No sessions yet — start one and your
activity appears here."* A bad range or zone is an error
(`unknown range "2w" (want 7d, 30d, 90d, 365d or all)`).

`--json` uses the same encoder as the API, so the output is the API body byte
for byte; only `scanned_files`, `scan_ms` and `cache_hit_ratio` change from
run to run.

## What is counted

The source is `workspace/projects/<project>/<session>.jsonl`, the top level of
each project folder: the same files [`cwm sessions`](Sessions-and-Resume)
finds. Subagent sidechains (`agent-*.jsonl` and the `<session>/subagents/`
folders) are not read.

| Number | Meaning |
|---|---|
| **Sessions** | Distinct sessions with at least one counted message in the range |
| **Messages** | Your prompts + Claude's distinct replies. Shown split as *prompts · replies* |
| **Tokens** | Per reply, from its `usage`: **input**, **output**, **cache write** (`cache_creation_input_tokens`) and **cache read** (`cache_read_input_tokens`). *Total* is their sum |
| **Active days** | Days in the range with at least one counted message |
| **Current / longest streak** | Runs of consecutive active days (see [below](#days-time-zones-and-streaks)) |
| **First / last activity** | The earliest and latest counted message in the range |
| **Per project** | The project folder name (`alpha`, …), top 10 |
| **Per model** | The model id of each reply (`claude-sonnet-4-5-20250929`, …), top 10, each with its share of the estimate |
| **Per account** | Every account, plus `unattributed` (see [Accounts](#accounts)) |

Top lists are ordered by total tokens, then messages, then name.

A session counts on every day it has a message, so one that runs past midnight
is active on both days, and still counts once in the total.

## How duplicates are handled

Transcripts repeat themselves in a few ways, and cwm counts each thing once:

- **One reply, several lines.** Claude Code writes one API response as several
  lines (one per streamed content block) that share a `message.id`. Each id
  counts **once**, across all files. Its tokens, model and time come from the
  line with the largest `output_tokens` (on a tie, the earliest, then the first
  one read).
- **Not every user line is a prompt.** A `user` entry that only carries tool
  results (`tool_result` blocks) is Claude Code passing a tool's answer back,
  not something you typed, so it is not a prompt. Neither is an entry marked
  `isMeta` (text Claude Code injects itself).
- **Copied entries.** A resumed transcript can copy earlier entries; the same
  entry (`uuid`) counts once.
- **Local placeholders.** Replies with model `<synthetic>` are Claude Code's
  local error placeholders, not API responses, and are not counted.
- **Broken lines.** A line that isn't valid JSON is skipped, never an error. The
  last line of a file Claude Code is still writing has no newline yet: it is
  left for the next scan instead of being half-read.

## Days, time zones and streaks

Days are **calendar days in your local time zone**: the machine's zone for
`cwm stats`, the browser's zone in the dashboard. `--tz ZONE` and `?tz=ZONE`
override it with any IANA zone name. Changing the zone moves activity near
midnight to the right day; it never needs a rescan, because cwm keeps events in
15-minute UTC buckets and applies the zone afterwards.

Streaks are **all-time**, whatever range you pick:

- **Current streak:** consecutive active days ending today, or ending
  yesterday while today has no activity yet. Otherwise 0.
- **Longest streak:** the longest run ever, with its first and last day (the
  most recent one on a tie).

## Accounts

Claude Code writes a `session-owner` entry with the Claude account's uuid
into each transcript. cwm gives every message to the account of the closest
`session-owner` line before it in the same file, and maps that uuid to a cwm
account name through the login recorded in `config.toml`, or, for an account
with none recorded, its account folder's `.claude.json`.

Anything else is **`unattributed`**: transcripts without an owner line (older
Claude Code versions, other tools), or an owner that isn't one of your cwm
accounts on this machine (for example an account you only use on another
device, or one you removed). cwm **never guesses**: not from the default
account, not from the device. Raw account uuids never appear in the dashboard,
the CLI, the API or the debug bundle; you only ever see account names.

In the dashboard, the **accounts** card appears when there is more than one entry
to show.

## The cost estimate

The **est. cost** is what the counted tokens would cost at Anthropic's public
API list prices. It is an **API-equivalent estimate only**, and it is labelled
*"est., list prices — your plan may be flat-rate"* everywhere it appears:
subscription plans are flat-rate, so this is not what you pay.

- The prices are one static table in the cwm binary
  ([`internal/stats/prices.go`](https://github.com/Mr-JoE1/cwm/blob/main/internal/stats/prices.go)),
  in USD per million tokens for input, output, 5-minute and 1-hour cache
  writes, and cache reads. The date they were last checked is shown as
  *prices as of …* (`prices_updated` in the JSON). cwm never fetches prices.
- A model id matches its table entry with or without a date suffix
  (`claude-sonnet-4-5-20250929` uses `claude-sonnet-4-5`).
- Cache writes use the 5-minute or 1-hour price as the transcript recorded
  them; without that detail a write counts as 5-minute. Tiered prices use the
  base tier. Batch, long-context and regional surcharges are not modelled.
- In the dashboard the estimate is prefixed with `≈` (*since v0.7.2*), so
  it never reads as an exact amount.
- **Models without a price** count as **$0** and are listed as *unpriced*
  (`unpriced` in the JSON, a line at the end of `cwm stats`, the cost card's
  tooltip in the dashboard).

## The cache and how fresh the numbers are

Reading every transcript each time would be slow, so cwm keeps an incremental
cache at **`~/.cwm/cache/stats.json`** (`<cwm home>/cache/`, private to your
user, never synced). For each transcript it remembers the size, modification
time, how far it has read and the counted events. On the next scan an
unchanged file is reused, a file that only grew is read from where it stopped,
and anything else is read again from the start. Files that disappeared drop
out.

The cache is **derived data and safe to delete**: the next scan rebuilds it.
A damaged cache, or one from another cwm version, is simply rebuilt, never an
error.

- **`cwm stats`** scans when you run it (a quick rescan when the cache is warm).
- **The dashboard agent** keeps the numbers in memory and rescans in the
  background **at most every 60 seconds**. Requests never wait for a scan,
  except the very first one after the agent starts. New activity therefore
  shows up within about a minute; open dashboards update on their own via the
  live event stream.

## Privacy

- **Local only.** Stats are computed from files that are already on your
  disk. cwm makes no network request for them, uses no Anthropic API, and
  sends the numbers nowhere.
- **Account uuids stay hidden.** Only account names are shown. The uuids
  stay in the files they come from (the transcripts, `config.toml`, the
  account's `.claude.json`) and in the private cache file.
- **No message text** is stored in the cache: only counts, times, session
  ids, models and owners.
- **Not in the debug bundle.** `cwm debug` and **Copy debug logs** include no
  stats data.
- **No live usage limits.** cwm doesn't show plan usage or rate limits: those
  come from an undocumented endpoint, and cwm only counts what is on disk.

See [Privacy & Data](Privacy-and-Data) for everything else cwm stores.

---

**See also:** [Dashboard Tour](Dashboard-Tour) · [CLI Reference](CLI-Reference#cwm-stats) · [Local API Reference](Local-API-Reference#get-apistats) · [Privacy & Data](Privacy-and-Data)
