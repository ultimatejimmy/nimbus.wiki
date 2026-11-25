# FAQ & Troubleshooting

Quick answers to common questions and fixes for sync, authentication, and client issues.

**Sections:** [General & Privacy](#general--privacy) · [Cloud & Authentication](#cloud--authentication) · [Books & Syncing](#books--syncing)

<br>

---

## General & Privacy

<details open>
<summary><strong>Does Nimbus store my books, logins, or reading data on any Nimbus server?</strong></summary>
<br>

**No.** Nimbus has zero backend, relay, or telemetry servers. Every client (KOReader, Calibre, and the Web PWA) connects directly to your chosen cloud storage (**Google Drive**, **OneDrive**, **Dropbox**, or **WebDAV**).

</details>

<br>

<details open>
<summary><strong>Where are my cloud logins and tokens stored?</strong></summary>
<br>

All OAuth tokens and WebDAV credentials are stored **locally on each device**. They are never sent to a Nimbus server and are never uploaded to your `/Nimbus` cloud folder.

| Client | Local Storage Location |
| :--- | :--- |
| **KOReader** | `settings/nimbus/oauth.lua` and `settings/nimbus/creds.lua` (inside KOReader's data directory) |
| **Calibre** | Local Calibre plugin config (`plugins/nimbus_calibre`) |
| **Web App (PWA)** | Browser `localStorage` (`nimbus_web_config_v1`); books & covers cached in `IndexedDB` |

> [!NOTE]
> On **Google Drive**, Nimbus requests only the minimal `drive.file` OAuth scope, so it can only access the `/Nimbus` folder and files it creates or opens.

</details>

<br>

<details open>
<summary><strong>Can I use a custom cloud folder name instead of <code>/Nimbus</code>?</strong></summary>
<br>

**Yes.** Change **Remote Root** (`remote_root`) in your client settings. Just make sure every device and client you want to sync together uses the **exact same folder name**.

</details>

<br>

---

## Cloud & Authentication

<details open>
<summary><strong>WebDAV fails to connect in the Web App (CORS error)</strong></summary>
<br>

**Cause:** Browsers block cross-origin `fetch()` requests unless your WebDAV server explicitly allows requests from the Web App's origin.

**Option 1 — Add CORS headers on your reverse proxy** (Nginx, Caddy, Traefik, Nextcloud):

```http
Access-Control-Allow-Origin: https://ultimatejimmy.github.io
Access-Control-Allow-Methods: PROPFIND, MKCOL, GET, PUT, DELETE, OPTIONS
Access-Control-Allow-Headers: Authorization, Depth, Content-Type
```

**Option 2 — Use a CORS proxy:**
Enter a **CORS Proxy URL** in the Web App's WebDAV connection modal.

> [!TIP]
> KOReader and Calibre are native apps and do **not** require CORS headers.

</details>

<br>

<details open>
<summary><strong>OAuth authorization expired or fails to refresh</strong></summary>
<br>

Nimbus refreshes OAuth tokens automatically using your saved refresh token. If you revoked app access or changed your cloud account password, reconnect your client:

| Client | How to Reconnect |
| :--- | :--- |
| **KOReader** | Open **Nimbus → Settings → Cloud Storage → Disconnect**, then sign in again |
| **Calibre** | Open **Nimbus → Manage Nimbus Cloud accounts…**, edit the account, and click **Sign In with Browser** |
| **Web App** | Open **Settings** (or **Connect Cloud**) and reconnect your provider |

</details>

<br>

---

## Books & Syncing

<details open>
<summary><strong>Why did a book appear as a duplicate instead of linking?</strong></summary>
<br>

**Cause:** Nimbus links books automatically when `hashes.partial_md5` or `hashes.sha256` matches. Reconverting an EPUB in Calibre (for example, embedding new metadata, covers, or CSS) changes the file's hash.

**Fix:**
- **In the Web App:** Use **Select to Merge** in the Library toolbar to merge duplicate entries into a single book.
- **In KOReader:** Open the Book Card for the local file and link it to the existing cloud book (or remove the older copy).

</details>

<br>

<details open>
<summary><strong>Auto-sync on KOReader didn't show an error, but my progress didn't update</strong></summary>
<br>

**Cause:** By design, KOReader's background sync hooks (`onReaderReady`, `onCloseDocument`, `onSuspend`) never interrupt reading with blocking error popups.

**How to diagnose:**
1. Confirm Wi-Fi is connected when opening/closing the book, or run a manual **Sync** from the Nimbus Library.
2. Open `crash.log` in your KOReader root directory and search for `Nimbus` to inspect the exact HTTP status or network error.

</details>

<br>

<details open>
<summary><strong>Calibre custom columns aren't updating after Pull Sync</strong></summary>
<br>

Check these three settings in order:

1. **Lookup name prefix:** In **Nimbus → Manage Nimbus Cloud accounts…**, confirm each custom column lookup name starts with `#` (e.g., `#nimbus_progress`).
2. **Column data types:** Confirm each Calibre column matches the expected type (e.g., *Floating point* or *Integer* for progress, *Date* for last read, *Long text, like comments* for highlights). See [[Calibre Custom Columns|Calibre-Custom-Columns]].
3. **Book matching:** Confirm the book has a `nimbus:<book_id>` identifier (or matches a cloud book by `partial_md5`).

</details>
