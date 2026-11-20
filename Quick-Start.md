# Quick Start

Get your cloud library and cross-device reading sync running in four steps.

---

## Step 1: Choose Your Cloud Provider

All clients must point to the **same cloud account** and the **same remote root folder** (default: `/Nimbus`).

| Provider | Best For | Auth Method | Web App Browser Notes |
| :--- | :--- | :--- | :--- |
| **Google Drive** | Most users | OAuth Device Code (`drive.file` scope) | Works out of the box |
| **Microsoft OneDrive** | Microsoft 365 users | OAuth Device Code (Microsoft Graph) | Works out of the box |
| **Dropbox** | Dropbox users | OAuth Device Code (API v2) | Works out of the box |
| **WebDAV** | Self-hosters (Nextcloud, Synology, Koofr) | URL + Username + Password | Requires CORS headers or CORS proxy for Web PWA |

See [[Cloud Providers|Cloud-Providers]] for provider-specific details.

---

## Step 2: Set Up Your First Client

Choose whichever client you use most:

- **KOReader (e-ink / Android / Kobo / Kindle)**: Install `nimbus.koplugin.zip` into `koreader/plugins/` (or via KOReader Storefront). Open **Nimbus** from KOReader's menu, pick your provider, and scan the QR code or enter the Device Code in a browser. Full guide: [[KOReader Plugin|KOReader-Plugin]].
- **Calibre (Desktop)**: Install `NimbusCalibre.zip` via *Preferences → Plugins → Load plugin from file*. Open Nimbus settings, add your cloud account, and sign in. Full guide: [[Calibre Plugin|Calibre-Plugin]].
- **Web App (Desktop / Mobile Browser)**: Visit [ultimatejimmy.github.io/nimbus](https://ultimatejimmy.github.io/nimbus/), click **Connect Cloud**, and authorize via Device Code or WebDAV. Full guide: [[Web App (PWA)|Web-App]].

> [!TIP]
> Already using `backup.koplugin` in KOReader? Nimbus automatically detects and offers to import your existing OAuth tokens and WebDAV credentials on first launch. See [[Migration & Backup Import|Migration-and-Backup-Import]].

---

## Step 3: Add Your First Book

- **From Calibre**: Select one or more books → click **Nimbus → Push to Nimbus Cloud**.
- **From KOReader**: Open the Nimbus Library → switch to the **On Device** tab → tap a book → **Upload to Cloud**.
- **From the Web App**: Click **Upload Book** in the Library view and select an `.epub`, `.pdf`, `.cbz`, `.mobi`, `.azw3`, or `.fb2` file.

---

## Step 4: Connect a Second Client & Verify Sync

1. Connect your second client (e.g., the Web App or another KOReader device) to the **same cloud provider** and **remote root** (`/Nimbus`).
2. Trigger a **Sync** (or open the library). Your uploaded book and cover will appear automatically.
3. Open the book on Device A, flip a few pages, and close it (or tap Sync).
4. Open the same book on Device B — with **Auto-Jump to Latest Page** enabled, Device B will jump directly to your latest reading position.
