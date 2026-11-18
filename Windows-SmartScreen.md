On Windows you may run into one or both of these:

1. A blue box: **"Microsoft Defender SmartScreen prevented an unrecognized app
   from starting"**, showing *App: cwm.exe* and *Publisher: Unknown publisher*.
2. **Microsoft Defender Antivirus quarantines or deletes `cwm.exe`**, right after
   extracting it or the first time you run it.

Neither means cwm is malware. cwm's release binaries are **not code-signed**, and
every release is a **brand-new file Microsoft hasn't seen before**. **You don't
need to buy anything to avoid either problem.** The free fixes come first.

> The source of this page is [docs/WINDOWS-SMARTSCREEN.md](https://github.com/Mr-JoE1/cwm/blob/main/docs/WINDOWS-SMARTSCREEN.md)
> in the repository, which also has the maintainer notes on code signing.

## Free fixes

Always get cwm from <https://github.com/Mr-JoE1/cwm/releases> (or the one-line
installer). To check a manual download, compare it with `checksums.txt` from
the same release:

```powershell
Get-FileHash .\cwm_*_windows_amd64.* -Algorithm SHA256
# compare with the matching line in checksums.txt
```

### 1. Use the one-line installer (v0.6+)

```powershell
irm https://mr-joe1.github.io/cwm/install.ps1 | iex
```

**No SmartScreen prompt.** The installer downloads with `Invoke-WebRequest`,
which doesn't add the Mark-of-the-Web, and it verifies the SHA-256 before
installing. See [Installation](Installation).

### 2. Extract the tar.gz with the built-in `tar.exe`

Releases include `cwm_<version>_windows_amd64.tar.gz` and `_arm64.tar.gz` next
to the zips. Download one, then extract it **from a terminal**:

```powershell
tar -xzf .\cwm_<version>_windows_amd64.tar.gz
.\cwm.exe version
```

**No SmartScreen prompt.** Windows' built-in `tar.exe` (bsdtar, included since
Windows 10 version 1803) doesn't copy the archive's Mark-of-the-Web onto the
files it extracts. **Don't** use File Explorer's "Extract all", which *does*
copy it. The same `tar` command also extracts the `.zip` without the mark:
`tar -xf .\cwm_<version>_windows_amd64.zip`.

### 3. Build it yourself with `go install`

```powershell
go install github.com/Mr-JoE1/cwm/cmd/cwm@latest
```

**No SmartScreen prompt.** The binary is compiled on your machine, so it was
never downloaded. Needs Go ≥ 1.25.

### 4. Already downloaded the zip? Unblock it

This removes the Mark-of-the-Web, so nothing you extract afterwards is tagged.

- **Before extracting:** right-click the `.zip` → **Properties** → **General** →
  tick **Unblock** → **OK**. No Unblock box means the file isn't tagged.
- **PowerShell** (on the zip, on an extracted `cwm.exe`, or both):

  ```powershell
  Unblock-File -Path .\cwm_*_windows_*.zip
  Get-ChildItem -Recurse -Filter cwm.exe | Unblock-File
  ```

Or click **More info → Run anyway** in the SmartScreen dialog. Windows remembers
that choice for this file.

### 5. Defender deleted or quarantined `cwm.exe`? Report the false positive

Removing the Mark-of-the-Web stops **SmartScreen**. It doesn't stop **Defender
Antivirus** from scanning the file. If Defender flags `cwm.exe`:

1. Open **Windows Security** → **Virus & threat protection** → **Protection
   history**. Find the cwm entry and note the **detection name** (for example
   `Trojan:Win32/Wacatac.B!ml`).
2. **Submit it to Microsoft as a false positive** at
   <https://www.microsoft.com/wdsi/filesubmission>. It's free, and it fixes the
   problem for everyone on that release. Choose **Home customer** (or
   *Enterprise customer* on a managed device), upload `cwm.exe` or the archive,
   select **Incorrectly detected as malware/malicious**, and paste the detection
   name. Once it's cleared, update definitions (`Update-MpSignature` in an admin
   PowerShell) and download again.
3. If the checksum matches and you need cwm right away, restore it from
   Protection history (**Actions → Allow on device**), or add a narrow exclusion
   just for the cwm folder:

   ```powershell
   # admin PowerShell. Keep the exclusion as narrow as possible.
   Add-MpPreference -ExclusionPath "$env:LOCALAPPDATA\cwm\bin"   # the one-line installer's folder
   ```

   On managed or work machines, ask your IT team instead. Exclusions are often
   blocked by policy, and they should be.

Please also [open an issue](https://github.com/Mr-JoE1/cwm/issues/new?template=bug_report.yml)
with the **detection name, cwm version and architecture**, so the maintainers
know which builds to submit.

> [!NOTE]
> **Smart App Control.** On Windows 11 with *Smart App Control* **On**, unsigned
> apps that carry the Mark-of-the-Web can be blocked with **no** "Run anyway"
> button. Fixes 1–4 avoid that, because the binary carries no mark. Smart App
> Control can't be turned back on once it's off, so don't disable it just for cwm.

## Why this happens: the Mark-of-the-Web

SmartScreen checks a program when it's launched through the Windows shell
(Explorer double-click) **and** the file carries the **Mark-of-the-Web (MOTW)**:
a hidden NTFS stream named `Zone.Identifier`, usually with `ZoneId=3`
(Internet). You can see it with `Get-Content .\file -Stream Zone.Identifier`. A
brand-new unsigned file has no reputation, so SmartScreen warns.

Browsers write MOTW on everything they download. Command-line and scripted
downloads (`curl.exe`, `Invoke-WebRequest`) don't. When you extract an archive,
the **extracting tool** decides whether the mark is copied onto the files inside.

| How you got `cwm.exe` | MOTW on `cwm.exe`? |
|---|---|
| One-line installer (`install.ps1`) | **No** |
| Browser download + Explorer "Extract all" | **Yes**, so SmartScreen applies |
| Browser download + `tar -xzf` / `tar -xf` (built-in `tar.exe`) | **No** |
| Browser download + 7-Zip | **No** by default (7-Zip can opt in to copying it) |
| `curl.exe -LO …`, then extract | **No** |
| `go install …@latest` | **No** (built locally) |

The archiver rows come from the community comparison
<https://github.com/nmantani/archiver-MOTW-support-comparison>. Explorer's
behaviour may change across Windows builds. The `tar` route is reliable because
it skips Explorer entirely.

### Why Defender flags Go binaries

Detections ending in `!ml` are machine-learning heuristics, separate from MOTW.
Go programs trip them often: they are large, statically linked, stripped
(`-s -w`), **unsigned** and **new**. The Go FAQ covers it:
<https://go.dev/doc/faq#virus>.

### Why it comes back with every release

For unsigned files, reputation and false-positive clearances are tied to the
**file hash**. Every release and architecture is a new file, so each starts from
zero. The installer, `tar.exe` and `go install` avoid the SmartScreen part every
time. For Defender, maintainers submit each new `cwm.exe` right after
publishing ([Release Process](Release-Process)).

## Code signing

cwm doesn't need code signing to be distributed or used. Signing would add a
named publisher and reputation that carries across releases, but it doesn't
make SmartScreen trust a file instantly, not even with an EV certificate. The
options (including the free SignPath Foundation program for open source) are
in the maintainer notes of
[docs/WINDOWS-SMARTSCREEN.md](https://github.com/Mr-JoE1/cwm/blob/main/docs/WINDOWS-SMARTSCREEN.md#optional-paid-code-signing).
The release config has a disabled signing hook ready for it.

---

**See also:** [Installation](Installation) · [Troubleshooting](Troubleshooting) · [Release Process](Release-Process)
