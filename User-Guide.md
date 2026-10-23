<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>📘 User Guide</span></h1><h2><span>ChatGPT Date Cleaner — v1.2.0 Beta</span></h2><p><span>Welcome to the official user manual for </span><strong><span>ChatGPT Date Cleaner</span></strong><span>, an independent Chrome extension that helps users review, filter, and remove older ChatGPT conversations using a customizable date.</span></p><p><strong><span>Take control of your conversation history.</span></strong></p><blockquote><p><span>⚠️ </span><strong><span>Beta software:</span></strong><span> ChatGPT Date Cleaner uses undocumented ChatGPT interfaces. Always create a full data backup and test the extension before performing bulk operations.</span></p></blockquote><div><hr></div><h2><span>1. Getting Started</span></h2><p><span>After installing the extension, open </span><a href="https://chatgpt.com/"><span>ChatGPT</span></a><span> and sign in to your account.</span></p><p><span>Locate the floating </span><strong><span>Chat cleanup</span></strong><span> launcher and click it to open the application.</span></p><h3><span>First Launch</span></h3><p><span>When launching the extension for the first time, you must select your preferred interface language.</span></p><p><span>The available languages are:</span></p>
Language | Native Name
-- | --
Italian | Italiano
English | English
Spanish | Español
Russian | Русский
Japanese | 日本語
Chinese | 简体中文
Arabic | العربية
French | Français

<p><span>If an error occurs, read the displayed message rather than repeatedly triggering the operation.</span></p><p><span>For HTTP 429 errors, do not immediately retry.</span></p><div><hr></div><h2><span>13. Recommended Safe Workflow</span></h2><p><span>For new users, the recommended procedure is:</span></p><p><strong><span>Preparation</span></strong></p><ul><li><p><span>Export and verify all ChatGPT data.</span></p></li><li><p><span>Choose the correct cutoff date.</span></p></li><li><p><span>Leave Project conversations excluded unless intentionally needed.</span></p></li></ul><p><strong><span>Review</span></strong></p><ul><li><p><span>Analyze conversations.</span></p></li><li><p><span>Examine the candidate list.</span></p></li><li><p><span>Export the CSV.</span></p></li><li><p><span>Reduce the selection when necessary.</span></p></li></ul><p><strong><span>Testing</span></strong></p><ul><li><p><span>Remove only one unimportant test chat.</span></p></li><li><p><span>Verify the result within ChatGPT.</span></p></li><li><p><span>Run a new analysis.</span></p></li></ul><p><strong><span>Controlled operation</span></strong></p><ul><li><p><span>Recheck the selected conversations.</span></p></li><li><p><span>Download a new CSV if the selection changed.</span></p></li><li><p><span>Accept the disclaimer only after reviewing it.</span></p></li><li><p><span>Prefer smaller batches over removing hundreds of conversations at once.</span></p></li><li><p><span>Verify the visible history again afterward.</span></p></li></ul><div><hr></div><h2><span>14. Privacy and Data Handling</span></h2><p><span>ChatGPT Date Cleaner uses the existing authenticated ChatGPT browser session.</span></p><p><span>According to the v1.2.0 source code:</span></p><ul><li><p><span>The extension runs on </span><code><span>chatgpt.com</span></code><span>.</span></p></li><li><p><span>It does not include third-party advertising or analytics.</span></p></li><li><p><span>The chosen language is stored locally.</span></p></li><li><p><span>Conversation metadata is processed within the browser session.</span></p></li><li><p><span>Exported CSV files are saved locally.</span></p></li><li><p><span>Authentication credentials are not intentionally sent to third-party services.</span></p></li></ul><p><span>The extension does communicate with ChatGPT's own service to retrieve and modify conversation information.</span></p><p><span>See the </span><a href="https://chatgpt.com/c/Privacy-Policy"><span>Privacy Policy</span></a><span> for more information.</span></p><div><hr></div><h2><span>15. Limitations and Disclaimer</span></h2><p><span>ChatGPT Date Cleaner is independent, unofficial, experimental software.</span></p><p><span>It is not affiliated with, endorsed by, or supported by OpenAI.</span></p><p><span>The developer cannot guarantee continued compatibility with ChatGPT's undocumented interfaces, the accuracy of all retrieved metadata, or permanent deletion of conversations.</span></p><p><span>The software is provided </span><strong><span>"as is"</span></strong><span>, without warranties to the extent permitted by applicable law.</span></p><p><span>Nothing in this documentation removes consumer rights or other rights and liabilities that cannot legally be excluded.</span></p><div><hr></div><h2><span>Need Help?</span></h2><p><span>For installation problems, see the </span><a href="https://chatgpt.com/c/Installation-Guide"><span>Installation Guide</span></a><span>.</span></p><p><span>For technical issues, consult </span><a href="https://chatgpt.com/c/FAQ-and-Troubleshooting"><span>FAQ &amp; Troubleshooting</span></a><span>.</span></p><p><span>For safety information, read </span><a href="https://chatgpt.com/c/Safety-and-Disclaimer"><span>Safety &amp; Disclaimer</span></a><span>.</span></p><p><span>You may also report reproducible problems through the GitHub repository's </span><strong><span>Issues</span></strong><span> section. Never disclose private conversations, passwords, session cookies, or authentication tokens.</span></p><div><hr></div><p><strong><span>ChatGPT Date Cleaner — v1.2.0 Beta</span></strong></p><p><em><span>Clean your history. Keep what matters.</span></em></p><p><a href="https://chatgpt.com/c/Installation-Guide"><span>← Installation Guide</span></a><span> | </span><a href="https://chatgpt.com/c/Home"><span>Home</span></a><span> | </span><a href="https://chatgpt.com/c/Safety-and-Disclaimer"><span>Safety &amp; Disclaimer →</span></a></p></body></html><!--EndFragment-->
</body>
</html># 📘 User Guide

## ChatGPT Date Cleaner — v1.2.0 Beta

Welcome to the official user manual for **ChatGPT Date Cleaner**, an independent Chrome extension that helps users review, filter, and remove older ChatGPT conversations using a customizable date.

**Take control of your conversation history.**

> ⚠️ **Beta software:** ChatGPT Date Cleaner uses undocumented ChatGPT interfaces. Always create a full data backup and test the extension before performing bulk operations.

---

## 1. Getting Started

After installing the extension, open [[ChatGPT](https://chatgpt.com/)](https://chatgpt.com) and sign in to your account.

Locate the floating **Chat cleanup** launcher and click it to open the application.

### First Launch

When launching the extension for the first time, you must select your preferred interface language.

The available languages are:

| Language | Native Name |
|---|---|
| Italian | Italiano |
| English | English |
| Spanish | Español |
| Russian | Русский |
| Japanese | 日本語 |
| Chinese | 简体中文 |
| Arabic | العربية |
| French | Français |

Your language preference is saved locally in Chrome.

To change it later, click the **🌐 globe icon** in the application header.

---

## 2. Understanding the Interface

The application is organized into three main stages:

1. **Language selection:** Choose the interface language.
2. **Date configuration:** Define which conversations must be preserved.
3. **Conversation management:** Scan, review, export, select, and remove conversations.

The interface also includes controls for changing the date, including archived and Project conversations, confirming backups, stopping operations, and minimizing the window.

### Moving the Window

Click and hold the green title bar, then drag the application to your preferred position within the browser viewport.

### Minimizing the Window

Click the **−** button in the upper-right corner.

The application collapses into a floating 🧹 icon.

Click the icon to restore the application.

You can also drag the minimized icon to a different position.

### Closing the Window

Use the **×** button to close the application interface.

The window cannot be closed while an operation is running. You can minimize it or request a stop instead.

---

## 3. Choosing the Conversation Retention Date

The first configuration step is selecting the date from which conversations must be preserved.

Under **Keep chats from this date onward (inclusive)**, choose your preferred date.

### Example

**Selected date: January 1, 2026**

| Conversation | Result |
|---|---|
| Created in 2024, updated in 2024 | Eligible |
| Created in 2025, updated in 2025 | Eligible |
| Created in 2024, updated in 2026 | Protected |
| Created January 1, 2026 | Protected |
| Created after January 1, 2026 | Protected |
| Missing creation or update date | Excluded |

**Date protection rule:**

A conversation is eligible only when both its creation date **and** its last update date are earlier than the selected cutoff date.

The cutoff date itself is included in the protected period.

All date comparisons use the browser's local time zone, which is displayed in the application.

### Changing the Date

Click **Change date** to select a different cutoff.

Changing the date invalidates the previous scan and requires a new analysis before any removal operation.

---

## 4. Configuring Conversation Filters

Before starting a scan, two options are available.

### Include Archived Chats

This option is enabled by default.

When enabled, the extension attempts to include archived conversations in the scan.

Disable it to limit the scan to regular conversations returned by the service.

### Include Chats Belonging to Projects

This option is disabled by default.

When disabled, the extension excludes conversations identified as belonging to ChatGPT Projects.

Enable it only if you intentionally want Project conversations to be considered.

**Warning:** Project identification depends on internal metadata, which may be incomplete. Always review the candidate list.

Changing either option requires a new scan.

---

## 5. Scanning Conversations

Click:

**1. Analyze chats**

The application connects to your existing ChatGPT session and retrieves available conversation metadata.

The scan may include:

- Conversation title
- Creation date
- Last modification date
- Conversation identifier
- Archived status where available
- Project association where available

### Understanding the Scan Results

After scanning, the application displays:

| Result | Meaning |
|---|---|
| Chats found | Total unique conversations detected |
| Eligible for deletion | Conversations matching the cutoff rule |
| Protected by date | Conversations created or updated on or after the cutoff |
| Missing dates | Conversations excluded because dates cannot be verified |
| Excluded Project chats | Recognized Project conversations excluded by the filter |

**Scanning does not modify or delete conversations.**

If a scan fails or produces incomplete results, do not attempt to bypass its safety checks.

---

## 6. Reviewing and Selecting Conversations

After a successful scan, a table displays eligible conversations.

The table includes:

- Selection checkbox
- Conversation title
- Creation date
- Last update date

Clicking a conversation title opens the corresponding ChatGPT conversation in a new browser tab.

### Important: Default Selection

**All eligible conversations are selected automatically after a successful scan.**

Review the selection carefully before performing any removal operation.

You may uncheck individual conversations to preserve them.

### Select All

The checkbox in the table header selects or deselects the full candidate list.

### Large Conversation Lists

For performance reasons, the interface displays a maximum of **350 conversation rows**.

If more than 350 conversations are eligible, the remaining candidates are not individually visible in the table but remain part of the selection.

The CSV export contains all eligible candidates.

**Safety recommendation:** For large collections, use smaller date ranges or review the complete CSV before proceeding. Deselecting the visible rows does not necessarily deselect candidates beyond the first 350.

---

## 7. Exporting the CSV List

Click:

**2. Download CSV list**

The application generates a CSV file containing the candidate conversations.

The export includes:

| Column | Description |
|---|---|
| Selected | Whether the conversation is currently selected |
| Title | Conversation title |
| Created | Creation date |
| Updated | Last modification date |
| URL | Link to the conversation |
| Keep-from date | Selected retention cutoff |

The CSV uses semicolon-separated fields and UTF-8 encoding.

### Important Distinction

**CSV export is not a backup of your conversations.**

It contains metadata and links, not the complete conversation contents.

A full ChatGPT data export must be obtained separately from ChatGPT settings.

### Selection Changes

Whenever you change the selected conversations, the previous CSV export is no longer considered current.

Download a new CSV before proceeding with deletion.

---

## 8. Creating a Full Backup

Before deleting anything, create a complete backup of your ChatGPT account data.

1. Open ChatGPT.
2. Go to **Settings**.
3. Select **Data Controls**.
4. Choose **Export Data**.
5. Follow the instructions provided by ChatGPT.
6. Download the export when it becomes available.
7. Verify that the backup contains the expected conversations.

After completing this process, return to ChatGPT Date Cleaner.

Select:

**I confirm that I have saved a complete copy of my data**

This checkbox is required to enable removal operations.

Selecting the checkbox is a declaration by the user; the extension cannot independently verify that the backup is complete.

---

## 9. Testing a Single Conversation

Before using bulk removal, always test the extension on one unimportant conversation.

Click:

**3. Delete 1 test chat**

The extension uses the first conversation in the currently selected candidate list.

A mandatory confirmation dialog appears.

### Mandatory Disclaimer

The dialog explains:

- The operation may be irreversible.
- The extension is unofficial and independent.
- ChatGPT's internal interfaces may change.
- Users should review the selected conversations.
- A complete backup is essential.
- Legal disclaimers apply only to the extent permitted by applicable law.

### Explicit Consent

To proceed, you must:

1. Read the displayed warning.
2. Check the consent checkbox.
3. Enter the exact confirmation phrase shown.
4. Click **Accept and delete**.

For the English interface, a single-chat operation requires:

`DELETE 1`

The phrase varies according to the selected language and number of conversations.

Click **Cancel** to leave the operation without sending a removal request.

### Verify the Result

After the operation:

1. Return to ChatGPT.
2. Check whether the conversation remains in your visible history.
3. Run a new scan.
4. Review the updated candidate list.
5. Export a new CSV.

A successful response from the server does not independently prove permanent deletion of account data.

---

## 10. Removing Multiple Conversations

Bulk removal should only be attempted after successful testing and review.

### Procedure

1. Choose the cutoff date.
2. Configure the archived and Project filters.
3. Run **Analyze chats**.
4. Review the candidate list.
5. Adjust the selection as needed.
6. Download the latest CSV.
7. Verify your complete data backup.
8. Select the backup confirmation checkbox.
9. Click **4. Delete selected chats**.
10. Review the disclaimer and enter the required confirmation phrase.

The extension then processes the selected conversations sequentially.

### Additional Safety Verification

Before sending each removal request, the extension attempts to retrieve the conversation's current creation and modification timestamps.

If the conversation was updated after the cutoff, or if the dates cannot be verified, processing stops.

If the conversation is identified as belonging to an excluded Project, processing also stops.

**Technical limitation:** The current beta sends an undocumented visibility-change request to ChatGPT. A successful response should not be treated as evidence that the conversation has been permanently erased from OpenAI's systems.

---

## 11. Stopping an Operation

Click **Stop** during an active scan or removal operation.

The application requests cancellation.

**Important:** A request already in progress may finish before processing stops.

The Stop button cannot undo operations already accepted by the server.

If a batch stops unexpectedly, run a new scan to determine which conversations remain.

Avoid closing or reloading the ChatGPT tab while an operation is running.

---

## 12. Understanding Status Messages

The application displays messages to report operation results and possible problems.

| Status | Meaning |
|---|---|
| Scan complete | Conversation analysis finished |
| Missing dates | Some conversations were excluded for safety |
| Settings changed | A fresh scan is required |
| Selection changed | A new CSV export is required |
| Deletion cancelled | No removal request was sent by that cancelled action |
| Deletion stopped | Processing was interrupted |
| HTTP 429 | Server rate limit reached |
| Session unavailable | Login or session information could not be retrieved |
| Safety check failed | Current metadata did not pass verification |

If an error occurs, read the displayed message rather than repeatedly triggering the operation.

For HTTP 429 errors, do not immediately retry.

---

## 13. Recommended Safe Workflow

For new users, the recommended procedure is:

**Preparation**

- Export and verify all ChatGPT data.
- Choose the correct cutoff date.
- Leave Project conversations excluded unless intentionally needed.

**Review**

- Analyze conversations.
- Examine the candidate list.
- Export the CSV.
- Reduce the selection when necessary.

**Testing**

- Remove only one unimportant test chat.
- Verify the result within ChatGPT.
- Run a new analysis.

**Controlled operation**

- Recheck the selected conversations.
- Download a new CSV if the selection changed.
- Accept the disclaimer only after reviewing it.
- Prefer smaller batches over removing hundreds of conversations at once.
- Verify the visible history again afterward.

---

## 14. Privacy and Data Handling

ChatGPT Date Cleaner uses the existing authenticated ChatGPT browser session.

According to the v1.2.0 source code:

- The extension runs on `chatgpt.com`.
- It does not include third-party advertising or analytics.
- The chosen language is stored locally.
- Conversation metadata is processed within the browser session.
- Exported CSV files are saved locally.
- Authentication credentials are not intentionally sent to third-party services.

The extension does communicate with ChatGPT's own service to retrieve and modify conversation information.

See the [[Privacy Policy](https://chatgpt.com/c/Privacy-Policy)](Privacy-Policy) for more information.

---

## 15. Limitations and Disclaimer

ChatGPT Date Cleaner is independent, unofficial, experimental software.

It is not affiliated with, endorsed by, or supported by OpenAI.

The developer cannot guarantee continued compatibility with ChatGPT's undocumented interfaces, the accuracy of all retrieved metadata, or permanent deletion of conversations.

The software is provided **"as is"**, without warranties to the extent permitted by applicable law.

Nothing in this documentation removes consumer rights or other rights and liabilities that cannot legally be excluded.

---

## Need Help?

For installation problems, see the [[Installation Guide](https://chatgpt.com/c/Installation-Guide)](Installation-Guide).

For technical issues, consult [[FAQ & Troubleshooting](https://chatgpt.com/c/FAQ-and-Troubleshooting)](FAQ-and-Troubleshooting).

For safety information, read [[Safety & Disclaimer](https://chatgpt.com/c/Safety-and-Disclaimer)](Safety-and-Disclaimer).

You may also report reproducible problems through the GitHub repository's **Issues** section. Never disclose private conversations, passwords, session cookies, or authentication tokens.

---

**ChatGPT Date Cleaner — v1.2.0 Beta**

*Clean your history. Keep what matters.*

[[← Installation Guide](https://chatgpt.com/c/Installation-Guide)](Installation-Guide) | [[Home](https://chatgpt.com/c/Home)](Home) | [[Safety & Disclaimer →](https://chatgpt.com/c/Safety-and-Disclaimer)](Safety-and-Disclaimer)