
# 🚀 Installation Guide

## ChatGPT Date Cleaner — Version 1.2.1 Beta

Welcome to the official installation guide for **ChatGPT Date Cleaner**, a free and open-source Chrome extension designed to help users review, organize, and selectively remove older ChatGPT conversations based on a custom date.

**Current Version:** 1.2.1 Beta

**Platform:** Google Chrome

**Manifest:** V3

**License:** MIT

> ⚠️ **Important:** ChatGPT Date Cleaner is an unofficial, experimental extension. It is not affiliated with, endorsed by, or supported by OpenAI. The extension uses undocumented ChatGPT interfaces that may change without notice.

---

## 1. System Requirements

Before installing ChatGPT Date Cleaner, make sure you have:

- A computer running Windows, macOS, or Linux.
- A recent version of Google Chrome supporting Manifest V3.
- An active ChatGPT account.
- An internet connection.
- Permission to install unpacked Chrome extensions.

No additional applications or external libraries are required.

**Supported browser:** Google Chrome.

Other Chromium-based browsers may work but have not been officially validated.

---

## 2. Download the Latest Version

The extension is available through the official GitHub repository.

### Latest Release

**ChatGPT Date Cleaner v1.2.1 Beta**

[⬇️ Download Latest Release](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/releases/tag/v1.2.1)

### Download Instructions

1. Open the release page.
2. Scroll to the **Assets** section.
3. Locate the following file:

   `ChatGPT_Date_Cleaner_Chrome_v1.2.1.zip`

4. Click the filename to download it.
5. Save the ZIP archive to your computer.

**Important:** Download the Chrome extension ZIP, not GitHub's automatically generated "Source code (zip)" or "Source code (tar.gz)" archives.

---

## 3. Extract the ZIP Archive

Before installing the extension, extract the downloaded archive.

### Windows

1. Locate the downloaded ZIP file.
2. Right-click the archive.
3. Select **Extract All**.
4. Choose a permanent destination folder.
5. Confirm extraction.

### macOS

1. Locate the ZIP archive in Finder.
2. Double-click it to extract the contents.
3. Move the extracted directory to a permanent location.

### Linux

Extract the archive using your file manager or a compatible ZIP utility.

### Expected Extension Files

The extracted extension should contain the following essential files:

- `manifest.json`
- `content.js`
- `locales.js`
- `assets/icon16.png`
- `assets/icon32.png`
- `assets/icon48.png`
- `assets/icon128.png`

Additional documentation and branding resources may also be included.

**Do not delete or relocate the installation folder while Chrome is using the unpacked extension.**

---

## 4. Enable Chrome Developer Mode

ChatGPT Date Cleaner is currently distributed through GitHub rather than the Chrome Web Store.

Manual installation requires Developer Mode.

### Procedure

1. Open Google Chrome.
2. Enter the following address:

   `chrome://extensions`

3. Press Enter.
4. Locate the **Developer mode** switch.
5. Enable Developer Mode.

Chrome will display additional extension management options.

---

## 5. Install ChatGPT Date Cleaner

Once Developer Mode is enabled:

1. Click **Load unpacked**.
2. Navigate to the extracted extension directory.
3. Select the folder containing `manifest.json`.
4. Confirm the folder selection.

Chrome should now display the extension.

### Expected Information

**Name:** ChatGPT Date Cleaner

**Version:** 1.2.1

**Manifest:** V3

The extension should display its official Tech Minimal icon.

### Official Extension Icon

Version 1.2.1 introduces the official project icon featuring:

- A conversation bubble.
- A calendar symbol.
- A selective cleaning element.
- Dark navy and turquoise colors.

If the extension loads correctly, make sure its toggle is enabled.

**Note:** The current extension runs inside the ChatGPT webpage. It does not require a separate toolbar popup.

---

## 6. Launch ChatGPT Date Cleaner

After installation:

1. Open [ChatGPT](https://chatgpt.com).
2. Sign in to your account.
3. Refresh the page if ChatGPT was already open.
4. Locate the floating launcher for ChatGPT Date Cleaner.
5. Click the launcher to open the application.

The extension interface appears inside the ChatGPT webpage.

It does not open a separate desktop application.

---

## 7. First-Time Language Configuration

On first launch, the extension asks you to select a preferred interface language.

### Supported Languages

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

Select your preferred language to continue.

The selected language is saved locally using Chrome extension storage.

### Changing the Language

You can change the language later using the globe icon in the application's interface.

The language selection does not change the language of your ChatGPT account.

---

## 8. Selecting a Retention Date

ChatGPT Date Cleaner allows users to specify the date from which conversations should be preserved.

The date is selected through the application's calendar interface.

### Example

**Selected retention date: January 1, 2026**

| Conversation | Expected Classification |
|---|---|
| Created in 2024, updated in 2024 | Eligible |
| Created in 2025, updated in 2025 | Eligible |
| Created in 2024, updated in 2026 | Protected |
| Created January 1, 2026 | Protected |
| Created after January 1, 2026 | Protected |
| Missing required date information | Excluded |

A conversation is eligible only when both its creation date and its last modification date are earlier than the selected cutoff.

The selected date itself belongs to the protected period.

Date comparisons use the browser's local time zone.

### Changing the Date

Users can change the retention date through the application.

Changing the date invalidates the previous scan.

A new analysis is required before attempting another removal operation.

---

## 9. Configuring Conversation Filters

Before analyzing conversations, review the available filtering options.

### Include Archived Conversations

This option allows the application to attempt to include archived ChatGPT conversations.

It is enabled by default.

### Include Project Conversations

This option allows the application to consider conversations associated with ChatGPT Projects.

It is disabled by default.

**Important:** Project identification relies on available ChatGPT metadata and may not detect every association.

Always review the candidate list before taking action.

---

## 10. Scanning Conversations

Click the application's **Analyze Conversations** button.

The extension attempts to retrieve conversation metadata from the authenticated ChatGPT session.

Available information may include:

- Conversation title.
- Conversation identifier.
- Creation timestamp.
- Last modification timestamp.
- Archived status.
- Project association.

### Scan Results

The application displays information about:

- Total conversations found.
- Conversations eligible under the selected date.
- Conversations protected by the retention date.
- Conversations excluded because of missing dates.
- Recognized Project conversations excluded by the current filters.

**A scan does not remove conversations.**

If a scan fails or returns incomplete information, do not bypass the application's safety checks.

---

## 11. Reviewing Conversation Selections

After a successful scan, eligible conversations are displayed in a table.

The table includes:

- Selection checkbox.
- Conversation title.
- Creation date.
- Last modification date.

### Default Selection

**All eligible conversations are selected automatically.**

Users must review the selection and deselect conversations they wish to preserve.

### Large Conversation Collections

For performance reasons, the application displays a maximum of 350 candidate rows.

If more conversations are eligible, additional candidates may remain selected even though they are not visible in the table.

The CSV export includes the full candidate list.

**Recommendation:** Review the complete CSV and prefer smaller, manageable selections before attempting removal operations.

---

## 12. Exporting the Conversation List

Click **Download CSV List**.

The extension generates a CSV file containing candidate conversation information.

The export may include:

- Selected status.
- Conversation title.
- Creation date.
- Last modification date.
- Conversation URL.
- Retention cutoff date.

The CSV is generated locally in the browser.

### Important Warning

**The CSV file is not a backup of conversation contents.**

It contains metadata and links, not complete conversation messages.

Users should store exported CSV files securely because conversation titles and URLs may contain personal information.

---

## 13. Creating a Complete ChatGPT Backup

Before attempting to remove conversations, create and verify a full export of your ChatGPT data.

### Recommended Procedure

1. Open ChatGPT.
2. Open your account settings.
3. Select **Data Controls**.
4. Locate **Export Data**.
5. Request a data export.
6. Follow the instructions provided by ChatGPT.
7. Download the export when it becomes available.
8. Check that it contains the information you need.
9. Store the backup securely.

The export option may depend on your ChatGPT account or workspace type.

For official instructions, visit:

[OpenAI — Exporting Your ChatGPT History and Data](https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data)

### Backup Confirmation

ChatGPT Date Cleaner requires users to acknowledge that they have saved a complete data backup before removal controls become available.

The extension cannot independently verify the backup's completeness.

---

## 14. Testing a Single Conversation

Before attempting bulk removal, users should first test the extension on one unimportant conversation.

### Procedure

1. Complete a successful scan.
2. Review the selected conversations.
3. Export the CSV list.
4. Verify your complete ChatGPT backup.
5. Select the backup confirmation checkbox.
6. Click the single-conversation test button.
7. Read the mandatory disclaimer.
8. Select the acknowledgment checkbox.
9. Enter the exact confirmation phrase requested.
10. Confirm the operation.

### Mandatory Safety Disclaimer

The confirmation dialog explains:

- The experimental nature of the extension.
- Risks of losing access to conversations.
- The importance of maintaining backups.
- The limitations of undocumented ChatGPT interfaces.
- Applicable limitations of developer responsibility.

The confirmation cannot proceed unless the required acknowledgment and typed confirmation are completed.

### Verify the Result

After the test:

1. Check your visible ChatGPT conversation history.
2. Run a new scan.
3. Review the updated results.

Do not interpret a successful server response as independent evidence of permanent data erasure.

---

## 15. Bulk Conversation Processing

Bulk operations should only be considered after successful testing and careful review.

### Recommended Workflow

1. Choose the intended retention date.
2. Configure archived and Project conversation filters.
3. Run a new scan.
4. Review eligible conversations.
5. Adjust the selection.
6. Export the current CSV list.
7. Verify a complete backup.
8. Confirm the backup acknowledgment.
9. Click the bulk removal button.
10. Read the disclaimer.
11. Enter the required confirmation phrase.
12. Confirm the requested operation.

The extension processes selected conversations sequentially.

### Important Limitation

Version 1.2.1 currently uses an undocumented ChatGPT operation that changes conversation visibility.

**Permanent deletion from OpenAI's systems is not independently verified or guaranteed.**

The extension does not provide an undo function.

---

## 16. Moving and Minimizing the Interface

ChatGPT Date Cleaner includes a movable floating interface.

### Move the Application

Drag the application's title bar to reposition the window within the browser viewport.

### Minimize the Application

Click the minimize button.

The interface collapses into a small floating icon.

### Restore the Application

Click the floating icon to reopen the window.

### During Active Operations

Use the application's Stop function to request an interruption.

A request already being processed may complete before the stop takes effect.

Avoid refreshing or closing the browser tab during active operations.

---

## 17. Updating the Extension

Extensions installed manually from GitHub do not automatically update when a new GitHub Release is published.

### Manual Update Procedure

1. Open the project's GitHub Releases page.
2. Download the new release ZIP.
3. Extract it into a separate folder.
4. Open `chrome://extensions`.
5. Disable or remove the previous unpacked installation.
6. Select **Load unpacked**.
7. Choose the new folder containing `manifest.json`.
8. Verify the displayed version.
9. Refresh ChatGPT.

Removing and reinstalling an unpacked extension may reset locally stored preferences.

Your ChatGPT conversations remain associated with your ChatGPT account, not with the extension installation folder.

### Verify the Version

The current release should display:

**ChatGPT Date Cleaner — Version 1.2.1**

---

## 18. Uninstalling the Extension

To uninstall ChatGPT Date Cleaner:

1. Open `chrome://extensions`.
2. Locate ChatGPT Date Cleaner.
3. Click **Remove**.
4. Confirm the removal.
5. Optionally delete the extracted installation folder.

Uninstalling the extension does not undo previous conversation operations.

---

## 19. Troubleshooting

### The extension does not appear in Chrome

- Confirm that the extension is enabled.
- Verify that the correct folder was selected.
- Check for errors in `chrome://extensions`.
- Refresh the ChatGPT webpage.

### The application does not appear on ChatGPT

- Confirm that you are using `https://chatgpt.com`.
- Verify that you are signed in.
- Check whether the extension is enabled.
- Refresh the ChatGPT tab.
- Review any errors displayed by Chrome.

### Chrome reports a manifest error

Make sure the extension folder contains:

- `manifest.json`
- `content.js`
- `locales.js`
- The icon files referenced in the manifest.

Download and extract the release archive again if files are missing.

### The scan finds no conversations

Possible reasons include:

- Incorrect retention date.
- Expired ChatGPT session.
- Archived conversations excluded from the scan.
- Project conversations excluded by the filter.
- Changes to ChatGPT's undocumented interfaces.

Verify the settings and try a new scan.

### Removal buttons are disabled

Check that:

- A successful scan has completed.
- At least one eligible conversation is selected.
- The CSV export is current.
- The backup acknowledgment is selected.
- No operation is already running.
- The retention date and filters have not changed.

Do not bypass safety checks.

### The extension reports HTTP 429

The service may have applied a rate limit.

Stop processing and avoid repeatedly retrying requests.

### The operation stops unexpectedly

Some requests may already have been processed.

Run a new scan to verify the remaining conversations.

Never assume that an interrupted operation has been completely reversed.

---

## 20. Privacy and Security

ChatGPT Date Cleaner operates within the user's authenticated ChatGPT browser session.

According to the v1.2.1 implementation:

- The extension does not intentionally include third-party advertising or analytics services.
- The selected language is stored locally.
- Conversation metadata is processed in the browser session.
- CSV exports are downloaded locally.
- Authentication information is not intentionally saved in persistent extension storage.

The extension communicates with ChatGPT to retrieve conversation information and perform user-confirmed operations.

Never share passwords, authentication tokens, session cookies, or private conversation contents.

For additional information, read the project's Privacy Policy.

[Read Privacy Policy](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Privacy-Policy)

---

## 21. Disclaimer

ChatGPT Date Cleaner is independent, unofficial, experimental software.

It is not affiliated with OpenAI.

The developer cannot guarantee:

- Uninterrupted compatibility.
- Accurate identification of every conversation.
- Correct behavior following ChatGPT API changes.
- Permanent deletion of conversation data.
- Recovery of conversations affected by an operation.

The software is distributed under the MIT License.

Any applicable warranty disclaimers and limitations of liability operate only to the extent permitted by law.

Nothing in the documentation excludes non-waivable legal rights or liabilities.

[Read Safety & Disclaimer](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Safety-and-Disclaimer)

---

## 22. Additional Documentation

| Page | Description |
|---|---|
| [Home](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Home) | Project overview |
| [User Guide](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/User-Guide) | Complete operating manual |
| [Safety & Disclaimer](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Safety-and-Disclaimer) | Safety and legal information |
| [Privacy Policy](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Privacy-Policy) | Data processing information |
| [FAQ & Troubleshooting](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/FAQ-and-Troubleshooting) | Common problems and solutions |
| [Changelog](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Changelog) | Version history |

---

## 23. Community and Support

For technical questions, bug reports, and feature requests, use the project's GitHub Issues section.

[Report an Issue](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/issues)

For downloads and updates:

[View All Releases](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/releases)

For the source code:

[Official GitHub Repository](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner)

---

### 🧹 ChatGPT Date Cleaner

**Current Version:** 1.2.1 Beta

**Platform:** Google Chrome

**Manifest:** V3

**Supported Languages:** 8

**License:** MIT

*Clean your history. Keep what matters.*

*Independent open-source project. Not affiliated with OpenAI.*

[← Back to Home](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Home) | [User Guide →](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/User-Guide)
