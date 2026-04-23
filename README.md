<p align="center">
  <img src="assets/icon.png" alt="QuickVault" width="100" />
</p>

<h1 align="center">QuickVault</h1>

<p align="center">
  <strong>Save bookmarks & notes instantly from anywhere on your desktop.</strong><br/>
  One hotkey. Zero distractions. All your links and notes in one place.
</p>

<p align="center">
  <a href="https://github.com/blowmuffin/quickvault-app/releases/latest"><img src="https://img.shields.io/badge/⬇_Download-Latest_Release-8b5cf6?style=for-the-badge&logo=windows" alt="Download" /></a>
  <img src="https://img.shields.io/badge/version-2.1.0-blue?style=for-the-badge" alt="Version" />
  <img src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge" alt="License" />
</p>

<p align="center">
  <img src="assets/screenshot-dark.png" alt="QuickVault in action" width="620" />
</p>

---

## 🎯 What is QuickVault?

QuickVault is a **lightweight desktop app** that gives you a floating overlay to save bookmarks and notes — without ever leaving the app you're working in.

Press **`Ctrl + Shift + Space`** from anywhere, and QuickVault pops up. Save a link, jot a note, search your collection, then press **`Esc`** and you're right back to work.

**Your data stays on your computer.** No accounts, no cloud, no tracking.

---

## ⬇️ Download & Install

### Windows

1. Go to the [**Releases page**](https://github.com/blowmuffin/quickvault-app/releases/latest)
2. Download **`QuickVault-Portable.exe`**
3. Run it — no installation needed!

> **Note:** Windows SmartScreen may show a warning since the app isn't code-signed. Click **"More info" → "Run anyway"** to proceed. The app is fully open source — you can inspect every line of code.

### macOS & Linux

Builds for macOS (`.dmg`) and Linux (`.AppImage`, `.deb`) will be available in future releases. In the meantime, you can build from source — see [Building from Source](#-building-from-source) below.

---

## ✨ What Can You Do With It?

<p align="center">
  <img src="assets/features-showcase.png" alt="QuickVault Features" width="580" />
</p>

### 🔗 Save Links Instantly
Paste any URL and QuickVault **automatically fetches the page title** for you. No need to type anything — just paste and press Enter.

### 📝 Quick Notes
Type anything to save it as a note. Use **`Shift + Enter`** for multi-line notes. Great for quick thoughts, reminders, or code snippets.

### 🔍 Blazing Fast Search
Start typing to **instantly search** through all your saved items. QuickVault uses full-text search, so it finds matches in titles, URLs, notes, and tags.

### 🏷️ Tags
Add **`#tags`** to any note or link to organize them. Click a tag to filter your view. For example:
```
Check this tutorial #learning #python
https://example.com/article #research
```

### 📌 Pin Important Items
Pin your most important bookmarks and notes to keep them at the top of the list.

### 🔒 Encrypt Sensitive Notes
Have a private note? Encrypt it with a password. QuickVault uses **military-grade AES-256-GCM encryption**. The password is never stored — only you can unlock it.

### 📊 Dashboard
View your stats at a glance — total items, top tags, most visited links, and recent activity.

### 📤 Export Your Data
Export everything (or filtered by tag) to **Markdown**, **JSON**, or **HTML**. Your data is always yours.

### 🌙 Dark & Light Mode
Switch between dark and light themes with one click. Beautiful on any screen.

---

## ⌨️ How to Use

### The Basics

| Step | What to Do |
|------|-----------|
| **1. Open** | Press **`Ctrl + Shift + Space`** from any app |
| **2. Save a link** | Paste a URL → press **Enter** |
| **3. Save a note** | Type anything → press **Enter** |
| **4. Add tags** | Include `#tagname` in your text |
| **5. Search** | Just start typing to search |
| **6. Close** | Press **`Esc`** |

### Keyboard Shortcuts

| Shortcut | What It Does |
|----------|-------------|
| `Ctrl + Shift + Space` | Open/close QuickVault |
| `Enter` | Save item / Open selected link |
| `Shift + Enter` | Add a new line (for longer notes) |
| `Esc` | Close QuickVault / Close popups |
| `↑` `↓` Arrow Keys | Navigate through your items |
| `Delete` | Delete the selected item |

### Toolbar Buttons

| Icon | What It Does |
|------|-------------|
| 📊 Grid | Toggle the dashboard view |
| ⬇️ Arrow | Export your data |
| ☰ Lines | Switch between expanded/compact view |
| 🌙 Moon / ☀️ Sun | Toggle dark/light theme |

---

## 💾 Where Is My Data Stored?

Everything is stored **locally on your computer** in a SQLite database. Nothing is ever sent to any server.

| What | Where |
|------|-------|
| **Windows** | `C:\Users\<you>\AppData\Roaming\quickvault\quickvault.db` |
| **macOS** | `~/Library/Application Support/quickvault/quickvault.db` |
| **Linux** | `~/.config/quickvault/quickvault.db` |

A backup (`quickvault.db.bak`) is automatically created every time you open the app.

---

## 🔒 Privacy & Security

- **100% offline** — no internet connection required (except for fetching link titles)
- **No accounts** — no sign-up, no login
- **No telemetry** — we don't track anything
- **No cloud** — your data never leaves your machine
- **AES-256-GCM encryption** — encrypt sensitive notes with a password
- **Open source** — inspect the code yourself at [quickvault](https://github.com/blowmuffin/quickvault)

---

## 🔧 Building from Source

Want to build it yourself? You'll need [Node.js](https://nodejs.org/) v18+ and [Git](https://git-scm.com/).

```bash
# Clone the source code repository
git clone https://github.com/blowmuffin/quickvault.git
cd quickvault

# Install dependencies
npm install

# Run the app
npm start

# Build a portable executable (Windows)
npm run build:win
```

For detailed build instructions, see the [developer repository](https://github.com/blowmuffin/quickvault).

---

## ❓ FAQ

<details>
<summary><strong>Is QuickVault free?</strong></summary>
<br/>
Yes! QuickVault is completely free and open source under the MIT License.
</details>

<details>
<summary><strong>Does it work on macOS / Linux?</strong></summary>
<br/>
The code supports all three platforms. Pre-built downloads are currently available for Windows. macOS and Linux users can build from source — it takes about 2 minutes.
</details>

<details>
<summary><strong>Windows shows a SmartScreen warning — is it safe?</strong></summary>
<br/>
Yes. The warning appears because the app isn't code-signed with a paid certificate. QuickVault is fully open source — you can review the source code at <a href="https://github.com/blowmuffin/quickvault">github.com/blowmuffin/quickvault</a>.
</details>

<details>
<summary><strong>Can I sync my data across devices?</strong></summary>
<br/>
QuickVault stores data locally. You can use the Export feature (Markdown/JSON/HTML) to move data between devices. Cloud sync may be added in a future version.
</details>

<details>
<summary><strong>I forgot my encryption password!</strong></summary>
<br/>
Unfortunately, encrypted notes cannot be recovered without the password. QuickVault uses strong encryption and <strong>never stores your password</strong>. This is by design for your security.
</details>

<details>
<summary><strong>How do I uninstall?</strong></summary>
<br/>
Since QuickVault is a portable app, just delete the <code>.exe</code> file. To also remove your data, delete the <code>quickvault</code> folder from <code>%APPDATA%</code>.
</details>

---

## 🐛 Found a Bug? Have a Suggestion?

We'd love to hear from you!

- **Report a bug**: [Open an issue](https://github.com/blowmuffin/quickvault-app/issues/new?template=bug_report.md)
- **Request a feature**: [Open an issue](https://github.com/blowmuffin/quickvault-app/issues/new?template=feature_request.md)
- **Contribute code**: See the [developer repository](https://github.com/blowmuffin/quickvault)

---

## 👨‍💻 For Developers

The source code, architecture docs, and contribution guide live in the **developer repository**:

👉 **[github.com/blowmuffin/quickvault](https://github.com/blowmuffin/quickvault)**

---

## 📄 License

QuickVault is open source under the [MIT License](LICENSE). Use it, modify it, share it.

---

<p align="center">
  <img src="assets/icon.png" alt="QuickVault" width="40" /><br/>
  <strong>QuickVault</strong><br/>
  <em>Your desktop command palette for bookmarks and notes.</em><br/><br/>
  ⭐ Star this repo if you find it useful!
</p>
