
# 🧹 ChatGPT Date Cleaner

### Clean your history. Keep what matters.

**Official Project Documentation — Version 1.2.1 Beta**

![Version](https://img.shields.io/badge/version-1.2.1-blue)
![Status](https://img.shields.io/badge/status-beta-orange)
![Chrome](https://img.shields.io/badge/browser-Google%20Chrome-blue)
![Manifest](https://img.shields.io/badge/manifest-v3-blue)
![Languages](https://img.shields.io/badge/languages-8-green)
![License](https://img.shields.io/badge/license-MIT-green)

Welcome to the official documentation of **ChatGPT Date Cleaner**, a free and open-source Google Chrome extension designed to help users review, organize, and selectively remove older ChatGPT conversations based on a custom date.

The application offers multilingual support, conversation filtering, CSV exports, and explicit safety confirmations.

> ⚠️ **Important:** ChatGPT Date Cleaner is an independent, unofficial project. It is not affiliated with, endorsed by, or supported by OpenAI.

---

## 📦 Download Latest Version

### ChatGPT Date Cleaner v1.2.1 — Beta

**Release date:** October 23, 2026

[⬇️ Download ChatGPT Date Cleaner v1.2.1](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/releases/tag/v1.2.1)

From the release's **Assets** section, download:

`ChatGPT_Date_Cleaner_Chrome_v1.2.1.zip`

**Important:** Download the extension ZIP, not the automatically generated **Source code (zip)** or **Source code (tar.gz)** archives.

The extension is distributed as an unpacked Chrome extension and requires manual installation in Developer Mode.

---

## ✨ Main Features

| Feature | Description |
|---|---|
| 📅 Custom Date Filtering | Choose the date from which conversations must be preserved |
| 🛡️ Conversation Protection | Exclude conversations created or updated on or after the selected date |
| 🔍 Conversation Scanning | Review available conversation metadata |
| ✅ Selective Processing | Choose which eligible conversations to process |
| 📄 CSV Export | Export candidate titles, dates, links, and selections |
| 🗃️ Archived Conversations | Optionally include archived chats |
| 📁 Project Conversations | Optionally include recognized Project conversations |
| 🌍 Multilingual Interface | Eight interface languages |
| 🪟 Movable Window | Drag the application window around the browser viewport |
| ➖ Minimizable Interface | Collapse the interface into a floating launcher |
| ⚠️ Mandatory Disclaimer | Acknowledge risks and provide typed confirmation before removal |
| 🧪 Test Operation | Try an operation on one selected conversation before larger batches |

---

## 🎨 What's New in Version 1.2.1

Version 1.2.1 introduces the project's **Tech Minimal** visual identity:

- Official Tech Minimal logo.
- Chrome extension icons in 16, 32, 48 and 128 px.
- Updated Manifest V3 icon configuration.
- New GitHub README banner and social preview.
- Updated project documentation.
- MIT open-source license.

The visual identity combines dark navy backgrounds, turquoise accents, and a symbol inspired by conversations, calendar filtering, and selective cleanup.

**This update does not intentionally change the conversation-processing logic introduced in version 1.2.0.**

[View complete version history](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Changelog)

---

## 🌐 Supported Languages

| Language | Native Name |
|---|---|
| 🇮🇹 Italian | Italiano |
| 🇬🇧 English | English |
| 🇪🇸 Spanish | Español |
| 🇷🇺 Russian | Русский |
| 🇯🇵 Japanese | 日本語 |
| 🇨🇳 Chinese (Simplified) | 简体中文 |
| 🇸🇦 Arabic | العربية |
| 🇫🇷 French | Français |

The preferred language is selected on first launch and stored locally.

It can be changed later from the application interface.

---

## 🚀 Quick Installation

1. Download the extension ZIP from [GitHub Releases](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/releases).
2. Extract it into a permanent folder on your computer.
3. Open Google Chrome and navigate to `chrome://extensions`.
4. Enable **Developer Mode**.
5. Click **Load unpacked**.
6. Select the extracted folder that contains `manifest.json`.
7. Open [ChatGPT](https://chatgpt.com) and sign in.
8. Refresh the page and launch ChatGPT Date Cleaner.

For full instructions, read the [Installation Guide](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Installation-Guide).

**Note:** GitHub ZIP installations do not provide automatic extension updates.

---

## 📘 How It Works

### Step 1 — Select Your Language

Choose your preferred language when opening the extension for the first time.

### Step 2 — Choose a Retention Date

Select the date from which conversations must be preserved.

For example, choosing January 1, 2026 protects conversations created or updated on or after that date.

### Step 3 — Configure the Filters

Decide whether to include archived conversations or conversations associated with ChatGPT Projects.

Recognized Project conversations are excluded by default.

### Step 4 — Analyze Conversations

Run the scan to retrieve available conversation metadata and identify eligible conversations.

### Step 5 — Review the Candidates

Review and adjust the candidate selection carefully.

**All eligible conversations are selected by default.**

For large collections, the interface may display only the first 350 candidates while others remain selected.

### Step 6 — Export the CSV

Download the candidate list with titles, timestamps, and selection information.

**The CSV is not a backup of conversation contents.**

### Step 7 — Create a Full Backup

Before attempting removal, export and verify your ChatGPT data using the official data export functionality.

### Step 8 — Test a Single Conversation

Use the single-conversation test operation on an unimportant conversation, after reviewing and accepting the mandatory disclaimer.

### Step 9 — Verify the Result

Check your visible ChatGPT history and run another scan.

Only consider additional operations after verifying the test result.

For detailed instructions, see the [User Guide](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/User-Guide).

---

## 🛡️ Safety First

ChatGPT Date Cleaner includes safeguards intended to reduce the risk of unintended operations:

- Date-based conversation protection.
- Exclusion of conversations with unverifiable timestamps.
- Pre-removal checks of available timestamp information.
- Optional exclusion of recognized Project conversations.
- Backup acknowledgment.
- Mandatory disclaimer acceptance.
- Typed confirmation before processing.
- A stop option between operations.

These safeguards cannot guarantee complete protection against software defects, changes to undocumented ChatGPT interfaces, or unexpected service responses.

### Important Technical Limitation

The extension uses undocumented ChatGPT interfaces.

Its current removal mechanism changes conversation visibility through an internal service request.

**A successful response does not independently prove permanent deletion from OpenAI's systems.**

For official data-management or privacy requests, use OpenAI's own account and privacy tools.

[Read Safety & Disclaimer](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Safety-and-Disclaimer)

---

## 🔒 Privacy

ChatGPT Date Cleaner operates within the user's authenticated ChatGPT browser session.

Version 1.2.1 does not intentionally include a developer-operated analytics or advertising backend.

The extension processes conversation metadata and may retrieve individual conversation records to verify eligibility before an operation.

Language preference is stored locally.

CSV files are downloaded to the user's computer.

Conversation titles, identifiers, and CSV files may contain sensitive personal information.

[Read Privacy Policy](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Privacy-Policy)

---

## 🧪 Development Status

**Current version:** 1.2.1 Beta

Initial checks include:

- Chrome installation.
- Extension icon display.
- Interface launch.
- Conversation scanning.
- Local technical checks using simulated data.

**Live-account removal operations have not been fully validated.**

Compatibility with every ChatGPT account or future service version cannot be guaranteed.

---

## 📚 Documentation

| Page | Description |
|---|---|
| [🏠 Home](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Home) | Project introduction |
| [🚀 Installation Guide](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Installation-Guide) | Installation, updating, and removal |
| [📘 User Guide](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/User-Guide) | Complete operating instructions |
| [⚠️ Safety & Disclaimer](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Safety-and-Disclaimer) | Risks, safeguards, and legal notices |
| [🔒 Privacy Policy](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Privacy-Policy) | Data processing and storage |
| [❓ FAQ & Troubleshooting](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/FAQ-and-Troubleshooting) | Common questions and problem solving |
| [📝 Changelog](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Changelog) | Version history |

---

## 🤝 Community & Contributions

ChatGPT Date Cleaner is distributed under the MIT License.

Community feedback, bug reports, translation suggestions, and technical contributions are welcome.

- [GitHub Repository](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner)
- [Releases](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/releases)
- [Report a Bug](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/issues)
- [MIT License](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/blob/main/LICENSE)

**Security reminder:** Do not publish passwords, authentication tokens, session cookies, private conversations, or other sensitive information in public GitHub Issues.

---

### 🧹 ChatGPT Date Cleaner

**Version:** 1.2.1 Beta

**Platform:** Google Chrome — Manifest V3

**Languages:** 8

**License:** MIT

*Clean your history. Keep what matters.*

*Independent open-source project. Not affiliated with OpenAI.*
