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
- **Downloads**: Books download when you choose them. Nothing is downloaded automatically.

<img src="images/koreader-book-menu.png" alt="KOReader Book Actions Menu" width="320" />

---

## Multiple Accounts

> [!NOTE]
> Needs version **26.12.16** or newer.

<img src="images/koreader-accounts.png" alt="KOReader Account Switcher" width="320" />

- **Add accounts** under **Settings → Accounts**: as many clouds as you like, including two from the same provider. Give each one a nickname.
- **Switch** from the account name at the top of the **Cloud** tab, next to *All Books*. It only shows once you have two or more accounts.
- **Books on your device aren't tied to one account.** A book that is in more than one of your clouds syncs its progress, highlights, ratings and reading time to each of them.
- **Nicknames follow you.** The nickname is also saved in the cloud folder, so another device suggests it when you add that account there.
- To add a second account from the same provider, switch accounts on the provider's sign-in page or use a private window. Otherwise it may sign you in to the first one again.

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

## Books Already in Your Cloud

Books that are already in your cloud storage, such as a Calibre library, can be imported once: **⋯ → Import from Cloud Folder...** in the library, or **Settings → Accounts → Import Books from Your Cloud**. Each book is copied into your Nimbus folder, which uses extra cloud storage; the original folder is never changed. For large libraries the screen also shows a QR code for the faster web app. See [[Importing Books|Importing-Books]].

---

## Books Already on Your Device

Nimbus links the books on your device to the same books in your cloud library, so they don't need to be downloaded again. Identical files are linked automatically.

> [!NOTE]
> The rest of this section needs version **26.12.4-beta4** or newer.

A copy that isn't identical, such as one sent from Calibre, is also linked automatically. Nimbus tries these in order:

1. Calibre's ID for the book, read from the `metadata.calibre` file Calibre leaves on your device
2. ISBN
3. Title and author (capitals, punctuation and "Last, First" order don't matter)

It only links when exactly one cloud book matches. A different edition with the same title and author could be linked and share reading progress.

If a book isn't linked, choose **Upload Books...** from the Nimbus menu and pick it. When Nimbus recognizes it as a book already in your cloud library, it links your copy instead of uploading another, although the message still says it was uploaded.

### Matching Cloud Folders (`match_cloud_folders`)

> [!NOTE]
> Asking before moving needs version **26.12.5-beta** or newer.

After a library sync, Nimbus offers to move linked books into the same folders they have in your cloud library, such as series folders. It shows how many books would move and where, and nothing moves until you answer:

- **Move** moves them now.
- **Not now** leaves them, and doesn't ask about those books again unless their cloud folder changes.
- **Always move** moves them, and moves later ones without asking. Turn off **Move Without Asking** in Nimbus Settings to be asked again.

Closing the question without answering means you're asked again at a later sync. It never appears while a book is open.

Reading progress, highlights, custom covers and history move with the books, and file names don't change. Folders the move leaves completely empty are removed; your book folder, HOME folder and folder shortcuts are kept. If a folder only has hidden files or leftover sidecar (`.sdr`) folders in it, Nimbus lists them and asks whether to **Remove** or **Keep** it, even with **Move Without Asking** on. If the list is too long for the question, **Show all** opens the whole thing. Anything else in a book's sidecar folder moves with the book. Turn off **Match Cloud Folders** to stop the offer. Turning it back on offers the books you turned down again.

Betas 26.12.4-beta4 to beta8 move books without asking.

A book stays where it is if:

- it's open
- you have more than one copy of it on the device
- it's outside your book folders
- the destination already has a file with the same name
- it has no folder saved in the cloud library (for example, it's only grouped by series in the web app)

If you move a book yourself after Nimbus has placed it, it stays there unless its cloud folder changes.

---

## Home Screen Mode

Enable **Use Nimbus as Library** (`use_as_home_screen`) in Nimbus Settings to show your Nimbus Library in place of KOReader's file list. KOReader's **Start in** setting is left as you set it; choose the file browser there if you want to launch straight into the library.

- Displays a clean, neutral library header with `[☰]` to access KOReader's native top menu.
- Keeps your local and cloud books unified in one distraction-free landing view.

---

## Reading Sync, Highlights & Statistics

### Automatic Background Sync
- **On Book Open (`auto_sync_open`)**: Pulls the latest merged progress and highlights for the book. If another device is further along, or read the book more recently, KOReader jumps to that position without asking. Use KOReader's *go back to previous location* to return.
- **On Book Close / Suspend (`auto_sync_close`)**: Pushes your updated reading position, highlights/notes (`sync_highlights`), and reading session.
- **Non-Intrusive Errors**: Background hooks never interrupt your reading with blocking error popups; network issues are logged to KOReader's `crash.log`.

### Highlights, Notes & Bookmarks (`sync_highlights`)
Highlights, notes and page bookmarks made in KOReader are uploaded when you close a book, and other devices pick them up when they open it. Edits and deletions carry across, and so do highlight colors and styles.

- Highlights you made earlier are uploaded during the next library sync, for books that are on the device.
- The book must be in your Nimbus Cloud library.
- In EPUBs, highlights made in the web app, or in a copy of the book where the text sits elsewhere, are found by their words. One is skipped if it's very short (under 8 letters) or Nimbus can't tell which occurrence was meant.
- Web app highlights are not drawn in PDFs, and PDF highlights only carry between copies with the same page layout.

### Ratings, Reviews, Covers & Book Details (`sync_book_info`)

> [!NOTE]
> Needs version **26.12.5-beta** or newer on each e-reader.

Your star rating, review, custom cover and edited book details (title, authors, series, language, keywords and description) are shared between your e-readers. They're uploaded when you close a book, and other devices pick them up when they open it. If two devices change the same thing, the newer change wins.

- The book must be in your Nimbus Cloud library.
- Cover images over 5 MB are skipped.
- Font, margin and other display settings are not shared, and the sidecar file itself is never uploaded.
- The web app doesn't show these yet.

### Reading Statistics (`statistics.sqlite3`)

> [!NOTE]
> Reading from other devices needs version **26.12.4-beta2** or newer.

- **Upload (`sync_stats`)**: Reads your KOReader `statistics.sqlite3` and pushes monthly shards to `_sync/devices/<device_slug>/sessions/YYYY-MM.json`.
- **Add Reading From Other Devices (`import_remote_stats`)**: On by default. Adds reading from your other e-readers and the web app to KOReader's own statistics.

Things to know about reading from other devices:

- A book needs to have been opened on this device first. Its history arrives within a day of that.
- Other e-readers need an up-to-date Nimbus plugin before their reading comes across.
- Web app reading has no page-by-page detail, so which pages were read is estimated. The time is not.
- Deleting statistics only affects the device you delete them on, and they are not added back.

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
| `sync_highlights` | `true` | Sync highlights and notes |
| `sync_book_info` | `true` | Sync ratings, reviews, custom covers and book details |
| `sync_stats` | `true` | Upload `statistics.sqlite3` reading sessions |
| `import_remote_stats` | `true` | Add other devices' reading to KOReader's statistics |
| `use_as_home_screen` | `false` | Show Nimbus Library instead of KOReader's file list |
| `match_cloud_folders` | `true` | Offer to move linked books into their cloud library folders |
| `match_cloud_folders_auto` | `false` | Move them without asking |

**Local Storage Paths** (under KOReader's data directory):
- Settings & OAuth tokens: `settings/nimbus/`
- Cover cache: `cache/nimbus/covers/`
- Default cloud downloads: `nimbus_books/`

---

## Related Guides

- **Bridging with CrossPoint / Readest / Stock KOSync?** See [[KOSync & Sink Bridge|KOSync-Bridge]].
- **Importing from `backup.koplugin`?** See [[Migration & Backup Import|Migration-and-Backup-Import]].
