# Welcome to the Nimbus Wiki

**Nimbus** is a zero-self-hosting, cloud-native ebook library and reading sync ecosystem for **KOReader**, **Calibre**, and the **Web**.

Instead of running a VPS, database, or third-party sync server, Nimbus uses your own cloud storage (**Google Drive**, **Microsoft OneDrive**, **Dropbox**, or **WebDAV**) as the single source of truth for your books, covers, reading progress, highlights, notes, and reading statistics.

### Web App (PWA)

![Web App Cloud Library](images/web-library-dark.png)

### KOReader Plugin (E-Ink)

<p align="center">
  <img src="images/koreader-library-grid.png" alt="KOReader Cloud Library" width="420" />
</p>

### Calibre Plugin (Desktop)

![Calibre Plugin Configuration](images/calibre-config.png)

---

## How the Ecosystem Fits Together

```mermaid
flowchart LR
    KO["KOReader<br/>(nimbus.koplugin)"] <-->|OAuth / WebDAV| Cloud["Your Cloud Storage<br/>/Nimbus/"]
    Cal["Calibre<br/>(NimbusCalibre)"] <-->|OAuth / WebDAV| Cloud
    Web["Web App (PWA)<br/>ultimatejimmy.github.io/nimbus"] <-->|OAuth / WebDAV| Cloud
    KO <-.->|Optional Bridge| KOSync["KOSync / Sink<br/>(CrossPoint, Readest)"]
```

---

## Client Capability Matrix

| Feature | KOReader (`nimbus.koplugin`) | Calibre (`NimbusCalibre`) | Web App (`nimbus-web` PWA) |
| :--- | :---: | :---: | :---: |
| **Cloud Library Browser** | Yes (Cover Grid & List) | Push & Pull | Yes (Cover Grid & List) |
| **Upload / Push Books** | Yes | Yes (batch + preferred formats) | Yes |
| **[[Book Folders\|Book-Folders]]** (use books already in your cloud) | Yes | Not yet | Yes |
| **Reading Progress Sync** | Yes (auto on open/close/suspend) | Pulls into custom columns | Yes (live + auto-sync) |
| **Highlights & Notes** | Yes (bidirectional) | Pulls HTML into custom column | Yes (bidirectional) |
| **Reading Statistics** | Yes (two-way with `statistics.sqlite3`) | — | Yes (dashboard & charts) |
| **Offline Reading** | Yes (local downloads) | Local Calibre library | Yes (IndexedDB PWA cache) |
| **Obsidian Markdown Export** | — | — | Yes (YAML frontmatter + chapters) |
| **Multi-Account Support** | Single active provider (+ 1-tap `backup.koplugin` import) | Yes (multiple accounts, tags, identifiers) | Single active provider |
| **KOSync / Sink Bridge** | Yes (`nimbus_kosync.lua`) | — | — |

---

## Where to Start

1. **New to Nimbus?** Follow the [[Quick Start|Quick-Start]] guide to connect your cloud and sync your first book in under 5 minutes.
2. **Picking a cloud backend?** Compare Google Drive, OneDrive, Dropbox, and WebDAV in [[Cloud Providers|Cloud-Providers]].
3. **Setting up a specific client?** Jump straight to [[KOReader Plugin|KOReader-Plugin]], [[Calibre Plugin|Calibre-Plugin]], or [[Web App (PWA)|Web-App]].
4. **Curious about reliability & conflicts?** Read [[How Sync Works|How-Sync-Works]] for the Schema v1 folder layout, `partial_md5` matching, and zero-collision device shards.
