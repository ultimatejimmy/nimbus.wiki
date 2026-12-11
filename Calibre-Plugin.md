# Calibre Plugin (`NimbusCalibre`)

The **Nimbus Calibre Companion Plugin** connects your desktop Calibre library directly to your cloud storage — no local folder sync daemons required. Push books, covers, and metadata to Nimbus Cloud, and pull merged reading progress and highlights back into Calibre custom columns.

---

## Installation

1. Download `NimbusCalibre.zip` from the [Calibre plugin releases](https://github.com/ultimatejimmy/nimbus/releases?q=calibre+prerelease%3Afalse&expanded=true) (the newest is at the top).
2. In Calibre, open **Preferences → Plugins → Load plugin from file**.
3. Select `NimbusCalibre.zip` and confirm.
4. Restart Calibre.

### Updates

From version 26.12.7, Nimbus checks for a new plugin release when Calibre starts and asks whether to install it. It asks once per version; after that, choose **Install Plugin Update** from the Nimbus menu. Restart Calibre after installing. To turn the check off, untick **Check for plugin updates when Calibre starts** under **Calibre Integration** in the Nimbus settings.

---

## Connecting Cloud Accounts

Open **Nimbus → Manage Nimbus Cloud accounts…** (from the main toolbar or Preferences → Plugins):

- **Add Account**: Choose **Google Drive**, **OneDrive**, **Dropbox**, or **WebDAV**, give the account a friendly name (e.g., `Jimmy`, `Emma`, `Leo`), and set the **Remote Root Folder** (default: `Nimbus`).
- **Reuse Login Across Multiple Folders (Same Cloud Provider)**: If you already have an account signed in, you can select **Reuse login from `<Account>`** under **Cloud Login** and point the new account to a different folder (e.g., `Nimbus-Emma` or `Nimbus/Emma`). No second OAuth login is needed!
- **OAuth Login**: Click **Sign In with Browser** to open your browser with the Device Code pre-copied to your clipboard (plus a **Copy Code** button if needed).
- **Default Account (`★ Default`)**: Select an account and click **Set as Default** — used for the primary toolbar button and **Sync Progress & Highlights**.
- **Multi-Account Support**: Add multiple cloud accounts (even on the same provider), assign per-account **Tag on Send** tags, and track each cloud separately using `nimbus:<book_id>` or `nimbus_<slug>:<book_id>` identifiers.

For full multi-account, shared-login, and custom column setup, see [[Calibre Custom Columns|Calibre-Custom-Columns]].

![Nimbus Cloud Configuration](images/calibre-config.png)

![Edit Nimbus Cloud Account](images/calibre-account.png)

---

## Pushing Books to Nimbus Cloud

You can push selected books from Calibre via:
- **Toolbar Button**: Click **Send to Nimbus (`<Default>`)** to push to your default account, or click the dropdown arrow → **Send to account** to pick any account (or **Select accounts…** to push to multiple clouds at once).
- **Context Menu**: Right-click books → **Nimbus Cloud** (`integrate_context_menu`).
- **Connect / Share Menu**: Integrated under Calibre's **Connect/share** menu (`integrate_connect_share`).

### How Pushing Works
- **Background Jobs**: Uploads run asynchronously via Calibre's `ThreadedJob` worker so the UI stays responsive.
- **Preferred Format Selection**: Automatically picks the best available format in order: `epub`, `pdf`, `cbz`, `mobi`, `azw3`, `fb2`.
- **Metadata & Covers**: Uploads the ebook file, `cover.jpg`, and `metadata.json`, updates `_sync/catalog.json`, and stamps `nimbus:<book_id>` into the book's Calibre identifiers.
- **Smart Matching**: If an identical file (`partial_md5` or `sha256`) already exists in the cloud catalog, Nimbus links to the existing `book_id` instead of creating a duplicate.

---

## Seeing Which Books Are in Nimbus

From version 26.12.10, books that are in Nimbus show a small Nimbus icon on their cover in cover view. An **In Nimbus** column lists which accounts each book is in, and you can filter by it in the Tag browser.

- After installing or updating, restart Calibre twice: the first start creates the column, and Calibre shows it after the next restart.
- Sending a book marks it right away.
- **Sync Progress & Highlights** checks all your accounts. A book deleted from the cloud loses its mark, and a book already in the cloud that came from this library is linked and marked.
- To turn it off, untick **Show a Nimbus icon on the covers of books that are in Nimbus** under **Calibre Integration** in the Nimbus settings.

---

## Pulling Progress & Highlights

Click **Nimbus → Pull progress & highlights from Nimbus Cloud**:
1. Downloads `_sync/catalog.json` and all device shards under `_sync/devices/*/`.
2. Runs the deterministic merge engine (matching [[How Sync Works|How-Sync-Works]]).
3. Matches books by `nimbus:<book_id>` identifier (or `partial_md5` fallback).
4. Populates your configured Calibre custom columns (`col_percent`, `col_status`, `col_last_read`, `col_highlights`, `col_rating`) and optionally applies a `sync_tag`.

See [[Calibre Custom Columns|Calibre-Custom-Columns]] for exact column types and setup steps.
