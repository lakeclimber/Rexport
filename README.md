# IG Chat Scraper (for AI Analysis)

Extracts an entire Instagram Direct conversation (with sender/receiver labels, dates, shared links/media notes, and multi-line text) from your already-logged-in Chrome browser and saves a clean `.txt` file straight to your **Downloads** folder.

## Setup (Chrome Extension — 30 Seconds)

1. **Unzip** `ig-chat-scraper.zip` anywhere easy to find (for example, inside `Downloads`).
2. Open Google Chrome and go to `chrome://extensions`.
3. Turn ON **Developer mode** (toggle in the top-right corner).
4. Click **Load unpacked** and select the unzipped `ig-chat-scraper` folder (the one containing `manifest.json`).
5. Optional: Click the puzzle-piece icon in Chrome's toolbar and pin **IG Chat Scraper**.

---

## How to Use

1. Log into Instagram in Chrome and open any chat (`https://www.instagram.com/direct/t/`), **or** open the extension, paste a `https://www.instagram.com/direct/t/` link, and click **Open**.
2. Click **Test Visible Messages** (optional) to preview the last few messages and confirm **Me** vs. the other person's label.
3. Click **Extract Whole Chat (.TXT)**.
   - It automatically scrolls upward through the conversation and waits for older messages to load.
   - By default, **manual Stop & Save** is used so slow Instagram loads never cut off your chat early: when you see the chat has reached the very top, click **Stop & Save** (in the floating box on the Instagram page or in the extension) to download the `.txt` file to **Downloads**.
   - Click **Full Tab** if you want a larger view with an **Auto-stop & save at top** toggle switch (OFF by default) and an **Executive Summary** below the preview.
   - When done, you can also click **Copy All for AI** to copy the transcript directly to your clipboard.

---

## Alternative: Zero-Install Console Script
If you don't want to load an unpacked extension:
1. Open the Instagram chat tab in Chrome (`https://www.instagram.com/direct/t/`).
2. Open DevTools Console (`Cmd + Option + J` on Mac, `Ctrl + Shift + J` on Windows).
3. If Chrome warns about pasting, type `allow pasting` and press Enter.
4. Paste the contents of `console-scraper.js` and press Enter. Click **Stop & Save** in the floating HUD once the chat reaches the top.
---

## Support & Donations

Help me keep this project **FREE and open to everyone**.

If you find this tool useful, consider supporting its continued development and maintenance.

- **Support via PayPal:** https://paypal.me/JOHANNESWONG888

Every contribution is greatly appreciated. Thank you for supporting this project!

---

## Contacts

Have questions, feedback, or suggestions? Feel free to reach out to me on Instagram.

- **Instagram:** https://www.instagram.com/lakeclimber/
