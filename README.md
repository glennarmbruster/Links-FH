# Links FH

Self-contained offline-first bookmarks launcher PWA optimized for iPhone, iPad, and desktop browsers.

## Features

- **Tabs, Sections & Favorites:** Organize bookmarks across tabs and named sections, star favorites (`★`) to pin them first, and switch between **Icons** and **List** views per device.
- **Custom Icons:** Automatic site icon lookup plus an embedded Lucide vector icon picker, emoji picker, and custom image upload/paste resized on-device.
- **Responsive Phone & Desktop Layouts:** Bottom tab bar on narrow screens (`< 1000 px`); top sticky header tabs, 2-column section cards, hover states, and keyboard shortcuts (`/`, `1–9`, `N`, `E`, `Esc`) on desktop and iPad landscape (`>= 1000 px`).
- **8 Per-Device Themes:** `Phone` (follows OS light/dark), `Light`, `Dark`, `Sand`, `Rose`, `Halloween`, `Christmas`, and `Fall`.
- **Isolated Storage & Multi-Device Sync:** Dedicated storage prefix (`goobs-lfh-`), IndexedDB (`goobs-lfh-db`), and Firestore collections (`lfhGroups, lfhSections, lfhLinks, lfhEvents, lfhFollows`) with startup/wake sync protection and encrypted JSON backup/restore.

## Files

- `index.html` — Single-file inline HTML, CSS, and JavaScript application (zero build step)
- `manifest.json` — Web App Manifest
- `sw.js` — Network-first service worker (`goobs-lfh-v2` shell cache, 4-second offline fallback, cached site icons)
- `icon-512.png`, `icon-192.png`, `apple-touch-icon.png`, `favicon.png` — App and browser icons
