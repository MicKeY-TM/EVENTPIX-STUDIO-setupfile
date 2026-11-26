# EventPix Studio — Installation, Distribution & Update Guide

This guide explains **exact files to distribute to studio users**, **how end users install cleanly**, and **how future updates from GitHub work automatically**.

---

## 1. What Files Do You Give to End Users?

### Option A — Direct Client Sharing (Single Installer or Complete ZIP)
Always link clients to the **Latest Release Page** (never hardcode an older version tag URL, so every click downloads the newest build):
👉 **`https://github.com/MicKeY-TM/EVENTPIX-STUDIO-setupfile/releases/latest`**

For offline USB / Google Drive delivery, give clients either:
- **`EventPix-Studio-Complete-Setup-<version>.zip`** *(Recommended for clients)* — Single ZIP containing `EventPix-Studio-Setup-<version>.exe`, `READ_ME_FIRST.txt`, `USER_GUIDE.md`, and `INSTALLATION_AND_UPDATE_GUIDE.md`.
- Or standalone **`EventPix-Studio-Setup-<version>.exe`**.

### Option B — Automatic Public GitHub Releases (`EVENTPIX-STUDIO-setupfile`)
Because the main code repo (`EVENTPIX-STUDIO`) is private, public installers & `electron-updater` fetch from the **public setup repository**:
`https://github.com/MicKeY-TM/EVENTPIX-STUDIO-setupfile/releases/latest`

A GitHub Actions workflow (`.github/workflows/auto-release.yml`) automatically builds and publishes **4 release assets**:
1. `EventPix-Studio-Setup-<version>.exe`
2. `EventPix-Studio-Setup-<version>.exe.blockmap`
3. `EventPix-Studio-Complete-Setup-<version>.zip`
4. `latest.yml` *(must stay named `latest.yml` for in-app auto-updates!)*

---

## 2. How Users Install EventPix Studio on Windows 10 / 11

1. Download **`EventPix-Studio-Setup-1.1.0.exe`** (from USB or GitHub Releases).
2. Double-click the installer:
   - If **SmartScreen** prompts *"Windows protected your PC"* *(expected on unsigned builds without a purchased EV/OV certificate)*, click **More info → Run anyway**.
   - Click **Yes** on the **Windows UAC** prompt so the installer has permission to:
     - Install cleanly to `C:\Program Files\EventPix Studio`
     - Create Desktop and Start Menu shortcuts
     - Add two clean Windows Firewall rules (`EventPix Studio` program rule + `TCP 4850` Private/Domain LAN rule) via standard `netsh.exe advfirewall` so Wi-Fi guests can load galleries immediately while keeping Public Wi-Fi protected.
3. Accept the **EULA License Agreement**, select destination folder, click **Install**, and click **Finish**.

### Storage & Permissions Architecture
- Application binaries reside in `Program Files\EventPix Studio` (read-only).
- Studio data (SQLite DB `eventpix.db`, Event folders, Thumbnails, Previews, Logs, Exports) stays in user-writable `%USERPROFILE%\Documents\EventPixData` (or the user's chosen external SSD), so normal studio runs require **zero UAC prompts** and avoid `EACCES` permission errors.

---

## 3. How Users Update an Already Installed App

### Method 1 — In-App 1-Click GitHub Auto-Update (Recommended)
Whenever the user's PC has temporary internet access:
1. Open EventPix Studio → **Settings → Updates & Support**.
2. Click **Check for Updates** (checks `https://github.com/MicKeY-TM/EVENTPIX-STUDIO-setupfile/releases/latest`).
3. If a newer version is available:
   - Click **Download v<new-version>**.
   - Once complete, click **Install & Restart Now**.
4. **All existing events, SQLite databases, photos, photographers, and settings stay preserved.**

### Method 2 — Manual Over-Install (Always Uses Latest Link)
- Download the latest installer or Complete Setup ZIP from **`https://github.com/MicKeY-TM/EVENTPIX-STUDIO-setupfile/releases/latest`** and run it over the existing installation. NSIS cleanly upgrades the program binaries while keeping `Documents\EventPixData` intact.

---

## 4. Antivirus, Firewall & Code-Signing Best Practices

- EventPix Studio ships with **0 vulnerable production dependencies** (`npm audit --omit=dev`), full **PE VersionInfo metadata**, standard **Microsoft `netsh.exe` firewall rules**, and **no obfuscated or Defender-modifying scripts**.
- **For zero SmartScreen warnings on customer downloads:** Obtain an **Authenticode Code Signing Certificate** (EV Certificate or Microsoft Azure Trusted Signing) and sign during release by setting `CSC_LINK` & `CSC_KEY_PASSWORD` before running `npm run dist:win` (and removing `signAndEditExecutable: false` if full automated signing is enabled).
