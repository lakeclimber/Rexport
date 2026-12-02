<p align="center">
  <img src="assets/rexport-logo.jpg" width="160" alt="Rexport Logo">
</p>

<h1 align="center">Rexport — IG Suite</h1>

<p align="center">
  <strong>All-in-One Instagram Data Exporter, Follower Analyzer &amp; AI Bridge for Chrome</strong>
  <br>
  Created by <strong>Johannes Wong</strong>
</p>

**Rexport — IG Suite** (v2.0.0) is a zero-dependency Chrome Extension (Manifest V3) that runs directly inside your authenticated Instagram browser session. It transforms your Instagram Direct messages, follower lists, and profile activity into clean, structured exports (`.txt`, `.html`, `.pdf`, `.json`) and sends them straight to **ChatGPT** or **Claude** with a single click.

---

## What's New in v2.0.0

Rexport has evolved from a single chat scraper into a complete **5-Node Interactive Hub Dashboard**:

1. **DM Scraper** – Full conversation history extraction with DOM-node stitching, sender/receiver detection, timestamps, and media/link annotations.
2. **Followers & Unfollowers Analyzer** – Scans any account's followers and following lists, identifies non-followers, and includes a safe **DOM-based Auto-Unfollow** tool.
3. **Idle Heartbeat Background Scraper** – Uses `chrome.idle` and `chrome.alarms` to automatically snapshot your profile stats, recent posts, DM inbox threads, stories tray, timeline feed, and saved collections when your computer goes idle.
4. **AI Tab Bridge** – Opens or focuses your active **ChatGPT** (`chatgpt.com`) or **Claude** (`claude.ai`) tab, injects prompt templates, and pastes your Instagram data directly into the prompt box (with optional auto-send).
5. **Multi-Format Converter** – Locally converts transcripts, reports, or custom text into styled **`.HTML`**, multi-page **`.PDF`**, or **`.TXT`** files without external servers.

---

## Core Features

### 1. DM Chat Scraper
- **Smart Timeline Stitching:** Automatically scrolls upward through virtualized and non-virtualized Instagram message containers, aligning DOM node UIDs and message anchors so no messages are duplicated or skipped.
- **Accurate Sender Classification:** Distinguishes between **Me** and the other participant using accessibility hints, avatar positioning, and layout geometry.
- **Rich Context Preservation:** Retains date dividers, per-row timestamps, emojis, shared links/Reels, and `[Photo]` / `[Video]` / `[Voice message]` markers.
- **Manual Stop & Save + Floating HUD:** Displays an in-page progress HUD with live message counts and a **Stop & Save** button so slow connections never cut off long chats prematurely.
- **Offline Executive Summary:** Automatically calculates message balance, word-per-message averages, question counts, session starters, shared media tallies, and recurring keywords.

### 2. Followers & Unfollowers Analyzer
- **4-Way Relationship Breakdown:** Categorizes accounts into **Don't Follow Back**, **You Don't Follow**, **All Followers**, and **Following**.
- **Persistent Snapshots & Reloadable Exports:** Automatically caches analyses in `chrome.storage.local` and embeds reloadable JSON metadata inside exported `.txt` files.
- **Safe Profile-DOM Auto-Unfollow:** Navigates to selected non-follower profiles and clicks *Following → Unfollow* with randomized delays, configurable limits, and automatic rate-limit/challenge detection.

### 3. Idle Heartbeat Background Scraper
- **Hands-Free Snapshots:** Triggers automatically after a configurable idle duration (default `60s`) and cooldown window (default `15m`).
- **Rate-Limit Aware:** Uses smart caching (`30m` freshness window) and backs off gracefully if Instagram returns an HTTP `429` throttle.
- **Comprehensive Capture:** Records profile metrics, recent posts, DM inbox previews, stories tray, timeline feed, and saved collections.

### 4. ChatGPT & Claude AI Bridge
- **One-Click Tab Injection:** Finds an open `chatgpt.com` or `claude.ai` tab (or opens a new one) and injects data via `ai-bridge.js` using synthetic `DataTransfer` paste events compatible with ProseMirror/TipTap editors.
- **Built-in Prompt Templates:** Includes presets for *Chat Dynamics & Tone*, *Key Points & Action Items*, *Non-Follower Audit*, or *Raw Data*.

### 5. Local HTML / PDF / TXT Converter
- **100% Offline & CSP-Compliant:** Generates standalone `.html` reports (with print stylesheets) and valid multi-page PDF 1.4 documents directly in the browser—zero third-party libraries or external uploads.

---

## Setup (Chrome Extension — 30 Seconds)

1. **Download** [Rexport.zip](./Rexport.zip) to your computer.
2. **Unzip** `Rexport.zip` anywhere easy to find (for example, inside `Downloads`).
3. Open Google Chrome and navigate to `chrome://extensions`.
4. Turn ON **Developer mode** (toggle in the top-right corner).
5. Click **Load unpacked** and select the extracted folder containing `manifest.json`.
6. *(Optional)* Click the puzzle-piece icon in Chrome's toolbar and pin **Rexport — IG Suite**.

---

## How to Use

### Using the Hub Dashboard
1. Log into [instagram.com](https://www.instagram.com/) in Chrome.
2. Click the **Rexport** extension icon in your toolbar and click **Open Dashboard**.
3. Your authenticated Instagram profile card will load at the center of the hub. Click any of the **5 surrounding nodes** (**DM Scraper**, **Followers**, **Idle Heartbeat**, **AI Bridge**, or **Converter**) to open its slide-over drawer.

### Extracting a DM Conversation
1. Open a chat in Instagram (`https://www.instagram.com/direct/t/...`) or paste the URL into the **DM Scraper** panel and click **Open**.
2. Click **Test Visible** (optional) to verify sender labels.
3. Click **Extract Whole Chat**. Once the chat scrolls to the very top, click **Stop & Save** in the floating HUD or dashboard drawer to download your file, or click **Paste to ChatGPT / Claude**.

---

## Alternative: Zero-Install Console Script

If you only need to export a DM chat without installing the unpacked extension:

1. Open your Instagram chat tab in Chrome (`https://www.instagram.com/direct/t/...`).
2. Open Chrome DevTools Console (`Cmd + Option + J` on Mac, `Ctrl + Shift + J` on Windows).
3. If Chrome warns about pasting code, type `allow pasting` and press `Enter`.
4. Paste the entire contents of `console-scraper.js` and press `Enter`.
5. Click **Stop & Save** in the bottom-right floating HUD once the chat reaches the top.

---

## Privacy & Security

- **100% Local Execution:** Rexport has no backend server. All scraping, PDF/HTML generation, and storage happen locally inside your Chrome browser using your existing Instagram session.
- **Open & Transparent:** All source files (`manifest.json`, `background.js`, `content.js`, `core.js`, `followers.js`, `heartbeat.js`, `ai-bridge.js`, `export-utils.js`) are plain, unminified JavaScript.

---

## Support & Donations

Help keep Rexport **FREE and open to everyone**. If you find this tool useful, consider supporting its continued development and maintenance:

- **Support via PayPal:** [paypal.me/JOHANNESWONG888](https://paypal.me/JOHANNESWONG888)
- **DuitNow / Malaysia National QR:**

<p align="center">
  <img src="assets/support-qr.jpg" width="220" alt="Buy Me A Coffee - Malaysia National QR">
</p>

Every contribution is greatly appreciated. Thank you!

---

## Author & Contact

**Johannes Wong**

Have questions, feedback, or feature suggestions?

- **Instagram:** [@lakeclimber](https://www.instagram.com/lakeclimber/)
