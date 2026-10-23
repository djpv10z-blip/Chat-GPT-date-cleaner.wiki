
# 🔒 Privacy Policy

## ChatGPT Date Cleaner — Version 1.2.1 Beta

**Privacy, Data Processing and Security Information**

**Last Updated:** October 23, 2026

**Current Version:** 1.2.1 Beta

**Platform:** Google Chrome — Manifest V3

**License:** MIT

> 🔒 **Privacy First**
>
> ChatGPT Date Cleaner is designed to operate within the user's existing ChatGPT browser session.
>
> Version 1.2.1 does not include a developer-operated data collection server, advertising network, or analytics service.
>
> The extension processes conversation information to provide its functions but does not intentionally transmit that information to the project developer.

---

# 1. Introduction

Welcome to the Privacy Policy of **ChatGPT Date Cleaner**.

ChatGPT Date Cleaner is a free and open-source Google Chrome extension designed to help users review, organize, and selectively remove older ChatGPT conversations using a customizable retention date.

This document explains:

- What information the extension accesses.
- How conversation metadata is processed.
- Which information is stored locally.
- How authentication is handled.
- How CSV exports are generated.
- Which external services are contacted.
- What users can control.
- Which security limitations remain.
- How privacy-related concerns may be reported.

### Independent Project

ChatGPT Date Cleaner is an independent third-party project.

It is not developed, maintained, sponsored, approved, or endorsed by OpenAI.

The project operates with ChatGPT but is not an official OpenAI integration.

---

# 2. Privacy Overview

The extension is designed around local browser processing.

Its principal privacy characteristics include:

- No developer-operated backend server.
- No developer-operated user account system.
- No third-party analytics integration.
- No advertising or tracking SDK.
- No intentional transmission of conversation data to the project maintainer.
- Local storage of the selected interface language.
- Local generation of CSV exports.
- Temporary processing of conversation information within the active browser session.
- Communication with ChatGPT for the requested functionality.

### Important Distinction

The extension itself does not operate a separate cloud-based conversation database.

However, it communicates with ChatGPT, which is operated by OpenAI.

Information processed by ChatGPT remains subject to OpenAI's applicable privacy and data-retention policies.

---

# 3. Information Accessed by the Extension

To provide its functions, ChatGPT Date Cleaner may access the following categories of information.

| Information | Purpose |
|---|---|
| Conversation titles | Identify and display conversations |
| Conversation identifiers | Identify conversations for processing |
| Creation timestamps | Apply the retention-date filter |
| Last modification timestamps | Protect conversations updated after the cutoff |
| Archived status | Support archived conversation filtering |
| Project association | Support Project conversation filtering |
| Selected retention date | Determine conversation eligibility |
| Conversation selections | Identify requested operations |
| Interface language | Display the application in the selected language |
| Session access token | Authenticate requests to ChatGPT |

### Personal Information

Conversation titles and identifiers may reveal personal, confidential, or professional information.

Users should therefore treat both the application interface and exported CSV files as potentially sensitive.

The extension does not require users to register a separate account with the project developer.

---

# 4. Access to Conversation Content

The extension primarily uses conversation metadata to identify and display candidates.

During a scan, it requests available conversation lists and associated metadata.

### Individual Conversation Verification

Immediately before attempting to process a selected conversation, the extension requests the current detailed conversation record from ChatGPT.

This additional request is used to verify:

- Creation timestamp.
- Last modification timestamp.
- Available Project association information.

The response returned by ChatGPT may also contain conversation message content.

The extension processes the returned response in memory but does not intentionally extract message contents into the CSV export or save them in persistent extension storage.

### Important Limitation

Because detailed conversation records are retrieved from ChatGPT, it would be inaccurate to claim that the extension never accesses message content.

The extension is designed to use the information necessary for its eligibility checks rather than intentionally collecting complete conversation histories.

---

# 5. Authentication and Session Handling

ChatGPT Date Cleaner operates through the user's existing authenticated ChatGPT browser session.

The user must already be signed in to ChatGPT.

### Authentication Process

The extension may request session information from ChatGPT through its current session interface.

When available, it obtains a temporary access token.

This token is used to authenticate requests made to ChatGPT's internal conversation-management endpoints.

### Token Handling

According to the current v1.2.1 implementation:

- Authentication tokens are held in JavaScript memory.
- Tokens are not intentionally written to persistent Chrome extension storage.
- Passwords are not requested directly by the extension.
- The extension does not intentionally send authentication tokens to developer-operated servers.

### Important Security Notice

Authentication tokens and session cookies are sensitive information.

Users should never disclose them through GitHub Issues, screenshots, technical reports, or messages to third parties.

The extension's access is dependent on the security and validity of the authenticated ChatGPT session.

---

# 6. Locally Stored Information

ChatGPT Date Cleaner uses Chrome extension storage for a limited purpose.

### Stored Preference

Version 1.2.1 stores the selected interface language using:

`chrome.storage.local`

This preference allows the extension to remember the language selected by the user.

### Information Not Intentionally Persisted

The extension does not intentionally store the following in persistent extension storage:

- Complete conversation contents.
- Conversation titles.
- Conversation candidate lists.
- Authentication tokens.
- ChatGPT passwords.
- Selected retention dates.
- Selected conversation identifiers.
- Complete conversation histories.

These values may be maintained temporarily in memory while the page session is active.

### Changing or Removing Preferences

Users can change their preferred language through the application interface.

Removing the extension through Chrome normally removes its extension-specific local storage.

---

# 7. Communication with External Services

ChatGPT Date Cleaner communicates with the ChatGPT service at:

`https://chatgpt.com`

The extension uses this communication to:

1. Retrieve current session authentication information.
2. Retrieve available conversation metadata.
3. Retrieve individual conversation records for verification.
4. Submit user-confirmed conversation visibility-change requests.

### Undocumented Interfaces

Version 1.2.1 uses undocumented ChatGPT interfaces.

These interfaces may change without prior notice.

The extension developer does not control the interfaces or their server-side behavior.

### No Developer Data Collection Endpoint

The current release does not include a feature that forwards conversation information to a separate server operated by the extension developer.

It also does not contain third-party analytics or advertising network integrations.

### External Links

The documentation and application may provide links to external websites.

Opening an external website may involve separate data processing by that website and is subject to its own privacy practices.

---

# 8. CSV Exports

ChatGPT Date Cleaner allows users to export conversation metadata to a local CSV file.

### Information Included

Depending on available metadata, the CSV may include:

| Field | Description |
|---|---|
| Selected | Whether a conversation is selected |
| Title | Conversation title |
| Created | Creation date |
| Updated | Last modification date |
| URL | Link to the conversation |
| Retention date | Date used for filtering |

### Local Generation

The CSV is generated inside the browser using the available conversation metadata.

The extension initiates a local browser download.

It does not intentionally upload the exported CSV to a developer-operated service.

### Privacy Risks

Exported CSV files may contain sensitive information.

Conversation titles may reveal:

- Personal details.
- Professional activities.
- Project names.
- Confidential topics.
- Other private information.

### Recommended Precautions

- Store exported files securely.
- Avoid uploading them to public websites.
- Do not attach unredacted exports to GitHub Issues.
- Delete exports that are no longer needed.
- Protect devices and storage locations containing sensitive information.

**Important: The CSV is not a complete backup of conversation contents.**

---

# 9. Conversation Scanning

The extension analyzes available conversation metadata to determine eligibility under the selected retention date.

The scan may include:

- Regular conversations.
- Archived conversations, when enabled.
- Recognized Project conversations, when enabled.

### Date Processing

The extension compares creation and modification timestamps with the selected retention date.

Conversations are intended to qualify only when both timestamps fall before the selected cutoff.

The cutoff date is interpreted using the browser's local time zone.

### Missing Information

Conversations without sufficient timestamp information are excluded.

### Privacy Considerations

Scanning requires information to be retrieved from ChatGPT into the active browser session.

The extension does not intentionally retain scanned conversation lists in persistent storage.

---

# 10. Conversation Processing and Removal

When a user confirms a conversation-removal operation, the extension sends a request to ChatGPT.

### Current Technical Behavior

Version 1.2.1 uses an undocumented conversation visibility-change request.

The request sets the conversation's visibility state through ChatGPT's internal service.

### Permanent Data Erasure

**The extension cannot independently guarantee permanent deletion of conversation data from OpenAI's systems.**

A successful response from the service does not establish that the conversation has been permanently erased.

### Official Deletion Tools

Users who require official conversation deletion or personal-data erasure should use the relevant tools provided directly by OpenAI.

Official information:

[OpenAI — Deleting and Archiving Chats](https://help.openai.com/en/articles/8809935-deleting-and-archiving-chats-in-chatgpt)

[OpenAI Privacy Portal](https://privacy.openai.com/)

### No Recovery Function

The extension does not provide a built-in conversation recovery or undo feature.

Users should maintain a complete backup before attempting removal operations.

---

# 11. Data Retention

Data retention differs depending on where information is held.

### Extension Preferences

The selected language remains in local Chrome extension storage until it is changed or the extension's storage is removed.

### Temporary Session Data

Conversation metadata, selected candidates, and authentication information are maintained temporarily in memory during the active browser page session.

The extension does not intentionally save these values in its persistent storage.

### CSV Files

Downloaded CSV files remain on the user's device until the user deletes them or they are otherwise managed by the operating system or browser.

The project developer does not control the retention of locally downloaded files.

### ChatGPT Data

Conversation data held by OpenAI is governed by OpenAI's applicable policies.

The extension developer does not control OpenAI's internal storage, backups, or retention periods.

---

# 12. Data Sharing

Version 1.2.1 does not intentionally:

- Sell user information.
- Transfer conversation data to data brokers.
- Share conversation metadata with advertisers.
- Upload conversation histories to developer-operated servers.
- Send usage analytics to third-party tracking services.

The extension communicates with ChatGPT to perform its requested functions.

### OpenAI Data Processing

OpenAI operates ChatGPT independently from this extension.

The extension's Privacy Policy does not replace or modify OpenAI's privacy documentation.

Users should review:

[OpenAI Privacy Policy](https://openai.com/policies/privacy-policy/)

[OpenAI European Privacy Policy](https://openai.com/policies/eu-privacy-policy/)

---

# 13. Chrome Extension Permissions

ChatGPT Date Cleaner v1.2.1 uses Chrome Manifest V3.

### Requested Permission

`storage`

This permission is used to save the selected interface language.

### Website Access

The extension is configured to run on:

`https://chatgpt.com/*`

This allows its interface to appear inside the ChatGPT webpage and interact with the existing session.

### Scope

The current manifest does not request content-script access to unrelated websites.

The extension operates within the browser permission model provided by Chrome.

---

# 14. Security Measures

ChatGPT Date Cleaner includes safeguards intended to reduce accidental conversation processing.

These include:

- User-selected retention dates.
- Date-based candidate filtering.
- Exclusion of conversations with missing timestamps.
- Verification of current timestamps before removal requests.
- Default exclusion of recognized Project conversations.
- Backup acknowledgment.
- Mandatory disclaimer acceptance.
- Explicit typed confirmation.
- A stop option during processing.

### Important Limitations

These safeguards do not guarantee complete protection against:

- Software defects.
- Incorrect metadata.
- Changes to undocumented ChatGPT interfaces.
- Unexpected server responses.
- Human errors.
- Interrupted operations.

The extension should be treated as experimental software.

---

# 15. User Privacy Controls

Users can control several aspects of the extension.

### Available Choices

Users may:

- Choose or change the interface language.
- Select the retention date.
- Enable or disable archived conversation inclusion.
- Choose whether to include recognized Project conversations.
- Review eligible conversations.
- Adjust candidate selections.
- Generate CSV exports.
- Cancel confirmation dialogs.
- Stop processing between supported operations.
- Disable the extension.
- Remove the extension from Chrome.

### Important Distinction

Removing the extension does not restore conversations previously affected by its operations.

---

# 16. Children and Minors

ChatGPT Date Cleaner does not include an independent age-verification system.

The extension is intended for use by individuals who are permitted to access ChatGPT under the applicable service terms and laws.

Parents, guardians, and administrators should consider the risks associated with conversation-removal functionality.

---

# 17. Open-Source Transparency

ChatGPT Date Cleaner is distributed through its public GitHub repository.

The source code can be inspected by users and contributors.

**Official Repository:**

https://github.com/djpv10z-blip/Chat-GPT-date-cleaner

### License

The project is distributed under the MIT License.

[View MIT License](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/blob/main/LICENSE)

### Important

Open-source availability does not guarantee that software is free of defects or security vulnerabilities.

Users should obtain release files from the official repository and review relevant updates.

---

# 18. Privacy Rights

Depending on applicable law, individuals may have rights relating to their personal information.

Such rights may include, where applicable:

- Access to personal information.
- Correction of inaccurate information.
- Erasure of personal information.
- Restriction of certain processing activities.
- Objection to certain processing activities.
- Data portability.
- Other rights provided by applicable legislation.

### Data Held by OpenAI

Requests concerning personal data held by OpenAI should be directed to OpenAI through its official privacy channels.

[OpenAI Privacy Portal](https://privacy.openai.com/)

### Questions About This Extension

Questions about the extension's behavior may be directed to the project maintainer.

The applicability of privacy-law obligations depends on the actual circumstances and roles of the parties involved.

This document does not constitute a legal determination of GDPR compliance.

---

# 19. Contact and Privacy Reports

**Project:** ChatGPT Date Cleaner

**Current Version:** 1.2.1 Beta

**Platform:** Google Chrome

**License:** MIT

**Maintainer:** Repository owner

**Official GitHub Repository:**

https://github.com/djpv10z-blip/Chat-GPT-date-cleaner

### General Questions and Bug Reports

For general, non-sensitive questions:

[GitHub Issues](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/issues)

### Sensitive Reports

Do not submit sensitive personal information through public GitHub Issues.

For sensitive privacy or security reports, use a private contact method provided by the project maintainer.

**A dedicated private contact channel should be published before broader public distribution.**

---

# 20. Changes to This Privacy Policy

This Privacy Policy may be updated to reflect:

- New application features.
- Changes to Chrome permissions.
- Changes in authentication handling.
- Changes to data processing.
- Additional third-party services, if introduced.
- Security improvements.
- Applicable legal requirements.

Material updates should be documented through GitHub releases or the project Changelog.

Users are encouraged to review the latest policy when installing a new version.

---

# 21. Legal and Compliance Notice

This Privacy Policy describes the intended technical data-handling behavior of ChatGPT Date Cleaner v1.2.1.

It is not a certification of compliance with the GDPR or any other privacy legislation.

The developer's applicable obligations depend on the software's distribution model, actual data processing, location, and relevant laws.

Additional information or disclosures may be required in certain circumstances.

Nothing in this document removes legal rights or liabilities that cannot lawfully be excluded.

The project is independent and is not affiliated with OpenAI.

---

# 22. Official Documentation

| Page | Description |
|---|---|
| [Home](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Home) | Project overview |
| [Installation Guide](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Installation-Guide) | Installation and updates |
| [User Guide](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/User-Guide) | Complete operating instructions |
| [Safety & Disclaimer](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Safety-and-Disclaimer) | Safety and legal information |
| [FAQ & Troubleshooting](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/FAQ-and-Troubleshooting) | Frequently asked questions |
| [Changelog](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Changelog) | Version history |

---

# 23. Final Privacy Summary

### ChatGPT Date Cleaner — v1.2.1 Beta

**No developer-operated tracking service.**

**No developer-operated conversation database.**

**Local CSV generation.**

**Local language preference storage.**

**User-confirmed operations.**

**Communication with ChatGPT through the existing browser session.**

### Important Reminder

Privacy and safety depend on responsible use, secure device settings, verified backups, and the continued compatibility of the extension with ChatGPT.

The extension cannot guarantee absolute security or permanent data erasure.

---

**ChatGPT Date Cleaner — Version 1.2.1 Beta**

**Platform:** Google Chrome — Manifest V3

**Supported Languages:** 8

**License:** MIT

*Clean your history. Keep what matters.*

*Independent open-source project. Not affiliated with OpenAI.*

[← Safety & Disclaimer](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Safety-and-Disclaimer) | [Home](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Home) | [FAQ & Troubleshooting →](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/FAQ-and-Troubleshooting)
