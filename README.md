import zipfile, os, shutil, textwrap
src="/mnt/data/Rexport_V12_16_1.zip"
work="/mnt/data/Rexport_V12_16_1_updated"
if os.path.exists(work): shutil.rmtree(work)
with zipfile.ZipFile(src) as zf: zf.extractall(work)
root=os.path.join(work,"Rexport_V12_16_1")
readme = r'''# Rexport

Rexport is a local-first Chrome extension with four main features: **Instagram, WhatsApp, Mail, and Frost**. It helps you capture, organise, search, and work with information from your accounts and the web while keeping the archive in your browser.

> **Privacy:** Rexport is designed to store captured content locally in your Chrome browser. It does not use a Rexport cloud backend.

## Features

### Instagram

![Rexport Instagram](Rexport%20Instagram.png)

- Capture Instagram direct-message conversations into the Local Archive.
- Read and export archived conversations.
- Use Turbo Reply or Breakdown with a supported AI provider.
- Includes Instagram-focused account and activity tools.

### WhatsApp

![Rexport WhatsApp](Rexport%20WhatsApp.png)

- Import exported WhatsApp chats or capture an open conversation from WhatsApp Web.
- Browse saved conversations in the Local Archive.
- Draft replies and generate conversation breakdowns.
- Use Turbo to generate a reply or breakdown from the active conversation.

### Mail

![Rexport Mail](Rexport%20Mail.png)

- Import Google Takeout `.mbox` files or `.eml` messages.
- Capture an open Gmail thread from Gmail in the browser.
- Search and read saved threads in the Inbox Nest.
- Use Messenger Bird to draft replies. Rexport does not send the email.
- Includes Attachment Vault, Waiting on Reply, and Mail Insights.

### Frost

![Rexport Frost](Rexport%20Frost.png)

- Extract text from PDF, PowerPoint (`.pptx`), Word (`.docx`), HTML, and plain-text files.
- Scrape the content of a website using the Rexport scraper panel.
- Save captured material in the Text Vault.
- Search across Instagram, WhatsApp, Mail, and Frost archives.
- Send saved material to ChatGPT, Claude, or Gemini for study and analysis.
- Files Vault and Telegram backup are planned, not currently available.

## Installation

1. Extract the ZIP file to a folder on your computer.
2. Open Chrome and visit `chrome://extensions`.
3. Enable **Developer mode**.
4. Select **Load unpacked**.
5. Choose the extracted `Rexport_V12_16_1` folder (the folder containing `manifest.json`).
6. To install an update, replace the old project files and click **Reload** on the Rexport extension card.

## Getting started

1. Click the Rexport icon in Chrome.
2. Select **Open Dashboard**.
3. Choose Instagram, WhatsApp, Mail, or Frost from the platform carousel.
4. Follow the instructions in the selected feature.

### Connecting a scraper

For supported sites, open the relevant page in Chrome and click the Rexport toolbar icon. Select **Connect scraper** to open the in-page capture panel. For Frost, use the scraper on a regular website; Instagram, WhatsApp Web, and Gmail have their own capture flows.

## Local storage and limitations

- Captured data is stored in the browser's local extension storage.
- Instagram, WhatsApp Web, and Gmail capture depends on the websites' current page structure and your existing logged-in session.
- Frost extracts text; it does not perform OCR on scanned PDFs.
- Frost's website scraper reads content already loaded on the page. Content inside inaccessible cross-origin frames or closed shadow roots may not be captured.
- Mail reply tools create drafts only; they do not send messages.
- Frost's Files Vault and Telegram backup are not yet implemented.

## Project files

The project includes the Chrome extension manifest, background service worker, dashboard, platform interfaces, parsers, capture scripts, archive storage, and AI bridge. See `CLAUDE_HANDOFF.md` for the development history, implementation notes, and remaining work.

## Roadmap

| Feature | Status |
|---|---|
| Instagram capture, archive, exports, and Turbo tools | Available |
| WhatsApp import, web capture, archive, and Turbo tools | Available |
| Mail import, Gmail thread capture, Inbox Nest, and insights | Available |
| Frost file extraction, website scraping, Text Vault, cross-platform Search, and Send to AI | Available |
| Frost Files Vault | Planned |
| Frost Telegram backup | Planned |
| Unified search improvements across archived conversations and mail | In progress |

## Support

- PayPal: [paypal.me/JOHANNESWONG888](https://paypal.me/JOHANNESWONG888)
- DuitNow / Malaysia National QR: see `assets/support-qr.jpg`

## Author

**Johannes Wong**

## License

Proprietary. All rights reserved. See `LICENSE`. Do not copy, redistribute, or reuse without written permission.
'''
readme_path=os.path.join(root,"README.md")
with open(readme_path,"w",encoding="utf-8") as f: f.write(readme)
# Remove any desktop-named PNG if present; none expected in supplied archive.
removed=[]
for base, dirs, files in os.walk(root):
    for fn in files:
        if fn.lower()=="desktop.png":
            os.remove(os.path.join(base,fn)); removed.append(os.path.relpath(os.path.join(base,fn),root))
# standalone README copy
md_out="/mnt/data/README_Rexport.md"
shutil.copy2(readme_path,md_out)
zip_out="/mnt/data/Rexport_V12_16_1_updated.zip"
with zipfile.ZipFile(zip_out,"w",zipfile.ZIP_DEFLATED) as zf:
    for base, dirs, files in os.walk(work):
        for fn in files:
            p=os.path.join(base,fn)
            arc=os.path.relpath(p,work)
            zf.write(p,arc)
print(md_out, os.path.getsize(md_out))
print(zip_out, os.path.getsize(zip_out))
print("removed desktop:",removed)
