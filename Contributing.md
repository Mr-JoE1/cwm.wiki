The in-depth contributor guide: how to propose changes, the binding coding rules, commit conventions and the pull-request flow. The short version is [CONTRIBUTING.md](https://github.com/Mr-JoE1/cwm/blob/main/CONTRIBUTING.md) in the repo. Everyone taking part agrees to the [Code of Conduct](https://github.com/Mr-JoE1/cwm/blob/main/CODE_OF_CONDUCT.md).

**On this page:** [Ways to contribute](#ways-to-contribute) · [Before you start](#before-you-start) · [Dev setup](#dev-setup) · [Rules](#rules) · [Commit messages](#commit-messages) · [Pull requests](#pull-requests) · [Design decisions](#design-decisions)

## Ways to contribute

| You want to… | Do this |
|---|---|
| report a bug | use the [bug form](https://github.com/Mr-JoE1/cwm/issues/new?template=bug_report.yml). See [Reporting-Issues](Reporting-Issues) for what to attach and how to redact it |
| suggest a feature | check the [Roadmap](Roadmap) first, then use the [feature form](https://github.com/Mr-JoE1/cwm/issues/new?template=feature_request.yml) |
| report a vulnerability | **privately**, as described in [SECURITY.md](https://github.com/Mr-JoE1/cwm/blob/main/SECURITY.md). Never in a public issue |
| fix something small | pick a [`good first issue`](https://github.com/Mr-JoE1/cwm/labels/good%20first%20issue) or [`help wanted`](https://github.com/Mr-JoE1/cwm/labels/help%20wanted) issue and comment that you're on it |
| improve docs | wiki pages and repo docs are both fair game: typos, unclear steps, missing troubleshooting tips |

## Before you start

**Open an issue first** for anything bigger than a bug fix: a new command or flag, a new dependency, changes to the sync layout, the account model, the dashboard API or the installers. Agreeing on the approach up front saves everyone a rewrite. Larger designs usually end with a new decision entry ([below](#design-decisions)).

## Dev setup

```sh
git clone https://github.com/<you>/cwm.git && cd cwm     # your fork
git remote add upstream https://github.com/Mr-JoE1/cwm.git
go build ./... && go test ./...
```

Go 1.25+, git and bash. Try your build against a throwaway `HOME` (and `USERPROFILE`) so it never touches your real `~/.cwm` or `~/.claude`. Details, every test target and the full gate: [Building-and-Testing](Building-and-Testing).

## Rules

These rules are binding, and reviews check them.

### Dependencies

- **No new dependencies without discussion.** The module depends only on `github.com/BurntSushi/toml`. A new dependency needs an issue and a decision entry first.
- The one pre-approved exception (D30): v0.8 may add exactly two, a PTY library with Windows ConPTY support and a WebSocket library, for the in-dashboard terminal.
- The dashboard has no npm, no framework and no build step (D23). The legacy kit uses no jq, python or node.

### Formatting and static checks

- `gofmt -l .` prints nothing.
- `go vet ./...` is clean for the host **and** for `GOOS=windows` and `GOOS=darwin`.
- Everything cross-builds for windows/amd64, linux/arm64 and darwin amd64/arm64. Put platform code in `_unix.go` / `_windows.go` files.

### Go code

- **Library code never panics.** Return errors.
- **Wrap errors with context:** `fmt.Errorf("launcher: git clone %s: %w", url, err)`. The package-name prefix is the existing convention.
- **Testable seams.** OS calls, command runners, terminal launchers, Syncthing clients and clocks sit behind small interfaces or package-level function variables that tests replace (for example `service.Runner`, `term.Launcher`, `gui.Options.SyncClient`).
- Comments explain **why**, not what.
- CLI output, `--json` shapes and `/api/*` bodies are public contracts (D26). The `cwm doctor` text output is pinned by golden files.

### Tests

- **No network.** Use local bare git repos and `httptest` servers.
- **Never** call real `claude`, `systemctl`, `schtasks`, `launchctl`, `reg`, or open a real terminal or browser. Use [`testdata/fakeclaude`](https://github.com/Mr-JoE1/cwm/blob/main/testdata/fakeclaude/fakeclaude.sh) and fakes.
- **Temp dirs:** `t.TempDir()` only. Never write outside it, never touch the real `~/.claude` or `~/.cwm`.
- **Home isolation:** any test that resolves a home directory sets **both** variables:
  ```go
  home := t.TempDir()
  t.Setenv("HOME", home)
  t.Setenv("USERPROFILE", home)
  ```
- **Windows skips (D22):** tests that depend on POSIX stubs (shell-script fakes, `chmod` semantics) skip on Windows with an explicit reason, and their coverage stays on ubuntu. Never skip silently:
  ```go
  if runtime.GOOS == "windows" {
      t.Skip("uses a POSIX shell stub for claude; covered on ubuntu (D22)")
  }
  ```
- New behaviour comes with tests in the same commit. User-visible flows get an e2e test under `test/` (`//go:build e2e`).

### Security-sensitive code

The dashboard server, the agent token, terminal launching, autostart and the installers follow the [Security-Model](Security-Model):

- argv arrays, never shell strings built from input
- strict allowlists that reject input (no "cleaning")
- loopback by default; anything else only through an explicit flag
- no secrets in logs, URLs (after the exchange), responses or test fixtures
- IDs from the browser are looked up, never trusted

### Frontend (`internal/gui/web`, D46)

No external references (CDN, fonts), no `innerHTML`/`outerHTML`/`insertAdjacentHTML`/`document.write`/`eval`, no inline `<script>` or `style=`, and a 150 KB total budget. A test enforces all of this. UI changes need screenshots in both themes, plus the phone layout when relevant.

### Shell and PowerShell

- `scripts/install.sh`: POSIX `sh`, shellcheck-clean, LF line endings.
- `scripts/install.ps1`: Windows PowerShell 5.1-compatible, ASCII, CRLF.
- Legacy bash kit: `#!/usr/bin/env bash`, `set -euo pipefail`, quote every expansion; hooks always exit 0.

## Commit messages

[Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<scope>): <imperative summary, lower case>
```

| Type | For |
|---|---|
| `feat` | user-visible functionality |
| `fix` | bug fixes |
| `docs` | documentation only |
| `test` | tests only |
| `build` | goreleaser, packaging, go.mod |
| `ci` | workflows |
| `refactor` | no behaviour change |
| `chore` | maintenance |

**Scopes** name the area (`gui`, `agent`, `service`, `installer`, `cli`, `sync`) or the release stage (`v0.6-A`, `v0.7-ui`, `arch-v2`). Cite the decision when a commit implements one. Real examples from history:

```text
feat(v0.6-A): internal/agent (persistent token, single-instance lock, probe, spawn) + gui agent mode (D31-D33)
feat(v0.6-F): macOS terminal launcher via osascript with tested AppleScript/shell quoting (D36)
test(v0.7): asset test covers every embedded file + 150KB budget (D46)
fix(ci): windows-green test suite — GOOS-aware assertions, HOME/USERPROFILE isolation, POSIX-stub skips (D22)
docs(arch-v2): renumber web-only/stats decisions to D47/D48
```

Keep commits focused: one logical change each, with its tests. No trailer lines are required.

## Pull requests

1. **Fork** and branch from an up-to-date `main`: `feat/<topic>`, `fix/<topic>` or `docs/<topic>`. CI also runs on pushes to `feat/**` branches.
2. **Make the change** with tests, and update the docs (README, wiki pages, specs) when user-visible behaviour changes.
3. **Run the [full gate](Building-and-Testing#the-full-gate)** locally.
4. **Open the PR** with a Conventional Commit title and fill in the [template](https://github.com/Mr-JoE1/cwm/blob/main/.github/PULL_REQUEST_TEMPLATE.md): what and why, how you tested it, and the checklist.
5. **CI must be green** on ubuntu and windows.
6. **Review.** A maintainer reviews it and may ask for changes or squash on merge. Small PRs get reviewed faster, so split big changes into steps that each build and pass on their own.

## Design decisions

Architectural choices are recorded as numbered decisions in [docs/PLAN.md](https://github.com/Mr-JoE1/cwm/blob/main/docs/PLAN.md), indexed on [Decision-Log](Decision-Log). Add a new entry, with the next free number (currently **D49**), in the same PR when your change alters:

- the architecture or package boundaries
- a security property (auth, binding, token, CSRF, allowlists, installers)
- the dependency set
- the sync layout or what syncs
- a public contract: CLI output, `--json` shapes, `/api/*`, file formats (`config.toml`, `repos.tsv`, `server.toml`)

Write it like the existing ones: the decision first, then the reason, and what it supersedes (if anything).

---

**See also:** [Building-and-Testing](Building-and-Testing) · [Project-Layout](Project-Layout) · [Reporting-Issues](Reporting-Issues) · [Decision-Log](Decision-Log)
