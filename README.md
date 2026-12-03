readme = r'''<div align="center">

<img src="https://github.com/lakeclimber/Rexport/blob/main/Logo.png?raw=true" alt="Rexport" width="220">

</div>

## Installation

1. Download and extract the project.
2. Open Google Chrome and go to `chrome://extensions`.
3. Enable **Developer mode**.
4. Click **Load unpacked**.
5. Select the extracted `Rexport` folder containing `manifest.json`.
6. Pin Rexport from Chrome's Extensions menu for convenient access.

To update Rexport, replace the existing project files and click **Reload** on the Rexport extension card.

---

## Features

### Instagram

![Rexport Instagram](./Rexport%20Instagram.png)

- Capture Instagram DM conversations into the Local Archive.
- Browse and export saved conversations.
- Use Turbo Reply and Turbo Breakdown on supported conversations.
- Access Instagram-focused follower tools, heartbeat, and insights.

### WhatsApp

![Rexport WhatsApp](./Rexport%20WhatsApp.png)

- Import exported WhatsApp chats.
- Capture conversations directly from WhatsApp Web.
- Browse saved conversations in the Local Archive.
- Create reply drafts and conversation breakdowns.
- Send selected conversation context to ChatGPT, Claude, or Gemini.

### Mail

![Rexport Mail](./Rexport%20Mail.png)

- Import Google Takeout `.mbox` files or `.eml` messages.
- Capture an open Gmail thread from Gmail in Chrome.
- Search and browse saved messages in Inbox Nest.
- Draft replies with Messenger Bird.
- Organise attachments and track conversations waiting for a reply.
- View Mail Insights.

### Frost

![Rexport Frost](./Rexport%20Frost.png)

- Extract text from PDF, PowerPoint (`.pptx`), Word (`.docx`), HTML, and plain-text files.
- Scrape website content using the in-page Rexport panel.
- Save extracted material in Text Vault.
- Search across saved Instagram, WhatsApp, Mail, and Frost content.
- Send selected content to ChatGPT, Claude, or Gemini for further analysis.

---

<div align="center">

**Support Rexport**

[![DuitNow QR code](https://github.com/lakeclimber/Rexport/blob/main/Buy%20Me%20A%20Coffee.jpg?raw=true)](https://github.com/lakeclimber/Rexport/blob/main/Buy%20Me%20A%20Coffee.jpg)

</div>
'''
with open(os.path.join(root,"README.md"),"w",encoding="utf-8",newline="\n") as f:
    f.write(readme)
md_out="/mnt/data/README_Rexport_GitHub.md"
shutil.copy2(os.path.join(root,"README.md"),md_out)
zip_out="/mnt/data/Rexport_V12_16_1_GitHub_README.zip"
with zipfile.ZipFile(zip_out,"w",zipfile.ZIP_DEFLATED) as zf:
    for base, dirs, files in os.walk(work):
        for fn in files:
            path=os.path.join(base,fn)
            zf.write(path,os.path.relpath(path,work))
print(os.path.getsize(md_out),os.path.getsize(zip_out))
