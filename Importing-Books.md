# Importing Books from Your Cloud

Already have books in your cloud storage, such as a Calibre library? Nimbus can import them in one go, from KOReader or the web app, so you don't have to upload them again from Calibre, KOReader or your computer.

- Each book is **copied** into your `Nimbus` folder, with its title, author, series and cover.
- Your original folder is **never changed**: nothing in it is moved, renamed, edited or deleted.
- After the import they are ordinary Nimbus books, on all your devices.

---

## What It Costs

> [!IMPORTANT]
> **The copies take up space in your cloud storage**, about as much as the books you import. Before anything is copied, Nimbus shows how many books it found and how much space they will use, so you can stop if your storage is nearly full.

Copies are made inside your cloud where the provider allows it, so the books do not travel through your device. A book with no Calibre details beside it is read once, to find its title and cover.

---

## Where It Works

| Provider | Folders you can import from |
| :--- | :--- |
| **Microsoft OneDrive** | Any folder in your OneDrive |
| **WebDAV** | Any folder under your WebDAV address |
| **Dropbox** | Folders inside Nimbus's own app folder (under `Apps` in your Dropbox), beside the `Nimbus` folder |
| **Google Drive** | Not available |

**Why not Google Drive?** Nimbus only asks Google for access to files it created itself, so it cannot see books you put there. Upload them through Nimbus instead.

When you use the web app, make sure it is signed in to the **same cloud account** as your other devices.

---

## How to Import

### In KOReader

1. In the Nimbus library, tap **⋯ → Import from Cloud Folder...** (also in **Settings → Cloud Storage**), and choose **Choose a folder**. An empty Cloud tab has an **Import from Cloud Folder** button too, and Nimbus offers the import once after you connect a cloud account.
2. Go into the folder that holds your books and choose **Import from here**.
3. Check the number of books and the storage they will use, then choose **Import**.
4. Keep the device awake and connected until it finishes. **Stop** ends it after the books in progress; import again to carry on.

An e-reader imports a few books at a time, so a large library takes a while. For hundreds of books the web app is much faster: the same screen in KOReader shows a QR code that opens it. The code only opens the web app; it does not sign you in.

### In the web app

1. Choose **Import from Cloud** at the top of the Library (or find **Import Books from Your Cloud** in **Settings**).
2. Choose **Choose a folder to import**, go into the folder that holds your books, and choose **Import from this folder**.
3. Check the number of books and the storage they will use, then choose **Import**.
4. Keep the page open until it finishes. If it stops, import again and it carries on where it left off.

---

## Titles, Authors and Covers

Nimbus uses the best information it can find:

1. **A Calibre library:** the `metadata.opf` and `cover.jpg` that Calibre saves beside each book.
2. **The book file itself**, for books without Calibre's details.
3. **The file name**, when neither has a title. `Author - Title.epub` works best.

Books from a Calibre library go into your top-level library, since Calibre sorts them into a folder per author. Other books keep the subfolder they were in as their library folder.

If a folder has the same book in several formats, one copy is imported (EPUB preferred).

**Supported formats:** EPUB, AZW3, MOBI, FB2, PDF and CBZ.

---

## Adding More Books Later

Books you add to the folder later are **not** picked up on their own. Import the folder again: books already imported are skipped, and so are books Nimbus already has from an upload.

---

## Don't Use It as Your Nimbus Folder

**Nimbus Folder** in the settings is where Nimbus keeps its own books and data. Do not point it at an existing library: Nimbus would add its own files there. If you pick a folder that looks like a Calibre library, Nimbus offers to import it instead.

---

## Related Guides

- [[Cloud Providers|Cloud-Providers]]
- [[KOReader Plugin|KOReader-Plugin]]
- [[Web App (PWA)|Web-App]]
