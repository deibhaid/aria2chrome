# Aria2Chrome privacy policy

Last updated: 18 December 2026

Aria2Chrome is a Chrome extension that sends browser downloads to an aria2c download server that you configure. This policy describes what the extension handles and where that data goes.

Aria2Chrome complies with the Chrome Web Store User Data Policy, including the Limited Use requirements.

## Who receives the data

The developer does not operate a server for this extension. Aria2Chrome does not include analytics, advertising, or telemetry.

Data leaves the browser only when the extension sends a download to the aria2 RPC address you set in Options. The default address is `http://localhost:6800/jsonrpc`, which is on your own computer. If you change that address to another machine, the download request is sent to that machine.

## Data the extension handles

Aria2Chrome handles the following data only to provide the download feature:

- Download URLs, file names, and the page URL and page title of the page where a download was started.
- Cookies for the download URL, so aria2 can download files from sites that require a logged-in session.
- Settings you enter, including the aria2 RPC URL, the optional RPC secret, and the download directory.
- The download list, status, and local logs kept by the extension.

The content script runs on pages you visit so it can detect file links and HTTP directory listings. It does not send your browsing history to the developer.

## Where data is stored

Settings are stored with `chrome.storage.sync`, which Chrome may sync across your signed-in Chrome browsers.

The download list and logs are stored with `chrome.storage.local` on the device.

You can delete this data by removing downloads in the extension, clearing the extension data, or uninstalling Aria2Chrome.

## Native helper

Reveal and rename use an optional native helper that you install yourself. That helper runs on your computer and does not send file paths to the developer.

## Contact

Questions about this policy can be opened on the project repository: https://github.com/deibhaid/aria2chrome/issues
