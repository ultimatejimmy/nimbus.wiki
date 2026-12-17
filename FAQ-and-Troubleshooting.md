# FAQ & Troubleshooting

Click any question below to expand the answer.

---

## General & Privacy

<details>
<summary><strong>Does Nimbus store my books, logins, or reading data on any Nimbus server?</strong></summary>

**No.** Nimbus has no library backend or analytics server. KOReader, Calibre, and the Web PWA transfer your books and reading data directly with your chosen cloud storage (**Google Drive**, **OneDrive**, **Dropbox**, or **WebDAV**).

Google Drive and Dropbox use a small relay (`backup.ultimatejimmy.workers.dev`) only to sign you in and renew that sign-in. For Google Drive it stores nothing. For Dropbox it holds your tokens for up to five minutes at sign-in until Nimbus collects them, then deletes them. Your books and reading data never pass through it. OneDrive and WebDAV do not use it.

</details>

<details>
<summary><strong>Where are my cloud logins and tokens stored?</strong></summary>

All OAuth tokens and WebDAV credentials are stored **locally on each device** and are never uploaded to your `/Nimbus` cloud folder. Google Drive and Dropbox tokens also pass through the sign-in relay described above.

| Client | Local Storage Location |
| :--- | :--- |
| **KOReader** | `settings/nimbus/oauth.lua` and `settings/nimbus/creds.lua` (inside KOReader's data directory) |
| **Calibre** | Local Calibre plugin config (`plugins/nimbus_calibre`) |
| **Web App (PWA)** | Browser `localStorage` (`nimbus_web_config_v1`); books & covers cached in `IndexedDB` |

> **Note:** On **Google Drive**, Nimbus requests only the minimal `drive.file` OAuth scope, so it can only access the `/Nimbus` folder and files it creates or opens.

</details>

<details>
<summary><strong>Can I use a custom cloud folder name instead of <code>/Nimbus</code>?</strong></summary>

**Yes.** Change **Remote Root** (`remote_root`) in your client settings. Just make sure every device and client you want to sync together uses the **exact same folder name**.

</details>

---

## Importing Books

### Can I use books that are already in my cloud storage?
Yes, on OneDrive, WebDAV and Dropbox: the web app can import them once. See [[Importing Books|Importing-Books]].

### Does importing change my original folder?
No. Books are copied into your Nimbus folder, and the original folder is only read. The copies do use extra cloud storage, about as much as the books.

### Why can't Google Drive do this?
Nimbus only asks Google for access to files it created, so books you added yourself are invisible to it. Upload them through Nimbus instead.

### Why can't I see my Dropbox folders?
Nimbus can only see its own folder under `Apps`. Move your books inside it, beside the `Nimbus` folder.

### I added books to the folder after importing
Import the folder again. Books already imported are skipped.

---

## Cloud & Authentication

<details>
<summary><strong>WebDAV fails to connect in the Web App (CORS error)</strong></summary>

**Cause:** Browsers block cross-origin `fetch()` requests unless your WebDAV server explicitly allows requests from the Web App's origin.

**Option 1 — Add CORS headers on your reverse proxy** (Nginx, Caddy, Traefik, Nextcloud):

```http
Access-Control-Allow-Origin: https://ultimatejimmy.github.io
Access-Control-Allow-Methods: PROPFIND, MKCOL, GET, PUT, DELETE, OPTIONS
Access-Control-Allow-Headers: Authorization, Depth, Content-Type
```

**Option 2 — Use a CORS proxy:**
Enter a **CORS Proxy URL** in the Web App's WebDAV connection modal.

> **Tip:** KOReader and Calibre are native apps and do **not** require CORS headers.

</details>

<details>
<summary><strong>OAuth authorization expired or fails to refresh</strong></summary>

Nimbus refreshes OAuth tokens automatically using your saved refresh token. If you revoked app access or changed your cloud account password, reconnect your client:

| Client | How to Reconnect |
| :--- | :--- |
| **KOReader** | Open **Nimbus → Settings → Accounts**, tap the gear next to the account, and choose **Sign In Again** |
| **Calibre** | Open **Nimbus → Manage Nimbus Cloud accounts…**, edit the account, and click **Sign In with Browser** |
| **Web App** | Open **Settings → Accounts** and click **Sign in again** on the account |

</details>

---

## Books & Syncing

<details>
<summary><strong>Why did a book appear as a duplicate instead of linking?</strong></summary>

**Cause:** Nimbus links books automatically when `hashes.partial_md5` or `hashes.sha256` matches. Reconverting an EPUB in Calibre (for example, embedding new metadata, covers, or CSS) changes the file's hash.

**Fix:**
- **In the Web App:** Use **Select to Merge** in the Library toolbar to merge duplicate entries into a single book.
- **In KOReader:** There is no manual linking. Remove the older copy: open its Book Card and choose **Delete from Cloud**.

</details>

<details>
<summary><strong>Auto-sync on KOReader didn't show an error, but my progress didn't update</strong></summary>

**Cause:** By design, KOReader's background sync hooks (`onReaderReady`, `onCloseDocument`, `onSuspend`) never interrupt reading with blocking error popups.

**How to diagnose:**
1. Confirm Wi-Fi is connected when opening/closing the book, or run a manual **Sync** from the Nimbus Library.
2. Open `crash.log` in your KOReader root directory and search for `Nimbus` to inspect the exact HTTP status or network error.

</details>

<details>
<summary><strong>Calibre custom columns aren't updating after Pull Sync</strong></summary>

Check these three settings in order:

1. **Lookup name prefix:** In **Nimbus → Manage Nimbus Cloud accounts…**, confirm each custom column lookup name starts with `#` (e.g., `#nimbus_progress`).
2. **Column data types:** Confirm each Calibre column matches the expected type (e.g., *Floating point* or *Integer* for progress, *Date* for last read, *Long text, like comments* for highlights). See [[Calibre Custom Columns|Calibre-Custom-Columns]].
3. **Book matching:** Confirm the book has a `nimbus:<book_id>` identifier (or matches a cloud book by `partial_md5`).

</details>
