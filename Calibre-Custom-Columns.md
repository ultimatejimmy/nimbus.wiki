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

If you manage separate libraries (for example, **Personal Google Drive** + **Work OneDrive**, or **Family WebDAV**):

1. Open **Nimbus → Configure Nimbus Cloud → Accounts → Add Account**.
2. Each account stores:
   - **Account Name** (e.g., `Personal`, `Kindle-Kids`)
   - **Provider & Credentials** (GDrive / OneDrive / Dropbox / WebDAV)
   - **Remote Root** (default: `Nimbus`)
   - **Per-Account Tag** (`tag`): Optional Calibre tag automatically applied to books pushed to this account.
   - **Identifier Key** (`identifier_key`): Automatically assigned (`nimbus` for the first account, `nimbus_<slug>` for additional accounts).
3. **Pushing to Specific Accounts**: When pushing books with multiple accounts configured, Nimbus lets you choose which account(s) to upload to and stamps each account's `identifier_key:<book_id>` onto the Calibre book.
4. **Default Account**: The account marked as **Default** is used for **Pull Sync** and quick actions.
