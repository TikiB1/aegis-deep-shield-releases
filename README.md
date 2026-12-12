# AEGIS DEEP SHIELD — downloads

**DETECT. ANALYZE. CONTAIN. PROTECT.**

## Install on Windows 10 / 11

1. Download **[AEGIS-DeepShield-Setup-0.1.0.exe](https://github.com/TikiB1/aegis-deep-shield-releases/releases/latest/download/AEGIS-DeepShield-Setup-0.1.0.exe)** (about 63 MB).
2. Double-click it.
   Windows may say **"Windows protected your PC"** because this early build is not yet code-signed.
   Click **More info → Run anyway**.
3. In the setup window choose your options and click **Install**. No administrator password is needed;
   AEGIS installs for your Windows account only.
4. AEGIS opens in its own window, and a shield icon appears next to the clock.
   Recommended first steps: **AEGIS Antivirus → Quick scan**, then add your Documents folder to
   **Real-time ransomware & file protection**.

AEGIS runs alongside Microsoft Defender and never turns it off. Threat definitions update automatically
while you are online, and every update is digitally signed and checked before use.

**Uninstall:** Settings → Apps → Installed apps → AEGIS DEEP SHIELD → Uninstall
(your quarantine and reports are kept unless you choose to delete them).

### Check the download (optional)

```powershell
Get-FileHash .\AEGIS-DeepShield-Setup-0.1.0.exe -Algorithm SHA256
```

Compare with the `.sha256` file attached to the release.

## What is in this repository

- `intel/` — signed threat-intelligence updates that installed copies download automatically
  (`latest.json` + `intel-<version>.zip`, Ed25519-signed; packages that fail verification are refused).
- [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) — licences of the open threat-intelligence sources included.

The application source code is not published here.
