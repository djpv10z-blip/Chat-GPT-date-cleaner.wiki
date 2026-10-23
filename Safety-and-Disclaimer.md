
# ⚠️ Safety & Disclaimer

## ChatGPT Date Cleaner — Version 1.2.1 Beta

**Safety Information, User Responsibilities and Legal Notices**

**Last Updated:** October 23, 2026

**Current Version:** 1.2.1 Beta

**License:** MIT

> ⚠️ **IMPORTANT WARNING**
>
> ChatGPT Date Cleaner is experimental software capable of modifying the visibility of conversations in your ChatGPT account.
>
> Operations may result in loss of access to important information.
>
> **Always create and verify a complete backup before using any removal function.**

---

# 1. About ChatGPT Date Cleaner

ChatGPT Date Cleaner is a free and open-source Google Chrome extension designed to help users review, organize, and selectively remove older ChatGPT conversations according to a customizable retention date.

The extension provides:

- Date-based conversation filtering.
- Conversation metadata analysis.
- Selective conversation processing.
- CSV exports.
- Archived conversation filtering.
- Optional inclusion of Project conversations.
- Multilingual support.
- Explicit confirmation before removal operations.

The project is distributed under the MIT License.

### Independent Software

**ChatGPT Date Cleaner is an independent, unofficial third-party project.**

It is not developed, maintained, sponsored, approved, or endorsed by OpenAI.

The use of the names "ChatGPT" and "OpenAI" is solely for identification and compatibility purposes.

All respective trademarks belong to their owners.

---

# 2. Experimental Software — Beta Status

ChatGPT Date Cleaner v1.2.1 is experimental software.

It interacts with undocumented ChatGPT interfaces that may change, become unavailable, or behave differently without notice.

These interfaces are not guaranteed public integration endpoints.

### Technical Risks

Possible risks include:

- Unexpected application errors.
- Incomplete conversation scanning.
- Incorrect or incomplete metadata.
- Temporary or permanent incompatibility.
- Authentication errors.
- Server-side request failures.
- Unexpected changes in conversation visibility.
- Interrupted processing.
- Unexpected results following service updates.

The developer cannot guarantee continuous compatibility with ChatGPT.

**Do not use the extension on irreplaceable data without first creating and verifying a complete backup.**

---

# 3. Risk of Losing Access to Conversations

ChatGPT conversations may contain valuable information, including:

- Personal notes and documents.
- Professional correspondence.
- Business information.
- Technical documentation.
- Source code and programming discussions.
- Academic research.
- Project information.
- Financial records.
- Other important content.

Using conversation-removal functions may cause selected conversations to disappear from the visible ChatGPT history.

The extension does not provide a built-in recovery or undo mechanism.

### Important

**An operation should be treated as potentially irreversible.**

Users should never assume that a conversation can be recovered after an operation.

---

# 4. Visibility Changes vs. Permanent Deletion

This distinction is particularly important.

### Current Extension Behavior

ChatGPT Date Cleaner v1.2.1 uses an undocumented internal operation that changes conversation visibility.

A successful server response does not independently demonstrate that the conversation has been permanently deleted from OpenAI's systems.

The precise server-side consequences of this undocumented operation have not been fully verified.

### Official ChatGPT Deletion

OpenAI provides official mechanisms for deleting conversations from ChatGPT.

According to OpenAI's documentation, conversations deleted through supported ChatGPT deletion controls are removed from the user's account view and scheduled for permanent deletion according to OpenAI's applicable retention rules and exceptions.

These official behaviors must not automatically be attributed to undocumented extension operations.

### Official Documentation

[OpenAI — Deleting and Archiving Chats](https://help.openai.com/en/articles/8809935-deleting-and-archiving-chats-in-chatgpt)

### Important Notice

**ChatGPT Date Cleaner does not guarantee permanent data erasure or compliance with formal data-erasure requests.**

Users requiring official deletion should use OpenAI's supported account-management and privacy tools.

---

# 5. Mandatory Backup Recommendation

Before performing any conversation-removal operation, users should create and verify a complete backup of their ChatGPT data.

### Recommended Backup Procedure

1. Open ChatGPT.
2. Access account Settings.
3. Navigate to Data Controls.
4. Select Export Data.
5. Follow the instructions provided by ChatGPT.
6. Download the data export when available.
7. Verify that important conversations are included.
8. Store the backup securely.

Official instructions:

[OpenAI — Exporting ChatGPT History and Data](https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data)

### Backup Verification

The extension requires users to acknowledge that a backup has been saved before enabling removal operations.

However, it cannot independently verify whether the backup is:

- Complete.
- Accurate.
- Accessible.
- Recoverable.
- Securely stored.

### CSV Export Warning

**The CSV file generated by ChatGPT Date Cleaner is not a complete backup.**

It contains conversation metadata rather than complete message contents.

Do not rely on the CSV as your only data backup.

---

# 6. Date Filtering and Conversation Protection

ChatGPT Date Cleaner allows users to define a date from which conversations should be preserved.

### Intended Protection Rule

A conversation is eligible for processing only when both its creation date and last modification date are earlier than the selected cutoff.

Conversations created or updated on or after the cutoff date are intended to be protected.

Conversations with insufficient timestamp information are excluded.

### Example

**Retention date: January 1, 2026**

| Conversation | Expected Classification |
|---|---|
| Created and updated in 2024 | Eligible |
| Created and updated in 2025 | Eligible |
| Created in 2024, updated in 2026 | Protected |
| Created January 1, 2026 | Protected |
| Created after January 1, 2026 | Protected |
| Required timestamps unavailable | Excluded |

### Limitations

Date filtering relies on metadata returned by undocumented ChatGPT interfaces.

The developer cannot guarantee that the metadata will always be accurate or complete.

Unexpected changes to these interfaces may affect classification.

**Users must independently review the candidate selection before confirmation.**

---

# 7. Archived and Project Conversations

The extension provides configuration options for archived and Project conversations.

### Archived Conversations

Archived conversations may be included when the corresponding option is enabled.

Users should remember that archiving and deleting are different operations within ChatGPT.

### Project Conversations

Recognized Project conversations are excluded by default.

Users may intentionally enable their inclusion.

### Important Limitation

Project identification relies on metadata exposed by ChatGPT.

Not every Project association is guaranteed to be detected correctly.

Users should not rely on this filter as an absolute protection mechanism.

---

# 8. Large Conversation Collections

The current Beta may identify more conversations than are displayed in the interface.

### Display Limitation

The conversation table displays a maximum of 350 candidate rows.

Additional candidates may remain selected even though they are not individually visible.

### Example

- Eligible conversations: 600.
- Visible conversations: 350.
- Initially selected conversations: 600.

**A conversation not visible in the table may still be selected for processing.**

### Safety Recommendations

Before any bulk operation:

1. Check the total number of selected conversations.
2. Review the complete CSV export.
3. Verify that important conversations are protected.
4. Prefer smaller selections where practical.
5. Avoid unattended bulk operations.

---

# 9. Mandatory Confirmation Before Processing

ChatGPT Date Cleaner includes a mandatory disclaimer before conversation-removal operations.

### Confirmation Requirements

Users must:

1. Read the displayed warning.
2. Acknowledge the potential risks.
3. Select the required consent checkbox.
4. Enter the exact confirmation phrase requested.
5. Explicitly confirm the operation.

The application is designed not to initiate the requested removal operation if these requirements have not been completed.

### Important Limitation

The confirmation system is intended to reduce accidental actions.

It cannot eliminate:

- Software defects.
- Human selection errors.
- Unexpected API behavior.
- Network failures.
- Server-side errors.
- Incomplete metadata.

**Accepting the disclaimer does not waive rights that cannot legally be waived.**

---

# 10. Single-Conversation Testing

Before attempting bulk processing, users are strongly encouraged to test the extension on one unimportant conversation.

### Recommended Procedure

1. Export and verify a complete backup.
2. Select the intended retention date.
3. Run the conversation scan.
4. Review the selected candidate.
5. Download the CSV.
6. Use the single-conversation test operation.
7. Read and accept the disclaimer.
8. Verify the visible result in ChatGPT.
9. Run a new scan.

### Important

**The single-conversation test is not a simulation.**

It may cause a real conversation to disappear from the visible history.

Select a conversation you are prepared to lose access to.

---

# 11. Bulk Processing Risks

Processing multiple conversations introduces additional risks.

Potential problems include:

- Incorrect candidate selection.
- Unexpected server responses.
- Rate limiting.
- Session expiration.
- Interrupted processing.
- Metadata changes during processing.
- Partial completion of operations.

### Sequential Processing

The extension is designed to process selected conversations sequentially.

Before each operation, it attempts to verify the available conversation metadata.

If required verification fails, processing is designed to stop.

### No Guarantee

These checks reduce certain risks but do not guarantee that every unintended action can be prevented.

Users should prefer small, reviewable batches.

---

# 12. Stopping an Operation

The extension provides a Stop control during supported active operations.

### How It Works

Selecting Stop requests that processing be interrupted.

However:

- Requests already in progress may finish.
- Previously completed operations remain effective.
- Stopping does not restore conversations.
- A new scan may be required to determine the current state.

### Important

**Stop is not an Undo function.**

After an interruption, verify the conversation history before attempting additional operations.

---

# 13. User Responsibilities

Users are responsible for making informed decisions when operating the extension.

Recommended responsibilities include:

- Selecting the correct retention date.
- Reviewing filtering settings.
- Examining eligible conversations.
- Checking the selected candidate count.
- Creating and verifying backups.
- Understanding the mandatory disclaimer.
- Confirming actions intentionally.
- Testing functionality before extensive use.
- Reviewing operation results.
- Protecting account credentials.
- Keeping the extension updated.
- Complying with applicable service terms and laws.

These recommendations do not remove any legal obligations that may apply to the software developer.

---

# 14. Limitation of Warranties

**To the maximum extent permitted by applicable law**, ChatGPT Date Cleaner is provided on an "AS IS" and "AS AVAILABLE" basis.

No guarantee is made regarding:

- Continuous availability.
- Uninterrupted operation.
- Compatibility with future ChatGPT versions.
- Accuracy of all conversation metadata.
- Successful processing of every selected conversation.
- Recovery of affected conversations.
- Permanent deletion of data from OpenAI systems.
- Fitness for a particular purpose.

The MIT License contains additional terms concerning warranties and liability.

See:

[MIT License](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/blob/main/LICENSE)

---

# 15. Limitation of Developer Liability

To the maximum extent permitted by applicable law, the developer and contributors disclaim liability for losses arising from the use of, or inability to use, this software.

Potential losses may include:

- Loss of access to conversations.
- Loss of information.
- Business interruption.
- Lost productivity.
- Unexpected changes to account history.
- Service incompatibility.
- Other direct or indirect consequences, where exclusion is legally permitted.

### Mandatory Legal Protections

**Nothing in this document excludes or limits liability that cannot lawfully be excluded or limited.**

This includes applicable mandatory consumer protections and liabilities that cannot be excluded under the governing law.

Any limitation of liability is effective only to the extent permitted by applicable law.

The user's acknowledgment of a disclaimer does not automatically release the developer from all legal responsibility.

---

# 16. No Official OpenAI Affiliation

ChatGPT Date Cleaner is an independent third-party project.

It is not an official OpenAI application, integration, or supported data-management service.

OpenAI does not provide technical support for this extension.

The developer does not control ChatGPT's infrastructure, authentication systems, internal interfaces, or data-retention policies.

### Third-Party Changes

OpenAI may modify its services without notice.

Such changes may affect extension compatibility or functionality.

No guarantee of continued compatibility is provided.

---

# 17. Privacy and Account Security

The extension interacts with ChatGPT through the user's existing authenticated browser session.

Conversation metadata may contain personal or confidential information.

### Security Recommendations

Never disclose:

- ChatGPT passwords.
- Authentication tokens.
- Session cookies.
- Private conversations.
- Sensitive CSV exports.
- Confidential business data.

### Bug Reports

When reporting issues, users should remove sensitive information from screenshots, logs, and exported files.

Do not upload complete private conversation histories to public GitHub Issues.

For more information:

[Privacy Policy](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Privacy-Policy)

---

# 18. Open-Source Distribution

ChatGPT Date Cleaner is distributed under the MIT License.

The license permits use, modification, redistribution, and other activities subject to its terms.

The MIT License also contains warranty and liability disclaimers.

Users and contributors should review the license before redistributing or modifying the software.

### Important

Open-source availability does not guarantee that software is free from defects or appropriate for every use case.

---

# 19. Recommended Safe Usage

For a safer experience:

1. Download the extension from the official GitHub repository.
2. Verify the release version.
3. Create and inspect a complete ChatGPT data backup.
4. Confirm the selected retention date.
5. Review archived and Project settings.
6. Run a conversation scan.
7. Export and review the CSV.
8. Check the total number of selected candidates.
9. Test with one unimportant conversation.
10. Verify the test result.
11. Prefer smaller batches.
12. Stop if unexpected behavior occurs.
13. Perform a final verification after processing.

**Never bypass the built-in safety and confirmation controls.**

---

# 20. Data Protection and Privacy Rights

Users seeking formal erasure of personal data should use the privacy tools provided by OpenAI.

ChatGPT Date Cleaner does not represent an official data-erasure mechanism.

### Official Resources

[OpenAI Privacy Policy](https://openai.com/policies/privacy-policy/)

[OpenAI Privacy Portal](https://privacy.openai.com/)

[OpenAI — Deleting and Archiving Chats](https://help.openai.com/en/articles/8809935-deleting-and-archiving-chats-in-chatgpt)

The extension developer cannot independently guarantee the permanent removal of information retained by OpenAI.

---

# 21. Reporting Security Issues

Security-related issues should be reported responsibly.

Avoid publishing:

- Credentials.
- Authentication tokens.
- Session cookies.
- Private user information.
- Sensitive conversation data.

General technical problems may be reported through:

[GitHub Issues](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/issues)

For sensitive security matters, use a private communication channel designated by the repository maintainer, if available.

---

# 22. Changes to This Disclaimer

This document may be updated following:

- Software changes.
- New features.
- Security improvements.
- Changes to underlying services.
- Applicable legal or regulatory developments.
- User or contributor feedback.

Material changes should be documented through the project's repository and release notes.

Users should review the applicable warnings when installing new versions.

---

# 23. Final User Acknowledgment

By intentionally confirming a conversation-removal operation through the extension, the user acknowledges having been presented with relevant safety information.

The user acknowledges that:

- The software is experimental.
- Conversation access may be affected.
- Unexpected technical behavior may occur.
- The extension does not guarantee permanent data erasure.
- A complete backup is strongly recommended.
- The application does not include a recovery mechanism.

### Legal Clarification

This acknowledgment does not constitute a blanket waiver of legal rights.

It does not override mandatory laws or eliminate liabilities that cannot legally be excluded.

---

# 24. Documentation

| Page | Description |
|---|---|
| [Home](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Home) | Project overview |
| [Installation Guide](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Installation-Guide) | Installation and updating |
| [User Guide](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/User-Guide) | Complete operating manual |
| [Privacy Policy](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Privacy-Policy) | Privacy and data processing |
| [FAQ & Troubleshooting](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/FAQ-and-Troubleshooting) | Common questions and solutions |
| [Changelog](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Changelog) | Version history |

---

# 25. Final Notice

**ChatGPT Date Cleaner — Version 1.2.1 Beta**

**Platform:** Google Chrome — Manifest V3

**License:** MIT

**Status:** Experimental

**Developer:** Independent project maintainer

**Official Repository:**

https://github.com/djpv10z-blip/Chat-GPT-date-cleaner

### Remember

**Back up your data. Review your selections. Test before performing bulk operations.**

*Clean your history. Keep what matters.*

*Independent open-source project. Not affiliated with OpenAI.*

[← User Guide](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/User-Guide) | [Home](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Home) | [Privacy Policy →](https://github.com/djpv10z-blip/Chat-GPT-date-cleaner/wiki/Privacy-Policy)
