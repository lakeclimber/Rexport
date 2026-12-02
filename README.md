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

Rexport is a local-first Chrome extension for archiving and working with Instagram DMs and WhatsApp chats, with Instagram account tools and plant-themed preview hubs for Gmail and Telegram.

<p align="center">
  <img src="Rexport Desktop.png" width="1000" alt="Rexport Desktop.png">
</p>

**Status: V10 (work in progress).** Instagram and WhatsApp features are available. Gmail and Telegram are preview hubs; live account synchronization is not implemented.

> **Privacy:** Rexport has no backend. Scraping, storage, and exports run inside your Chrome browser using your existing logins. Nothing is uploaded to a Rexport server. Use the AI Bridge only when you choose to send content to an external AI service.

---

## Install

1. Unzip the project.
2. Open Chrome and go to `chrome://extensions`.
3. Turn on **Developer mode**.
4. Click **Load unpacked** and select the `Rexport_V10` folder containing `manifest.json`.
5. Optional: pin **Rexport** from the puzzle-piece menu.
6. After changing the extension files, click the reload icon on its extension card.

**Requirement:** Chrome 111 or newer.

## Features

| Platform / Tool | State | What it does |
|---|---|---|
| Instagram DM Scraper | Available | Extracts a conversation from Instagram Direct and saves it to the Local Archive; includes a standalone console-scraper option |
| Local Archive | Available | Stores captured chats locally, lets you browse conversations and search within a selected chat, with modern and classic viewer layouts |
| Followers & Unfollowers | Available | Analyzes followers, following, accounts that do or do not follow back; supports saved/imported data, filtering, and selected-account unfollow actions |
| Instagram Insights | Available | Collects visible account insights and post metrics from Instagram Insights pages |
| Idle Heartbeat | Available | Optional Instagram activity/heartbeat feature |
| Export / Converter | Available | Export supported chat data as TXT, HTML, or PDF |
| WhatsApp | Available | Import exported WhatsApp `.txt` files or iPhone `.zip` exports, or capture a chat from WhatsApp Web; includes chat reading, reply drafts, situation breakdown, and AI prompt handoff |
| AI Bridge | Available | Prepare selected chat content for ChatGPT, Claude, or Gemini; phone numbers are hidden in AI prompts by default and prompts can be limited to the last N messages |
| Gmail | Preview only | Plant-themed hub preview; no live Gmail sync |
| Telegram | Preview only | Plant-themed hub preview; no live Telegram sync |

## Using Rexport

- Click the Rexport extension icon, then **Open Dashboard**.
- Switch platforms using the carousel at the top, **Alt + Left/Right**, or swiping.
- **Instagram DMs:** Open an Instagram Direct conversation (`https://www.instagram.com/direct/t/...`) and use **Extract Whole Chat**. When the conversation has reached the top, choose **Stop & Save** to store it in the Local Archive.
- **Local Archive:** Open the archive from the dashboard to browse saved conversations.
- **WhatsApp import:** In the WhatsApp hub, choose **Import WhatsApp chat**, select the exported `.txt` or `.zip`, identify which participant is you, choose a branch, then **Plant leaf**.
- **WhatsApp Web capture:** Open `web.whatsapp.com`, open a conversation, and choose **Capture this chat**.
- **Followers analysis:** Open the Followers & Unfollowers tool, analyze the logged-in account or enter a profile, or load a previously exported file.
- **Standalone Instagram scraper:** For the zero-install workflow, paste `console-scraper.js` into the DevTools console on an Instagram chat tab.

Some Instagram and WhatsApp functions depend on the relevant website being logged in and open in the same Chrome profile.

## Project layout

| File | Role |
|---|---|
| `manifest.json`, `background.js`, `popup.html/js/css` | Chrome extension manifest, service worker, and popup |
| `dashboard.html/js`, `scenes.css`, `plant-hub.css/js` | Main dashboard, platform hubs, and plant-themed UI |
| `tree-scene.js` | Tree scene renderer |
| `content.js`, `core.js`, `console-scraper.js` | Instagram DM extraction |
| `archive-store.js`, `archive-ui.html/js` | Local Archive storage and viewer |
| `followers.js`, `followers-ui.html/js` | Followers/following analysis and actions |
| `heartbeat.js` | Instagram heartbeat feature |
| `insights.js`, `insights-wa.js`, `insights-net.js` | Instagram Insights collection and processing |
| `wa-parser.js`, `wa-ui.js`, `wa-web-capture.js`, `wa.css` | WhatsApp import, interface, and Web capture |
| `ai-bridge.js`, `export-utils.js` | AI prompt handoff and chat exports |
| `dino-theme.js` | Dino theme styling support |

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
