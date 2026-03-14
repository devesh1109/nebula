# Nebula Mind – Space‑Themed Second Brain PWA

Nebula Mind is a single‑file Progressive Web App designed primarily for iPad and Apple Pencil.  
It combines an advanced reader (PDF / text) with a wiki‑style note system and a graph view, acting as a local‑first “second brain” that runs entirely in the browser.

---

## ✨ Features

- **Multi‑format reader**
  - PDF (via PDF.js) with selectable text layer
  - TXT, Markdown, HTML, and simple EPUB text rendering
  - Reading progress indicator and percentage
  - Themes: Space (dark), Light, and Sepia

- **Notes as constellations**
  - Auto‑created daily notes (`daily-YYYY-MM-DD`)
  - Rich text editor (bold, italic, H2, lists, quotes, inline code)
  - Wiki links with `[[Title]]` syntax
  - Automatic backlinks and backlinks panel
  - Tag system via `#hashtags` (auto‑extracted)

- **Graph view**
  - D3.js force‑directed graph of notes
  - Nodes sized by connection count, colored by type (daily vs regular)
  - Draggable nodes; tap/click to open the note

- **Knowledge management**
  - Universal search (`⌘/Ctrl + K`) across notes, clips, and books
  - Clips from text selections with source reference
  - Books library with drag‑and‑drop / file‑picker import
  - Export all data as JSON (notes, books, clips, theme)

- **PWA + iPad optimizations**
  - Single `index.html` with embedded CSS and JS
  - Service Worker providing offline support and caching
  - Touch‑first layout, large tap targets, Apple Pencil friendly
  - Quick capture FAB + keyboard shortcut (`⌘/Ctrl + Enter`)

---

## 🚀 Getting Started

### 1. Open the app

If this project is deployed (e.g. via GitHub Pages), open the app URL in a modern browser:

- Chrome / Edge / Safari on desktop
- Safari on iPad (recommended)

No build step is required; the app runs directly from `index.html`.

### 2. Basic usage

- Use the **Books** tab in the left sidebar to import PDFs or text files.
- Use the **Notes** tab and the center **Note editor** to write and link notes.
- Daily notes are created automatically for each calendar day.

Keyboard shortcuts:

- `⌘ / Ctrl + K` – Universal search overlay  
- `⌘ / Ctrl + N` – New note  
- `⌘ / Ctrl + Enter` – Quick capture into today’s daily note  
- `Esc` – Close modals / selection popup  

All data is stored locally in the browser’s `localStorage`.

---

## 📱 iPad: Add to Home Screen (PWA)

To install Nebula Mind as a PWA on iPad:

1. Open **Safari** and navigate to the deployed app URL.
2. Wait a few seconds so offline support can initialize.
3. Tap the **Share** icon in Safari’s toolbar.
4. Choose **Add to Home Screen**.
5. Name the app (e.g. “Nebula Mind”) and tap **Add**.
6. Launch it from the Home Screen icon for a full‑screen, app‑like experience.

Notes, books, clips, and settings remain local to that browser profile on the device.

---

## 🧱 Data Model

The app uses `localStorage` with the following keys:

- `memory_notes` – array of note objects:
  - `id`, `title`, `content`, `isDaily`, `createdAt`, `updatedAt`, `tags[]`, `links[]`, `backlinks[]`
- `memory_books` – array of book objects:
  - `id`, `title`, `author`, `type`, `content`, `addedAt`, `cover`
- `memory_clips` – array of clips:
  - `id`, `text`, `noteId`, `noteTitle`, `bookId?`, `createdAt`
- `memory_theme` – `"light" | "dark" | "sepia"`

A JSON backup export is available from within the UI.

---

## 🛠 Tech Stack

- **HTML + CSS + vanilla JS** in a single page
- **PDF.js** (3.11.174) for PDF rendering and text layer
- **D3.js** v7 for the force‑directed graph
- **Service Worker** for offline caching and PWA behavior

No external build tools or bundlers are required.
