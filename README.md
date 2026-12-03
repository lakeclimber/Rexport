import os, shutil, zipfile, textwrap
work="/mnt/data/Rexport_V12_16_1_updated"
root=os.path.join(work,"Rexport_V12_16_1")
readme = r'''<div align="center">

# Rexport

**Your conversations, mail, and research — organised in one private workspace.**

A local-first Chrome extension for Instagram, WhatsApp, Mail, and Frost.

</div>

---

## Features

### Instagram

![Rexport Instagram](./Rexport%20Instagram.png)

- Capture Instagram DM conversations into your Local Archive.
- Browse and export saved conversations in TXT, HTML, or PDF.
- Use Turbo Reply and Turbo Breakdown on supported conversations.
- Includes Instagram follower tools, heartbeat, and insights.

### WhatsApp

![Rexport WhatsApp](./Rexport%20WhatsApp.png)

- Import WhatsApp chat exports (`.txt` or iPhone `.zip`).
- Capture conversations directly from WhatsApp Web.
- Browse saved chats in the Local Archive.
- Create reply drafts and conversation breakdowns.
- Send selected conversation context to ChatGPT, Claude, or Gemini.

### Mail

![Rexport Mail](./Rexport%20Mail.png)

- Import Google Takeout `.mbox` files or `.eml` messages.
- Capture an open Gmail thread from Gmail in Chrome.
- Search saved messages in Inbox Nest.
- Draft replies with Messenger Bird; Rexport does not send emails.
- Includes Attachment Vault, Waiting on Reply, and Mail Insights.
- Live Gmail sync is not implemented.

### Frost

![Rexport Frost](./Rexport%20Frost.png)

- Extract text from PDF, PowerPoint (`.pptx`), Word (`.docx`), HTML, and plain-text files.
- Scrape the content of a website using the in-page Rexport panel.
- Save extracted material in Text Vault.
- Search across saved chats, mail, and extracted text.
- Send selected content to ChatGPT, Claude, or Gemini.
- Files Vault and Telegram archive/backup are planned, not yet available.

---

## Installation

1. Download and extract this repository.
2. Open Google Chrome and navigate to `chrome://extensions`.
3. Enable **Developer mode**.
4. Click **Load unpacked**.
5. Select the extracted `Rexport_V12_16_1` folder — the folder containing `manifest.json`.
6. Optionally pin Rexport using Chrome's Extensions menu.

To install an updated version, replace the project files and click **Reload** on the Rexport extension card.

## Getting started

1. Click the Rexport extension icon.
2. Select **Open Dashboard**.
3. Switch between Instagram, WhatsApp, Mail, and Frost using the platform carousel.
4. Open the feature you want and follow its on-screen instructions.

### Capture from supported websites

- **Instagram:** Open an Instagram DM conversation and use the Instagram capture controls.
- **WhatsApp:** Open a conversation in WhatsApp Web and use **Capture this chat**.
- **Mail:** Open a Gmail conversation and use **Capture this thread**.
- **Frost:** Open a regular website and use **Connect scraper** from the Rexport toolbar popup.

### Import chat and mail files

- **WhatsApp:** Import an exported `.txt` chat or supported iPhone `.zip` export.
- **Mail:** Import a Google Takeout `.mbox` file or `.eml` messages.

---

## Privacy and limitations

Rexport is designed as a local-first extension. Capturing, storage, and exports are handled in your Chrome browser using your existing website sessions; Rexport does not operate its own cloud backend.

- Website capture depends on the current page structure and your logged-in session.
- Gmail live synchronisation is not implemented; use file import or capture an open thread.
- Mail reply features create drafts and do not send emails.
- Frost extracts document text; scanned PDFs that contain only images may not produce extractable text.
- Frost's website scraper works with content available to the page and may not access restricted cross-origin frames or closed shadow roots.
- Frost Files Vault and Telegram archive/backup are planned features.

## Project structure

The repository contains the Chrome extension manifest, background service worker, dashboard, platform interfaces, parsers, capture scripts, local archive storage, and AI bridge.

For implementation history, development notes, and remaining work, see [`CLAUDE_HANDOFF.md`](./CLAUDE_HANDOFF.md).

## Roadmap

| Feature | Status |
|---|---|
| Instagram capture, Local Archive, exports, and Turbo tools | Available |
| WhatsApp import, WhatsApp Web capture, Local Archive, and Turbo tools | Available |
| Mail import, Gmail thread capture, Inbox Nest, and insights | Available |
| Frost document extraction, website scraping, Text Vault, Search, and Send to AI | Available |
| Frost Files Vault | Planned |
| Frost Telegram archive/backup | Planned |
| Live Gmail sync | Not implemented |

## Support

If Rexport is useful to you, you can support its development:

- [PayPal](https://paypal.me/JOHANNESWONG888)
- DuitNow / Malaysia National QR: [`assets/support-qr.jpg`](./assets/support-qr.jpg)

## Author

**Johannes Wong** · [Instagram @lakeclimber](https://www.instagram.com/lakeclimber/)

## License

Proprietary. All rights reserved. See [`LICENSE`](./LICENSE). Do not copy, redistribute, or reuse without written permission.
'''
with open(os.path.join(root,"README.md"),"w",encoding="utf-8",newline="\n") as f:
    f.write(readme)
md_out="/mnt/data/README_Rexport_GitHub.md"
shutil.copy2(os.path.join(root,"README.md"),md_out)
zip_out="/mnt/data/Rexport_V12_16_1_GitHub_ README.zip".replace(" ","")
with zipfile.ZipFile(zip_out,"w",zipfile.ZIP_DEFLATED) as zf:
    for base, dirs, files in os.walk(work):
        for fn in files:
            path=os.path.join(base,fn)
            zf.write(path,os.path.relpath(path,work))
print(md_out, os.path.getsize(md_out))
print(zip_out, os.path.getsize(zip_out))
