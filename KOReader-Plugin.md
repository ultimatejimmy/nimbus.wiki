# KOReader Plugin (`nimbus.koplugin`)

`nimbus.koplugin` brings a native monochrome e-ink Cloud Library browser, automatic Reading Sync, highlight/note sync, reading statistics sync, and an optional Home Screen replacement to KOReader.

---

## Installation

### Option A: KOReader Storefront
If you use KOReader's Storefront plugin, install **Nimbus Cloud** directly from the Storefront catalog.

### Option B: Manual Release Install
1. Download `nimbus.koplugin.zip` from [GitHub Releases](https://github.com/ultimatejimmy/nimbus/releases).
2. Extract the archive so that the `nimbus.koplugin` folder sits inside your device's `koreader/plugins/` directory (e.g., `koreader/plugins/nimbus.koplugin/main.lua`).
3. Restart KOReader.

---

## Cloud Library Browser

| Cloud Library & Home Screen | Book Details & Actions |
| :---: | :---: |
| <img src="images/koreader-library-grid.png" alt="KOReader Cloud Library" width="320" /> | <img src="images/koreader-book-card.png" alt="KOReader Book Details" width="320" /> |

Open **Nimbus** from KOReader's top menu (or set it as your Home Screen):

- **Tabs (`On Device` / `Cloud`)**: Switch between books stored locally on your e-reader and books in your `/Nimbus/Books/` cloud library.
- **Views (`Cover Grid` / `List`)**: Toggle between cover thumbnails and a compact metadata list.
- **Search & Filters**: Search directly from the header bar and filter by status (`All`, downloaded, cloud-only, etc.).
- **Book Actions**: Download from cloud, open in reader, upload a local book, or soft-delete from cloud. Local files are matched to cloud books automatically. Long-press a book for its actions menu, which also sets the reading status and has **Select**, **Cut**, **Copy** and **Paste**.
- **Auto-Download New Books (`auto_download_new_books`)**: Automatically download newly discovered cloud books to your `download_dir` during sync.

<img src="images/koreader-book-menu.png" alt="KOReader Book Actions Menu" width="320" />

---

## Folders & Selection

Both tabs show folders. Tap a folder to open it, and long-press it for its menu.

| Folder Menu (`On Device`) | Selection | Paste |
| :---: | :---: | :---: |
| <img src="images/koreader-folder-menu.png" alt="KOReader Folder Menu" width="260" /> | <img src="images/koreader-selection.png" alt="KOReader Selection Mode" width="260" /> | <img src="images/koreader-paste.png" alt="KOReader Paste Bar" width="260" /> |

- **On Device folder menu**: Select, cut, copy, paste or rename; offload the books that are in the cloud; make a folder inside; set it as your HOME folder or a folder shortcut; show it in Files; or delete it from the device. The new-folder icon above the grid creates a folder where you are.
- **Cloud folder menu**: Select or rename the folder, **Download All** its books, or delete them from the cloud.
- **Selection**: Choose **Select** from a book or folder menu, tap more items, then **Cut**, **Copy** or open **More**. A selection covers one folder level.
- **Cut, Copy & Paste**: On the **On Device** tab, open the destination folder and tap **Paste here**.

---

## Home Screen Mode

Enable **Use Nimbus as Library** (`use_as_home_screen`) in Nimbus Settings to show your Nimbus Library in place of KOReader's file list. KOReader's **Start in** setting is left as you set it; choose the file browser there if you want to launch straight into the library.

- Displays a clean, neutral library header with `[☰]` to access KOReader's native top menu.
- Keeps your local and cloud books unified in one distraction-free landing view.

---

## Reading Sync, Highlights & Statistics

### Automatic Background Sync
- **On Book Open (`auto_sync_open`)**: Pulls the latest merged progress and highlights for the book. If **Auto-Jump to Latest Page** is enabled and another device is ahead, KOReader jumps to that position.
- **On Book Close / Suspend (`auto_sync_close`)**: Pushes your updated reading position, highlights/notes (`sync_highlights`), and reading session.
- **Non-Intrusive Errors**: Background hooks never interrupt your reading with blocking error popups; network issues are logged to KOReader's `crash.log`.

### Reading Statistics (`statistics.sqlite3`)
- **Export (`sync_stats`)**: Reads your KOReader `statistics.sqlite3` sessions and pushes monthly shards to `_sync/devices/<device_slug>/sessions/YYYY-MM.json`.
- **Import (`import_remote_stats`)**: Opt-in setting to merge reading sessions from other devices (such as the Web App or another e-reader) back into KOReader.

---

## Localization

`nimbus.koplugin` ships with **19 translations** in `languages/*.po`:
`ar`, `de`, `en`, `es`, `fr`, `hu`, `id`, `it`, `ja`, `ko`, `nl`, `pl`, `pt_br`, `ru`, `sk`, `sr`, `tr`, `uk`, `zh_CN`.

---

## Settings & Local Paths Reference

<img src="images/koreader-settings.png" alt="KOReader Nimbus Settings" width="340" />

| Setting Key | Default | Description |
| :--- | :--- | :--- |
| `provider` | `none` | Active cloud backend (`gdrive`, `onedrive`, `dropbox`, `webdav`) |
| `remote_root` | `Nimbus` | Root folder name in cloud storage |
| `auto_sync_open` | `true` | Pull progress & highlights when opening a book |
| `auto_sync_close` | `true` | Push progress & highlights when closing/suspending |
| **Auto-Jump to Latest Page** | `true` | Automatically jump to the newest reading position when opening a book |
| `sync_highlights` | `true` | Sync highlights and notes |
| `sync_stats` | `true` | Export `statistics.sqlite3` reading sessions |
| `import_remote_stats` | `false` | Merge remote device sessions into local stats |
| `use_as_home_screen` | `false` | Show Nimbus Library instead of KOReader's file list |
| `auto_download_new_books` | `true` | Download new cloud books automatically during sync |

**Local Storage Paths** (under KOReader's data directory):
- Settings & OAuth tokens: `settings/nimbus/`
- Cover cache: `cache/nimbus/covers/`
- Default cloud downloads: `nimbus_books/`

---

## Related Guides

- **Bridging with CrossPoint / Readest / Stock KOSync?** See [[KOSync & Sink Bridge|KOSync-Bridge]].
- **Importing from `backup.koplugin`?** See [[Migration & Backup Import|Migration-and-Backup-Import]].
