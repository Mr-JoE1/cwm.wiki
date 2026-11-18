How a cwm release is built and published, and the checklist maintainers follow. Releases are fully automated by GoReleaser on a version tag. A release is only done when **CI on `main` and the Release workflow are both green**.

**On this page:** [Overview](#overview) · [Versioning and tags](#versioning-and-tags) · [What gets built](#what-gets-built) · [Archives and checksums](#archives-and-checksums) · [Debian packages](#debian-packages) · [Installers on GitHub Pages](#installers-on-github-pages) · [Code signing](#code-signing) · [Release checklist](#release-checklist)

## Overview

```
push to main ──▶ CI (ci.yml) green on ubuntu + windows
      │
git tag vX.Y.Z && git push origin vX.Y.Z
      │
      ▼
Release (release.yml) ── goreleaser release --clean ──▶ GitHub Release
                                                       ├─ cwm_<ver>_<os>_<arch>.tar.gz   (+ .zip on Windows)
                                                       ├─ cwm_<ver>_linux_<arch>.deb
                                                       └─ checksums.txt (SHA-256)
push to main touching scripts/install.* ──▶ Pages (pages.yml) ──▶ https://mr-joe1.github.io/cwm/install.sh | install.ps1
```

## Versioning and tags

- Tags are `v<semver>`: `v0.5.0`, `v0.6.0`, … Pushing any tag matching `v*` triggers [`release.yml`](https://github.com/Mr-JoE1/cwm/blob/main/.github/workflows/release.yml).
- Released so far: `v0.1.0`, `v0.1.1`, `v0.2.0`, `v0.3.0`, `v0.4.0`, `v0.4.1`, `v0.4.2`, `v0.5.0` (latest, beta). v0.6 and v0.7 are merged on `main` but not tagged yet. See [Roadmap](Roadmap).
- The version shown by `cwm version` comes from the tag (GoReleaser's `{{.Version}}`, without the `v`). Local builds show `dev`.

## What gets built

[`release.yml`](https://github.com/Mr-JoE1/cwm/blob/main/.github/workflows/release.yml) runs on `ubuntu-latest`: checkout with full history, Go `1.25.x`, then `goreleaser release --clean` with the workflow's `GITHUB_TOKEN` (`contents: write`). Configuration: [`.goreleaser.yaml`](https://github.com/Mr-JoE1/cwm/blob/main/.goreleaser.yaml).

| Build id | Main | OS × arch | Notes |
|---|---|---|---|
| `cwm` | `./cmd/cwm` | linux, windows, darwin × amd64, arm64 | `CGO_ENABLED=0`, `-s -w` |
| `cwmd` | `./cmd/cwmd` | windows × amd64, arm64 | adds `-H=windowsgui`: the windowless agent (D35) |

Both inject the build identity:

```
-X github.com/Mr-JoE1/cwm/internal/cli.Version={{.Version}}
-X github.com/Mr-JoE1/cwm/internal/cli.Commit={{.Commit}}
```

## Archives and checksums

| Platform | Files | Contents |
|---|---|---|
| Linux | `cwm_<ver>_linux_amd64.tar.gz`, `…_arm64.tar.gz` | `cwm` |
| macOS (since v0.6) | `cwm_<ver>_darwin_amd64.tar.gz`, `…_arm64.tar.gz` | `cwm` |
| Windows | `cwm_<ver>_windows_amd64.zip` **and** `.tar.gz`, same for arm64 | `cwm.exe` + `cwmd.exe` |

- **The archive name template `{{ .ProjectName }}_{{ .Version }}_{{ .Os }}_{{ .Arch }}` is pinned.** `install.sh` and `install.ps1` build exactly this name, and so does the installer harness. Changing it breaks installs.
- Windows ships both formats. The `.tar.gz` is for extraction with the built-in `tar.exe`, which does not copy the Mark-of-the-Web. The `.zip` is kept for Explorer users and for `install.ps1` (`Expand-Archive`). See [Windows-SmartScreen](Windows-SmartScreen).
- `checksums.txt` lists the SHA-256 of every artifact, including the `.deb`s. The installers refuse to install anything that is not listed or does not match (D37).

## Debian packages

GoReleaser `nfpms` (D25) builds `cwm_<ver>_linux_amd64.deb` and `…_arm64.deb` from the Linux `cwm` builds only:

- binary in `/usr/bin/cwm`, license in `/usr/share/doc/cwm/copyright`
- `Recommends: git, syncthing`
- section `utils`, license MIT

No Homebrew or Scoop (maintainer decision, D25). winget is deferred to v1.0.

## Installers on GitHub Pages

[`pages.yml`](https://github.com/Mr-JoE1/cwm/blob/main/.github/workflows/pages.yml) publishes `scripts/install.sh`, `scripts/install.ps1` and `scripts/pages/index.html` to GitHub Pages (D29) on pushes to `main` that touch those files or the workflow, and on manual dispatch. It shellchecks `install.sh` first.

> [!WARNING]
> **One-time setup required:** repo **Settings → Pages → Build and deployment → Source: GitHub Actions**. Pages is **not enabled yet**, so `https://mr-joe1.github.io/cwm/install.sh` and `install.ps1` return 404 until it is. After enabling it, run the Pages workflow once (Actions → Pages → Run workflow).

The installers always download the **latest release** (or `--version X`). A v0.6 installer published before a v0.6.x tag exists would install v0.5.0, whose archives contain no agent or autostart commands. Publish the installers together with, or after, the first v0.6 tag.

## Code signing

Windows binaries are **not Authenticode-signed**. The signing hook in `.goreleaser.yaml` is commented out until a certificate is available (options and costs: [docs/WINDOWS-SMARTSCREEN.md](https://github.com/Mr-JoE1/cwm/blob/main/docs/WINDOWS-SMARTSCREEN.md#optional-paid-code-signing)). Authenticode must run as a post-build hook, before archiving and before `checksums.txt` is computed. Never commit a PFX.

## Release checklist

1. **`main` is green.** The latest CI run on `main` passed on ubuntu and windows ([Actions → CI](https://github.com/Mr-JoE1/cwm/actions/workflows/ci.yml?query=branch%3Amain)).
2. **Docs are current.** The spec for the release is complete, decisions are in `docs/PLAN.md`, and the README and wiki pages describe the new behaviour.
3. **Optional dry run:** `goreleaser release --snapshot --clean` locally, and inspect `dist/`.
4. **Tag and push:**
   ```sh
   git switch main && git pull --ff-only
   git tag -a v0.6.0 -m "v0.6.0"
   git push origin v0.6.0
   ```
5. **Release workflow is green** ([Actions → Release](https://github.com/Mr-JoE1/cwm/actions/workflows/release.yml)).
6. **Verify the assets** on the release page: every OS/arch archive (Windows zip + tar.gz with `cwm.exe` and `cwmd.exe`), both `.deb`s, `checksums.txt`. Spot-check one:
   ```sh
   curl -fsSLO https://github.com/Mr-JoE1/cwm/releases/download/v0.6.0/checksums.txt
   curl -fsSLO https://github.com/Mr-JoE1/cwm/releases/download/v0.6.0/cwm_0.6.0_linux_amd64.tar.gz
   sha256sum -c --ignore-missing checksums.txt
   ```
7. **Pages is live:** `curl -fsSI https://mr-joe1.github.io/cwm/install.sh` returns 200, and a fresh one-line install on Linux (and ideally Windows and macOS) ends with the dashboard open.
8. **Windows false positives:** submit the new `cwm.exe` and `cwmd.exe` (amd64 and arm64) at <https://www.microsoft.com/wdsi/filesubmission> as **Software developer**.
9. **Write the release notes** (highlights, breaking changes, decisions) and mark the release as pre-release if it is beta.
10. **Update the [Roadmap](Roadmap)** and the README status, and close the milestone.

---

**See also:** [Building-and-Testing](Building-and-Testing) · [Installation](Installation) · [Windows-SmartScreen](Windows-SmartScreen) · [Roadmap](Roadmap)
