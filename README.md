<p align="center">
  <img src="Logo.png" width="160" alt="Rexport Logo">
</p>

<h1 align="center">Rexport — Scraper AI Workspace</h1>

<p align="center">
  <strong>Multi-Source Data Scraper, Organiser &amp; AI Bridge for Chrome</strong>
  <br>
  Created by <strong>Johannes Wong</strong>
</p>

<p align="center">
  <img src="Start%20Page.png" width="900" alt="Rexport Start Page">
</p>

Rexport is a local-first Chrome extension that turns information from social platforms, email, documents, and websites into organised, searchable data that is ready for AI-assisted work.

Capture or import content, organise it in local archives and vaults, explore the information, and prepare selected context for AI tools such as ChatGPT, Claude, and Gemini.

---

## Install

**Requirement:** Google Chrome 111 or newer.

1. Download `Rexport_V15.5.5.zip` from this repository.
2. Extract the ZIP file.
3. Open Chrome and go to `chrome://extensions`.
4. Turn on **Developer mode**.
5. Click **Load unpacked** and select the extracted Rexport folder containing `manifest.json`.
6. Optional: pin **Rexport** from Chrome's Extensions menu.
7. After changing the extension files, click the reload icon on its extension card.

## Release 15.5.5

- Consistent incoming DM alignment with avatars at the end of message groups.
- Same-tab navigation between archive, dashboard and AI Bridge.
- Reel links open the original Instagram reel; available captured previews remain visible. Offline video playback is not supported.
- Phone-link capture preserves visible numbers. Existing AI prompt phone masking is unchanged.
- Includes the prior 15.5.4 rescan and deletion repairs. Live Instagram verification remains pending.

## Features

### Instagram

<p align="center">
  <img src="Instagram.png" width="900" alt="Rexport Instagram">
</p>

| Tool | What it does |
|---|---|
| Instagram DM Scraper | Extracts conversations from Instagram Direct and saves them to the Local Archive. |
| Local Archive | Stores captured chats, lets you browse conversations and search within a selected chat. |
| Followers & Unfollowers | Analyses followers, following, and follow-back status; supports saved or imported data, filtering, and selected-account unfollow actions. |
| Instagram Insights | Collects visible account insights and post metrics from Instagram Insights pages. |
| Export / Converter | Exports supported chat data as TXT, HTML, or PDF. |
| AI Bridge | Prepares selected conversation content for ChatGPT, Claude, or Gemini. Phone numbers are hidden in AI prompts by default, and prompts can be limited to the latest N messages. |

### WhatsApp

<p align="center">
  <img src="Whatsapp.png" width="900" alt="Rexport WhatsApp">
</p>

| Tool | What it does |
|---|---|
| Chat Import | Imports exported WhatsApp `.txt` chats or supported iPhone `.zip` exports. |
| WhatsApp Web Capture | Captures conversations directly from WhatsApp Web, including currently rendered messages in short chats. |
| Chat Archive & Reader | Lets you browse and read saved conversations in the Local Archive. |
| AI Bridge | Provides reply drafting and situation breakdown using conversation context. |
| AI Prompt Handoff | Prepares selected chat context for ChatGPT, Claude, or Gemini. |

### Gmail

<p align="center">
  <img src="Gmail.png" width="900" alt="Rexport Gmail">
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
  <img src="Frost.png" width="900" alt="Rexport Frost">
</p>

| Tool | What it does |
|---|---|
| Document Extraction | Extracts text from supported PDF, PowerPoint (`.pptx`), Word (`.docx`), HTML, and plain-text files. |
| Website Scraper | Captures website content using the Rexport in-page scraper. |
| Universal Vault | Stores and organises documents, extracted text, and saved content in one place. |
| Cross-Feature Search | Searches across saved Instagram, WhatsApp, Gmail, and Frost content. |
| AI Bridge | Prepares selected material for ChatGPT, Claude, or Gemini. |
| Exam Prep | A dedicated study dashboard for preparing study guides, flashcards, quizzes, and mock exams from uploaded learning materials. |

### Universal Vault

<p align="center">
  <img src="Universal%20Vault.png" width="900" alt="Rexport Universal Vault">
</p>

Universal Vault brings saved content and imported documents together in one searchable archive.

- Organise saved conversations, documents, and extracted content.
- Search and filter stored material.
- Retain original uploaded files alongside extracted text.
- Access saved content across supported Rexport features.

### Exam Prep

<p align="center">
  <img src="Exam%20Prep.png" width="900" alt="Rexport Exam Prep">
</p>

Exam Prep is an integrated study workspace accessible through the Frost dashboard.

- Import PDF, PPTX, DOCX, HTML, and text materials.
- Generate study-guide and revision prompts.
- Prepare flashcards and practice quizzes.
- Create mock exams and review answers.
- Send selected study material to supported AI assistants.

### Backup & Encryption

Rexport includes a Backup & Encryption Centre for exporting and restoring archive data.

- Create password-protected encrypted `.rexport` backups.
- Uses PBKDF2-SHA-256 key derivation and AES-256-GCM encryption.
- Preview backup contents before restoring.
- Restore supported archive records without replacing existing records.
- Supports legacy JSON archive exports.

**Important:** Keep your backup password safe. Encrypted backups cannot be recovered without the correct password.

---

## Support & Donations

Help keep Rexport **FREE and open to everyone**. If you find this tool useful, consider supporting its continued development and maintenance:

- **Support via PayPal:** [paypal.me/JOHANNESWONG888](https://paypal.me/JOHANNESWONG888)
- **DuitNow / Malaysia National QR**

<p align="center">
  <img src="Buy%20Me%20A%20Coffee.jpg" width="220" alt="DuitNow / Malaysia National QR">
</p>

Every contribution is greatly appreciated. Thank you!

