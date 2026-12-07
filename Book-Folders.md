# Books in Your Cloud (Book Folders)

Already have books sitting in your cloud storage? Point Nimbus at the folder and they show up in your library. There is nothing to upload.

- Your books **stay where they are**. Nimbus does not copy, move or rename them.
- **New books are picked up** on later syncs.
- Your files are only deleted if you ask for it.

> [!IMPORTANT]
> Update Nimbus on **every device** first. Older versions list these books but cannot download them.

---

## Where It Works

| Provider | Which folders |
| :--- | :--- |
| **Microsoft OneDrive** | Any folder in your OneDrive |
| **WebDAV** | Any folder under your WebDAV address |
| **Dropbox** | Folders inside Nimbus's own app folder (under `Apps` in your Dropbox), beside the `Nimbus` folder |
| **Google Drive** | Not available |

**Why not Google Drive?** Nimbus only asks Google for access to files it created itself, so it cannot see books you put there. Upload them through Nimbus instead.

A book folder cannot be your `Nimbus` folder, hold it, or sit inside it.

---

## Adding a Folder

- **Web App:** open **Settings**, find **Books in Your Cloud**, choose **Add a folder**, browse to the folder and choose **Use this folder**.
- **KOReader:** open **Nimbus → Settings → Cloud Storage → Books in Your Cloud**, then **Add a folder**. Go into the folder that holds your books and choose **Use this folder**.

The folder is shared by all your devices, so you only add it once.

> [!TIP]
> **Add it in the web app first.** The first scan reads every book, which is slow on an e-reader. After the web app has finished it, KOReader only has to pick up what changed.

> [!NOTE]
> This is separate from **Nimbus Folder** in the settings, which is where Nimbus keeps its *own* data. Do not point that at your books. If you pick a folder that looks like a Calibre library there, Nimbus offers to add it as a book folder instead.

Calibre cannot add or scan book folders yet. It does keep these books working when you push or update them.

---

## When New Books Appear

| Where | When it looks |
| :--- | :--- |
| **Web App** | When it syncs, at most every 15 minutes. **Scan now** looks right away. |
| **KOReader** | About once a day after a library sync, for folders the web app has already scanned once, on OneDrive and Dropbox. **Scan now** looks right away. |

On OneDrive and Dropbox, Nimbus asks the cloud what changed, so an unchanged folder costs a request or two. WebDAV cannot do that, so KOReader scans a WebDAV folder only when you choose **Scan now**.

KOReader adds up to **25 new books per scan**, so a large folder fills in over several scans. Books are not downloaded until you choose them.

---

## Titles, Authors and Covers

Nimbus uses the best information it can find:

1. **A Calibre library:** the `metadata.opf` and `cover.jpg` saved beside each book.
2. **The book file itself:** the web app reads a few books at a time in the background, and KOReader reads a book when you download it.
3. **The file name** until then. `Author - Title.epub` works best.

Subfolders become library folders. If you move a book to another folder inside Nimbus, your choice is kept and the file stays put.

If the same book is there in several formats under the same name, you get one entry (EPUB preferred).

**Supported formats:** EPUB, AZW3, MOBI, FB2, PDF and CBZ.

---

## Changes in the Folder

| What you do | What Nimbus does |
| :--- | :--- |
| Add a book | Adds it on the next scan |
| Rename or move it within the folder | Keeps the same book, with your progress and highlights |
| Replace the file at the same path | Keeps the same book and uses the new file |
| Delete it | Hides the book after two scans miss it |
| Put it back | The book returns with your progress and highlights |

If a lot of books vanish at once (more than three, and more than a quarter of the folder), nothing is removed until you confirm. This protects your library when a folder is moved or still syncing.

---

## Deleting and Removing

- **Deleting a book in Nimbus** asks whether to delete your original file too. By default the file is kept, and the book stays out of your library.
- **Calibre libraries:** Nimbus never deletes files from a folder that contains a Calibre library, because Calibre would be left with a broken entry. Remove the book in Calibre instead.
- **Removing a book folder** takes its books out of your library. Your files are not touched.

---

## Related Guides

- [[Cloud Providers|Cloud-Providers]]
- [[KOReader Plugin|KOReader-Plugin]]
- [[Web App (PWA)|Web-App]]
