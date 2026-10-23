<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>🔒 Privacy Policy</span></h1><h2><span>ChatGPT Date Cleaner — Version 1.2.0 Beta</span></h2><p><strong><span>Last updated:</span></strong><span> October 23, 2026</span></p><p><span>Your privacy matters.</span></p><p><span>This Privacy Policy explains how </span><strong><span>ChatGPT Date Cleaner</span></strong><span>, an independent Google Chrome extension, accesses, processes, stores, and protects information when you use its features.</span></p><p><span>ChatGPT Date Cleaner is an unofficial, third-party project and is not affiliated with, sponsored by, or endorsed by OpenAI.</span></p><div><hr></div><h2><span>1. Overview</span></h2><p><span>ChatGPT Date Cleaner is designed to help users review and manage their ChatGPT conversation history according to a user-defined retention date.</span></p><p><span>The extension operates locally within Google Chrome and communicates directly with ChatGPT using the user's existing authenticated browser session.</span></p><p><strong><span>The current version does not include a developer-operated backend server, analytics platform, or advertising network.</span></strong></p><h2><span>2. Information Processed by the Extension</span></h2><p><span>To perform its functions, ChatGPT Date Cleaner may process the following information:</span></p>
Data | Purpose
-- | --
Conversation titles | Display and identify conversations
Conversation identifiers | Identify conversations for operations
Creation timestamps | Determine eligibility by date
Last modification timestamps | Protect recently updated conversations
Archived status | Support archived conversation filtering
Project identifiers | Identify conversations associated with Projects
Selected retention date | Apply the user's date filter
Conversation selections | Determine which conversations to process
Interface language | Display the application in the chosen language

<p><span>Conversation titles and identifiers may contain or reveal personal information.</span></p><p><span>This information is processed within the active browser session.</span></p><h3><span>Conversation Content</span></h3><p><span>The extension does not intentionally collect or export complete conversation messages.</span></p><p><span>However, immediately before attempting to remove a selected conversation, it retrieves that conversation's detailed record from ChatGPT to verify its timestamps.</span></p><p><strong><span>This detailed response may also contain message content.</span></strong><span> Such content is not intentionally retained in persistent extension storage or included in the generated CSV.</span></p><h2><span>3. Authentication and Account Access</span></h2><p><span>ChatGPT Date Cleaner uses the user's existing authenticated ChatGPT browser session.</span></p><p><span>The extension may obtain a temporary authentication access token through ChatGPT's session interface to communicate with ChatGPT's internal endpoints.</span></p><p><span>This token is held in memory while the browser page remains active.</span></p><p><span>The extension does not intentionally save passwords, authentication tokens, or session cookies in Chrome's persistent extension storage.</span></p><p><span>Authentication information is used solely to communicate with ChatGPT.</span></p><p><strong><span>Never share your account credentials, session tokens, or cookies with the project maintainer or other users.</span></strong></p><h2><span>4. Locally Stored Information</span></h2><p><span>Version 1.2.0 uses </span><code><span>chrome.storage.local</span></code><span> to save the user's preferred interface language.</span></p><p><span>The stored language preference allows the application to display the previously selected language on subsequent launches.</span></p><p><span>The extension does not intentionally store conversation titles, conversation histories, selected conversation lists, or authentication tokens in persistent extension storage.</span></p><p><span>The selected date, candidate list, and operation state are maintained in memory during the active page session.</span></p><p><span>Removing the extension clears its Chrome extension storage according to Chrome's storage behavior.</span></p><h2><span>5. Communication with External Services</span></h2><p><span>ChatGPT Date Cleaner communicates with ChatGPT's service at:</span></p><p><code><span>https://chatgpt.com</span></code></p><p><span>These communications are required to:</span></p><ul><li><p><span>Obtain current session authentication information.</span></p></li><li><p><span>Retrieve available conversation metadata.</span></p></li><li><p><span>Retrieve individual conversation details for verification.</span></p></li><li><p><span>Submit user-confirmed conversation visibility changes.</span></p></li></ul><h3><span>No Developer-Operated Data Collection Server</span></h3><p><span>Version 1.2.0 does not include any feature that sends conversation data to a server operated by the extension developer.</span></p><p><span>It also does not contain:</span></p><ul><li><p><span>Third-party analytics services.</span></p></li><li><p><span>Advertising networks.</span></p></li><li><p><span>Tracking pixels.</span></p></li><li><p><span>External telemetry services.</span></p></li><li><p><span>Third-party data collection endpoints.</span></p></li></ul><p><strong><span>Important:</span></strong><span> ChatGPT itself may process and retain information according to OpenAI's own privacy policies.</span></p><p><span>This Privacy Policy describes the extension's behavior, not OpenAI's data processing practices.</span></p><h2><span>6. CSV Exports</span></h2><p><span>Users may generate and download a CSV file containing information about conversations identified during a scan.</span></p><p><span>The CSV may include:</span></p><ul><li><p><span>Whether a conversation is selected.</span></p></li><li><p><span>Conversation title.</span></p></li><li><p><span>Creation date.</span></p></li><li><p><span>Last modification date.</span></p></li><li><p><span>Conversation URL.</span></p></li><li><p><span>Selected retention date.</span></p></li></ul><p><span>CSV generation occurs locally in the browser.</span></p><p><span>The extension does not intentionally upload generated CSV files to an external service.</span></p><h3><span>User Responsibility</span></h3><p><span>Exported CSV files may contain sensitive information, particularly in conversation titles.</span></p><p><span>Users should store these files securely and avoid sharing them publicly.</span></p><p><strong><span>CSV exports are not complete backups of conversation contents.</span></strong></p><h2><span>7. Conversation Removal Operations</span></h2><p><span>When a user confirms a removal operation, the extension sends a request to ChatGPT's internal service.</span></p><p><span>Version 1.2.0 currently uses a conversation visibility-change request.</span></p><p><span>The exact server-side effect of this undocumented operation has not been independently verified.</span></p><p><span>Consequently, the extension cannot guarantee permanent deletion of conversation data from OpenAI's systems.</span></p><p><span>For official account data management, deletion requests, or privacy rights, users should consult OpenAI's available privacy tools.</span></p><p><span>The extension does not control OpenAI's storage policies, backups, retention periods, or account deletion procedures.</span></p><h2><span>8. Data Retention</span></h2><h3><span>Information Stored by the Extension</span></h3><p><span>The preferred interface language remains in Chrome's local extension storage until it is changed or the extension's storage is cleared.</span></p><p><span>Temporary conversation information and authentication data are maintained in memory during the active page session and are not intentionally persisted by the extension.</span></p><h3><span>Exported Files</span></h3><p><span>CSV files downloaded by the user remain on the user's device until the user deletes them.</span></p><p><span>The developer does not control the retention of downloaded files.</span></p><h3><span>Information Held by OpenAI</span></h3><p><span>Conversation data processed by ChatGPT is subject to OpenAI's own data retention and privacy policies.</span></p><p><span>The developer of ChatGPT Date Cleaner cannot independently erase information retained by OpenAI.</span></p><h2><span>9. Data Sharing</span></h2><p><span>Version 1.2.0 does not intentionally sell, rent, or disclose user conversation data to advertisers, data brokers, or analytics providers.</span></p><p><span>No developer-operated account registration system is required.</span></p><p><span>However, information continues to be exchanged with ChatGPT as part of normal extension functionality.</span></p><p><span>Users should review OpenAI's Privacy Policy to understand how OpenAI processes information.</span></p><h2><span>10. Permissions Requested</span></h2><p><span>The Chrome extension requests the following permission:</span></p><p><strong><span>Storage</span></strong></p><p><span>Used to save the selected interface language locally.</span></p><h3><span>Website Access</span></h3><p><span>The extension runs on:</span></p><p><code><span>https://chatgpt.com/*</span></code></p><p><span>This access allows the application to provide its interface and interact with ChatGPT conversation management functions.</span></p><p><span>The supplied v1.2.0 manifest does not request access to unrelated websites.</span></p><h2><span>11. Security Measures and Limitations</span></h2><p><span>The extension includes several safeguards intended to reduce the risk of unintended operations:</span></p><ul><li><p><span>Explicit user confirmation before removal.</span></p></li><li><p><span>Mandatory acknowledgment of the deletion warning.</span></p></li><li><p><span>Date-based conversation filtering.</span></p></li><li><p><span>Conversation metadata verification before removal requests.</span></p></li><li><p><span>Exclusion of conversations with unverifiable timestamps.</span></p></li><li><p><span>Optional protection of recognized Project conversations.</span></p></li><li><p><span>Ability to stop processing between operations.</span></p></li></ul><p><span>These safeguards cannot guarantee that every unintended operation will be prevented.</span></p><p><span>The extension depends on undocumented ChatGPT interfaces that may change without notice.</span></p><p><span>No software can guarantee absolute security.</span></p><h2><span>12. User Choices and Controls</span></h2><p><span>Users may:</span></p><ul><li><p><span>Choose or change the interface language.</span></p></li><li><p><span>Select a retention date.</span></p></li><li><p><span>Enable or disable archived conversation inclusion.</span></p></li><li><p><span>Choose whether to include recognized Project conversations.</span></p></li><li><p><span>Review and adjust conversation selections.</span></p></li><li><p><span>Generate CSV exports.</span></p></li><li><p><span>Cancel confirmation dialogs.</span></p></li><li><p><span>Stop active processing.</span></p></li><li><p><span>Disable or uninstall the extension.</span></p></li></ul><p><span>Uninstalling the extension does not restore conversations previously removed from ChatGPT's visible history.</span></p><h2><span>13. Children and Minors</span></h2><p><span>ChatGPT Date Cleaner is intended for users who are permitted to use ChatGPT under the applicable service terms and local laws.</span></p><p><span>The extension does not include dedicated age-verification or parental-control functionality.</span></p><p><span>Parents, guardians, and administrators should consider the potential risks before allowing access to conversation-removal functionality.</span></p><h2><span>14. Third-Party Services</span></h2><p><span>The extension is designed to operate with ChatGPT, a service provided by OpenAI.</span></p><p><span>OpenAI's data processing is governed by its applicable privacy documentation.</span></p><p><span>For additional information, visit:</span></p><ul><li><p><a href="https://openai.com/policies/privacy-policy/"><span>OpenAI Privacy Policy</span></a></p></li><li><p><a href="https://openai.com/policies/eu-privacy-policy/"><span>OpenAI European Privacy Policy</span></a></p></li><li><p><a href="https://privacy.openai.com/"><span>OpenAI Privacy Portal</span></a></p></li><li><p><a href="https://help.openai.com/en/articles/7730893-data-controls-in-chatgpt"><span>ChatGPT Data Controls</span></a></p></li></ul><p><span>The extension developer does not control the content or operation of these external services.</span></p><h2><span>15. Privacy Rights and Requests</span></h2><p><span>Depending on applicable privacy legislation, individuals may have rights relating to their personal data.</span></p><p><span>Requests concerning personal data held by OpenAI should be directed to OpenAI through its official privacy channels.</span></p><p><span>Questions about how this extension operates may be directed to the project maintainer through the GitHub repository.</span></p><p><strong><span>Do not include passwords, authentication tokens, conversation contents, or other sensitive information in public GitHub Issues.</span></strong></p><p><span>The project maintainer should provide a suitable private contact method for sensitive privacy or security requests.</span></p><h2><span>16. Changes to This Privacy Policy</span></h2><p><span>This Privacy Policy may be revised as the extension develops.</span></p><p><span>Changes may reflect:</span></p><ul><li><p><span>New features.</span></p></li><li><p><span>Changes in browser permissions.</span></p></li><li><p><span>Changes in data processing.</span></p></li><li><p><span>Security improvements.</span></p></li><li><p><span>Updates to applicable legal requirements.</span></p></li></ul><p><span>Material changes should be documented in the project's GitHub repository and release history.</span></p><p><span>Users are encouraged to review the applicable policy when installing a new release.</span></p><h2><span>17. Contact and Project Information</span></h2><p><strong><span>Project:</span></strong><span> ChatGPT Date Cleaner</span></p><p><strong><span>Version:</span></strong><span> 1.2.0 Beta</span></p><p><strong><span>Platform:</span></strong><span> Google Chrome</span></p><p><strong><span>Project website:</span></strong><span> Official GitHub repository</span></p><p><strong><span>Maintainer:</span></strong><span> Repository owner</span></p><p><strong><span>Privacy contact:</span></strong><span> To be provided by the project maintainer before public release.</span></p><p><span>General technical questions, feature requests, and bug reports may be submitted through GitHub Issues.</span></p><p><span>Sensitive reports should be made through a private contact channel once one is provided.</span></p><h2><span>18. Legal Notice</span></h2><p><span>This document describes the technical data-handling behavior observed in ChatGPT Date Cleaner v1.2.0.</span></p><p><span>It is not a certification of compliance with the GDPR or any other privacy legislation.</span></p><p><span>Additional disclosures, contact details, or legal obligations may apply depending on the developer's role, location, distribution model, and data processing activities.</span></p><p><span>The Privacy Policy should be reviewed whenever the extension's code or data-handling practices change.</span></p><div><hr></div><h3><span>Privacy by Design</span></h3><p><strong><span>No developer-operated data collection server. No advertising trackers. User-controlled operations.</span></strong></p><p><span>ChatGPT Date Cleaner is an independent, unofficial project.</span></p><p><a href="https://chatgpt.com/c/Safety-and-Disclaimer"><span>← Safety &amp; Disclaimer</span></a><span> | </span><a href="https://chatgpt.com/c/Home"><span>Home</span></a><span> | </span><a href="https://chatgpt.com/c/FAQ-and-Troubleshooting"><span>FAQ &amp; Troubleshooting →</span></a></p></body></html><!--EndFragment-->
</body>
</html># 🔒 Privacy Policy

## ChatGPT Date Cleaner — Version 1.2.0 Beta

**Last updated:** October 23, 2026

Your privacy matters.

This Privacy Policy explains how **ChatGPT Date Cleaner**, an independent Google Chrome extension, accesses, processes, stores, and protects information when you use its features.

ChatGPT Date Cleaner is an unofficial, third-party project and is not affiliated with, sponsored by, or endorsed by OpenAI.

---

## 1. Overview

ChatGPT Date Cleaner is designed to help users review and manage their ChatGPT conversation history according to a user-defined retention date.

The extension operates locally within Google Chrome and communicates directly with ChatGPT using the user's existing authenticated browser session.

**The current version does not include a developer-operated backend server, analytics platform, or advertising network.**

## 2. Information Processed by the Extension

To perform its functions, ChatGPT Date Cleaner may process the following information:

| Data | Purpose |
|---|---|
| Conversation titles | Display and identify conversations |
| Conversation identifiers | Identify conversations for operations |
| Creation timestamps | Determine eligibility by date |
| Last modification timestamps | Protect recently updated conversations |
| Archived status | Support archived conversation filtering |
| Project identifiers | Identify conversations associated with Projects |
| Selected retention date | Apply the user's date filter |
| Conversation selections | Determine which conversations to process |
| Interface language | Display the application in the chosen language |

Conversation titles and identifiers may contain or reveal personal information.

This information is processed within the active browser session.

### Conversation Content

The extension does not intentionally collect or export complete conversation messages.

However, immediately before attempting to remove a selected conversation, it retrieves that conversation's detailed record from ChatGPT to verify its timestamps.

**This detailed response may also contain message content.** Such content is not intentionally retained in persistent extension storage or included in the generated CSV.

## 3. Authentication and Account Access

ChatGPT Date Cleaner uses the user's existing authenticated ChatGPT browser session.

The extension may obtain a temporary authentication access token through ChatGPT's session interface to communicate with ChatGPT's internal endpoints.

This token is held in memory while the browser page remains active.

The extension does not intentionally save passwords, authentication tokens, or session cookies in Chrome's persistent extension storage.

Authentication information is used solely to communicate with ChatGPT.

**Never share your account credentials, session tokens, or cookies with the project maintainer or other users.**

## 4. Locally Stored Information

Version 1.2.0 uses `chrome.storage.local` to save the user's preferred interface language.

The stored language preference allows the application to display the previously selected language on subsequent launches.

The extension does not intentionally store conversation titles, conversation histories, selected conversation lists, or authentication tokens in persistent extension storage.

The selected date, candidate list, and operation state are maintained in memory during the active page session.

Removing the extension clears its Chrome extension storage according to Chrome's storage behavior.

## 5. Communication with External Services

ChatGPT Date Cleaner communicates with ChatGPT's service at:

`https://chatgpt.com`

These communications are required to:

- Obtain current session authentication information.
- Retrieve available conversation metadata.
- Retrieve individual conversation details for verification.
- Submit user-confirmed conversation visibility changes.

### No Developer-Operated Data Collection Server

Version 1.2.0 does not include any feature that sends conversation data to a server operated by the extension developer.

It also does not contain:

- Third-party analytics services.
- Advertising networks.
- Tracking pixels.
- External telemetry services.
- Third-party data collection endpoints.

**Important:** ChatGPT itself may process and retain information according to OpenAI's own privacy policies.

This Privacy Policy describes the extension's behavior, not OpenAI's data processing practices.

## 6. CSV Exports

Users may generate and download a CSV file containing information about conversations identified during a scan.

The CSV may include:

- Whether a conversation is selected.
- Conversation title.
- Creation date.
- Last modification date.
- Conversation URL.
- Selected retention date.

CSV generation occurs locally in the browser.

The extension does not intentionally upload generated CSV files to an external service.

### User Responsibility

Exported CSV files may contain sensitive information, particularly in conversation titles.

Users should store these files securely and avoid sharing them publicly.

**CSV exports are not complete backups of conversation contents.**

## 7. Conversation Removal Operations

When a user confirms a removal operation, the extension sends a request to ChatGPT's internal service.

Version 1.2.0 currently uses a conversation visibility-change request.

The exact server-side effect of this undocumented operation has not been independently verified.

Consequently, the extension cannot guarantee permanent deletion of conversation data from OpenAI's systems.

For official account data management, deletion requests, or privacy rights, users should consult OpenAI's available privacy tools.

The extension does not control OpenAI's storage policies, backups, retention periods, or account deletion procedures.

## 8. Data Retention

### Information Stored by the Extension

The preferred interface language remains in Chrome's local extension storage until it is changed or the extension's storage is cleared.

Temporary conversation information and authentication data are maintained in memory during the active page session and are not intentionally persisted by the extension.

### Exported Files

CSV files downloaded by the user remain on the user's device until the user deletes them.

The developer does not control the retention of downloaded files.

### Information Held by OpenAI

Conversation data processed by ChatGPT is subject to OpenAI's own data retention and privacy policies.

The developer of ChatGPT Date Cleaner cannot independently erase information retained by OpenAI.

## 9. Data Sharing

Version 1.2.0 does not intentionally sell, rent, or disclose user conversation data to advertisers, data brokers, or analytics providers.

No developer-operated account registration system is required.

However, information continues to be exchanged with ChatGPT as part of normal extension functionality.

Users should review OpenAI's Privacy Policy to understand how OpenAI processes information.

## 10. Permissions Requested

The Chrome extension requests the following permission:

**Storage**

Used to save the selected interface language locally.

### Website Access

The extension runs on:

`https://chatgpt.com/*`

This access allows the application to provide its interface and interact with ChatGPT conversation management functions.

The supplied v1.2.0 manifest does not request access to unrelated websites.

## 11. Security Measures and Limitations

The extension includes several safeguards intended to reduce the risk of unintended operations:

- Explicit user confirmation before removal.
- Mandatory acknowledgment of the deletion warning.
- Date-based conversation filtering.
- Conversation metadata verification before removal requests.
- Exclusion of conversations with unverifiable timestamps.
- Optional protection of recognized Project conversations.
- Ability to stop processing between operations.

These safeguards cannot guarantee that every unintended operation will be prevented.

The extension depends on undocumented ChatGPT interfaces that may change without notice.

No software can guarantee absolute security.

## 12. User Choices and Controls

Users may:

- Choose or change the interface language.
- Select a retention date.
- Enable or disable archived conversation inclusion.
- Choose whether to include recognized Project conversations.
- Review and adjust conversation selections.
- Generate CSV exports.
- Cancel confirmation dialogs.
- Stop active processing.
- Disable or uninstall the extension.

Uninstalling the extension does not restore conversations previously removed from ChatGPT's visible history.

## 13. Children and Minors

ChatGPT Date Cleaner is intended for users who are permitted to use ChatGPT under the applicable service terms and local laws.

The extension does not include dedicated age-verification or parental-control functionality.

Parents, guardians, and administrators should consider the potential risks before allowing access to conversation-removal functionality.

## 14. Third-Party Services

The extension is designed to operate with ChatGPT, a service provided by OpenAI.

OpenAI's data processing is governed by its applicable privacy documentation.

For additional information, visit:

- [[OpenAI Privacy Policy](https://openai.com/policies/privacy-policy/)](https://openai.com/policies/privacy-policy/)
- [[OpenAI European Privacy Policy](https://openai.com/policies/eu-privacy-policy/)](https://openai.com/policies/eu-privacy-policy/)
- [[OpenAI Privacy Portal](https://privacy.openai.com/)](https://privacy.openai.com/)
- [[ChatGPT Data Controls](https://help.openai.com/en/articles/7730893-data-controls-in-chatgpt)](https://help.openai.com/en/articles/7730893-data-controls-in-chatgpt)

The extension developer does not control the content or operation of these external services.

## 15. Privacy Rights and Requests

Depending on applicable privacy legislation, individuals may have rights relating to their personal data.

Requests concerning personal data held by OpenAI should be directed to OpenAI through its official privacy channels.

Questions about how this extension operates may be directed to the project maintainer through the GitHub repository.

**Do not include passwords, authentication tokens, conversation contents, or other sensitive information in public GitHub Issues.**

The project maintainer should provide a suitable private contact method for sensitive privacy or security requests.

## 16. Changes to This Privacy Policy

This Privacy Policy may be revised as the extension develops.

Changes may reflect:

- New features.
- Changes in browser permissions.
- Changes in data processing.
- Security improvements.
- Updates to applicable legal requirements.

Material changes should be documented in the project's GitHub repository and release history.

Users are encouraged to review the applicable policy when installing a new release.

## 17. Contact and Project Information

**Project:** ChatGPT Date Cleaner

**Version:** 1.2.0 Beta

**Platform:** Google Chrome

**Project website:** Official GitHub repository

**Maintainer:** Repository owner

**Privacy contact:** To be provided by the project maintainer before public release.

General technical questions, feature requests, and bug reports may be submitted through GitHub Issues.

Sensitive reports should be made through a private contact channel once one is provided.

## 18. Legal Notice

This document describes the technical data-handling behavior observed in ChatGPT Date Cleaner v1.2.0.

It is not a certification of compliance with the GDPR or any other privacy legislation.

Additional disclosures, contact details, or legal obligations may apply depending on the developer's role, location, distribution model, and data processing activities.

The Privacy Policy should be reviewed whenever the extension's code or data-handling practices change.

---

### Privacy by Design

**No developer-operated data collection server. No advertising trackers. User-controlled operations.**

ChatGPT Date Cleaner is an independent, unofficial project.

[[← Safety & Disclaimer](https://chatgpt.com/c/Safety-and-Disclaimer)](Safety-and-Disclaimer) | [[Home](https://chatgpt.com/c/Home)](Home) | [[FAQ & Troubleshooting →](https://chatgpt.com/c/FAQ-and-Troubleshooting)](FAQ-and-Troubleshooting)