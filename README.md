<h1 align="center">
  <img src="https://api.iconify.design/lucide:palette.svg?color=%23f59e0b&width=48&height=48" alt="Pro Doodle Icon" /><br/>
  Pro Doodle Live
</h1>

<p align="center">
  <strong>Real-Time Collaborative Whiteboard — Draw Together, Anywhere.</strong><br/>
  <em>No accounts. No setup. Just share a code and start drawing.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-2.0-f59e0b?style=for-the-badge&logo=sparkles&logoColor=white" alt="Version"/>
  <img src="https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge" alt="License"/>
  <img src="https://img.shields.io/badge/Built%20With-Vanilla%20JS-f97316?style=for-the-badge&logo=javascript&logoColor=white" alt="Vanilla JS"/>
  <img src="https://img.shields.io/badge/Powered%20By-PeerJS-3b82f6?style=for-the-badge" alt="PeerJS"/>
  <img src="https://img.shields.io/badge/Single%20File-HTML-e11d48?style=for-the-badge&logo=html5&logoColor=white" alt="Single File HTML"/>
</p>

---

## 📸 Screenshots

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./screenshot_lobby.jpg" width="220" alt="Lobby Screen"/><br/>
      <sub><b>🏠 Lobby — Create or Join a Room</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="./screenshot_canvas.jpg" width="220" alt="Canvas Screen"/><br/>
      <sub><b>🎨 Live Canvas — Draw Together in Real-Time</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="./screenshot_tools.jpg" width="220" alt="Tools Panel"/><br/>
      <sub><b>🛠️ Tools, Colors & Chat Panel</b></sub>
    </td>
  </tr>
</table>

---

## ✨ Features

### 🔗 Real-Time Collaboration
| Feature | Description |
|---|---|
| 🌐 **Cross-Device Connect** | Works across different devices, networks & browsers via PeerJS |
| ⚡ **Instant Sync** | Every stroke is synced to your partner in real-time |
| 🔒 **Private Rooms** | 12-character unique room codes — no one else can join |
| 👥 **2-User Max** | Designed for focused 1-on-1 collaboration |
| 🚫 **Unique Nicknames** | Duplicate usernames blocked with friendly error messages |
| ✅ **Safe Join Flow** | Guest only enters canvas after verified connection |

### 🎨 Drawing Tools
| Tool | Icon | Description |
|---|---|---|
| **Pencil** | ✏️ | Classic freehand drawing |
| **Brush** | 🖌️ | Smooth paintbrush strokes |
| **Highlighter** | 🖊️ | Semi-transparent highlight overlay |
| **Eraser** | 🧹 | Destination-out pixel eraser |
| **Fill Bucket** | 🪣 | Flood-fill any closed area |
| **Line** | ➖ | Straight line tool |
| **Arrow** | ➡️ | Directional arrow |
| **Rectangle** | ▭ | Draw boxes and frames |
| **Circle** | ⭕ | Draw circles and ellipses |
| **Star** | ⭐ | Five-pointed star shape |

### 🖼️ Canvas Options
- **Grid Patterns:** None / Grid / Dots / Dark mode canvas
- **Brush Size:** 1–50px adjustable slider
- **Opacity Control:** 10%–100% brush transparency
- **30+ Color Swatches** + custom color picker
- **Undo / Redo** (25-step history)
- **Clear Canvas** with partner sync
- **Export as PNG** with background preserved

### 💬 Communication
- **In-App Chat** — real-time messaging with toast notifications
- **Unread Badge** — message count badge on chat button
- **Partner Cursor** — see where your partner is drawing, live

---

## 🚀 Getting Started

### Option 1 — Open Directly (Zero Setup)
```bash
# Just open in any modern browser
open pro_doodle.html
```
> No server, no install, no build step. Works offline for solo use.

### Option 2 — Serve Locally (for LAN Testing)
```bash
# Using Python
python -m http.server 8080

# Using Node.js
npx serve .
```
Then open `http://localhost:8080/pro_doodle.html`

### Option 3 — Deploy (for Cross-Device / Internet Use)
Host `pro_doodle.html` on any static host:
- **GitHub Pages** — free, instant
- **Netlify / Vercel** — drag & drop deploy
- **Any web server** — copy the file and it works

> ⚠️ **HTTPS required** for cross-device connections (PeerJS WebRTC needs a secure context).

---

## 🎮 How to Use

### Creating a Room
1. Open `pro_doodle.html` in your browser
2. Enter your **Nickname**
3. Click **Create Room** → A 12-char code like `ABCD-1234-EFGH` appears
4. Share this code with your drawing partner
5. Wait for them to join — you'll see **"2/2 Connected"** ✅

### Joining a Room
1. Open `pro_doodle.html` in your browser
2. Enter your **Nickname** (must differ from the host's!)
3. Paste the room code in **"Enter Room Code"** field
4. Click **Join Room** → spinner shows while connecting
5. Canvas opens automatically once connected ✅

---

## 🛡️ Connection Rules

```
✅ Max 2 users per room
✅ Unique nicknames enforced — no duplicates allowed
✅ Guest stays on lobby until connection is fully verified
✅ 15-second timeout with friendly error if host not found
✅ Graceful disconnect messages when partner leaves
```

---

## 🏗️ Tech Stack

| Technology | Purpose |
|---|---|
| **HTML5 Canvas** | Core drawing surface |
| **Vanilla JavaScript** | All app logic, zero frameworks |
| **PeerJS 1.5** | WebRTC peer-to-peer data relay |
| **Tailwind CSS (CDN)** | Utility-first styling |
| **Lucide Icons** | Clean icon set |
| **Plus Jakarta Sans** | Premium UI typography |
| **JetBrains Mono** | Monospace for room codes |
| **Web Audio API** | Join/leave sound tones |

---

## 🎨 Design System

| Token | Value | Usage |
|---|---|---|
| `--bg-base` | `#09090b` | App background (Obsidian) |
| `--bg-card` | `#121215` | Card surfaces |
| `--accent-amber` | `#f59e0b` | Primary actions, active states |
| `--accent-orange` | `#f97316` | Gradient complements |
| `--text-primary` | `#fafafa` | Headings, labels |
| `--text-muted` | `#71717a` | Secondary text |
| `--success` | `#10b981` | Connected status |
| `--warning` | `#f59e0b` | Toast warnings |

---

## 📁 Project Structure

```
Pro-Doodle/
├── pro_doodle.html        # 🎯 Single-file app (everything included)
├── screenshot_lobby.jpg   # 📸 Lobby screen screenshot
├── screenshot_canvas.jpg  # 📸 Drawing canvas screenshot
├── screenshot_tools.jpg   # 📸 Tools panel screenshot
└── README.md              # 📖 This file
```

---

## 🐛 Changelog — v2.0

| Fix | Detail |
|---|---|
| ✅ Room connection | Replaced `BroadcastChannel` (same-tab only) with **PeerJS** (any device, any network) |
| ✅ Duplicate username | Host rejects guests with same nickname; guest stays on lobby with error |
| ✅ Safe canvas redirect | Guest enters canvas only after `HANDSHAKE` confirmed, not on raw open |
| ✅ Canvas patterns | None / Grid / Dots / Dark all work via CSS pattern classes |
| ✅ Quick eraser | Floating eraser toggle added to canvas toolbar |

---

## 📜 License

```
MIT License — Free to use, modify, and distribute.
```

---

<p align="center">
  Made with ❤️ using Vanilla JS + PeerJS<br/>
  <sub>Draw together. Create together. 🎨</sub>
</p>
