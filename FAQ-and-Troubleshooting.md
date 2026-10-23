
# ❓ FAQ & Troubleshooting

## ChatGPT Date Cleaner — Version 1.2.1 Beta

**Frequently Asked Questions, Technical Support and Troubleshooting**

**Current Version:** 1.2.1 Beta

**Platform:** Google Chrome — Manifest V3

**Supported Languages:** 8

**License:** MIT

[⬇️ Download Latest Release](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/releases/tag/v1.2.1)

Welcome to the official FAQ and Troubleshooting Guide for **ChatGPT Date Cleaner**.

This document provides answers to common questions, installation issues, scanning problems, CSV export errors, interface configuration, and conversation-removal limitations.

> ⚠️ **Important:** ChatGPT Date Cleaner is independent, unofficial Beta software. It is not affiliated with, endorsed by, or supported by OpenAI.
>
> The extension uses undocumented ChatGPT interfaces that may change without notice. Always back up important information before attempting conversation-removal operations.

---

# 1. General Questions

### What is ChatGPT Date Cleaner?

ChatGPT Date Cleaner is a free and open-source Google Chrome extension designed to help users identify and manage older ChatGPT conversations according to a customizable retention date.

The extension provides conversation scanning, date filtering, selection controls, CSV exports, a multilingual interface, and safety confirmations.

### Is ChatGPT Date Cleaner free?

Yes.

The extension is distributed free of charge through its official GitHub repository.

There is no subscription or payment requirement imposed by the extension.

### Is ChatGPT Date Cleaner an official OpenAI product?

No.

The project is developed independently and is not affiliated with, approved by, or supported by OpenAI.

### Is the project open source?

Yes.

The source code is publicly available on GitHub under the MIT License.

[View Source Code](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner)

[View MIT License](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/blob/main/LICENSE)

### What is the latest version?

The current documented release is:

**ChatGPT Date Cleaner v1.2.1 Beta**

[Download v1.2.1](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/releases/tag/v1.2.1)

Check the Releases page for any newer versions.

### Why is the extension still in Beta?

The extension depends on undocumented ChatGPT interfaces.

While installation, interface launch, and conversation scanning have undergone initial testing, live-account conversation-removal behavior has not been fully validated.

Beta status indicates that users should expect possible compatibility issues and unexpected behavior.

---

# 2. Browser Compatibility

### Which browsers are supported?

The current version is designed primarily for Google Chrome.

It uses Chrome Manifest V3.

Other Chromium-based browsers may support compatible extensions, but they have not been officially validated for this release.

### Does it work with Mozilla Firefox?

Firefox is not officially supported by version 1.2.1.

### Does it work with Safari?

Safari is not officially supported.

### Does it work on smartphones?

The current installation procedure is designed for desktop Google Chrome.

Mobile support is not officially provided.

### Does it work on Windows, macOS, and Linux?

The extension is designed for desktop Chrome environments on these operating systems.

Actual compatibility depends on the installed browser and its extension policies.

---

# 3. Installation Problems

### How do I install the extension?

1. Download the latest ZIP from GitHub Releases.
2. Extract the archive.
3. Open Google Chrome.
4. Navigate to `chrome://extensions`.
5. Enable Developer Mode.
6. Click **Load unpacked**.
7. Select the folder containing `manifest.json`.
8. Open ChatGPT and refresh the page.

For detailed instructions:

[Installation Guide](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Installation-Guide)

### Can I install the ZIP directly?

No.

Chrome requires the archive to be extracted before using **Load unpacked**.

### Why does Chrome display "Manifest file is missing or unreadable"?

This usually means the selected folder does not contain a valid `manifest.json`.

**Solution:**

1. Extract the complete ZIP.
2. Open the extracted folder.
3. Verify that `manifest.json` exists.
4. Select that folder in Chrome.

Do not select the ZIP archive itself.

### Why does Chrome display a JSON manifest error?

The manifest may be incomplete, invalid, or incorrectly modified.

**Solution:**

1. Download the official release ZIP again.
2. Extract it without modifying its contents.
3. Verify that all required files are present.
4. Try installing the extension again.

If the problem persists, report the exact error on GitHub.

### What files should the extension contain?

The essential files include:

- `manifest.json`
- `content.js`
- `locales.js`
- `assets/icon16.png`
- `assets/icon32.png`
- `assets/icon48.png`
- `assets/icon128.png`

Additional documentation and branding files may also be included.

### Why does the extension not appear on ChatGPT?

Check the following:

- The extension is enabled.
- You are using `https://chatgpt.com`.
- You are signed in to ChatGPT.
- The browser tab has been refreshed.
- Chrome does not report extension loading errors.

The extension is designed to display its interface inside the ChatGPT webpage.

### Why is there no toolbar popup?

Version 1.2.1 uses an interface injected into the ChatGPT webpage.

It does not currently provide a separate Chrome toolbar popup.

---

# 4. Tech Minimal Branding and Icons

### What changed in version 1.2.1?

Version 1.2.1 introduced the official Tech Minimal visual identity.

The update includes:

- Official project logo.
- New Chrome extension icons.
- Updated Manifest V3 configuration.
- GitHub README banner.
- GitHub social preview.
- Updated documentation.

### Why does Chrome still show an old icon?

Possible reasons include an older installed version or cached extension resources.

**Solution:**

1. Open `chrome://extensions`.
2. Verify the installed version.
3. Confirm that version 1.2.1 is installed.
4. Reload the unpacked extension.
5. Restart Chrome if necessary.

### Does the new logo change the floating launcher inside ChatGPT?

Not necessarily.

The icons declared in `manifest.json` are used by Chrome.

The floating launcher displayed inside ChatGPT is controlled separately by the extension interface.

### Where are the official branding files?

The repository contains an `assets` directory with the project branding resources.

[View Repository](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner)

---

# 5. Language and Interface

### Which languages are available?

ChatGPT Date Cleaner supports eight languages.

| Language | Native Name |
|---|---|
| Italian | Italiano |
| English | English |
| Spanish | Español |
| Russian | Русский |
| Japanese | 日本語 |
| Chinese (Simplified) | 简体中文 |
| Arabic | العربية |
| French | Français |

### How do I select a language?

The extension requests a language selection during the first launch.

Choose your preferred language to continue.

### Can I change the language later?

Yes.

Click the globe icon in the application header and select another language.

### Why is the language selection requested again?

This may happen after reinstalling the extension or clearing its local storage.

Select your preferred language again.

### How do I move the application window?

Drag the application's title bar with your mouse.

The window can be repositioned within the browser viewport.

### How do I minimize the application?

Click the minimize button in the application header.

The interface collapses into a floating launcher.

### How do I restore the application?

Click the floating launcher.

### Why can't I close the application during an operation?

The interface may restrict closing while processing is active.

This helps reduce accidental interruptions.

Use the Stop control to request an interruption before closing or refreshing the page.

---

# 6. Retention Date and Filtering

### What is the retention date?

The retention date defines the beginning of the period you want to preserve.

For example:

**Retention date: January 1, 2026**

Conversations created and last updated before this date may qualify as candidates.

Conversations created or updated on or after this date are intended to be protected.

### Is the selected date included in the protected period?

Yes.

The selected date itself is protected.

### What happens to an old conversation updated recently?

A conversation created in 2024 but updated in 2026 is protected when the cutoff is January 1, 2026.

Both creation and modification dates must be earlier than the cutoff.

### Which time zone is used?

The extension uses the browser's local time zone.

### Can I change the retention date after scanning?

Yes.

Changing the date invalidates the previous scan.

You must run a new scan before attempting another removal operation.

### Are conversations with missing dates eligible?

No.

Conversations without sufficient timestamp information are excluded as a safety measure.

---

# 7. Archived and Project Conversations

### Can the extension scan archived conversations?

Yes.

Enable **Include Archived Chats** before scanning.

The extension attempts to retrieve archived conversation metadata when this option is enabled.

### Are archived chats included by default?

The current version enables archived conversation inclusion by default.

Review the option before scanning.

### Can Project conversations be included?

Yes.

The extension provides an option to include recognized Project conversations.

### Are Project conversations protected by default?

Recognized Project conversations are excluded by default.

### Is Project identification guaranteed?

No.

Project identification depends on available metadata from undocumented ChatGPT interfaces.

Not every association is guaranteed to be detected.

Users must review the candidate list carefully.

---

# 8. Conversation Scanning Problems

### The scan does not find any conversations. Why?

Possible causes include:

- Incorrect retention date.
- Expired ChatGPT session.
- Archived conversations excluded.
- Project conversations excluded.
- Network errors.
- Changes to ChatGPT's undocumented interfaces.

**Recommended procedure:**

1. Verify that ChatGPT works normally.
2. Confirm that you are signed in.
3. Review the retention date.
4. Review the filtering options.
5. Refresh the page.
6. Start a new scan.

### Why are some conversations classified as protected?

Conversations are protected when their creation or modification date is on or after the selected cutoff.

Project filtering and missing metadata may also exclude conversations.

### Why does the application report missing timestamps?

Some conversation records may not contain usable date information.

The extension excludes such records rather than assuming they are eligible.

### What happens if the scan fails halfway?

The scan may stop because of authentication errors, network interruptions, service restrictions, or unexpected API responses.

Do not attempt removal based on an incomplete scan.

### Is scanning itself destructive?

Scanning is intended to retrieve and analyze conversation metadata.

It does not intentionally remove conversations.

---

# 9. Conversation Selection

### Are eligible conversations selected automatically?

Yes.

After a successful scan, all eligible conversations are selected by default.

**Review the selection carefully before proceeding.**

### Can I select individual conversations?

Yes.

Use the checkboxes in the candidate table to include or exclude visible conversations.

### Why can I see only 350 conversations?

The current interface limits the displayed candidate rows to 350.

This is intended to reduce interface performance problems.

### Are conversations beyond the first 350 still selected?

They may be.

**Important:** Conversations not visible in the table can remain selected.

The complete candidate list is represented in the CSV export.

### How can I manage a large selection safely?

- Review the total selected count.
- Export the CSV.
- Check the complete candidate list.
- Prefer smaller, reviewable selections.
- Do not assume that unseen candidates are deselected.

### What happens when I modify the selection?

The previous CSV export is considered outdated.

Download a new CSV before proceeding with removal controls.

---

# 10. CSV Export Problems

### What is the CSV export used for?

It creates a local record of conversation candidates and their available metadata.

### What information does the CSV contain?

Depending on the available metadata, it may include:

- Selected status.
- Conversation title.
- Creation timestamp.
- Modification timestamp.
- Conversation URL.
- Retention date.

### Does the CSV contain full conversation messages?

No.

**CSV export is not a complete conversation backup.**

### Why is the CSV download not working?

Possible causes include:

- No successful scan.
- Browser download restrictions.
- Download blocked by Chrome.
- Unexpected application errors.

Check Chrome's Downloads section and any warning messages.

### How do I open the CSV in Excel?

The file uses UTF-8 encoding and semicolon-separated fields.

If Excel displays the entire row in one column, import the file using `;` as the delimiter.

### Is the CSV uploaded to the developer?

The current version generates the CSV locally.

It does not intentionally upload CSV files to a developer-operated server.

### Are CSV files private?

They may contain sensitive information.

Titles and conversation URLs can reveal private topics.

Store CSV files securely and avoid uploading them to public GitHub Issues.

---

# 11. Backup and Data Safety

### Should I back up my ChatGPT data?

Yes.

A complete backup is strongly recommended before attempting any conversation-removal operation.

### How do I export my ChatGPT data?

Open ChatGPT Settings and locate **Data Controls → Export Data**, where available.

Follow the instructions provided by ChatGPT.

Official documentation:

[OpenAI — Exporting ChatGPT History and Data](https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data)

### Does the extension verify my backup?

No.

The extension requires an acknowledgment that a backup has been saved.

It cannot independently verify that the backup is complete or recoverable.

### Can the CSV replace the official backup?

No.

The CSV contains metadata rather than complete conversation contents.

---

# 12. Removal Buttons and Confirmation

### Why are the removal buttons disabled?

The extension requires several conditions before allowing removal controls.

Verify that:

- A successful scan has completed.
- At least one eligible conversation is selected.
- A current CSV export has been downloaded.
- The backup acknowledgment is selected.
- No operation is currently running.
- The retention date and filters have not changed since the scan.

### Why is a disclaimer displayed?

The disclaimer explains important risks before a potentially destructive operation.

### Can the disclaimer be skipped?

No.

The application requires explicit acknowledgment and typed confirmation before proceeding.

### What does "Delete 1 Test Chat" do?

It attempts to process the first conversation in the current selected candidate list.

**This is a real operation, not a simulation.**

Choose an unimportant conversation and verify your backup first.

### What does "Delete Selected Chats" do?

It attempts to process the selected eligible conversations sequentially after the mandatory confirmation.

### Can I cancel before processing starts?

Yes.

Cancel the confirmation dialog before accepting the operation.

### Can I undo a completed operation?

The extension does not provide an undo or recovery function.

Do not assume affected conversations can be restored.

---

# 13. Permanent Deletion and Visibility

### Does the extension permanently delete conversations?

**Permanent server-side deletion is not guaranteed.**

Version 1.2.1 uses an undocumented ChatGPT operation that changes conversation visibility.

The exact server-side consequences have not been independently verified.

### Does a successful response mean the data is permanently erased?

No.

A successful response does not independently demonstrate permanent data erasure from OpenAI's systems.

### How can I use official ChatGPT deletion tools?

Refer to OpenAI's supported conversation-management controls.

Official documentation:

[OpenAI — Deleting and Archiving Chats](https://help.openai.com/en/articles/8809935-deleting-and-archiving-chats-in-chatgpt)

### Can the extension recover removed conversations?

No.

There is no built-in recovery feature.

---

# 14. HTTP Errors and Technical Issues

### HTTP 401 — Unauthorized

The ChatGPT session may be expired or unavailable.

**Solution:**

1. Confirm that you are signed in.
2. Refresh ChatGPT.
3. Sign in again if required.
4. Perform a new scan.

### HTTP 403 — Forbidden

The service rejected the request.

Possible causes include authorization restrictions or changes to internal service behavior.

Do not attempt to bypass access controls.

### HTTP 429 — Too Many Requests

ChatGPT has applied a rate limit.

Stop processing and avoid repeated immediate retries.

### HTTP 500 — Server Error

The ChatGPT service may be experiencing a temporary issue or may have changed its internal behavior.

Stop the operation and verify normal service availability.

### Current timestamps cannot be verified

The extension cannot confirm the conversation's current eligibility.

Processing is designed to stop as a protective measure.

### Settings changed

The cutoff date or filtering options have changed.

Run a new scan and download an updated CSV.

### Selection changed

The previously downloaded CSV may no longer represent the current selection.

Download a new CSV.

### Operation stopped unexpectedly

Some earlier requests may already have completed.

Check the visible conversation history and run a new scan.

**Never immediately repeat a large batch without reviewing the results.**

---

# 15. Stopping Active Operations

### How do I stop processing?

Click the Stop button during an active operation.

### Does Stop immediately cancel everything?

Not necessarily.

A request already being processed may finish before the stop takes effect.

### Does stopping undo previous operations?

No.

Stop is not an undo function.

### What should I do after stopping?

1. Review the application status.
2. Check your ChatGPT history.
3. Run a new scan.
4. Review remaining candidates.
5. Download a new CSV if necessary.

---

# 16. Updating ChatGPT Date Cleaner

### Does the extension update automatically?

No.

GitHub ZIP installations require manual updates.

### How do I update to a new version?

1. Download the latest release ZIP.
2. Extract it into a new folder.
3. Open `chrome://extensions`.
4. Disable or remove the previous unpacked installation.
5. Click **Load unpacked**.
6. Select the new folder containing `manifest.json`.
7. Refresh ChatGPT.

### Will updating remove my conversations?

Installing or updating the extension does not itself request conversation removal.

However, previous removal operations are not automatically reversed.

### Will my language setting be preserved?

It may be reset when the extension is removed and reinstalled.

Choose your preferred language again if requested.

### Where can I find previous versions?

[GitHub Releases](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/releases)

---

# 17. Uninstalling the Extension

### How do I uninstall ChatGPT Date Cleaner?

1. Open `chrome://extensions`.
2. Locate ChatGPT Date Cleaner.
3. Click **Remove**.
4. Confirm removal.
5. Optionally delete the installation folder.

### Will uninstalling restore conversations?

No.

Uninstalling the extension does not undo previous operations.

### Will uninstalling delete my ChatGPT account?

No.

Removing the Chrome extension does not delete your ChatGPT account.

---

# 18. Privacy and Security Questions

### Does the extension store my ChatGPT password?

The current version does not intentionally collect or persist passwords in extension storage.

It uses the existing authenticated browser session.

### Does it use authentication tokens?

The extension may use a temporary session access token to communicate with ChatGPT.

According to the current implementation, this token is not intentionally saved in persistent extension storage.

### Does the extension collect conversation content?

The extension primarily uses conversation metadata.

However, detailed conversation records retrieved for pre-removal verification may include message content.

Such content is not intentionally saved in persistent extension storage or included in the CSV export.

### Does it send information to third-party tracking services?

Version 1.2.1 does not intentionally include third-party analytics, advertising networks, or developer-operated conversation collection endpoints.

### Is the extension GDPR compliant?

No formal compliance certification is claimed.

Privacy-law obligations depend on the actual circumstances and applicable law.

Read the project Privacy Policy for additional information.

[Privacy Policy](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Privacy-Policy)

---

# 19. Reporting Bugs

### Where can I report an issue?

Use the official GitHub Issues page.

[Report a Bug](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/issues)

### What information should I provide?

Include:

- Extension version.
- Chrome version.
- Operating system.
- Problem description.
- Steps to reproduce.
- Expected behavior.
- Actual behavior.
- Non-sensitive error messages.

### Suggested Issue Template

    Extension version:
    Chrome version:
    Operating system:

    Problem description:

    Steps to reproduce:
    1.
    2.
    3.

    Expected behavior:

    Actual behavior:

    Error message:

### What information should I avoid sharing?

Never post:

- Passwords.
- Authentication tokens.
- Session cookies.
- Private conversations.
- Sensitive CSV exports.
- Personal information belonging to other people.

For sensitive security reports, use a private contact method provided by the maintainer when available.

---

# 20. Feature Requests and Community Contributions

### Can I suggest a new feature?

Yes.

Use GitHub Issues to submit feature requests.

### Can I contribute to the source code?

Yes.

The project is distributed under the MIT License.

Contributions may include:

- Bug fixes.
- Translation improvements.
- Interface improvements.
- Documentation updates.
- Accessibility improvements.
- Compatibility testing.
- Safety enhancements.

### Where can I find the source code?

[Official GitHub Repository](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner)

### Where can I read the version history?

[Changelog](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Changelog)

---

# 21. Recommended Troubleshooting Checklist

Before reporting an issue, verify the following:

- [ ] The latest available version is installed.
- [ ] Google Chrome is updated.
- [ ] The extension is enabled.
- [ ] ChatGPT works normally without the extension.
- [ ] You are signed in to ChatGPT.
- [ ] The retention date is correct.
- [ ] Archived and Project filters are configured correctly.
- [ ] A new scan has been completed.
- [ ] Candidate selections have been reviewed.
- [ ] The CSV export is up to date.
- [ ] A complete data backup exists.
- [ ] No previous operation remains active.
- [ ] Any displayed errors have been reviewed.

Do not bypass built-in safety checks to resolve a problem.

---

# 22. Official Documentation

| Page | Description |
|---|---|
| [Home](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Home) | Project overview |
| [Installation Guide](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Installation-Guide) | Installation instructions |
| [User Guide](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/User-Guide) | Complete operating manual |
| [Safety & Disclaimer](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Safety-and-Disclaimer) | Safety and legal information |
| [Privacy Policy](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Privacy-Policy) | Privacy and data processing |
| [Changelog](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Changelog) | Version history |

---

# 23. Final Safety Reminder

**ChatGPT Date Cleaner — Version 1.2.1 Beta**

- Always back up important data.
- Review your retention date.
- Check the candidate selection.
- Remember that unseen candidates may remain selected.
- Test only with an unimportant conversation.
- Understand the mandatory disclaimer.
- Avoid unattended bulk operations.
- Verify results after processing.
- Never assume permanent server-side data erasure.

The extension is provided as experimental software under the MIT License.

It is not affiliated with OpenAI.

---

### 🧹 ChatGPT Date Cleaner

**Version:** 1.2.1 Beta

**Platform:** Google Chrome — Manifest V3

**Supported Languages:** 8

**License:** MIT

**Official Repository:**

https://github.com/djpv10z-blip/Chat-GPT-date-cleaner

*Clean your history. Keep what matters.*

*Independent open-source project. Not affiliated with OpenAI.*

[← Privacy Policy](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Privacy-Policy) | [Home](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Home) | [Changelog →](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Changelog)
