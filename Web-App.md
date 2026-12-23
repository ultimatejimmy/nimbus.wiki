# Web App (PWA)

The **Nimbus Web App** (`nimbus-web`) is a serverless React + TypeScript Progressive Web App hosted on GitHub Pages. It runs 100% in your browser — talking directly to your Google Drive, OneDrive, Dropbox, or WebDAV storage.

**Live URL:** [https://ultimatejimmy.github.io/nimbus/](https://ultimatejimmy.github.io/nimbus/)

![Nimbus Web App — Home](images/web-home.png)

---

## Home

Home opens first and gathers your reading in one place: the book you left off in, today's minutes, your week, your streak, the next book in a series and more. Click a module to open the full page behind it.

Click **Customize** to make it yours, or press and hold a module to go straight to its options:
- **Add, move and remove modules**: Drag a module by its handle, or use the arrow keys.
- **Style**: Every module has a *Classic* design and a *Bold* one. Set them one at a time, or all at once with a theme.
- **Color and size**: Pick a color for a Bold module, or have it match the cover of the book you're reading. Small modules sit side by side on a phone.

Your layout syncs to your other browsers through your cloud folder.

![Customizing the Home screen](images/web-home-customize.png)

### Themes

A theme sets the style and color of every module at once. Your modules, their order and their sizes stay as they are, and you can still change any of them afterwards.

- **Mixed**: Some modules in Classic and some in Bold. This is the default, shown at the top of this page.
- **Classic**: Quiet cards that read like pages from a reading journal, with lists, small charts and a calendar of the days you've read.
- **Bold**: Every module in full color, with big numbers and pictures.

The same modules in both:

| Classic | Bold |
| :---: | :---: |
| <img src="images/web-home-classic.png" alt="Home screen in the Classic theme" width="440" /> | <img src="images/web-home-bold.png" alt="Home screen in the Bold theme" width="440" /> |

All of them work in light and dark mode, and on a phone:

<img src="images/web-phone-home.png" alt="Home screen on a phone" width="240" />

### Modules

You can add any of these:

| Module | What it shows |
| :--- | :--- |
| Continue reading | Pick up where you left off |
| Today | Minutes read against your daily goal |
| Your week | Minutes read over the last seven days |
| Quote of the day | A famous line, one of your highlights, or both |
| Next in series | The next book in a series you read |
| Recently added | The newest books in your library |
| Streak | Days in a row you have read |
| Books this year | Finished books against your goal |
| Who's who | Characters so far, for books with X-Ray data |
| Finish tonight | Books you can end in the time you have |
| When you read | Your best hours of the day |
| A folder | Any library folder as its own row |

---

## Folders & Bulk Actions

![Cloud Library in the web app](images/web-library-dark.png)

The library is organized into folders, which your KOReader **Cloud** tab shows too. A book with no folder chosen is shown in a folder named after its series.

- **Browse**: Click a folder to open it and use the path above the grid to go back. Searching or choosing a status filter looks through the whole library.
- **New Folder**: Create a folder, then move books into it. An empty folder is kept only in this browser; it appears on your other devices once it holds a book.
- **Move**: Click the move icon on a book or folder (or **Select** several, then **Move**), open the destination and choose **Paste here**. If a name is already taken, you can keep both, replace the book or skip it. Moving changes the catalog only; book files stay where they are in cloud storage.
- **Rename & Delete**: Rename or delete a folder from its card. Deleting removes the books inside from Nimbus Cloud; local copies stay on your devices.
- **Upload into a folder**: Books you upload or drag in while a folder is open are added to that folder.

---

## Editing Book Details & Covers

Click the pencil on a book to change its title, authors, series, tags, description and more. To change several books at once, use **Select** first.

- **Find Details** looks the book up on Open Library, and on Apple Books if you turn it on.
- **Find Cover** shows covers to choose from. Apple Books and Amazon are optional extra sources.

Changes are saved in your Nimbus library. The book file itself is never edited. To see them on KOReader and in Calibre, use 26.12.23-beta or newer of the KOReader plugin and 26.12.23 or newer of the Calibre plugin.

![Edit Details in the web app](images/web-edit-details.png)

---

## Importing Books Already in Your Cloud

Bring in a folder of books that is already in your cloud storage, such as a Calibre library: **Import from Cloud** at the top of the Library. The books are copied into your Nimbus folder, which uses extra storage; the original folder is never changed. See [[Importing Books|Importing-Books]].

---

## Installing as a PWA

You can install the web app on your phone, tablet or computer. It gets its own Nimbus icon, opens full screen without the browser's address bar, and keeps working offline. It's still the same web app, so there's nothing to download from an app store, and it updates itself whenever a new version is out.

Open [https://ultimatejimmy.github.io/nimbus/](https://ultimatejimmy.github.io/nimbus/) in your browser first, then follow the steps for your device.

### Android

- **Chrome**: Tap the **⋮** menu, then **Add to Home screen** → **Install**. (Chrome may also show an *Install Nimbus* banner at the bottom of the page.)
- **Firefox**: Tap the **⋮** menu, then **Add to Home screen** (on some versions it's **Install**).
- **Samsung Internet**: Tap the **≡** menu, then **Add page to** → **Home screen**.
- **Edge**: Tap the **⋯** menu, then **Add to phone**.

### iPhone & iPad

- **Safari**: Tap the **Share** button, scroll down and tap **Add to Home Screen**, then **Add**.
- **Chrome, Firefox, Edge and others**: On iOS 16.4 or newer, tap the **Share** button (in Chrome it's in the address bar, in Firefox it's in the **≡** menu) and choose **Add to Home Screen**.

> **Note:** On iPhone and iPad, the installed app keeps its data apart from the browser. Connect your cloud storage again inside the installed app, and download books there to read them offline.

### Windows, Mac & Linux

- **Chrome / Edge**: Click the **Install** icon at the right of the address bar, or open the menu and choose **Install Nimbus** (Edge: **Apps → Install this site as an app**).
- **Safari (macOS Sonoma or newer)**: Choose **File → Add to Dock**.
- **Firefox**: Desktop Firefox doesn't install web apps. Use the web app in a normal tab, or install it from Chrome or Edge.

### Removing it

Remove it like any other app: long-press the icon and choose **Remove** or **Uninstall** on a phone, or uninstall it from the app's own menu on a computer.

---

## Connecting Your Cloud Storage

Click **Connect Cloud** (or open the **Settings** tab):
- **Google Drive / OneDrive / Dropbox**: Uses the OAuth Device Code flow. Nimbus copies the user code to your clipboard and opens the authorization tab; once approved, it connects automatically.
- **WebDAV**: Enter your WebDAV URL, username, password, and an optional **CORS Proxy** URL if your server does not allow browser `fetch()` requests from `ultimatejimmy.github.io`.

![Settings & Connected Devices](images/web-settings.png)

### Multiple Accounts

Add more accounts with **Add Account** under **Settings → Accounts**, or from the account menu beside the **Cloud Library** heading, which is also where you switch between them. Each account has its own nickname, and the nickname is shared with your other devices through the cloud folder.

![Account menu in the web app](images/web-accounts.png)

### Privacy & Sign-In

Nimbus has no account of its own and no analytics. Your sign-in tokens or WebDAV credentials are saved in your browser (`localStorage`), your offline library is kept in your browser (IndexedDB), and your books and reading data are transferred between your browser and your own cloud storage.

Some connections pass through another server:
- **Google Drive and Dropbox sign-in** uses a small relay at `backup.ultimatejimmy.workers.dev`. It is used only for authentication: signing you in and renewing that sign-in. For Google Drive it stores nothing. For Dropbox it holds your tokens for up to five minutes at sign-in until Nimbus collects them, then deletes them. Your books and reading data never pass through it.
- **OneDrive** signs in directly with Microsoft.
- **WebDAV with a CORS Proxy**: if you set one, your requests, including your username, password and files, pass through that proxy. Use only a proxy you trust.

The app itself is served by GitHub Pages.

---

## Built-in Reader & Offline Mode

![Built-in EPUB Reader](images/web-reader.png)

### Supported Engines
- **EPUB / Reflowable**: Powered by `foliate-js` with pagination, TOC navigation, themes, and CFI-based position tracking.
- **PDF**: Powered by `pdf.js` with page-based position tracking.

### Reading Tools
Tap the top or middle of the page to show the controls, and the sides to turn the page.
- **Look**: Five fonts (Literata, Source Serif, Inter, Atkinson Hyperlegible and OpenDyslexic) besides the book's own, plus themes, margins, spacing, alignment and hyphenation.
- **Search** the whole book, and jump back to where you were afterwards.
- **Bookmarks** sync with KOReader.
- **Look up** a selected word, and open footnotes without leaving the page.
- **Time left** in the chapter and the book, based on your own reading speed.
- **X-Ray**: If you use the X-Ray plugin in KOReader, its characters, places and terms show up here too, only up to where you are. Needs Nimbus for KOReader 26.12.21-beta or newer.

### Reading Aloud
Tap the headphones to have a book read to you, with each sentence highlighted as it goes. While it reads, tapping the page only shows or hides the controls.

Tap **1× · Voice** to change the speed or the voice. Besides the voices on your device, you can download eight natural English voices. They're free and work offline, and the text never leaves your device. **Medium** (45 MB) sounds better; **Small** (28 MB) suits slower phones. Voices marked *Online* are run by your browser's maker, which receives the text being read. Reading aloud isn't available for PDFs.

| Reading along | Speed and voices |
| :---: | :---: |
| <img src="images/web-phone-listen.png" alt="A sentence highlighted while it is read aloud" width="260" /> | <img src="images/web-phone-voices.png" alt="Speed and voice panel" width="260" /> |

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
