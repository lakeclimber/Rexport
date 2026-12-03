from pathlib import Path
import zipfile, shutil, os

base = Path("/mnt/data/Rexport_V12_16_1_updated/Rexport_V12_16_1")
base.mkdir(parents=True, exist_ok=True)

readme = """<p align="center">
  <img src="Logo.png" width="160" alt="Rexport Logo">
</p>

<h1 align="center">Rexport — Social Suite</h1>

<p align="center">
  <strong>All-in-One Instagram, WhatsApp &amp; Mail Archive, Data Tools and AI Bridge for Chrome</strong>
  <br>
  Created by <strong>Johannes Wong</strong>
</p>

Rexport is a local-first Chrome extension for capturing, importing, archiving, analysing, and working with Instagram conversations, WhatsApp chats, email, and extracted document or website content.

---

## Install

**Requirement:** Google Chrome 111 or newer.

1. Download and extract the project.
2. Open Chrome and go to `chrome://extensions`.
3. Turn on **Developer mode**.
4. Click **Load unpacked** and select the extracted `Rexport_V12_16_1` folder containing `manifest.json`.
5. Optional: pin **Rexport** from Chrome's Extensions menu.
6. After changing the extension files, click the reload icon on its extension card.

## Features

### Instagram

<p align="center">
  <img src="Rexport Instagram.png" width="900" alt="Rexport Instagram">
</p>

| Tool | What it does |
|---|---|
| Instagram DM Scraper | Extracts conversations from Instagram Direct and saves them to the Local Archive. |
| Local Archive | Stores captured chats, lets you browse conversations and search within a selected chat, with the available viewer layouts. |
| Followers & Unfollowers | Analyses followers, following, and follow-back status; supports saved or imported data, filtering, and selected-account unfollow actions. |
| Instagram Insights | Collects visible account insights and post metrics from Instagram Insights pages. |
| Idle Heartbeat | Provides an optional Instagram activity/heartbeat feature. |
| Export / Converter | Exports supported chat data as TXT, HTML, or PDF. |
| AI Bridge | Prepares selected conversation content for ChatGPT, Claude, or Gemini. Phone numbers are hidden in AI prompts by default, and prompts can be limited to the latest N messages. |

### WhatsApp

<p align="center">
  <img src="Rexport WhatsApp.png" width="900" alt="Rexport WhatsApp">
</p>

| Tool | What it does |
|---|---|
| Chat Import | Imports exported WhatsApp `.txt` chats or supported iPhone `.zip` exports. |
| WhatsApp Web Capture | Captures a conversation directly from WhatsApp Web. |
| Chat Archive & Reader | Lets you browse and read saved conversations in the Local Archive. |
| Reply Drafts | Generates suggested replies using conversation context. |
| Situation Breakdown | Analyses a conversation and its context. |
| AI Prompt Handoff | Prepares selected chat context for ChatGPT, Claude, or Gemini. |

### Mail

<p align="center">
  <img src="Rexport Mail.png" width="900" alt="Rexport Mail">
</p>

| Tool | What it does |
|---|---|
| Mail Import | Imports Google Takeout `.mbox` files or `.eml` messages. |
| Gmail Capture | Captures an open Gmail conversation from Gmail in Chrome. |
| Inbox Nest | Lets you browse and search imported or captured email conversations. |
| Messenger Bird | Prepares email reply drafts; Rexport does not send emails. |
| Attachment Vault | Organises attachments associated with saved mail. |
| Waiting on Reply | Helps track conversations awaiting a response. |
| Mail Insights | Reviews insights generated from saved email data. |

### Frost

<p align="center">
  <img src="Rexport Frost.png" width="900" alt="Rexport Frost">
</p>

| Tool | What it does |
|---|---|
| Document Extraction | Extracts text from supported PDF, PowerPoint (`.pptx`), Word (`.docx`), HTML, and plain-text files. |
| Website Scraper | Captures website content using the Rexport in-page scraper. |
| Text Vault | Saves and organises extracted text. |
| Cross-Feature Search | Searches across saved Instagram, WhatsApp, Mail, and Frost content. |
| Send to AI | Prepares selected material for ChatGPT, Claude, or Gemini for further analysis. |

---

## Support & Donations

Help keep Rexport **FREE and open to everyone**. If you find this tool useful, consider supporting its continued development and maintenance:

- **Support via PayPal:** [paypal.me/JOHANNESWONG888](https://paypal.me/JOHANNESWONG888)
- **DuitNow / Malaysia National QR:**

<p align="center">
  <img src="Buy Me A Coffee.jpg" width="220" alt="DuitNow / Malaysia National QR">
</p>

Every contribution is greatly appreciated. Thank you!
"""

# Write the standalone README and the project copy.
out_readme = Path("/mnt/data/README_Rexport_GitHub.md")
out_readme.write_text(readme, encoding="utf-8")
(base / "README.md").write_text(readme, encoding="utf-8")

# Rebuild the distributable archive from the updated project folder.
zip_path = Path("/mnt/data/Rexport_V12_16_1_GitHub_README.zip")
with zipfile.ZipFile(zip_path, "w", compression=zipfile.ZIP_DEFLATED) as zf:
    for p in sorted(base.rglob("*")):
        if p.is_file():
            zf.write(p, p.relative_to(base.parent))

print(f"Updated README: {out_readme}")
print(f"Updated project ZIP: {zip_path}")
print("Note: screenshot and logo image files are referenced by their exact filenames; they were not present in the project folder to bundle.")
