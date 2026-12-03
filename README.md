readme = r'''<div align="center">

<img src="https://github.com/lakeclimber/Rexport/blob/main/Logo.png?raw=true" alt="Rexport" width="220">

</div>

## Installation

**Requirement:** Google Chrome 111 or newer.

1. Download and extract the project.
2. Open Chrome and go to `chrome://extensions`.
3. Turn on **Developer mode**.
4. Click **Load unpacked**.
5. Select the extracted `Rexport` folder containing `manifest.json`.
6. Optional: pin **Rexport** from Chrome's Extensions menu.

After changing the extension files, click the reload icon on its extension card.

---

## Features

### Instagram

![Rexport Instagram](./Rexport%20Instagram.png)

- **Instagram DM Scraper:** Extract conversations from Instagram Direct and save them to the Local Archive.
- **Local Archive:** Browse saved conversations, search within a selected chat, and use the available viewer layouts.
- **Followers & Unfollowers:** Analyse followers, following, and follow-back status; work with saved or imported data, filter results, and perform selected-account unfollow actions.
- **Instagram Insights:** Collect visible account insights and post metrics from Instagram Insights pages.
- **Idle Heartbeat:** Optional Instagram activity/heartbeat feature.
- **Export & Converter:** Export supported chat data as TXT, HTML, or PDF.
- **AI Bridge:** Prepare selected conversation content for ChatGPT, Claude, or Gemini. Phone numbers are hidden in AI prompts by default, and prompts can be limited to the latest N messages.

### WhatsApp

![Rexport WhatsApp](./Rexport%20WhatsApp.png)

- **Chat Import:** Import exported WhatsApp `.txt` chats or supported iPhone `.zip` exports.
- **WhatsApp Web Capture:** Capture a conversation directly from WhatsApp Web.
- **Chat Archive & Reader:** Browse and read saved conversations in the Local Archive.
- **Reply Drafts:** Generate suggested replies from conversation context.
- **Situation Breakdown:** Analyse a conversation and its context.
- **AI Prompt Handoff:** Send selected chat context to ChatGPT, Claude, or Gemini.

### Mail

![Rexport Mail](./Rexport%20Mail.png)

- **Mail Import:** Import Google Takeout `.mbox` files or `.eml` messages.
- **Gmail Capture:** Capture an open Gmail conversation from Gmail in Chrome.
- **Inbox Nest:** Browse and search imported or captured email conversations.
- **Messenger Bird:** Prepare email reply drafts; Rexport does not send emails.
- **Attachment Vault:** Organise attachments associated with saved mail.
- **Waiting on Reply:** Keep track of conversations awaiting a response.
- **Mail Insights:** Review insights generated from saved email data.

### Frost

![Rexport Frost](./Rexport%20Frost.png)

- **Document Extraction:** Extract text from supported PDF, PowerPoint (`.pptx`), Word (`.docx`), HTML, and plain-text files.
- **Website Scraper:** Capture website content using the Rexport in-page scraper.
- **Text Vault:** Save and organise extracted text.
- **Cross-Feature Search:** Search across saved Instagram, WhatsApp, Mail, and Frost content.
- **Send to AI:** Send selected material to ChatGPT, Claude, or Gemini for further analysis.

---

<div align="center">

**Support Rexport**

[![DuitNow QR code](https://github.com/lakeclimber/Rexport/blob/main/Buy%20Me%20A%20Coffee.jpg?raw=true)](https://github.com/lakeclimber/Rexport/blob/main/Buy%20Me%20A%20Coffee.jpg)

*DuitNow / Malaysia National QR*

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
print("README",os.path.getsize(md_out),"ZIP",os.path.getsize(zip_out))
