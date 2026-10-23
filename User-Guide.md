
# 📘 User Guide

## ChatGPT Date Cleaner — Version 1.2.1 Beta

**Clean your history. Keep what matters.**

Welcome to the official user manual for **ChatGPT Date Cleaner**, a free and open-source Google Chrome extension designed to help users review, filter, organize, and selectively remove older ChatGPT conversations based on a customizable retention date.

**Current Version:** 1.2.1 Beta

**Platform:** Google Chrome — Manifest V3

**Supported Languages:** 8

**License:** MIT

[⬇️ Download Latest Version](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/releases/tag/v1.2.1)

> ⚠️ **Important:** ChatGPT Date Cleaner is an independent, unofficial Beta extension. It is not affiliated with, endorsed by, or supported by OpenAI.
>
> The extension relies on undocumented ChatGPT interfaces. Its removal mechanism changes conversation visibility, and permanent data erasure has not been independently verified.
>
> Always create a complete backup before attempting removal operations.

---

# 1. Getting Started

Before using ChatGPT Date Cleaner, make sure the extension is installed and enabled.

### Launching the Extension

1. Open Google Chrome.
2. Navigate to https://chatgpt.com.
3. Sign in to your ChatGPT account.
4. Refresh the page if necessary.
5. Locate the floating ChatGPT Date Cleaner launcher.
6. Click the launcher to open the application interface.

The extension operates inside the ChatGPT webpage.

It does not require a separate desktop application.

### First-Time Setup

When opening the extension for the first time, you will be asked to choose your preferred language.

The language preference is stored locally and can be changed later.

For detailed installation instructions, visit:

[Installation Guide](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Installation-Guide)

---

# 2. Understanding the Interface

ChatGPT Date Cleaner is organized around the following workflow:

1. Select your preferred language.
2. Choose a retention date.
3. Configure conversation filters.
4. Analyze available conversations.
5. Review and select eligible conversations.
6. Export the candidate list to CSV.
7. Verify a complete data backup.
8. Test a single conversation.
9. Confirm any additional operations.

The interface also contains controls for moving, minimizing, restoring, and closing the application window.

### Main Controls

| Control | Function |
|---|---|
| Language selector | Change interface language |
| Retention date | Define which conversations must be preserved |
| Include archived chats | Include archived conversations in scanning |
| Include Project chats | Include recognized Project conversations |
| Analyze conversations | Start a conversation scan |
| Download CSV | Export the candidate list |
| Delete 1 test chat | Attempt processing one selected conversation |
| Delete selected chats | Attempt processing the selected candidates |
| Stop | Request interruption of an active operation |
| Minimize | Collapse the interface into a floating launcher |
| Close | Close the application panel when permitted |

Button labels may vary depending on the selected interface language.

---

# 3. Language Selection

ChatGPT Date Cleaner supports eight languages.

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

### Choosing a Language

On first launch:

1. Open the extension.
2. Select your preferred language.
3. Confirm your selection.
4. Continue to the date configuration screen.

### Changing the Language

To change the language later:

1. Open the extension.
2. Click the globe icon in the header.
3. Select another available language.

The interface updates to reflect the selected language.

### Language Storage

Your language preference is stored locally through Chrome extension storage.

The extension does not change the language settings of your ChatGPT account.

---

# 4. Movable and Minimizable Interface

Version 1.2.0 introduced a movable application interface, retained in version 1.2.1.

### Moving the Window

1. Position the mouse pointer over the application's title bar.
2. Click and hold the left mouse button.
3. Drag the window to your preferred position.
4. Release the mouse button.

The application can be repositioned within the browser viewport.

### Minimizing the Window

Click the minimize button in the application header.

The window collapses into a floating launcher.

### Restoring the Window

Click the floating launcher to restore the application interface.

### Moving the Minimized Launcher

The minimized icon can also be dragged to another position.

### Closing the Window

Use the close button to dismiss the application interface.

During an active operation, the application may restrict closing to prevent accidental interruption.

**Recommendation:** Use the Stop control before closing or refreshing the webpage during an operation.

---

# 5. Selecting a Retention Date

The retention date is the most important configuration option.

It determines which conversations should be preserved.

### How the Retention Date Works

Select the date from which conversations must be kept.

**Example: January 1, 2026**

| Conversation | Expected Result |
|---|---|
| Created in 2024, last updated in 2024 | Eligible |
| Created in 2025, last updated in 2025 | Eligible |
| Created in 2024, last updated in 2026 | Protected |
| Created on January 1, 2026 | Protected |
| Created after January 1, 2026 | Protected |
| Missing required date information | Excluded |

### Date Protection Rule

A conversation is eligible only if:

- Its creation date is earlier than the selected cutoff.
- Its latest modification date is earlier than the selected cutoff.

The selected date itself is included in the protected period.

### Time Zone

Date comparisons use the browser's local time zone.

The extension displays the applicable time zone near the date configuration.

### Changing the Retention Date

You may choose a different retention date whenever needed.

Changing the date invalidates the previous scan.

You must run a new scan before another removal operation.

**Important:** Never rely on an old scan after changing the cutoff date.

---

# 6. Conversation Filters

Before scanning, review the available filtering options.

## Include Archived Chats

This option is enabled by default.

When enabled, the extension attempts to include archived conversations in its analysis.

Disable the option if you do not want archived conversations considered.

## Include Project Chats

This option is disabled by default.

When disabled, conversations recognized as belonging to ChatGPT Projects are excluded.

Enable it only if you intentionally want Project conversations to be included.

### Important Limitation

Project identification depends on metadata returned by ChatGPT's undocumented interfaces.

Not every Project association is guaranteed to be detected.

Always inspect the candidate list.

### Changing Filters

Changing either filtering option requires a new scan before removal controls can be used.

---

# 7. Scanning Conversations

Once the retention date and filters are configured, you can begin analyzing the conversation history.

### Procedure

1. Open ChatGPT Date Cleaner.
2. Verify the retention date.
3. Configure archived and Project filters.
4. Click **Analyze Conversations**.
5. Review the results displayed by the application.

### Information Retrieved

The extension attempts to retrieve available conversation metadata, including:

- Conversation title.
- Conversation identifier.
- Creation timestamp.
- Last modification timestamp.
- Archived status.
- Project association, where available.

### Scan Results

After scanning, the application displays a summary.

| Result | Meaning |
|---|---|
| Conversations found | Total unique conversations detected |
| Eligible candidates | Conversations matching the date filter |
| Protected conversations | Conversations excluded by the retention date |
| Missing dates | Conversations excluded because timestamps are unavailable |
| Excluded Project chats | Recognized Project conversations excluded by configuration |

### Important

**Scanning does not remove or modify conversations.**

It is a read-oriented operation intended to identify candidates.

If a scan returns incomplete information or reports an error, do not attempt to bypass the safety checks.

---

# 8. Reviewing the Conversation List

After a successful scan, the extension displays eligible conversations in a table.

### Available Columns

- Selection checkbox.
- Conversation title.
- Creation date.
- Last modification date.

### Opening a Conversation

Clicking a conversation title opens the corresponding ChatGPT conversation in a new browser tab.

This allows you to review its contents before deciding whether to preserve it.

### Default Selection

**All eligible conversations are selected by default after a successful scan.**

This behavior requires particular attention.

You should review the selection before attempting any removal operation.

### Selecting or Deselecting Conversations

Each visible conversation has an individual checkbox.

- Checked: included in the selected candidates.
- Unchecked: excluded from the selected candidates.

The table header checkbox can be used to select or deselect the candidate list.

---

# 9. Important Limitation for Large Conversation Lists

To maintain interface performance, the current Beta limits the number of candidate rows displayed simultaneously.

### Display Limit

The application displays a maximum of 350 conversation rows.

If the scan identifies more than 350 eligible conversations, the additional candidates may not be individually visible in the table.

### Critical Safety Information

**Candidates beyond the visible 350 rows may remain selected.**

For example:

- Eligible conversations: 600.
- Visible rows: 350.
- Initially selected conversations: 600.

The absence of a conversation from the visible table does not necessarily mean that it has been excluded.

### Recommended Precautions

- Review the complete CSV export.
- Use smaller retention-date ranges where practical.
- Avoid processing large selections without verification.
- Check the selected candidate count before confirming an operation.

Never assume that reviewing only the visible rows is sufficient for a large collection.

---

# 10. Exporting the CSV File

ChatGPT Date Cleaner can generate a CSV file containing information about eligible conversations.

### Procedure

1. Complete a successful scan.
2. Review the candidate list.
3. Adjust the selection if necessary.
4. Click **Download CSV List**.
5. Save the downloaded file.

### CSV Information

The export may include:

| Field | Description |
|---|---|
| Selected | Whether the candidate is currently selected |
| Title | Conversation title |
| Created | Creation date |
| Updated | Last modification date |
| URL | Conversation link |
| Retention date | Cutoff used during the scan |

The CSV is generated locally in the browser.

### Opening the CSV in Excel

The exported file uses UTF-8 encoding and semicolon-separated fields.

If Microsoft Excel displays all values in one column, import the file using the semicolon delimiter.

### Important Warning

**The CSV is not a backup of conversation contents.**

It contains metadata rather than complete conversation messages.

### Selection Changes

Changing the candidate selection invalidates the previous CSV export for the removal workflow.

Download a new CSV after changing the selection.

### Privacy Recommendation

Conversation titles and links may contain personal information.

Store exported files securely and avoid sharing them publicly.

---

# 11. Creating a Complete ChatGPT Backup

Before using any removal function, create and verify a complete backup of your ChatGPT data.

### Recommended Backup Procedure

1. Open ChatGPT.
2. Open your account settings.
3. Navigate to **Data Controls**.
4. Select **Export Data**.
5. Follow the instructions provided by ChatGPT.
6. Download the export when it becomes available.
7. Verify that the export contains your important conversations.
8. Store the backup in a secure location.

Official OpenAI instructions:

[Exporting Your ChatGPT History and Data](https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data)

### Backup Confirmation

The extension requires an acknowledgment that a backup has been saved before enabling removal operations.

This confirmation is provided by the user.

The extension cannot independently verify that a backup is complete or recoverable.

**Do not select the backup confirmation checkbox unless you have actually completed and verified your backup.**

---

# 12. Testing a Single Conversation

Before processing multiple conversations, always begin with one unimportant conversation.

### Recommended Procedure

1. Select the intended retention date.
2. Run a successful scan.
3. Review the eligible conversations.
4. Select an unimportant conversation.
5. Export the updated CSV.
6. Confirm that a complete ChatGPT backup exists.
7. Click **Delete 1 Test Chat**.
8. Review the mandatory disclaimer.
9. Complete the required consent confirmation.
10. Verify the result in ChatGPT.

### Which Conversation Is Processed?

The test operation uses the first conversation in the currently selected candidate list.

If you want to test a specific conversation, review the selection carefully before proceeding.

### Important Warning

The test operation is a real operation, not a simulation.

It may cause the selected conversation to disappear from the visible ChatGPT history.

Use only a conversation you are prepared to lose access to.

---

# 13. Mandatory Disclaimer and Confirmation

Before a removal operation, ChatGPT Date Cleaner displays a safety confirmation dialog.

### Purpose

The disclaimer explains:

- The experimental nature of the software.
- The risks associated with conversation removal.
- The need for a complete backup.
- The limitations of unofficial ChatGPT interfaces.
- The absence of guaranteed recovery.
- Applicable limitations of developer responsibility.

### Confirmation Procedure

To proceed, users must:

1. Read the disclaimer.
2. Select the required acknowledgment checkbox.
3. Enter the exact confirmation phrase displayed.
4. Click the final confirmation button.

The required phrase may vary according to the selected language and number of conversations.

### Cancellation

Clicking **Cancel** closes the confirmation dialog without initiating the requested removal operation.

### Legal Notice

The disclaimer is intended to inform users and reduce accidental operations.

It does not eliminate legal rights or liabilities that cannot lawfully be excluded.

For detailed legal information:

[Safety & Disclaimer](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Safety-and-Disclaimer)

---

# 14. Processing Multiple Conversations

Bulk operations should only be attempted after careful review and successful testing.

### Procedure

1. Verify your retention date.
2. Configure conversation filters.
3. Run a new scan.
4. Review the candidate list.
5. Adjust selections.
6. Download the latest CSV.
7. Verify your complete backup.
8. Select the backup acknowledgment checkbox.
9. Click **Delete Selected Chats**.
10. Review the mandatory disclaimer.
11. Enter the requested confirmation phrase.
12. Confirm the operation.

### Sequential Processing

The extension processes selected conversations sequentially.

It does not intentionally initiate all selected operations simultaneously.

### Additional Verification

Before processing an individual conversation, the extension attempts to retrieve current metadata.

It checks the conversation's creation and modification timestamps against the selected cutoff date.

If the timestamps cannot be verified, processing is designed to stop.

Processing may also stop if the conversation is identified as belonging to an excluded Project.

### Important Technical Limitation

The current Beta uses an undocumented conversation visibility-change operation.

**A successful request does not independently demonstrate permanent deletion from OpenAI's systems.**

The extension does not offer an undo function.

---

# 15. Stopping an Operation

During an active scan or removal process, the application provides a Stop control.

### How to Stop

Click **Stop**.

The extension requests that the operation be interrupted.

### Important Limitations

- A request already being processed may complete.
- Previously processed conversations are not automatically restored.
- Stopping does not provide an undo function.
- The final state must be verified through a new scan.

### After Stopping

1. Review the displayed status message.
2. Check your visible ChatGPT history.
3. Run a new scan.
4. Export a fresh CSV if needed.

Do not assume that stopping has reversed operations already completed.

---

# 16. Understanding Status Messages

The application may display informational messages or errors.

| Message or Condition | Meaning |
|---|---|
| Scan complete | Conversation analysis finished |
| No eligible conversations | No candidates matched the current filters |
| Missing timestamps | Some conversations were excluded for safety |
| Retention date changed | A new scan is required |
| Selection changed | A new CSV export is required |
| Backup not confirmed | Removal controls remain unavailable |
| Operation cancelled | The current confirmation was cancelled |
| Operation stopped | Processing was interrupted |
| HTTP 401 | Authentication may be unavailable |
| HTTP 403 | Request rejected by the service |
| HTTP 429 | Request rate limit encountered |
| HTTP 500 | Server or service error |
| Metadata verification failed | A safety check could not be completed |

Exact message wording may differ depending on the selected language.

---

# 17. Common Problems

## The Scan Finds No Conversations

Check that:

- You are signed in to ChatGPT.
- The selected retention date is correct.
- Archived conversation scanning is configured appropriately.
- Project conversation filtering matches your intentions.
- ChatGPT is working normally.

Refresh the page and run a new scan.

## Removal Buttons Are Disabled

Verify that:

- A successful scan has completed.
- At least one eligible conversation is selected.
- A current CSV export has been downloaded.
- The backup acknowledgment is selected.
- No operation is already running.
- The date and filters have not changed since the scan.

Do not bypass safety checks.

## HTTP 429 — Too Many Requests

ChatGPT may have applied a request limit.

Stop processing and avoid repeated immediate retries.

Do not attempt to circumvent service restrictions.

## The Operation Stops Unexpectedly

Possible causes include:

- Expired session.
- Rate limiting.
- Missing timestamps.
- Unexpected API changes.
- Server errors.
- User-requested interruption.

Some previous operations may already have completed.

Run a new scan before taking further action.

## A Conversation Remains Visible

A request may have failed or the service may have behaved differently than expected.

Do not repeatedly submit requests without reviewing the status and performing a new scan.

For additional help:

[FAQ & Troubleshooting](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/FAQ-and-Troubleshooting)

---

# 18. Privacy and Security

ChatGPT Date Cleaner operates within the authenticated ChatGPT browser session.

According to the v1.2.1 implementation:

- The extension does not intentionally include advertising integrations.
- It does not intentionally include developer-operated analytics.
- The language preference is stored locally.
- Conversation metadata is processed within the active browser session.
- CSV files are generated and downloaded locally.
- Authentication data is not intentionally stored in persistent extension storage.

The extension communicates with ChatGPT to retrieve conversation information and perform user-confirmed operations.

### Sensitive Information

Never publish or share:

- ChatGPT passwords.
- Authentication tokens.
- Session cookies.
- Private conversation content.
- Sensitive CSV exports.

For additional information:

[Privacy Policy](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Privacy-Policy)

---

# 19. Recommended Safe Workflow

For safer operation, follow these recommendations.

### Preparation

- Install the latest available version.
- Confirm that ChatGPT works normally.
- Export and verify your complete account data.

### Configuration

- Choose the intended retention date.
- Review archived and Project conversation filters.

### Analysis

- Run a new scan.
- Review eligible candidates.
- Check the selected conversation count.
- Download the CSV.

### Testing

- Select an unimportant conversation.
- Perform the single-conversation test.
- Verify the visible result.

### Controlled Processing

- Prefer small, reviewable selections.
- Review the mandatory disclaimer.
- Confirm operations intentionally.
- Check results after processing.

### Final Verification

- Run another scan.
- Review remaining conversations.
- Preserve your backup securely.

---

# 20. Important Technical Limitations

ChatGPT Date Cleaner uses undocumented ChatGPT service interfaces.

These interfaces are not part of a guaranteed public integration contract.

OpenAI may change them without notice.

Potential consequences include:

- Failed scans.
- Incomplete metadata.
- Unexpected service errors.
- Changes to conversation visibility behavior.
- Temporary or permanent incompatibility.

The developer cannot guarantee that every conversation will be correctly identified or processed.

### Permanent Data Erasure

The current Beta cannot independently verify permanent server-side deletion.

For official data deletion or privacy requests, users should consult OpenAI's official tools.

---

# 21. Updating the Extension

GitHub installations do not automatically update when new versions are released.

### Update Procedure

1. Open GitHub Releases.
2. Download the latest extension ZIP.
3. Extract it into a separate directory.
4. Open `chrome://extensions`.
5. Disable or remove the previous unpacked installation.
6. Click **Load unpacked**.
7. Select the new folder containing `manifest.json`.
8. Verify the displayed version.
9. Refresh ChatGPT.

Latest release:

[Download v1.2.1 Beta](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/releases/tag/v1.2.1)

---

# 22. Reporting Bugs and Requesting Features

Community feedback is welcome.

Use the GitHub Issues section to report reproducible problems or propose improvements.

[GitHub Issues](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/issues)

### Recommended Bug Report

Include:

- Extension version.
- Chrome version.
- Operating system.
- Problem description.
- Steps to reproduce.
- Expected behavior.
- Actual behavior.
- Non-sensitive error messages.

Do not include credentials, session tokens, or private conversations.

---

# 23. Additional Documentation

| Page | Description |
|---|---|
| [Home](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Home) | Project overview |
| [Installation Guide](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Installation-Guide) | Installation and updates |
| [Safety & Disclaimer](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Safety-and-Disclaimer) | Safety and legal information |
| [Privacy Policy](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Privacy-Policy) | Privacy and data processing |
| [FAQ & Troubleshooting](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/FAQ-and-Troubleshooting) | Common problems and solutions |
| [Changelog](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Changelog) | Version history |

---

# 24. License and Disclaimer

ChatGPT Date Cleaner is distributed under the MIT License.

[View MIT License](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/blob/main/LICENSE)

The software is provided "as is", subject to applicable law.

ChatGPT Date Cleaner is independent and is not affiliated with OpenAI.

Nothing in this documentation excludes legal rights or liabilities that cannot lawfully be excluded.

---

### 🧹 ChatGPT Date Cleaner

**Version:** 1.2.1 Beta

**Platform:** Google Chrome — Manifest V3

**Languages:** 8

**License:** MIT

**Official Repository:**

https://github.com/djpv10z-blip/Chat-GPT-date-cleaner

*Clean your history. Keep what matters.*

*Independent open-source project. Not affiliated with OpenAI.*

[← Installation Guide](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Installation-Guide) | [Home](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Home) | [Safety & Disclaimer →](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Safety-and-Disclaimer)
