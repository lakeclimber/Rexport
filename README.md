<p align="center">
  <img src="Logo.png" width="200" alt="logo">
</p>

<p align="center">
  
<p align="center">
  Instagram Direct Message Exporter for AI Analysis
  <br>
  Created by Johannes Wong
</p>

Rexport extracts entire Instagram Direct conversations from your already-logged-in Chrome browser and exports them into clean, readable `.txt` files.

It preserves sender/receiver labels, timestamps, shared links, media notes, and multi-line messages, making conversations easier to archive, review, and analyse with AI.

---

## Versions

- **Rexport** – Instagram chat scraper. 
- **rexport alpha v2** – More features, but still in testing mode. 

---

## Features

- **Full Conversation Extraction** – Automatically scrolls through conversations to retrieve older messages.
- **Sender Identification** – Distinguishes between Me and the other participant.
- **Timestamp Preservation** – Retains message dates and times.
- **Media & Link Notes** – Includes shared links and media references.
- **AI-Ready Export** – Produces clean `.txt` transcripts.
- **Copy for AI** – Copies the complete conversation directly to your clipboard.
- **Manual Stop & Save** – Prevents premature exports when Instagram loads slowly.
- **Executive Summary** – Provides a summary in the Full Tab interface.

---

## Setup (Chrome Extension — 30 Seconds)

1. **Download** [Rexport.zip](./Rexport.zip) directly to your computer.
2. **Unzip** `Rexport.zip` anywhere easy to find (for example, inside `Downloads`).
3. Open Google Chrome and go to `chrome://extensions`.
4. Turn ON **Developer mode** (toggle in the top-right corner).
5. Click **Load unpacked** and select the unzipped `ig-chat-scraper` folder (the one containing `manifest.json`).
6. Optional: Click the puzzle-piece icon in Chrome's toolbar and pin **Rexport**.

---

## How to Use

1. Log into Instagram in Chrome and open any chat (`https://www.instagram.com/direct/t/`), or open the extension, paste a chat link, and click **Open**.
2. Click **Test Visible Messages** (optional) to preview the last few messages and confirm **Me** versus the other person's label.
3. Click **Extract Whole Chat (.TXT)**.
   - It automatically scrolls upward through the conversation and waits for older messages to load.
   - By default, **manual Stop & Save** is used so slow Instagram loads do not cut off your chat early. When the chat reaches the very top, click **Stop & Save** in the floating box or extension.
   - Click **Full Tab** for a larger view with an **Auto-stop & save at top** toggle (OFF by default) and an **Executive Summary**.
4. Click **Copy All for AI** to copy the transcript directly to your clipboard, if needed.

---

## Alternative: Zero-Install Console Script

If you don't want to load an unpacked extension:

1. Open the Instagram chat tab in Chrome (`https://www.instagram.com/direct/t/`).
2. Open DevTools Console (`Cmd + Option + J` on Mac, `Ctrl + Shift + J` on Windows).
3. If Chrome warns about pasting, type `allow pasting` and press Enter.
4. Paste the contents of `console-scraper.js` and press Enter.
5. Click **Stop & Save** in the floating HUD once the chat reaches the top.

---

## Support & Donations

Help keep Rexport **FREE and open to everyone**.

If you find this tool useful, consider supporting its continued development and maintenance.

- **Support via PayPal:** https://paypal.me/JOHANNESWONG888

Duitnow option

<p align="center">
  <img src="Buy%20Me%20A%20Coffee.jpg" width="200" alt="Buy Me A Coffee">
</p>

<p align="center">
  Created by <strong>Johannes Wong</strong>
</p>

Every contribution is greatly appreciated. Thank you!

---

## Author & Contact

**Johannes Wong**

Have questions, feedback, or suggestions?

- **Instagram:** https://www.instagram.com/lakeclimber/
