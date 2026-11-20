# Calibre Custom Columns & Multi-Account Setup

The Calibre Companion Plugin can write synced reading progress, status, last-read timestamps, highlights, and ratings directly into **Calibre custom columns**, and supports **multiple cloud accounts** with per-account tags and identifiers.

---

## Custom Columns Reference

All 5 custom columns are optional — configure only the ones you want in **Nimbus → Configure Nimbus Cloud**.

| Nimbus Setting | Purpose | Recommended Calibre Column Type | Example Lookup Name |
| :--- | :--- | :--- | :--- |
| `col_percent` | Reading progress (`0.0–100.0` or integer %) | **Floating point numbers** (or **Integers**) | `#nimbus_progress` |
| `col_status` | Reading status (e.g. `unread`, `reading`, `finished`) | **Text, column shown in the tag browser** | `#nimbus_status` |
| `col_last_read` | Timestamp of latest reading session | **Date** | `#nimbus_last_read` |
| `col_highlights` | Formatted HTML list of highlights & notes | **Long text, like comments** (HTML) | `#nimbus_highlights` |
| `col_rating` | Book rating synced from cloud metadata | **Ratings** (or **Integers**) | `#nimbus_rating` |

### Step-by-Step Setup in Calibre
1. In Calibre, go to **Preferences → Add your own columns**.
2. Click **Add custom column** for each field you want from the table above.
   - Make sure **Lookup name** is lowercase without spaces (Calibre prefixes it with `#`, e.g., `#nimbus_progress`).
   - For `col_highlights`, choose **Long text, like comments, not shown in the tag browser** so HTML formatting and notes render cleanly in Calibre's Book Details pane.
3. Click **Apply** and restart Calibre if prompted.
4. Open **Nimbus → Configure Nimbus Cloud**, map each `#lookup_name` to its matching dropdown, and optionally set a **`sync_tag`** (e.g., `nimbus-synced`) to automatically tag books that have cloud sync data.

> [!TIP]
> After mapping your columns, run **Nimbus → Pull progress & highlights from Nimbus Cloud** to populate all matched books immediately.

---

## Multi-Account Workflows

Calibre supports managing **multiple Nimbus Cloud accounts** — either across different cloud providers (e.g., **Personal Google Drive** + **Work OneDrive**) or **multiple folders under the same cloud login** (e.g., family members sharing one Google Drive or WebDAV account).

### Option A: Separate Cloud Logins
1. Open **Nimbus → Manage Nimbus Cloud accounts… → Add Account…**.
2. Leave **Cloud Login** set to **Sign in with separate credentials**, pick the provider, set **Remote Root Folder**, and sign in.

### Option B: Multiple Folders Under One Cloud Login (Shared Login)
Great for family profiles (e.g., `Jimmy`, `Emma`, `Leo`) sharing a single Google Drive, OneDrive, Dropbox, or WebDAV account:
1. Create and sign in to your first account (e.g., `Jimmy` → `Nimbus`).
2. Click **Add Account…** again.
3. In **Cloud Login**, choose **Reuse login from `Jimmy (...)`**.
4. Give the account a name (e.g., `Emma`) and enter a **distinct Remote Root Folder** (e.g., `Nimbus-Emma` or `Nimbus/Emma`).

> [!WARNING]
> **Folder Collision Guard**: Nimbus automatically warns you if two accounts share the same cloud login and the same normalized folder path, preventing their `_sync/catalog.json` files from overwriting each other.

> [!NOTE]
> **Safe Account Removal**: If you remove a parent account whose login is shared by other accounts, Nimbus automatically promotes the first dependent account to own the credentials and re-links the others.

### Per-Account Tags, Identifiers & Multi-Send
- **Tag on Send (Optional)**: Automatically adds a Calibre tag (e.g., `Nimbus: Emma`) whenever books are pushed to that account.
- **Calibre Identifier Key**: Automatically generated per account (`nimbus` for the first account, `nimbus_<slug>` for additional accounts). You can filter your library in Calibre's search bar with `identifiers:<key>:true` (e.g., `identifiers:nimbus_emma:true`).
- **Send to Multiple Accounts at Once**: Under **Send to account → Select accounts…**, check multiple accounts to upload the selected books to all of them in a single background job.
- **Default Account (`★ Default`)**: The account marked as **★ Default** is used for the primary toolbar button and **Sync Progress & Highlights**.
