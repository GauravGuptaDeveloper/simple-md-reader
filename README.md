# Markdown Reader

A simple browser tool to open and read `.md` files with rendered preview.

## Quick start

### Option 1: Open directly (file picker)

Double-click `index.html` or open it in your browser, then use **Open .md** or drag a file onto the page.

### Option 2: Local server (for `?file=` URLs)

From this folder:

```bash
python3 -m http.server 8080
```

Then open:

- http://localhost:8080/
- http://localhost:8080/?file=sample.md

## Usage

1. Click **Open .md** or drag a markdown file onto the drop zone.
2. Recently opened files appear in the **Recent** sidebar — click to reopen from browser cache.
3. Use the **Contents** sidebar to jump to headings.
4. Toggle **Theme** for light/dark mode.

## Browser cache

Opened files are stored in **IndexedDB** (up to 30 recent files). Your last opened file is restored automatically on reload. Use **Clear** in the sidebar to wipe the cache, or **×** on a single item to remove it.

No install or build step required.
