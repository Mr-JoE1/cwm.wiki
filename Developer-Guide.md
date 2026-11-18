How cwm is designed, built, tested and released. Read this before you open a
pull request. For using cwm, see the [User Guide](User-Guide).

## Understand the code

| Page | What's inside |
|---|---|
| [Architecture](Architecture) | The big picture: one Go codebase, the workspace/account/launch split, the agent, the data flow |
| [Project Layout](Project-Layout) | Every package and directory in the repository, and what it owns |
| [Local API Reference](Local-API-Reference) | Every `/api` endpoint of the dashboard agent: auth, CSRF, request and response shapes, status codes |
| [Security Model](Security-Model) | Tokens, CSRF, the Host allow-list, loopback binding, installer verification, the threat model |
| [Decision Log](Decision-Log) | Index of the numbered architecture decisions D1–D48 |

## Work on the code

| Page | What's inside |
|---|---|
| [Building & Testing](Building-and-Testing) | Go 1.25, the full CI matrix, cross-builds, e2e tests, the installer harness |
| [Contributing](Contributing) | Coding rules, commit conventions and the pull-request flow |
| [Reporting Issues](Reporting-Issues) | Using the issue forms, what to attach, and how to redact it |
| [Release Process](Release-Process) | goreleaser, tags, checksums, `.deb`, the Pages installers, the release checklist |
| [Roadmap](Roadmap) | What has shipped, what is on `main`, and what comes next |

## Quick links

- Source of truth in the repo: [docs/PLAN.md](https://github.com/Mr-JoE1/cwm/blob/main/docs/PLAN.md) (decision log) · [docs/ARCH-V2.md](https://github.com/Mr-JoE1/cwm/blob/main/docs/ARCH-V2.md) (architecture v2) · `SPEC-V*.md` (per-release specs)
- [CONTRIBUTING.md](https://github.com/Mr-JoE1/cwm/blob/main/CONTRIBUTING.md) · [SECURITY.md](https://github.com/Mr-JoE1/cwm/blob/main/SECURITY.md) · [Code of Conduct](https://github.com/Mr-JoE1/cwm/blob/main/CODE_OF_CONDUCT.md)
- [CI runs](https://github.com/Mr-JoE1/cwm/actions/workflows/ci.yml) · [Open issues](https://github.com/Mr-JoE1/cwm/issues)
