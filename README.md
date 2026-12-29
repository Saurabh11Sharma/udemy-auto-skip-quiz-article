# Udemy Auto-Skip — Chrome Extension

An experimental Chrome extension that can advance past Udemy curriculum items identified as quizzes or articles. It uses a Manifest V3 background service worker, a popup control and a content script injected into the active Udemy tab.

**Repository:** [Saurabh11Sharma/udemy-auto-skip-quiz-article](https://github.com/Saurabh11Sharma/udemy-auto-skip-quiz-article)

## What it does

- Adds an extension popup with an enable / disable control.
- Uses the Manifest V3 `chrome.scripting` API to inject its content script into the active tab.
- Checks the current Udemy curriculum item title.
- When the title indicates a quiz or article and the Udemy next-item control is present, clicks that control to move to the next item.
- Runs the check periodically while enabled and stops when disabled.

This is a small experimental utility, not a production-supported product. It does not implement video playback automation; it leaves video lessons untouched.

## Implementation

| File | Responsibility |
|---|---|
| `manifest.json` | Manifest V3 metadata, popup, service worker and Udemy host permissions. |
| `popup.html` / `popup.js` | Toolbar popup and enable / disable control. |
| `background.js` | Extension state and content-script injection / messaging. |
| `content.js` | Checks the current curriculum item and activates the next-item control when a quiz or article is detected. |
| `icon16.png`, `icon48.png`, `icon128.png` | Chrome extension icons. |

## Install locally in Chrome

The extension is distributed as source code and is loaded unpacked. It is not installed from the Chrome Web Store.

1. Clone this repository:

   ```bash
   git clone https://github.com/Saurabh11Sharma/udemy-auto-skip-quiz-article.git
   cd udemy-auto-skip-quiz-article
   ```

2. Open `chrome://extensions` in Google Chrome.
3. Turn on **Developer mode**.
4. Select **Load unpacked**.
5. Choose the cloned repository folder containing `manifest.json`.
6. Open a Udemy course page, select the extension icon and choose **Enable Auto-Skip**.

Use the popup again to disable the extension.

## Permissions and compatibility

The manifest requests:

- `activeTab` — access to the tab after the user interacts with the extension.
- `scripting` — inject the content script into the active tab.
- Host access for `www.udemy.com` — limits the declared site scope to Udemy.

The implementation relies on Udemy page selectors such as the current curriculum title and next-item control. If Udemy changes its page structure or navigation behavior, the extension may stop detecting items correctly and require code updates. It currently targets Chrome and Udemy course pages; compatibility with other browsers or learning platforms is not claimed.

## Known limitations

- This is an experimental personal project and has no published automated browser-test suite.
- The extension depends on the current Udemy page structure and selectors.
- The popup state is maintained by the background service worker for the current extension session.
- The extension does not guarantee that every quiz or article type will be detected.

## Contributing

Issues and pull requests are welcome. Please include the Chrome version, affected Udemy page type and reproduction steps when reporting a problem. Do not include course content, personal account information or other private data in issue reports.
