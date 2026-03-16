# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the App

No build tools or package manager required. Open `index.html` directly in a browser, or serve with:

```bash
python -m http.server 8000
```

## Architecture

This is a single-page Vanilla JS app with no framework or bundler.

**Two-layer separation:**
- `js/storage.js` — `BucketStorage` object handles all LocalStorage read/write. Every method calls `load()` then `save()` on each operation (no in-memory cache).
- `js/app.js` — `BucketListApp` class owns all DOM interaction and event handling. It calls `BucketStorage` for data, then calls `this.render()` to re-render the full list on every state change.

**Data flow:** User action → `app.js` handler → `BucketStorage` mutation → `render()` → full DOM re-render via `innerHTML`.

**Storage key:** `'bucketList'` in `localStorage`, stored as a JSON array.

**Item schema:**
```js
{ id: String (timestamp), title: String, completed: Boolean, createdAt: ISO string, completedAt: ISO string | null }
```

## Styling

- Tailwind CSS loaded via CDN — no local build step.
- `css/styles.css` only supplements Tailwind for: filter button active state, `slideIn`/`fadeIn`/`scaleIn` animations, mobile responsive overrides (≤640px), and dark mode (`prefers-color-scheme`).
