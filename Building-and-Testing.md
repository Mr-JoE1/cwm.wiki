How to build cwm, run every check CI runs, and try a development build without touching your real setup.

**On this page:** [Requirements](#requirements) · [Build](#build) · [Run a dev build safely](#run-a-dev-build-safely) · [Unit tests](#unit-tests) · [End-to-end tests](#end-to-end-tests) · [Cross-platform builds](#cross-platform-builds) · [Legacy bash kit](#legacy-bash-kit) · [Installer checks](#installer-checks) · [What CI runs](#what-ci-runs) · [The full gate](#the-full-gate)

## Requirements

| Tool | Needed for |
|---|---|
| **Go 1.25+** (`go.mod`: `go 1.25`) | everything |
| **git**, **bash** | tests, e2e, the legacy kit |
| `shellcheck` | installer lint (when you touch `scripts/install.sh` or `scripts/test-install.sh`) |
| `python3` | installer harness (local HTTP server, zip building) |
| `pwsh` (optional) | installer harness runs `install.ps1` too; skipped without it |

No Node, no frontend build: the dashboard is static files embedded with `embed`.

## Build

```sh
git clone https://github.com/Mr-JoE1/cwm.git
cd cwm
go build ./...                    # every package compiles
go build -o cwm ./cmd/cwm         # the CLI
GOOS=windows go build -o cwmd.exe -ldflags "-H=windowsgui" ./cmd/cwmd   # optional: the windowless agent
```

A local build reports `cwm dev (<os>/<arch>, dev)`. Release builds inject the version and commit with `-X github.com/Mr-JoE1/cwm/internal/cli.Version=…` and `…cli.Commit=…` (see [Release-Process](Release-Process)).

## Run a dev build safely

cwm resolves its home from `$CWM_HOME`, else `~/.cwm`. Point `HOME` (and `USERPROFILE` on Windows) at a throwaway directory so nothing touches your real `~/.cwm` or `~/.claude`:

```sh
tmp=$(mktemp -d)
HOME=$tmp USERPROFILE=$tmp ./cwm init
HOME=$tmp USERPROFILE=$tmp ./cwm doctor
HOME=$tmp USERPROFILE=$tmp ./cwm gui --no-open     # prints the sign-in URL; Ctrl-C stops it
```

Useful environment variables:

| Variable | Effect |
|---|---|
| `CWM_HOME` | cwm home directory (default `~/.cwm`) |
| `CWM_REPOS_ROOT` | clone root (default `~/repos`) |
| `CWM_SYNCTHING_URL`, `CWM_SYNCTHING_API_KEY` | point at a specific Syncthing instance |
| `CWM_SERVICE_DRYRUN=1` | every `cwm service` mutation only prints its plan (same as global `--dry-run`) |
| `CWM_HOLD_ON_ERROR=1` | a failing command waits for Enter before exiting (set by terminal launches) |

To use fakeclaude instead of a real Claude Code, put a copy of [`testdata/fakeclaude/fakeclaude.sh`](https://github.com/Mr-JoE1/cwm/blob/main/testdata/fakeclaude/fakeclaude.sh) named `claude` first on `PATH` and set `FAKECLAUDE_CAPTURE` to a file.

## Unit tests

```sh
go test ./...
go test ./internal/gui/ -run TestAuthMatrix -v     # one package / one test
```

Unit tests never touch the network, a real `claude`, a real terminal, or real `systemctl` / `schtasks` / `launchctl` / `reg`. OS calls go through seams that tests replace. The doctor text output is compared byte-for-byte against `internal/doctor/testdata/golden/`, and the static-asset test in `internal/gui` enforces the D46 frontend rules (no external references, no `innerHTML`/`eval`, no inline scripts or styles, 150 KB budget).

## End-to-end tests

```sh
go test -tags e2e ./test/
```

The `e2e` tag builds the real `cwm` binary and drives it in a sandbox `HOME` with local bare git repos as remotes and fakeclaude as `claude`: open, clone-on-demand and resume, launch modes, MCP config, SessionEnd `sync/<host>` push, doctor, sessions and `--json`, GUI state, the agent lifecycle and `cwm service install` in dry-run mode. No network. CI runs it on ubuntu only (D22).

## Cross-platform builds

Build and vet for the platforms you are not on:

```sh
GOOS=windows GOARCH=amd64 go build ./...
GOOS=linux   GOARCH=arm64 go build ./...
GOOS=darwin  GOARCH=arm64 go build ./...
GOOS=darwin  GOARCH=amd64 go build ./...
GOOS=darwin  go vet ./...
GOOS=windows go vet ./...
```

**Windows test contract (D22).** `windows-latest` runs build, vet and platform-logic tests. Tests that need POSIX stubs (shell-script fakes, `chmod` semantics) skip on Windows with an explicit `t.Skip` message. Real-Windows junction/linker verification is an opt-in integration test:

```powershell
$env:CWM_WIN_INTEGRATION = '1'; go test ./internal/workspace/
```

Run it on a real Windows machine, not in CI.

## Legacy bash kit

```sh
bash tests/test.sh
```

The v0.1 kit (`bin/`, `hooks/`, `templates/`, `bootstrap.*`) must keep passing until it is removed in v1.0.

## Installer checks

Only needed when you touch `scripts/install.*`:

```sh
shellcheck -s sh scripts/install.sh && shellcheck scripts/test-install.sh
bash scripts/test-install.sh                 # PWSH=/path/to/pwsh to choose a PowerShell
```

The harness builds a snapshot release for this host with goreleaser's archive names (no goreleaser needed), serves it from `python3 -m http.server` on 127.0.0.1 as a stand-in for both the GitHub API and the download host, and runs `install.sh` (and `install.ps1` under `pwsh`, if present) in a throwaway `HOME` with `CWM_SERVICE_DRYRUN=1`. It covers a fresh install, an idempotent re-run with `--version`, refusal on a tampered `checksums.txt` or a missing entry, an unknown version, and `--uninstall`. No network, nothing outside the sandbox.

## What CI runs

[`.github/workflows/ci.yml`](https://github.com/Mr-JoE1/cwm/blob/main/.github/workflows/ci.yml) runs on pushes to `main` and `feat/**`, on pull requests and on demand, with Go `1.25.x`:

| Step | ubuntu-latest | windows-latest |
|---|:---:|:---:|
| `gofmt -l .` must be empty | ✅ | |
| `go vet ./...` | ✅ | ✅ |
| `go test ./...` | ✅ | ✅ |
| `go test -tags e2e ./test/` | ✅ | |
| Cross-build windows/amd64, linux/arm64, darwin/arm64, darwin/amd64 | ✅ | |
| `GOOS=darwin go vet`, `GOOS=windows go vet` | ✅ | |
| `bash tests/test.sh` (legacy kit) | ✅ | |
| shellcheck installers | ✅ | |
| `bash scripts/test-install.sh` (with pwsh) | ✅ | |
| `install.ps1` parses under Windows PowerShell 5.1 | | ✅ |

Both jobs must be green before a merge.

## The full gate

Copy-paste before every push:

```sh
set -e
test -z "$(gofmt -l .)" || { gofmt -l .; echo "gofmt: files need formatting"; exit 1; }
go vet ./...
go test ./...
go test -tags e2e ./test/
GOOS=windows GOARCH=amd64 go build ./...
GOOS=linux   GOARCH=arm64 go build ./...
GOOS=darwin  GOARCH=arm64 go build ./...
GOOS=darwin  GOARCH=amd64 go build ./...
GOOS=windows go vet ./...
GOOS=darwin  go vet ./...
bash tests/test.sh
# only when scripts/install.* changed:
# shellcheck -s sh scripts/install.sh && shellcheck scripts/test-install.sh && bash scripts/test-install.sh
```

---

**See also:** [Contributing](Contributing) · [Project-Layout](Project-Layout) · [Release-Process](Release-Process)
