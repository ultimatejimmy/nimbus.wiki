# Calibre Plugin (`NimbusCalibre`)

The **Nimbus Calibre Companion Plugin** connects your desktop Calibre library directly to your cloud storage — no local folder sync daemons required. Push books, covers, and metadata to Nimbus Cloud, and pull merged reading progress and highlights back into Calibre custom columns.

---

## Installation

1. Download `NimbusCalibre.zip` from [GitHub Releases](https://github.com/ultimatejimmy/nimbus/releases) (look for `calibre-*` releases).
2. In Calibre, open **Preferences → Plugins → Load plugin from file**.
3. Select `NimbusCalibre.zip` and confirm.
4. Restart Calibre.

---

## Connecting Cloud Accounts

Open **Nimbus → Configure Nimbus Cloud** (from the main toolbar or Preferences → Plugins):

- **Add Account**: Choose **Google Drive**, **OneDrive**, **Dropbox**, or **WebDAV**, give the account a friendly name (e.g., `Personal` or `Work`), and set the remote root (default: `Nimbus`).
- **OAuth Login**: Click sign-in to open your browser with the Device Code pre-copied to your clipboard.
- **Default Account**: Select which account is used by default for **Pull Sync** and single-click pushes.
- **Multi-Account Support**: Add multiple cloud accounts, assign per-account Calibre tags, and track each cloud separately using `nimbus:<book_id>` (or `nimbus_<slug>:<book_id>`) identifiers.

For full multi-account and custom column setup, see [[Calibre Custom Columns|Calibre-Custom-Columns]].

---

## Pushing Books to Nimbus Cloud

You can push selected books from Calibre via:
- **Toolbar Icon**: `Nimbus` menu → **Push selected books to Nimbus Cloud**
- **Context Menu**: Right-click books (`integrate_context_menu`)
- **Connect / Share Menu**: Integrated under Calibre's **Connect/share** menu (`integrate_connect_share`)

### How Pushing Works
- **Background Jobs**: Uploads run asynchronously via Calibre's `ThreadedJob` worker so the UI stays responsive.
- **Preferred Format Selection**: Automatically picks the best available format in order: `epub`, `pdf`, `cbz`, `mobi`, `azw3`, `fb2`.
- **Metadata & Covers**: Uploads the ebook file, `cover.jpg`, and `metadata.json`, updates `_sync/catalog.json`, and stamps `nimbus:<book_id>` into the book's Calibre identifiers.
- **Smart Matching**: If an identical file (`partial_md5` or `sha256`) already exists in the cloud catalog, Nimbus links to the existing `book_id` instead of creating a duplicate.

---

## Pulling Progress & Highlights

Click **Nimbus → Pull progress & highlights from Nimbus Cloud**:
1. Downloads `_sync/catalog.json` and all device shards under `_sync/devices/*/`.
2. Runs the deterministic merge engine (matching [[How Sync Works|How-Sync-Works]]).
3. Matches books by `nimbus:<book_id>` identifier (or `partial_md5` fallback).
4. Populates your configured Calibre custom columns (`col_percent`, `col_status`, `col_last_read`, `col_highlights`, `col_rating`) and optionally applies a `sync_tag`.

See [[Calibre Custom Columns|Calibre-Custom-Columns]] for exact column types and setup steps.
