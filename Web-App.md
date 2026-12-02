# Web App (PWA)

The **Nimbus Web App** (`nimbus-web`) is a serverless React + TypeScript Progressive Web App hosted on GitHub Pages. It runs 100% in your browser — talking directly to your Google Drive, OneDrive, Dropbox, or WebDAV storage.

**Live URL:** [https://ultimatejimmy.github.io/nimbus/](https://ultimatejimmy.github.io/nimbus/)

![Nimbus Web App — Cloud Library](images/web-library-dark.png)

---

## Folders & Bulk Actions

The library is organized into folders, which your KOReader **Cloud** tab shows too. A book with no folder chosen is shown in a folder named after its series.

- **Browse**: Click a folder to open it and use the path above the grid to go back. Searching or choosing a status filter looks through the whole library.
- **New Folder**: Create a folder, then move books into it. An empty folder is kept only in this browser; it appears on your other devices once it holds a book.
- **Move**: Click the move icon on a book or folder (or **Select** several, then **Move**), open the destination and choose **Paste here**. If a name is already taken, you can keep both, replace the book or skip it. Moving changes the catalog only; book files stay where they are in cloud storage.
- **Rename & Delete**: Rename or delete a folder from its card. Deleting removes the books inside from Nimbus Cloud; local copies stay on your devices.
- **Upload into a folder**: Books you upload or drag in while a folder is open are added to that folder.

---

## Installing as a PWA

For an app-like full-screen experience and reliable offline caching:
- **Chrome / Edge (Desktop & Android)**: Click the **Install** icon in the address bar (or menu → *Install Nimbus*).
- **Safari (iOS / iPadOS)**: Tap **Share → Add to Home Screen**.

---

## Connecting Your Cloud Storage

Click **Connect Cloud** (or open the **Settings** tab):
- **Google Drive / OneDrive / Dropbox**: Uses the OAuth Device Code flow. Nimbus copies the user code to your clipboard and opens the authorization tab; once approved, it connects automatically.
- **WebDAV**: Enter your WebDAV URL, username, password, and an optional **CORS Proxy** URL if your server does not allow browser `fetch()` requests from `ultimatejimmy.github.io`.

![Settings & Connected Devices](images/web-settings.png)

---

## Built-in Reader & Offline Mode

![Built-in EPUB Reader](images/web-reader.png)

### Supported Engines
- **EPUB / Reflowable**: Powered by `foliate-js` with pagination, TOC navigation, theme support (Light/Dark), and CFI-based position tracking.
- **PDF**: Powered by `pdf.js` with page-based position tracking.

### Offline Reading (IndexedDB)
The Web App stores your catalog, covers, merged progress, highlights, reading sessions, and downloaded book blobs locally in **IndexedDB** (via Dexie):
- Books you open or download for offline use remain readable without an internet connection.
- Progress and highlights created offline are saved locally and pushed on your next sync.

---

## Highlights & Obsidian Markdown Export

Open the **Highlights** tab to browse all active highlights and notes across your library:
- Filter by book or search across highlight text and notes.
- Click **Export to Obsidian** (Markdown) to download a `.md` file formatted with:
  - **YAML Frontmatter**: `title`, `authors`, `series`, `tags`, `nimbus_id`, and `exported_at`.
  - **Chapter Grouping**: Highlights grouped under `## <Chapter>` headings with percentage markers and `**Note:**` callouts.

![Highlights & Notes](images/web-highlights.png)

---

## Reading Statistics Dashboard

Open the **Stats** tab to view aggregated reading statistics across all your Nimbus devices (KOReader + Web), powered by `recharts`:
- Total reading time, pages read, active days, books finished, daily reading minutes and average speed, merged from `_sync/devices/*/sessions/YYYY-MM.json`.

![Reading Statistics Dashboard](images/web-stats.png)
