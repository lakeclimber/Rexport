<p align="center">
  <img src="Logo.png" width="160" alt="Rexport Logo">
</p>

<h1 align="center">Rexport — IG Suite</h1>

<p align="center">
  <strong>All-in-One Instagram Data Exporter, Follower Analyzer &amp; AI Bridge for Chrome</strong>
  <br>
  Created by <strong>Johannes Wong</strong>
</p>

# Rexport — Social Suite

A local-first Chrome extension that archives your chats into a private, searchable "tree".
Instagram DMs and WhatsApp chats become leaves on a tree; Gmail and Telegram are coming-soon scenes.

**Status: V5 (work in progress).** Instagram and WhatsApp work. Gmail and Telegram are UI previews only.

> **Privacy:** Rexport has no backend. Scraping, storage, and exports all happen inside your own
> Chrome browser using your existing logins. Nothing is uploaded anywhere.

---

## Install (30 seconds)

1. Unzip the project anywhere (e.g. `Downloads`).
2. Open Chrome and go to `chrome://extensions`.
3. Turn on **Developer mode** (top right).
4. Click **Load unpacked** and select the `Rexport_V5` folder (the one containing `manifest.json`).
5. Optional: pin **Rexport** from the puzzle-piece menu.
6. After updating files, click the reload icon on the extension card.

## Features

| Platform | State | What it does |
|---|---|---|
| Instagram | Working | Scrolls a DM thread to the top and saves it to the private Local Archive; Local Archive viewer with chat bubbles; followers tools; heartbeat; export to TXT/HTML/PDF |
| WhatsApp | Working | Import an exported `.txt` / iPhone `.zip`, or capture a chat from WhatsApp Web; Read, Reply drafts, Situation breakdown; send prompt to ChatGPT / Claude / Gemini |
| Gmail | Preview only | Bird-and-nest scene, no live sync |
| Telegram | Preview only | Boat-and-water scene, no live sync |

### Using it
- Click the Rexport icon, then **Open Dashboard**.
- Switch platforms with the carousel at the top, **Alt + Left/Right**, or by swiping.
- **WhatsApp:** Dashboard, WhatsApp, **Import WhatsApp chat** (choose which participant is you, pick a branch, **Plant leaf**). Or open `web.whatsapp.com`, open a chat, and click **Capture this chat**.
- **Instagram:** open `https://www.instagram.com/direct/t/...`, click **Extract Whole Chat**, and when the chat reaches the top click **Stop & Save**.
- **Zero-install option:** paste `console-scraper.js` into the DevTools console on an Instagram chat tab.

Phone numbers are hidden in AI prompts by default, and only the last N messages are included.

## Project layout

| File | Role |
|---|---|
| `manifest.json`, `background.js`, `popup.*` | Extension shell, service worker, popup |
| `dashboard.html/js`, `scenes.css`, `wa.css` | Main dashboard, carousel, tree UI |
| `tree-scene.js` | New sapling-to-tree + knock-over rocks renderer (`window.RexportTree`) |
| `scene-gmail.js`, `scene-telegram.js` | Preview scenes for the two coming-soon platforms |
| `wa-parser.js`, `wa-ui.js`, `wa-web-capture.js` | WhatsApp import, UI, WhatsApp Web capture |
| `content.js`, `core.js`, `console-scraper.js` | Instagram DM scraping |
| `archive-store.js`, `archive-ui.*` | Local Archive storage and viewer |
| `ai-bridge.js`, `export-utils.js` | Paste-to-AI and TXT/HTML/PDF export |
| `followers*`, `heartbeat.js`, `insights*` | Instagram extras |

---

## Support & Donations

Help keep Rexport **FREE and open to everyone**. If you find this tool useful, consider supporting its continued development and maintenance:

- **Support via PayPal:** [paypal.me/JOHANNESWONG888](https://paypal.me/JOHANNESWONG888)
- **DuitNow / Malaysia National QR:**

<p align="center">
  <img src="Buy Me A Coffee.jpg" width="220" alt="Buy Me A Coffee - Malaysia National QR">
</p>

Every contribution is greatly appreciated. Thank you!

---

## Author & Contact

**Johannes Wong**

Have questions, feedback, or feature suggestions?

- **Instagram:** [@lakeclimber](https://www.instagram.com/lakeclimber/)
