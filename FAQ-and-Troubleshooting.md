# ❓ FAQ & Troubleshooting

## ChatGPT Date Cleaner — Version 1.2.0 Beta

Welcome to the official Frequently Asked Questions and Troubleshooting Guide for **ChatGPT Date Cleaner**.

This page provides answers to common questions, installation issues, scanning problems, and conversation-removal errors.

> ⚠️ **Important:** ChatGPT Date Cleaner is an independent, experimental Chrome extension. It is not affiliated with or endorsed by OpenAI. It uses undocumented ChatGPT interfaces that may change without notice.

---

# 1. General Questions

### What is ChatGPT Date Cleaner?

ChatGPT Date Cleaner is a free Chrome extension designed to help users identify and manage older ChatGPT conversations based on a custom retention date.

It provides a movable interface, conversation scanning, date filtering, CSV exports, selection controls, and user-confirmed removal operations.

### Is ChatGPT Date Cleaner free?

Yes. The extension is currently distributed free of charge through its official GitHub repository.

No subscription or payment is required by the extension.

### Is this an official OpenAI extension?

No.

ChatGPT Date Cleaner is an independent third-party project.

It is not developed, sponsored, approved, or maintained by OpenAI.

### Does the extension work with all ChatGPT accounts?

The extension is designed to operate within an authenticated ChatGPT browser session.

Compatibility may vary depending on the account, browser environment, available features, and changes to ChatGPT's internal interfaces.

Compatibility with every account or subscription type is not guaranteed.

### Which browsers are supported?

The current version targets **Google Chrome** using Manifest V3.

Other Chromium-based browsers may support similar extensions, but they have not been officially validated for this release.

Firefox and Safari are not officially supported.

### Which languages are available?

The application supports eight languages:

- 🇮🇹 Italian
- 🇬🇧 English
- 🇪🇸 Spanish
- 🇷🇺 Russian
- 🇯🇵 Japanese
- 🇨🇳 Simplified Chinese
- 🇸🇦 Arabic
- 🇫🇷 French

The language can be changed using the globe icon in the application header.

---

# 2. Installation Problems

### The extension does not appear in Chrome.

Check the following:

1. Open `chrome://extensions`.
2. Verify that ChatGPT Date Cleaner is installed and enabled.
3. Make sure you installed the folder containing `manifest.json`.
4. Open `https://chatgpt.com`.
5. Refresh the ChatGPT page.

If the extension still does not appear, check the extension card in Chrome for errors.

### Chrome displays "Manifest file is missing or unreadable."

This usually means the wrong folder was selected or the ZIP was not extracted correctly.

**Solution:**

1. Download the extension ZIP again from GitHub Releases.
2. Extract the complete archive.
3. Open the extracted folder.
4. Confirm that `manifest.json`, `content.js`, and `locales.js` are present.
5. In Chrome, select the directory containing those files.

Do not select the ZIP file itself.

### Can I install it directly from GitHub?

Yes, but GitHub does not install Chrome extensions automatically.

You must download the release archive, extract it, and install the extension manually using Chrome Developer Mode.

### Does the extension update automatically?

No.

Versions installed manually through Chrome Developer Mode do not receive automatic updates from GitHub Releases.

Download and install each new version manually.

### Will uninstalling the extension delete my ChatGPT conversations?

No.

Removing the extension does not itself delete conversations.

However, it will not restore conversations previously affected by removal operations.

---

# 3. Language and Interface

### Can I change the language after the first launch?

Yes.

Click the 🌐 globe icon in the application header.

Select another language to update the interface.

Your preference is saved locally.

### How do I move the application window?

Click and hold the green title bar.

Drag the window to your preferred position inside the browser viewport.

Release the pointer to place it.

### How do I minimize the application?

Click the **−** button.

The application becomes a small floating 🧹 icon.

Click the icon to restore the full interface.

### Why can't I close the window during an operation?

The extension is designed to prevent accidental closure while a scan or removal operation is running.

You may minimize it or use the **Stop** button to request interruption.

Do not reload or close the browser tab during active operations.

---

# 4. Date Filtering

### How does the retention date work?

The user chooses a date from which conversations must be preserved.

For example:

**Selected date: January 1, 2026**

Conversations created and last updated before that date may be eligible.

Conversations created or updated on or after that date are protected by the filter.

### Is the selected date included in the protected period?

Yes.

The selected date is inclusive.

A conversation created or updated on the selected date is excluded from removal.

### What happens if an old conversation was recently updated?

It is protected if its latest update falls on or after the cutoff date.

Both the creation date and last modification date must be earlier than the cutoff for a conversation to qualify.

### Which time zone does the extension use?

Dates are interpreted using the browser's local time zone.

The extension displays the applicable time zone next to the date selection.

### Can I change the cutoff date after scanning?

Yes.

Click **Change date**, select a different date, and confirm.

The previous scan is invalidated.

You must scan again before attempting another removal operation.

---

# 5. Conversation Scanning

### The scan does not find any conversations.

Possible causes include:

- You are not signed in to ChatGPT.
- Your selected cutoff date does not match any conversations.
- ChatGPT's internal API has changed.
- The browser session has expired.
- Conversations are archived but archived scanning is disabled.
- Conversations belong to Projects excluded by the current filters.

**Recommended solution:**

1. Confirm that ChatGPT is working normally.
2. Refresh the page.
3. Verify your date and filtering options.
4. Run a new scan.

### Why are some conversations protected?

The extension protects conversations when their creation or update date is on or after the selected cutoff.

It also excludes conversations without sufficient date information.

Recognized Project conversations are excluded by default unless the Project option is enabled.

### Why does the extension report "Missing dates"?

Some conversation records may not provide usable creation or modification timestamps.

The extension excludes those conversations rather than treating missing dates as old dates.

This is an intentional safety measure.

### Can archived conversations be included?

Yes.

Enable **Include archived chats** before scanning.

The extension will attempt to retrieve both regular and archived conversations.

### Are conversations inside Projects included?

By default, Project conversations identified through available metadata are excluded.

Enable **Include Project chats** if you intentionally want to consider them.

Project identification depends on undocumented metadata and may not detect every association.

### Why does the scan stop unexpectedly?

Possible reasons include:

- Authentication errors.
- Rate limiting.
- Internal ChatGPT API changes.
- Unexpected pagination data.
- Network interruptions.

Read the displayed error message.

Do not attempt removal after an incomplete scan.

---

# 6. Conversation Selection

### Are conversations selected automatically?

Yes.

After a successful scan, **all eligible conversations are selected by default**.

Users must review the selection and uncheck conversations they wish to preserve.

### Can I remove only specific conversations?

Yes.

Use the checkboxes in the candidate list to adjust the selection.

Only selected conversations are submitted to the removal workflow.

### Why are only 350 conversations visible?

To maintain performance, the current interface displays a maximum of 350 candidate rows.

However, the full candidate list may contain more conversations.

**Important:** Conversations beyond the first 350 may remain selected even though they are not visible in the table.

The CSV export includes all candidates.

For large collections, review the entire CSV and consider using smaller date ranges.

### What happens when I change my selection?

The previous CSV export is invalidated.

You must download a new CSV before the removal buttons can be enabled again.

---

# 7. CSV Export

### What is the CSV file used for?

It provides a local record of conversations identified by the scan.

The file may include conversation titles, timestamps, links, selected status, and the retention date.

### Does the CSV contain my complete conversations?

No.

**The CSV is not a conversation backup.**

It contains metadata rather than full conversation messages.

Use ChatGPT's official Export Data feature for a complete account data export.

### Why doesn't the CSV download?

Possible causes include browser download settings, blocked downloads, or an unsuccessful scan.

Try the following:

1. Verify that the scan completed successfully.
2. Confirm that eligible conversations were found.
3. Click **Download CSV list**.
4. Check Chrome's Downloads section.
5. Review any browser download warnings.

### Can I open the CSV in Microsoft Excel?

Yes.

The file uses UTF-8 encoding and semicolon-separated fields.

If Excel places all information in one column, import the file using the semicolon (`;`) delimiter.

### Is the exported CSV sent to the developer?

The current extension generates the CSV locally in your browser.

It does not intentionally upload the CSV to a developer-operated server.

Always store exported files securely, as titles and conversation links may reveal personal information.

---

# 8. Removal and Confirmation

### Why are the removal buttons disabled?

The extension requires several conditions before enabling them:

- A successful scan.
- At least one eligible conversation selected.
- An up-to-date CSV export.
- Confirmation that a complete ChatGPT backup has been saved.
- No active operation.
- An unchanged retention date and filter configuration.

Check each requirement before continuing.

### Why is a disclaimer displayed?

Removal operations may lead to loss of access to conversations.

The disclaimer explains the risks, the experimental nature of the extension, and the limitations of the software.

It also requires explicit consent and a typed confirmation.

### Can I skip the disclaimer?

No.

The application is designed to prevent removal requests unless the confirmation process has been completed.

### What does "Delete 1 test chat" do?

It attempts to remove the first conversation in the currently selected candidate list.

This allows users to test the workflow before processing a larger number of conversations.

Choose an unimportant conversation and create a verified backup first.

### What is the difference between test removal and bulk removal?

**Test removal:** Processes one selected conversation.

**Bulk removal:** Processes the selected conversations sequentially.

Both require the mandatory disclaimer and explicit confirmation.

### Can I undo a removal operation?

The extension does not provide an undo or conversation recovery function.

Do not assume that a successfully processed conversation can be restored.

### Does the extension permanently erase conversations from OpenAI servers?

**Permanent data erasure is not guaranteed.**

Version 1.2.0 uses an undocumented ChatGPT conversation visibility-change operation.

A successful response does not independently prove permanent deletion from OpenAI systems.

Users who require official deletion or exercise of privacy rights should use OpenAI's official account-management and privacy tools.

---

# 9. Errors and Technical Problems

### Error: HTTP 401 or session unavailable

Your ChatGPT authentication may no longer be valid.

**Solution:**

1. Confirm that you are signed in.
2. Refresh ChatGPT.
3. Sign in again if necessary.
4. Run a new scan.

### Error: HTTP 403

ChatGPT may have rejected the request.

Possible causes include authentication, permissions, or service-side restrictions.

Stop the operation and verify that ChatGPT works normally.

Do not attempt to bypass authentication or access controls.

### Error: HTTP 429 — Too Many Requests

ChatGPT has applied a request rate limit.

The extension intentionally stops processing when the service rejects requests.

**Solution:**

Do not immediately retry or attempt to bypass the limit.

Wait until the service permits normal requests and verify the account before starting another scan.

### Error: HTTP 500 or another server error

This may indicate a temporary ChatGPT service problem or a change in internal API behavior.

Stop the operation and try a new scan when the service is operating normally.

### Error: "Current dates cannot be verified"

Before processing a conversation, the extension attempts to retrieve its current timestamps again.

If those timestamps cannot be verified, processing stops to reduce the risk of affecting a protected conversation.

### Error: "Settings changed"

The selected date or conversation filters have changed since the previous scan.

Run a new analysis and download an updated CSV.

### Error: "Conversation belongs to an excluded Project"

The pre-removal verification identified a Project association that is not permitted by the current filter settings.

Processing stops.

Review the conversation and run a new scan if appropriate.

### The operation stopped after processing some conversations.

Possible causes include:

- Rate limits.
- Session expiration.
- Server errors.
- Missing or changed timestamps.
- User-requested interruption.

Some earlier requests may already have succeeded.

**Do not immediately repeat the original batch.**

Run a new scan, inspect the remaining conversations, and download a fresh CSV.

---

# 10. Safety and Privacy

### Does the extension store my ChatGPT password?

The current version does not intentionally store passwords or authentication tokens in persistent extension storage.

It uses your existing authenticated ChatGPT session.

### Does the extension send data to third-party servers?

Version 1.2.0 does not include developer-operated analytics or data collection endpoints.

It communicates with ChatGPT to retrieve information and perform user-confirmed operations.

### Is a data backup required?

A complete backup is strongly recommended before any removal operation.

The extension requires the user to confirm that a backup has been saved, but it cannot independently verify the backup's contents.

### Can I stop a bulk removal operation?

Yes.

Click **Stop**.

The extension requests interruption between operations.

A request already being processed may finish before the stop takes effect.

Previously completed operations cannot be undone by the Stop button.

---

# 11. Reporting Bugs

If you discover a reproducible issue, please report it through the GitHub repository's **Issues** section.

When creating a report, include:

- Extension version.
- Chrome version.
- Operating system.
- Description of the problem.
- Steps required to reproduce it.
- Expected result.
- Actual result.
- Relevant error message, if available.

**Never include passwords, authentication tokens, session cookies, or private conversation contents.**

Avoid uploading CSV exports containing sensitive titles or conversation identifiers.

### Suggested Issue Title

`[BUG] Short description of the problem`

### Suggested Issue Format

```text
Extension version:
Chrome version:
Operating system:

Problem description:

Steps to reproduce:
1.
2.
3.

Expected result:

Actual result:

Error message (if any):
```

---

# 12. Recommended Troubleshooting Checklist

Before reporting a problem:

- Verify that the latest available extension version is installed.
- Confirm that Chrome is supported and updated.
- Check whether ChatGPT works normally without the extension.
- Refresh the browser tab.
- Verify the retention date.
- Check the archived and Project filters.
- Run a new scan.
- Review any displayed error.
- Do not bypass built-in confirmation or safety checks.

If the problem persists, open a GitHub Issue with non-sensitive diagnostic information.

---

## Additional Documentation

- [[🏠 Home](https://chatgpt.com/c/Home)](Home)
- [[🚀 Installation Guide](https://chatgpt.com/c/Installation-Guide)](Installation-Guide)
- [[📘 User Guide](https://chatgpt.com/c/User-Guide)](User-Guide)
- [[⚠️ Safety & Disclaimer](https://chatgpt.com/c/Safety-and-Disclaimer)](Safety-and-Disclaimer)
- [[🔒 Privacy Policy](https://chatgpt.com/c/Privacy-Policy)](Privacy-Policy)
- [[📝 Changelog](https://chatgpt.com/c/Changelog)](Changelog)

---

**ChatGPT Date Cleaner — Version 1.2.0 Beta**

*Independent project. Not affiliated with OpenAI.*

[[← Privacy Policy](https://chatgpt.com/c/Privacy-Policy)](Privacy-Policy) | [[Home](https://chatgpt.com/c/Home)](Home) | [[Changelog →](https://chatgpt.com/c/Changelog)](Changelog)