<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>🚀 Installation Guide</span></h1><p><span>Welcome to the official installation guide for </span><strong><span>ChatGPT Date Cleaner</span></strong><span>, a free Chrome extension designed to help users manage and selectively delete ChatGPT conversations based on a custom date.</span></p><p><strong><span>Current version:</span></strong><span> 1.2.0 Beta</span></p><blockquote><p><span>⚠️ </span><strong><span>Important:</span></strong><span> This is an unofficial extension, not affiliated with or endorsed by OpenAI. The project is currently in beta and uses undocumented ChatGPT interfaces that may change without notice.</span></p></blockquote><div><hr></div><h2><span>1. System Requirements</span></h2><p><span>Before installing the extension, make sure you have:</span></p><ul><li><p><span>A computer running Windows, macOS, or Linux.</span></p></li><li><p><span>A recent version of Google Chrome with Manifest V3 extension support.</span></p></li><li><p><span>An active ChatGPT account.</span></p></li><li><p><span>An internet connection.</span></p></li><li><p><span>Permission to install unpacked Chrome extensions.</span></p></li></ul><p><span>No additional software or external libraries are required.</span></p><h2><span>2. Download the Extension</span></h2><ol start="1"><li><p><span>Open the </span><strong><span>ChatGPT Date Cleaner</span></strong><span> GitHub repository.</span></p></li><li><p><span>Navigate to the </span><strong><span>Releases</span></strong><span> section.</span></p></li><li><p><span>Select the latest available release.</span></p></li><li><p><span>Under </span><strong><span>Assets</span></strong><span>, download </span><code><span>ChatGPT_Date_Cleaner_Chrome_v1.2.0.zip</span></code><span>.</span></p></li><li><p><span>Save the ZIP archive to your computer.</span></p></li></ol><p><strong><span>Important:</span></strong><span> Download the extension ZIP from the release assets, not GitHub's automatically generated source code archive.</span></p><h2><span>3. Extract the ZIP Archive</span></h2><ol start="1"><li><p><span>Locate the downloaded ZIP file.</span></p></li><li><p><span>Right-click and select </span><strong><span>Extract All</span></strong><span> (Windows), or use the equivalent extraction option on your operating system.</span></p></li><li><p><span>Extract the archive into a permanent folder.</span></p></li></ol><p><span>The extension directory should contain the following files:</span></p><pre><code><span>ChatGPT_Date_Cleaner_v1.2.0/
├── manifest.json
├── content.js
├── locales.js
├── README.md
├── CHANGELOG.md
├── PRIVACY.md
└── ISTRUZIONI.txt</span></code></pre><p><strong><span>Do not delete or relocate the installation folder after loading it into Chrome.</span></strong></p><h2><span>4. Enable Developer Mode</span></h2><ol start="1"><li><p><span>Open Google Chrome.</span></p></li><li><p><span>Enter </span><code><span>chrome://extensions</span></code><span> in the address bar.</span></p></li><li><p><span>Press Enter.</span></p></li><li><p><span>Enable </span><strong><span>Developer mode</span></strong><span>, usually located in the upper-right corner.</span></p></li></ol><p><span>Developer Mode allows Chrome to load an extension directly from a local folder without using the Chrome Web Store.</span></p><h2><span>5. Install ChatGPT Date Cleaner</span></h2><ol start="1"><li><p><span>On the Chrome Extensions page, click </span><strong><span>Load unpacked</span></strong><span>.</span></p></li><li><p><span>Navigate to the extracted extension directory.</span></p></li><li><p><span>Select the folder containing </span><code><span>manifest.json</span></code><span>.</span></p></li><li><p><span>Confirm the folder selection.</span></p></li></ol><p><span>Chrome should now display:</span></p><p><strong><span>ChatGPT Date Cleaner — Version 1.2.0</span></strong></p><p><span>Make sure the extension is enabled.</span></p><h2><span>6. Launch the Extension</span></h2><ol start="1"><li><p><span>Open </span><a href="https://chatgpt.com/"><span>ChatGPT</span></a><span>.</span></p></li><li><p><span>Sign in to your account.</span></p></li><li><p><span>Refresh the page if it was already open.</span></p></li><li><p><span>Locate the floating ChatGPT Date Cleaner launcher.</span></p></li><li><p><span>Click the launcher to open the application.</span></p></li></ol><p><span>The extension runs inside the ChatGPT browser page and does not require a separate application window.</span></p><h2><span>7. First-Time Configuration</span></h2><p><span>When you open the extension for the first time, you will be asked to choose your preferred language.</span></p><h3><span>Supported Languages</span></h3>
Language | Native Name
-- | --
Italian | Italiano
English | English
Spanish | Español
Russian | Русский
Japanese | 日本語
Chinese (Simplified) | 简体中文
Arabic | العربية
French | Français

<p><span>Your selection is saved locally in Chrome's extension storage.</span></p><p><span>You can change the language later using the 🌐 button.</span></p><h3><span>Select Your Date</span></h3><p><span>Choose the date from which you want conversations to be preserved.</span></p><p><span>For example:</span></p><p><strong><span>Selected date: January 1, 2026</span></strong></p><ul><li><p><span>Conversations created and last updated before January 1, 2026, may be eligible for deletion.</span></p></li><li><p><span>Conversations created or updated on or after January 1, 2026, are protected by the date filter.</span></p></li><li><p><span>Conversations without sufficient date information are excluded.</span></p></li></ul><p><span>The selected day itself is preserved. Dates are evaluated using your browser's local time zone.</span></p><h2><span>8. Before Deleting Conversations</span></h2><p><span>Deletion may be irreversible.</span></p><p><span>Before using any deletion function:</span></p><ol start="1"><li><p><span>Open ChatGPT settings.</span></p></li><li><p><span>Navigate to </span><strong><span>Data Controls → Export Data</span></strong><span>.</span></p></li><li><p><span>Request a complete export of your account data.</span></p></li><li><p><span>Download and verify the backup.</span></p></li><li><p><span>Run a scan using ChatGPT Date Cleaner.</span></p></li><li><p><span>Review the conversations identified for deletion.</span></p></li><li><p><span>Export the candidate list to CSV.</span></p></li><li><p><span>Begin with the single-conversation test deletion.</span></p></li></ol><p><span>The CSV file contains conversation metadata only. It is </span><strong><span>not</span></strong><span> a backup of your conversation contents.</span></p><p><span>Before every deletion operation, the extension displays a disclaimer that must be explicitly accepted, followed by a typed confirmation.</span></p><p><span>The extension attempts to recheck timestamps before sending deletion requests, but this safeguard cannot guarantee complete protection against API changes or unexpected behavior.</span></p><h2><span>9. Moving and Minimizing the Interface</span></h2><p><span>The extension includes a movable floating interface.</span></p><p><strong><span>Move the window:</span></strong><span> Drag the green title bar to reposition the interface inside the browser viewport.</span></p><p><strong><span>Minimize:</span></strong><span> Click the − button to collapse the interface into a floating 🧹 icon.</span></p><p><strong><span>Restore:</span></strong><span> Click the floating icon to reopen the interface.</span></p><p><span>During active deletion, use the application's Stop control rather than closing the browser tab.</span></p><h2><span>10. Updating the Extension</span></h2><p><span>GitHub installations do not provide automatic extension updates.</span></p><p><span>When a new version becomes available:</span></p><ol start="1"><li><p><span>Download the new release ZIP.</span></p></li><li><p><span>Extract it into a separate folder.</span></p></li><li><p><span>Open </span><code><span>chrome://extensions</span></code><span>.</span></p></li><li><p><span>Remove the previous unpacked extension.</span></p></li><li><p><span>Click </span><strong><span>Load unpacked</span></strong><span>.</span></p></li><li><p><span>Select the new version's folder.</span></p></li><li><p><span>Refresh the ChatGPT page.</span></p></li></ol><p><span>Your conversations belong to your ChatGPT account and are not stored in the extension directory.</span></p><p><strong><span>Note:</span></strong><span> Removing an ex</span></p></body></html><!--EndFragment-->
</body>
</html># 🚀 Installation Guide

Welcome to the official installation guide for **ChatGPT Date Cleaner**, a free Chrome extension designed to help users manage and selectively delete ChatGPT conversations based on a custom date.

**Current version:** 1.2.0 Beta

> ⚠️ **Important:** This is an unofficial extension, not affiliated with or endorsed by OpenAI. The project is currently in beta and uses undocumented ChatGPT interfaces that may change without notice.

---

## 1. System Requirements

Before installing the extension, make sure you have:

- A computer running Windows, macOS, or Linux.
- A recent version of Google Chrome with Manifest V3 extension support.
- An active ChatGPT account.
- An internet connection.
- Permission to install unpacked Chrome extensions.

No additional software or external libraries are required.

## 2. Download the Extension

1. Open the **ChatGPT Date Cleaner** GitHub repository.
2. Navigate to the **Releases** section.
3. Select the latest available release.
4. Under **Assets**, download `ChatGPT_Date_Cleaner_Chrome_v1.2.0.zip`.
5. Save the ZIP archive to your computer.

**Important:** Download the extension ZIP from the release assets, not GitHub's automatically generated source code archive.

## 3. Extract the ZIP Archive

1. Locate the downloaded ZIP file.
2. Right-click and select **Extract All** (Windows), or use the equivalent extraction option on your operating system.
3. Extract the archive into a permanent folder.

The extension directory should contain the following files:

```text
ChatGPT_Date_Cleaner_v1.2.0/
├── manifest.json
├── content.js
├── locales.js
├── README.md
├── CHANGELOG.md
├── PRIVACY.md
└── ISTRUZIONI.txt
```

**Do not delete or relocate the installation folder after loading it into Chrome.**

## 4. Enable Developer Mode

1. Open Google Chrome.
2. Enter `chrome://extensions` in the address bar.
3. Press Enter.
4. Enable **Developer mode**, usually located in the upper-right corner.

Developer Mode allows Chrome to load an extension directly from a local folder without using the Chrome Web Store.

## 5. Install ChatGPT Date Cleaner

1. On the Chrome Extensions page, click **Load unpacked**.
2. Navigate to the extracted extension directory.
3. Select the folder containing `manifest.json`.
4. Confirm the folder selection.

Chrome should now display:

**[ChatGPT](https://chatgpt.com/) Date Cleaner — Version 1.2.0**

Make sure the extension is enabled.

## 6. Launch the Extension

1. Open [ChatGPT](https://chatgpt.com).
2. Sign in to your account.
3. Refresh the page if it was already open.
4. Locate the floating ChatGPT Date Cleaner launcher.
5. Click the launcher to open the application.

The extension runs inside the ChatGPT browser page and does not require a separate application window.

## 7. First-Time Configuration

When you open the extension for the first time, you will be asked to choose your preferred language.

### Supported Languages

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

Your selection is saved locally in Chrome's extension storage.

You can change the language later using the 🌐 button.

### Select Your Date

Choose the date from which you want conversations to be preserved.

For example:

**Selected date: January 1, 2026**

- Conversations created and last updated before January 1, 2026, may be eligible for deletion.
- Conversations created or updated on or after January 1, 2026, are protected by the date filter.
- Conversations without sufficient date information are excluded.

The selected day itself is preserved. Dates are evaluated using your browser's local time zone.

## 8. Before Deleting Conversations

Deletion may be irreversible.

Before using any deletion function:

1. Open ChatGPT settings.
2. Navigate to **Data Controls → Export Data**.
3. Request a complete export of your account data.
4. Download and verify the backup.
5. Run a scan using ChatGPT Date Cleaner.
6. Review the conversations identified for deletion.
7. Export the candidate list to CSV.
8. Begin with the single-conversation test deletion.

The CSV file contains conversation metadata only. It is **not** a backup of your conversation contents.

Before every deletion operation, the extension displays a disclaimer that must be explicitly accepted, followed by a typed confirmation.

The extension attempts to recheck timestamps before sending deletion requests, but this safeguard cannot guarantee complete protection against API changes or unexpected behavior.

## 9. Moving and Minimizing the Interface

The extension includes a movable floating interface.

**Move the window:** Drag the green title bar to reposition the interface inside the browser viewport.

**Minimize:** Click the − button to collapse the interface into a floating 🧹 icon.

**Restore:** Click the floating icon to reopen the interface.

During active deletion, use the application's Stop control rather than closing the browser tab.

## 10. Updating the Extension

GitHub installations do not provide automatic extension updates.

When a new version becomes available:

1. Download the new release ZIP.
2. Extract it into a separate folder.
3. Open `chrome://extensions`.
4. Remove the previous unpacked extension.
5. Click **Load unpacked**.
6. Select the new version's folder.
7. Refresh the ChatGPT page.

Your conversations belong to your ChatGPT account and are not stored in the extension directory.

**Note:** Removing an extension may reset locally stored preferences such as your selected language. Choose your language again if requested.

## 11. Uninstalling the Extension

To remove ChatGPT Date Cleaner:

1. Open `chrome://extensions`.
2. Find **ChatGPT Date Cleaner**.
3. Click **Remove**.
4. Confirm the removal.
5.