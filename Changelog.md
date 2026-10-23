<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>📝 Changelog</span></h1><h2><span>ChatGPT Date Cleaner — Version History</span></h2><p><span>This page documents the evolution of </span><strong><span>ChatGPT Date Cleaner</span></strong><span>, including new features, improvements, safety changes, and known limitations.</span></p><p><span>The project follows a version-numbering convention inspired by </span><a href="https://semver.org/"><span>Semantic Versioning</span></a><span>.</span></p><blockquote><p><strong><span>Current version: 1.2.0 Beta</span></strong></p><p><span>ChatGPT Date Cleaner is experimental software. Features that depend on undocumented ChatGPT interfaces may change or stop working without notice.</span></p></blockquote><div><hr></div><h2><span>🚀 Version 1.2.0 — Multilingual &amp; Enhanced Interface</span></h2><p><strong><span>Status:</span></strong><span> Beta</span></p><h3><span>✨ New Features</span></h3><p><strong><span>Movable Application Window</span></strong></p><ul><li><p><span>The extension window can now be dragged around the browser viewport.</span></p></li><li><p><span>Improved interface positioning for greater flexibility.</span></p></li></ul><p><strong><span>Minimizable Interface</span></strong></p><ul><li><p><span>Added a minimize button.</span></p></li><li><p><span>The application can collapse into a floating icon.</span></p></li><li><p><span>Users can restore the interface without restarting the application.</span></p></li></ul><p><strong><span>Multilingual Support</span></strong></p><p><span>Added support for eight languages:</span></p><ul><li><p><span>🇮🇹 Italian</span></p></li><li><p><span>🇬🇧 English</span></p></li><li><p><span>🇪🇸 Spanish</span></p></li><li><p><span>🇷🇺 Russian</span></p></li><li><p><span>🇯🇵 Japanese</span></p></li><li><p><span>🇨🇳 Simplified Chinese</span></p></li><li><p><span>🇸🇦 Arabic</span></p></li><li><p><span>🇫🇷 French</span></p></li></ul><p><span>Language selection is requested on first launch and stored locally.</span></p><p><span>Users can change their preferred language through the application interface.</span></p><p><strong><span>Mandatory Safety Disclaimer</span></strong></p><ul><li><p><span>Added a dedicated warning dialog before conversation removal.</span></p></li><li><p><span>Added mandatory acknowledgment of the risks.</span></p></li><li><p><span>Added explicit typed confirmation.</span></p></li><li><p><span>Added additional warnings about the experimental nature of the extension.</span></p></li></ul><h3><span>🛡️ Safety Improvements</span></h3><ul><li><p><span>Additional verification of conversation timestamps before removal requests.</span></p></li><li><p><span>Improved handling of conversations with missing or unverifiable dates.</span></p></li><li><p><span>Added additional safeguards for recognized Project conversations.</span></p></li><li><p><span>Improved protection against unintended removal operations.</span></p></li></ul><h3><span>📚 Documentation</span></h3><ul><li><p><span>Updated installation instructions.</span></p></li><li><p><span>Added multilingual feature documentation.</span></p></li><li><p><span>Expanded safety and privacy information.</span></p></li><li><p><span>Prepared documentation for GitHub distribution.</span></p></li></ul><div><hr></div><h2><span>📅 Version 1.1.0 — Custom Date Selection</span></h2><p><strong><span>Status:</span></strong><span> Beta</span></p><h3><span>✨ New Features</span></h3><p><strong><span>Custom Retention Date</span></strong></p><p><span>Users can now choose the date from which ChatGPT conversations should be preserved.</span></p><p><span>The application is no longer limited to a fixed retention date.</span></p><p><span>For example:</span></p><p><strong><span>Selected date: January 1, 2026</span></strong></p><p><span>Conversations created and last updated before the selected date may be eligible for removal.</span></p><p><span>Conversations created or updated on or after the selected date are protected by the date filter.</span></p><h3><span>🔧 Improvements</span></h3><ul><li><p><span>Added a date-selection interface.</span></p></li><li><p><span>Added local time-zone handling.</span></p></li><li><p><span>Added automatic invalidation of scan results when the cutoff date changes.</span></p></li><li><p><span>Improved conversation selection logic.</span></p></li><li><p><span>Preserved CSV export and test-removal functionality.</span></p></li></ul><h3><span>🛡️ Safety</span></h3><ul><li><p><span>Conversations without sufficient timestamp information are excluded.</span></p></li><li><p><span>Changing the retention date requires a new scan before removal.</span></p></li></ul><div><hr></div><h2><span>🧹 Version 1.0.0 — Initial Experimental Version</span></h2><p><strong><span>Status:</span></strong><span> Initial prototype</span></p><h3><span>✨ Initial Features</span></h3><ul><li><p><span>ChatGPT conversation scanning.</span></p></li><li><p><span>Fixed retention cutoff: January 1, 2026.</span></p></li><li><p><span>Identification of conversations eligible for removal.</span></p></li><li><p><span>Conversation selection using checkboxes.</span></p></li><li><p><span>CSV export of conversation metadata.</span></p></li><li><p><span>Single-conversation test operation.</span></p></li><li><p><span>Sequential processing of selected conversations.</span></p></li><li><p><span>Backup confirmation requirement.</span></p></li><li><p><span>Protection of recognized Project conversations by default.</span></p></li></ul><h3><span>🎯 Initial Objective</span></h3><p><span>Provide a convenient way to identify and manage older ChatGPT conversations without manually processing each conversation individually.</span></p><p><span>The initial version was primarily designed for personal testing and experimentation.</span></p><div><hr></div><h2><span>⚠️ Known Limitations — Version 1.2.0</span></h2><p><span>The following limitations apply to the current Beta:</span></p>
Limitation | Description
-- | --
Unofficial integration | Uses undocumented ChatGPT interfaces
Browser support | Designed and tested primarily for Google Chrome
Automatic updates | Not available for manually installed GitHub releases
Permanent deletion | Not independently verified
Large selections | The interface displays a limited number of candidate rows
API changes | ChatGPT updates may affect compatibility
Account compatibility | Not guaranteed for every ChatGPT account or configuration

<h3><span>Important Technical Notice</span></h3><p><span>The current Beta uses a ChatGPT conversation visibility-change operation.</span></p><p><span>A successful response does not independently demonstrate permanent deletion of conversation data from OpenAI's systems.</span></p><p><span>Users should always export a complete backup and verify the results of any removal operation.</span></p><div><hr></div><h2><span>🛣️ Future Development Ideas</span></h2><p><span>The following features are possible improvements, not confirmed release commitments.</span></p><h3><span>User Experience</span></h3><ul><li><p><span>Search conversations by title.</span></p></li><li><p><span>Additional sorting and filtering options.</span></p></li><li><p><span>Improved handling of large conversation collections.</span></p></li><li><p><span>More detailed operation progress indicators.</span></p></li></ul><h3><span>Internationalization</span></h3><ul><li><p><span>Review and refine existing translations.</span></p></li><li><p><span>Add additional languages based on community requests.</span></p></li></ul><h3><span>Safety</span></h3><ul><li><p><span>Additional automated tests.</span></p></li><li><p><span>Improved error reporting.</span></p></li><li><p><span>More comprehensive validation of API responses.</span></p></li><li><p><span>Expanded compatibility testing.</span></p></li></ul><h3><span>Distribution</span></h3><ul><li><p><span>Chrome Web Store publication, subject to the applicable requirements.</span></p></li><li><p><span>Improved release automation.</span></p></li><li><p><span>Community translations and contributions.</span></p></li></ul><div><hr></div><h2><span>🔄 Updating ChatGPT Date Cleaner</span></h2><p><span>New versions are published through the project's GitHub Releases page.</span></p><p><span>To update a manually installed version:</span></p><ol start="1"><li><p><span>Download the latest release archive.</span></p></li><li><p><span>Extract the ZIP file.</span></p></li><li><p><span>Open </span><code><span>chrome://extensions</span></code><span>.</span></p></li><li><p><span>Remove the previous unpacked installation.</span></p></li><li><p><span>Select </span><strong><span>Load unpacked</span></strong><span>.</span></p></li><li><p><span>Choose the folder containing the new version.</span></p></li><li><p><span>Refresh ChatGPT.</span></p></li></ol><p><span>Before using a new version, review its release notes and safety information.</span></p><div><hr></div><h2><span>🐛 Bug Reports and Suggestions</span></h2><p><span>Community feedback is welcome.</span></p><p><span>Use the GitHub repository's </span><strong><span>Issues</span></strong><span> section to report bugs or propose improvements.</span></p><p><span>Please include the extension version, browser version, operating system, and steps to reproduce the problem.</span></p><p><span>Never publish authentication tokens, private conversations, or other sensitive information.</span></p><div><hr></div><h2><span>📖 Documentation</span></h2><ul><li><p><a href="https://chatgpt.com/c/Home"><span>🏠 Home</span></a></p></li><li><p><a href="https://chatgpt.com/c/Installation-Guide"><span>🚀 Installation Guide</span></a></p></li><li><p><a href="https://chatgpt.com/c/User-Guide"><span>📘 User Guide</span></a></p></li><li><p><a href="https://chatgpt.com/c/Safety-and-Disclaimer"><span>⚠️ Safety &amp; Disclaimer</span></a></p></li><li><p><a href="https://chatgpt.com/c/Privacy-Policy"><span>🔒 Privacy Policy</span></a></p></li><li><p><a href="https://chatgpt.com/c/FAQ-and-Troubleshooting"><span>❓ FAQ &amp; Troubleshooting</span></a></p></li></ul><div><hr></div><p><strong><span>ChatGPT Date Cleaner — v1.2.0 Beta</span></strong></p><p><em><span>Clean your history. Keep what matters.</span></em></p><p><em><span>Independent project. Not affiliated with OpenAI.</span></em></p></body></html><!--EndFragment-->
</body>
</html># 📝 Changelog

## ChatGPT Date Cleaner — Version History

This page documents the evolution of **ChatGPT Date Cleaner**, including new features, improvements, safety changes, and known limitations.

The project follows a version-numbering convention inspired by [[Semantic Versioning](https://semver.org/)](https://semver.org/).

> **Current version: 1.2.0 Beta**
>
> ChatGPT Date Cleaner is experimental software. Features that depend on undocumented ChatGPT interfaces may change or stop working without notice.

---

## 🚀 Version 1.2.0 — Multilingual & Enhanced Interface

**Status:** Beta

### ✨ New Features

**Movable Application Window**
- The extension window can now be dragged around the browser viewport.
- Improved interface positioning for greater flexibility.

**Minimizable Interface**
- Added a minimize button.
- The application can collapse into a floating icon.
- Users can restore the interface without restarting the application.

**Multilingual Support**

Added support for eight languages:

- 🇮🇹 Italian
- 🇬🇧 English
- 🇪🇸 Spanish
- 🇷🇺 Russian
- 🇯🇵 Japanese
- 🇨🇳 Simplified Chinese
- 🇸🇦 Arabic
- 🇫🇷 French

Language selection is requested on first launch and stored locally.

Users can change their preferred language through the application interface.

**Mandatory Safety Disclaimer**
- Added a dedicated warning dialog before conversation removal.
- Added mandatory acknowledgment of the risks.
- Added explicit typed confirmation.
- Added additional warnings about the experimental nature of the extension.

### 🛡️ Safety Improvements

- Additional verification of conversation timestamps before removal requests.
- Improved handling of conversations with missing or unverifiable dates.
- Added additional safeguards for recognized Project conversations.
- Improved protection against unintended removal operations.

### 📚 Documentation

- Updated installation instructions.
- Added multilingual feature documentation.
- Expanded safety and privacy information.
- Prepared documentation for GitHub distribution.

---

## 📅 Version 1.1.0 — Custom Date Selection

**Status:** Beta

### ✨ New Features

**Custom Retention Date**

Users can now choose the date from which ChatGPT conversations should be preserved.

The application is no longer limited to a fixed retention date.

For example:

**Selected date: January 1, 2026**

Conversations created and last updated before the selected date may be eligible for removal.

Conversations created or updated on or after the selected date are protected by the date filter.

### 🔧 Improvements

- Added a date-selection interface.
- Added local time-zone handling.
- Added automatic invalidation of scan results when the cutoff date changes.
- Improved conversation selection logic.
- Preserved CSV export and test-removal functionality.

### 🛡️ Safety

- Conversations without sufficient timestamp information are excluded.
- Changing the retention date requires a new scan before removal.

---

## 🧹 Version 1.0.0 — Initial Experimental Version

**Status:** Initial prototype

### ✨ Initial Features

- ChatGPT conversation scanning.
- Fixed retention cutoff: January 1, 2026.
- Identification of conversations eligible for removal.
- Conversation selection using checkboxes.
- CSV export of conversation metadata.
- Single-conversation test operation.
- Sequential processing of selected conversations.
- Backup confirmation requirement.
- Protection of recognized Project conversations by default.

### 🎯 Initial Objective

Provide a convenient way to identify and manage older ChatGPT conversations without manually processing each conversation individually.

The initial version was primarily designed for personal testing and experimentation.

---

## ⚠️ Known Limitations — Version 1.2.0

The following limitations apply to the current Beta:

| Limitation | Description |
|---|---|
| Unofficial integration | Uses undocumented ChatGPT interfaces |
| Browser support | Designed and tested primarily for Google Chrome |
| Automatic updates | Not available for manually installed GitHub releases |
| Permanent deletion | Not independently verified |
| Large selections | The interface displays a limited number of candidate rows |
| API changes | ChatGPT updates may affect compatibility |
| Account compatibility | Not guaranteed for every ChatGPT account or configuration |

### Important Technical Notice

The current Beta uses a ChatGPT conversation visibility-change operation.

A successful response does not independently demonstrate permanent deletion of conversation data from OpenAI's systems.

Users should always export a complete backup and verify the results of any removal operation.

---

## 🛣️ Future Development Ideas

The following features are possible improvements, not confirmed release commitments.

### User Experience
- Search conversations by title.
- Additional sorting and filtering options.
- Improved handling of large conversation collections.
- More detailed operation progress indicators.

### Internationalization
- Review and refine existing translations.
- Add additional languages based on community requests.

### Safety
- Additional automated tests.
- Improved error reporting.
- More comprehensive validation of API responses.
- Expanded compatibility testing.

### Distribution
- Chrome Web Store publication, subject to the applicable requirements.
- Improved release automation.
- Community translations and contributions.

---

## 🔄 Updating ChatGPT Date Cleaner

New versions are published through the project's GitHub Releases page.

To update a manually installed version:

1. Download the latest release archive.
2. Extract the ZIP file.
3. Open `chrome://extensions`.
4. Remove the previous unpacked installation.
5. Select **Load unpacked**.
6. Choose the folder containing the new version.
7. Refresh ChatGPT.

Before using a new version, review its release notes and safety information.

---

## 🐛 Bug Reports and Suggestions

Community feedback is welcome.

Use the GitHub repository's **Issues** section to report bugs or propose improvements.

Please include the extension version, browser version, operating system, and steps to reproduce the problem.

Never publish authentication tokens, private conversations, or other sensitive information.

---

## 📖 Documentation

- [[🏠 Home](https://chatgpt.com/c/Home)](Home)
- [[🚀 Installation Guide](https://chatgpt.com/c/Installation-Guide)](Installation-Guide)
- [[📘 User Guide](https://chatgpt.com/c/User-Guide)](User-Guide)
- [[⚠️ Safety & Disclaimer](https://chatgpt.com/c/Safety-and-Disclaimer)](Safety-and-Disclaimer)
- [[🔒 Privacy Policy](https://chatgpt.com/c/Privacy-Policy)](Privacy-Policy)
- [[❓ FAQ & Troubleshooting](https://chatgpt.com/c/FAQ-and-Troubleshooting)](FAQ-and-Troubleshooting)

---

**ChatGPT Date Cleaner — v1.2.0 Beta**

*Clean your history. Keep what matters.*

*Independent project. Not affiliated with OpenAI.*