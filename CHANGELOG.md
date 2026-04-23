# Changelog

All notable changes to QuickVault will be documented in this file.

## [2.1.0] — 2026-04-23

### ✨ What's New
- **Blazing-fast search** — Now powered by SQLite FTS5 full-text search for instant results
- **Proper undo** — Deleted items can be fully restored with all original data
- **Loading indicators** — Skeleton loading animation while data loads
- **Error feedback** — Toast notifications when something goes wrong
- **Better accessibility** — ARIA labels on all interactive elements
- **Reduced motion** — Animations are disabled if your OS prefers reduced motion

### 🔒 Security
- Content Security Policy (CSP) enforced
- IPC rate limiting (60 calls/sec per channel)
- Renderer process fully sandboxed

### 🐛 Fixes
- Fixed tag colors changing randomly on re-render
- Fixed memory leaks from per-card event listeners
- Fixed double-click on action buttons causing duplicate operations

---

## [2.0.0] — 2026-04-22

### ✨ Initial Release
- Global hotkey overlay (`Ctrl+Shift+Space`)
- Save bookmarks with auto-title fetching
- Quick notes with multi-line support
- Inline `#tags` for organization
- Pin important items
- AES-256-GCM encryption for sensitive notes
- Dashboard with stats
- Export to Markdown, JSON, HTML
- Dark and light themes
- Keyboard-first navigation
- System tray integration
- Cross-platform support (Windows, macOS, Linux)
