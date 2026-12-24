# Verified build artifacts

Artifacts retained for later authorized lab work. None of the files have
been executed or installed.

## Sources

```text
sc.msi: https://temp.sh/uEyEz/sc.msi
sc.exe: https://temp.sh/bOjXO/sc.exe
exchange.rar: https://temp.sh/AfHoN/exchange.rar
```

## Direct downloads

```text
https://raw.githubusercontent.com/SimonToo/build-cache-7c41a2/main/sc.msi
https://raw.githubusercontent.com/SimonToo/build-cache-7c41a2/main/sc.exe
https://raw.githubusercontent.com/SimonToo/build-cache-7c41a2/main/exchange.rar
https://raw.githubusercontent.com/SimonToo/build-cache-7c41a2/main/exchange/exchange.exe
https://raw.githubusercontent.com/SimonToo/build-cache-7c41a2/main/exchange/exchange.msi
https://raw.githubusercontent.com/SimonToo/build-cache-7c41a2/main/ScreenConnect_Access_Agent_update-solutions.com_p53.msi
https://raw.githubusercontent.com/SimonToo/build-cache-7c41a2/main/ScreenConnect_Access_Agent_update-solutions.com_p443.msi
```

Temp.sh returned an HTML confirmation page for a normal GET. The files were
downloaded with a POST request from inside the Surfshark WireGuard Docker
container on 2026-12-10. `exchange.rar` was downloaded with a POST request
on 2026-12-18.

## Files

```text
sc.msi  9912320 bytes  Windows Installer database
sc.exe  5620584 bytes  PE32 i386 GUI executable
exchange.rar  6495971 bytes  RAR5 archive
```

MSI metadata identifies ScreenConnect Client `24.3.7.9067`. The installer
contains an embedded relay configuration; its raw key is intentionally not
reproduced in this note.

`exchange.rar` lists two members:

```text
exchange/exchange.exe  5620624 bytes
exchange/exchange.msi  9912320 bytes
```

The extracted exchange pipeline files are also stored directly:

```text
exchange/exchange.exe  da10aadce0401fdce17d629484750d226df56e244ace801d919f118d78677d34
exchange/exchange.msi  4130c2dca382e8b9699372616405a3501fbc80246d069a8f55c5b4a5a8669f71
```

The two `update-solutions.com` ScreenConnect Access Agent installers use
separate fixed relay ports:

```text
ScreenConnect_Access_Agent_update-solutions.com_p53.msi  9912320 bytes  update-solutions.com:53/tcp
ScreenConnect_Access_Agent_update-solutions.com_p443.msi 9912320 bytes  update-solutions.com:443/tcp
```

This client version does not automatically fall back between TCP/53 and
TCP/443.

## Verification

```bash
sha256sum -c SHA256SUMS
```

Keep files mode `0600`. Do not execute them on the operator host.
