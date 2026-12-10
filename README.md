# Verified build artifacts

Artifacts retained for later authorized lab work. Neither file has been
executed or installed.

## Sources

```text
sc.msi: https://temp.sh/uEyEz/sc.msi
sc.exe: https://temp.sh/bOjXO/sc.exe
```

## Direct downloads

```text
https://raw.githubusercontent.com/SimonToo/build-cache-7c41a2/main/sc.msi
https://raw.githubusercontent.com/SimonToo/build-cache-7c41a2/main/sc.exe
```

Temp.sh returned an HTML confirmation page for a normal GET. The files were
downloaded with a POST request from inside the Surfshark WireGuard Docker
container on 2026-12-10.

## Files

```text
sc.msi  9912320 bytes  Windows Installer database
sc.exe  5620584 bytes  PE32 i386 GUI executable
```

MSI metadata identifies ScreenConnect Client `24.3.7.9067`. The installer
contains an embedded relay configuration; its raw key is intentionally not
reproduced in this note.

## Verification

```bash
sha256sum -c SHA256SUMS
```

Keep files mode `0600`. Do not execute them on the operator host.
