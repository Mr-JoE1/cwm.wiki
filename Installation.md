cwm is one self-contained binary (plus `cwmd.exe` on Windows). Install it per
user with one line, from a release archive, from a `.deb`, or from source.

**On this page:** [One-line install](#one-line-install) · [Installer options](#installer-options) · [What the installer does](#what-the-installer-does) · [Manual downloads](#manual-downloads) · [Verifying checksums](#verifying-checksums) · [Install from source or main](#install-from-source-or-main) · [Upgrading](#upgrading) · [Uninstall](#uninstall)

> [!IMPORTANT]
> **Release status.** The one-line installers, the always-on agent and the macOS
> builds arrive with **v0.6.0**. They are merged on `main`, but v0.6.0 isn't
> tagged yet, and the installer URLs go live with it. The latest release is
> **v0.5.0** (Linux and Windows archives plus `.deb`, no macOS build, no
> agent/autostart). Until v0.6.0 ships, use
> [`go install …@main`](#install-from-source-or-main) to get the current
> features, or a [v0.5.0 download](#manual-downloads).

## One-line install

**Linux / macOS**

```sh
curl -fsSL https://mr-joe1.github.io/cwm/install.sh | sh
```

**Windows (PowerShell 5.1 or 7)**

```powershell
irm https://mr-joe1.github.io/cwm/install.ps1 | iex
```

No sudo, no admin rights. The scripts are plain text, so you can read them first:
[install.sh](https://github.com/Mr-JoE1/cwm/blob/main/scripts/install.sh) ·
[install.ps1](https://github.com/Mr-JoE1/cwm/blob/main/scripts/install.ps1).

## Installer options

`install.sh` takes flags after `sh -s --`. `irm | iex` can't pass parameters, so
on Windows use environment variables, or the scriptblock form.

| What | install.sh | install.ps1 |
|---|---|---|
| Install a specific release | `--version v0.6.0` | `$env:CWM_VERSION='v0.6.0'` or `-Version v0.6.0` |
| Skip autostart at login | `--no-service` | `$env:CWM_NO_SERVICE='1'` or `-NoService` |
| Don't open the dashboard at the end | `--no-open` | `$env:CWM_NO_OPEN='1'` or `-NoOpen` |
| Uninstall (keeps your workspace) | `--uninstall` | `$env:CWM_UNINSTALL='1'` or `-Uninstall` |
| Install somewhere else | `CWM_INSTALL_DIR=/path` | `$env:CWM_INSTALL_DIR='C:\path'` |

```sh
curl -fsSL https://mr-joe1.github.io/cwm/install.sh | sh -s -- --version v0.6.0 --no-service
```

```powershell
& ([scriptblock]::Create((irm https://mr-joe1.github.io/cwm/install.ps1))) -Version v0.6.0 -NoService
```

## What the installer does

1. Detects your OS and CPU (amd64 or arm64) and finds the latest release (or
   the one you asked for).
2. Downloads the release archive and `checksums.txt`, and checks the archive's
   SHA-256. **On a mismatch, a missing entry or a missing hash tool it stops
   before writing anything.**
3. Installs the binary. If an older cwm is there, it stops the running agent
   first, so the new binary serves the dashboard.
4. Adds the install folder to your `PATH` (see below).
5. Runs `cwm init` if there is no workspace yet.
6. Runs `cwm service install` (autostart at login), unless you passed `--no-service`.
7. Runs `cwm dashboard` to open the dashboard, unless you passed `--no-open`.

Where things go:

| OS | Binaries | PATH change |
|---|---|---|
| Linux / macOS | `~/.local/bin/cwm` | one line marked `# added by cwm installer` in `~/.profile`, plus `~/.bashrc`, `~/.zshrc` and `~/.zprofile` if they exist |
| Windows | `%LOCALAPPDATA%\cwm\bin\cwm.exe` and `cwmd.exe` | one entry in your user `Path` |

Your workspace is `~/.cwm` (`%USERPROFILE%\.cwm` on Windows), or `$CWM_HOME` if
you set it. Open a new terminal after installing so the `PATH` change applies.

> [!TIP]
> **Windows and SmartScreen.** The PowerShell installer downloads with
> `Invoke-WebRequest`, which doesn't add the Mark-of-the-Web, so you won't see a
> SmartScreen prompt. If you download archives by hand in a browser, read
> [Windows SmartScreen](Windows-SmartScreen).

## Manual downloads

Every release on [GitHub Releases](https://github.com/Mr-JoE1/cwm/releases) has:

| File | Platforms |
|---|---|
| `cwm_<version>_linux_<arch>.tar.gz` | Linux amd64, arm64 |
| `cwm_<version>_darwin_<arch>.tar.gz` | macOS amd64 (Intel), arm64 (Apple silicon), **from v0.6.0** |
| `cwm_<version>_windows_<arch>.zip` and `.tar.gz` | Windows amd64, arm64 (both formats carry `cwm.exe`, and `cwmd.exe` from v0.6.0) |
| `cwm_<version>_linux_<arch>.deb` | Debian / Ubuntu amd64, arm64 |
| `checksums.txt` | SHA-256 of every file above |

**Linux / macOS (tar.gz):**

```sh
tar -xzf cwm_<version>_linux_amd64.tar.gz
mkdir -p ~/.local/bin && mv cwm ~/.local/bin/
cwm init
```

**Debian / Ubuntu (.deb):** installs `cwm` to `/usr/bin` and pulls in `git` and
`syncthing` as recommended packages.

```sh
sudo apt install ./cwm_<version>_linux_amd64.deb
cwm init
```

**Windows:** extract the archive **from a terminal** with the built-in `tar`,
which doesn't copy the Mark-of-the-Web onto `cwm.exe`:

```powershell
tar -xzf .\cwm_<version>_windows_amd64.tar.gz
.\cwm.exe init
```

If you extract the `.zip` with Explorer instead, unblock it first
(right-click → **Properties** → **Unblock**). See
[Windows SmartScreen](Windows-SmartScreen) for details and for Defender false
positives.

**macOS:** a browser download is quarantined by Gatekeeper. Either download
with `curl` (which doesn't set the quarantine flag), or clear it after
extracting: `xattr -d com.apple.quarantine ./cwm`. The macOS builds are
cross-compiled and tested in CI, but haven't been verified on real Mac
hardware yet.

After a manual install, run `cwm service install` if you want the dashboard
agent to start at login ([Auto-Start & Service](Auto-Start-and-Service), v0.6+).

## Verifying checksums

Download `checksums.txt` from the same release, then:

```sh
# Linux
sha256sum --ignore-missing -c checksums.txt

# macOS
shasum -a 256 cwm_<version>_darwin_arm64.tar.gz    # compare with checksums.txt
```

```powershell
# Windows
Get-FileHash .\cwm_<version>_windows_amd64.zip -Algorithm SHA256
# compare the hash (case doesn't matter) with the matching line in checksums.txt
```

The one-line installers do this for you and refuse to install on any mismatch.

## Install from source or main

With Go ≥ 1.25:

```sh
go install github.com/Mr-JoE1/cwm/cmd/cwm@latest   # latest tagged release
go install github.com/Mr-JoE1/cwm/cmd/cwm@main     # current main (v0.6 + v0.7 features)
cwm init
```

`go install` puts `cwm` in `$(go env GOPATH)/bin` (usually `~/go/bin`), so make
sure that's on your `PATH`. A binary built from source reports its version as
`dev`.

From a clone:

```sh
git clone https://github.com/Mr-JoE1/cwm.git
cd cwm
go build -o cwm ./cmd/cwm
```

On Windows, `cwmd.exe` is the same code linked as a GUI program:
`go build -ldflags "-H=windowsgui" -o cwmd.exe ./cmd/cwmd`.

## Upgrading

| Installed with | Upgrade by |
|---|---|
| One-line installer | Run the same one-liner again. It stops the running agent, replaces the binary and keeps your workspace, accounts and autostart. |
| `.deb` | `sudo apt install ./cwm_<new-version>_linux_amd64.deb` |
| Archive | Replace the binary. Run `cwm service stop` first, then `cwm dashboard` to start the new version. |
| `go install` | Run the `go install …@latest` (or `@main`) command again. |

Check what you are running with `cwm version` (or `cwm -v`).

## Uninstall

```sh
curl -fsSL https://mr-joe1.github.io/cwm/install.sh | sh -s -- --uninstall
```

```powershell
$env:CWM_UNINSTALL='1'; irm https://mr-joe1.github.io/cwm/install.ps1 | iex
```

This removes the autostart entries, stops the agent, deletes the binaries and
removes the marked `PATH` lines. **Your workspace (`~/.cwm`) is kept.** Delete
it yourself if you want it gone, and note that it holds your account logins
and, if you haven't synced it elsewhere, your only copy of your sessions.

For other install methods, run `cwm service uninstall` and `cwm service stop`,
then remove the binary (`sudo apt remove cwm` for the `.deb`).

---

**See also:** [First-Time Setup](First-Time-Setup) · [Auto-Start & Service](Auto-Start-and-Service) · [Windows SmartScreen](Windows-SmartScreen) · [Troubleshooting](Troubleshooting)
