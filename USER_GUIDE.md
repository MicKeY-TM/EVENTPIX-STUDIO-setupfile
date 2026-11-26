# EventPix Studio — Complete User Manual (`v1.1.0`)

**Capture. Share. Celebrate.**

Welcome to **EventPix Studio**, a complete offline Windows event-photography production system designed for weddings, receptions, corporate events, and stage galas. Photographers shoot with tethered or FTP cameras, review or auto-publish frames in real time, showcase highlights on a 3-column HDMI venue screen, and let guests find and download individual photos over local Wi-Fi — **with zero internet required during the event**.

---

## Table of Contents
1. [Installation & First-Time Windows Permissions](#1-installation--first-time-windows-permissions)
2. [Connecting Venue Wi-Fi, Camera Tethering & HDMI Projector](#2-connecting-venue-wifi-camera-tethering--hdmi-projector)
3. [Creating & Configuring an Event](#3-creating--configuring-an-event)
4. [Auto-Publish vs Manual Approval Workflow](#4-auto-publish-vs-manual-approval-workflow)
5. [Guest Experience & Individual Multi-Photo Downloads](#5-guest-experience--individual-multi-photo-downloads)
6. [3-Column Projector Stage & Display Customization](#6-3-column-projector-stage--display-customization)
7. [Team Accounts (RBAC) & Mobile Web Admin](#7-team-accounts-rbac--mobile-web-admin)
8. [Updating EventPix Studio from GitHub Releases](#8-updating-eventpix-studio-from-github-releases)
9. [Error Code Reference (`EPX-xxxx`)](#9-error-code-reference-epx-xxxx)

---

## 1. Installation & First-Time Windows Permissions

1. Run **`EventPix-Studio-Setup-1.1.0.exe`**.
2. If Windows UAC prompts *"Do you want to allow this app to make changes to your device?"*, click **Yes** — this standard installer elevation allows:
   - Installing cleanly into `Program Files\EventPix Studio`
   - Registering a scoped **Windows Defender Firewall** Private/Domain LAN rule so guests on studio Wi-Fi can reach your gallery server cleanly without manual firewall errors (while Public Wi-Fi remains locked)
   - Creating Desktop and Start Menu shortcuts
3. Review and click **I Agree** on the EULA screen, choose the install location, and click **Install**.
4. *(Note if SmartScreen appears)*: Until signed with an organizational EV/OV Authenticode certificate, Windows Defender SmartScreen may show *"Windows protected your PC"*. Click **More info → Run anyway** when installing the verified latest release downloaded from:  
   **`https://github.com/MicKeY-TM/EVENTPIX-STUDIO-setupfile/releases/latest`**

> **Data Safety:** All events, SQLite database (`Documents\EventPixData\Database\eventpix.db`), processed galleries, and original camera files remain safely untouched when upgrading or uninstalling.

---

## 2. Connecting Venue Wi-Fi, Camera Tethering & HDMI Projector

1. **Network / Router Setup:** Connect your Windows PC and guest smartphones to the **same dedicated Wi-Fi router / studio Access Point** (ensure Windows network profile is **Private**, and router **AP/Client Isolation is OFF**).
2. **Camera Tether / FTP Folders:** Point Canon EOS Utility, Nikon NX Tether, Sony Imaging Edge Desktop, or Fuji X Acquire to output JPG files into a user-owned folder (for example, `D:\Tether\PriyaWedding\CamA`). EventPix never deletes or modifies files in your camera folders.
3. **HDMI TV / Stage Projector:** Extend your Windows display via **HDMI (`Win + P → Extend`)**, open `/projector/<event-slug>` in Chrome/Edge on the extended screen, and press **`F11`** for clean borderless fullscreen.

---

## 3. Creating & Configuring an Event

Open **Events → Create New Event** (or **Clone** an existing event setup):
- **Sub-Events / Sessions:** Define comma-separated sessions (e.g., `Engagement, Ceremony, Reception`). Guests see session filter tabs and you can assign separate camera folders to each session.
- **Workflow Mode:** Choose **Auto-Publish (Instant Live)** or **Manual Approval Required**.
- **Branding Logo & Watermark:** Attach your studio/client logo and optional corner text watermark applied non-destructively to guest previews and downloads.
- **Security & Limits:** Set optional Gallery Password, **Access Expiry** date/time, and **Max Guest Downloads** (`0` = unlimited).
- **Watched Folders & Batch Import:** Inside **Event Workspace**, assign multiple camera folders (e.g., Canon R5 + Nikon Z8) with Photographer & Session tags, or click **Import Folder** to batch-import an existing card/folder cleanly.

---

## 4. Auto-Publish vs Manual Approval Workflow

- In **Manual Approval Mode**, arriving camera photos are thumbnailed and placed in **Review & Approval Studio** (`status = review`) — **never visible to guests, projector, downloads, or face search** until approved.
- Open **Review & Approval** (Desktop sidebar or Mobile Web Admin `/admin`):
  - Select single or multiple frames and click **Approve & Publish**, **Reject**, **Hide**, **Add Internal Notes**, or **Feature & Pin TV**.
  - Quality warnings (blur/low-res/under-exposed heuristics) appear non-destructively for quick inspection.
- In **Processing Queue**, you can **Pause/Resume Queue**, **Cancel Pending**, **Retry Failed**, or **Pause/Resume/Retry Face AI**.

---

## 5. Guest Experience & Individual Multi-Photo Downloads

Guests scan the event QR code (`http://<LAN-IP>:4850/event/<slug>`) in any phone browser:
- **Browse & Filter:** Masonry grid filtered by **Sessions**, **Favourites**, **Photographer** (if enabled), or filename search, plus **Data Saver Mode** for low-bandwidth Wi-Fi.
- **Find My Photos (Local Selfie AI):** Guests accept local-only consent, take/upload a selfie, and receive matching published photos; the temporary selfie is deleted immediately.
- **Download Selected (`N Photos`) — Individual Images:** Selecting multiple photos opens the **Guest Download Manager**, downloading each photo sequentially as an **individual image** directly into the phone's gallery/Downloads folder (with Original vs Optimized size choice, progress counter `X of Y`, unique filenames, Pause/Cancel/Retry, and manual per-photo **Save** buttons if the mobile browser throttles popups). *Optional ZIP download remains available as a secondary link.*

---

## 6. 3-Column Projector Stage & Display Customization

Open **Projector Studio** in Desktop Studio:
- Switch between **3-Column Stage** (scrolling left & right photo streams flanking the large center spotlight frame) and **Classic Spotlight**.
- Customize colors, dark/ivory/midnight themes, fonts, title/logo/photographer credit overlays, slide duration, and QR overlay, and save reusable templates.
- Click **Pin TV** on any approved photo to hold it center-stage immediately via Socket.IO.
- For **OBS Studio**, add a `1920×1080` **Browser Source** pointing to `http://<LAN-IP>:4850/projector/<event-slug>`.

---

## 7. Team Accounts (RBAC) & Mobile Web Admin

Open `http://<LAN-IP>:4850/admin` on a tablet or laptop:
- Default Super Admin: `admin` / `admin1234` (change password immediately in **Settings → Security**).
- Create scoped accounts in **Settings → Team Roles (RBAC)**:
  - `super_admin`: Full studio settings, user management, backups, all events.
  - `event_admin`: Manage assigned events, sessions, folders, approvals, projector, analytics.
  - `photographer`: Review/approve assigned event photos + direct Mobile Web Upload (`/admin` → Team Upload).
  - `display_operator`: Start/pause projector and pin/hide frames on assigned event screens.

---

## 8. Updating EventPix Studio Automatically

1. When you are between events and connected to the internet, open **Settings → Updates & Support**.
2. Click **Check for Updates** (automatically checks the latest public release at `https://github.com/MicKeY-TM/EVENTPIX-STUDIO-setupfile/releases/latest`).
3. If a newer version is available, click **Download** and then **Install & Restart Now** — your SQLite database, events, photos, and settings remain intact automatically.
4. Prefer manual download? Always get the latest installer or complete ZIP from the always-current link:  
   👉 **`https://github.com/MicKeY-TM/EVENTPIX-STUDIO-setupfile/releases/latest`**

---

## 9. Error Code Reference (`EPX-xxxx`)

If an error appears in **Activity Logs**, **Processing Queue**, or **Notifications**, note the **`EPX-xxxx`** code (use **Copy Error Summary** in **Activity Logs**) and check the table below or report the exact code to your developer:

| Code | Module | Meaning & Quick Resolution |
| --- | --- | --- |
| `EPX-1001` | LocalServer | Port already in use — change port in **Network & QR** (e.g., `4850` → `4860`) and restart server. |
| `EPX-1002` | LocalServer | Windows Firewall / OS denied port bind — choose port `>1024` or verify EventPix Windows Firewall rule. |
| `EPX-1003` | LocalServer | General server bind failure — check active Wi-Fi/Ethernet adapter in **Network & QR**. |
| `EPX-2001` | FolderWatcher | Watched folder missing or external SSD/card reader disconnected — reconnect drive. |
| `EPX-2002` | FolderWatcher | Read permission denied on watched folder — move tether output folder to `Documents` or `D:\Events`. |
| `EPX-2003` | FolderWatcher | Folder already watched by another event — use **Reassign Folder** or choose a separate folder. |
| `EPX-3001` | ImageProcessor | Corrupted/incomplete image header from camera — re-copy file and click **Retry Failed**. |
| `EPX-3002` | ImageProcessor | Write permission denied on event storage folder — pick a user-writable drive/folder. |
| `EPX-3003` | ImageProcessor | Destination SSD/HDD is full (`ENOSPC`) — free space or switch new events to another drive. |
| `EPX-3004` | ImageProcessor | Unsupported file format — configure camera tether software for JPG/JPEG/PNG/WebP. |
| `EPX-4001` | Database | SQLite read/write failure — verify `Documents\EventPixData\Database` is writable. |
| `EPX-4002` | BackupService | Invalid restore file — choose a valid `.db` backup created by EventPix Studio. |
| `EPX-4003` | BackupService | Event package ZIP export failed — check Exports drive free space. |
| `EPX-5001` | FaceIndex | Local face model initialization failure — verify installation files or reinstall setup `.exe`. |
| `EPX-5002` | FaceIndex | No clear front face found in guest selfie — retry selfie in brighter lighting. |
| `EPX-6001` | Auth | Wrong username or password. |
| `EPX-6002` | Auth | Account disabled by Super Admin — re-enable in **Settings → Team Roles**. |
| `EPX-6003` | RBAC | Role or event scope forbids this action (`HTTP 403`). |
| `EPX-6004` | GuestGallery | Event stopped or Access Expiry time passed. |
| `EPX-6005` | GuestGallery | Per-guest download limit reached (`HTTP 429`). |
| `EPX-7001` | Updater | Offline / GitHub unreachable — connect to internet only when checking updates. |
| `EPX-7002` | Updater | Update download/checksum error — retry or download latest `.exe` from GitHub Releases. |
