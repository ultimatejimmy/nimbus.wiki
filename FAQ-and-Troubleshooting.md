# FAQ & Troubleshooting

---

## General & Privacy

### Does Nimbus store my books, logins, or reading data on any Nimbus server?
**No.** Nimbus has zero backend, relay, or telemetry servers. All clients (KOReader, Calibre, and the Web PWA) communicate directly with your chosen cloud storage (**Google Drive**, **OneDrive**, **Dropbox**, or **WebDAV**).

### Where are my cloud logins and tokens stored?
Your OAuth tokens and WebDAV credentials are saved **only locally** on each device—they are never sent to any Nimbus server and are never uploaded into your `/Nimbus` cloud folder:
- **KOReader**: `settings/nimbus/oauth.lua` and `settings/nimbus/creds.lua` inside KOReader's data directory.
- **Calibre**: Calibre's local plugin configuration (`plugins/nimbus_calibre`).
- **Web App (PWA)**: Your browser's `localStorage` (`nimbus_web_config_v1`), with books and covers cached locally in `IndexedDB`.

On **Google Drive**, Nimbus also requests only the minimal `drive.file` OAuth scope, meaning it can only see the `/Nimbus` folder and files it creates or opens.

### Can I use a custom cloud folder name instead of `/Nimbus`?
Yes. Change **Remote Root** (`remote_root`) in your client settings. Just make sure every device and client you want to sync together uses the **exact same folder name**.

---

## Cloud & Authentication

### WebDAV fails to connect in the Web App (CORS error)
Browsers block cross-origin `fetch()` requests unless the WebDAV server explicitly allows them.
- **Fix 1**: Configure your WebDAV reverse proxy (Nginx, Caddy, Traefik, Nextcloud) to return `Access-Control-Allow-Origin: https://ultimatejimmy.github.io` (and allow `PROPFIND`, `MKCOL`, `GET`, `PUT`, `DELETE`, `OPTIONS`, plus `Authorization`, `Depth`, `Content-Type` headers).
- **Fix 2**: Enter a **CORS Proxy URL** in the Web App's WebDAV connection modal.
- *(Note: KOReader and Calibre are native apps and do not require CORS.)*

### OAuth authorization expired or fails to refresh
Nimbus automatically refreshes OAuth access tokens using your stored refresh token. If you revoked app access or changed your cloud password:
- **KOReader**: Open **Nimbus → Settings → Cloud Account → Disconnect/Log Out**, then sign in again.
- **Calibre**: Open **Nimbus → Configure Nimbus Cloud**, edit the account, and re-run OAuth sign-in.
- **Web App**: Open **Settings** (or **Connect Cloud**) and reconnect your provider.

---

## Books & Syncing

### Why did a book appear as a duplicate instead of linking?
Nimbus links books automatically when `hashes.partial_md5` or `hashes.sha256` matches. If you reconverted an EPUB in Calibre (for example, embedded new metadata or changed cover/CSS inside the file), its file hash changed.
- **Fix**: In KOReader's Library, open the Book Card for the local file and link it to the existing cloud book, or remove the older copy.

### Auto-sync on KOReader didn't show an error, but my progress didn't update
By design, KOReader's background sync hooks (`onReaderReady`, `onCloseDocument`, `onSuspend`) never interrupt your reading with blocking error popups.
- **How to diagnose**:
  1. Ensure Wi-Fi is connected when opening/closing the book, or trigger a manual **Sync** from the Nimbus Library.
  2. Check KOReader's `crash.log` (in your KOReader root directory) for lines containing `Nimbus` to see the exact HTTP status or network error.

### Calibre custom columns aren't updating after Pull Sync
1. Verify each custom column's **Lookup name** in **Nimbus → Configure Nimbus Cloud** includes the `#` prefix (e.g. `#nimbus_progress`).
2. Verify the Calibre column types match what Nimbus expects (e.g., `Floating point numbers` or `Integers` for `col_percent`, `Date` for `col_last_read`, `Long text, like comments` for `col_highlights`). See [[Calibre Custom Columns|Calibre-Custom-Columns]].
3. Ensure the book has a `nimbus:<book_id>` identifier (or matches a cloud book by `partial_md5`).
