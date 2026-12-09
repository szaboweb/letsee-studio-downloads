# LetSee Studio — Companion Downloads

Official public downloads for the **100% Read-Only** LetSee Studio PC Companion (**LetSeeSync**).

- **Web Platform:** https://letsee-studio.com
- **Latest Release:** https://github.com/szaboweb/letsee-studio-downloads/releases/latest

## 100% Read-Only Guarantee
LetSeeSync never modifies game files, never writes to game memory, and never automates gameplay actions.

## Windows PC Downloads (`desktop-v1.0.0`)
- **`LetSeeSync-Setup.exe`** — Windows installer (per-user install under `%LocalAppData%\LetSeeSync`, no admin rights required, registers the `letsee://` browser link).
- **`LetSeeSync-win64-portable.zip`** — Portable Windows 64-bit folder (`LetSeeSync.exe` + dependencies).
- **`SHA256SUMS.txt`** — SHA-256 checksums for verifying downloaded binaries.

## Windows SmartScreen Notice (Unsigned Beta)
Early Windows beta builds are not Authenticode-signed yet. If Windows SmartScreen warns about an unrecognized app, click **More info** -> **Run anyway**, and verify your download hash in PowerShell:

```powershell
Get-FileHash .\LetSeeSync-Setup.exe -Algorithm SHA256
```