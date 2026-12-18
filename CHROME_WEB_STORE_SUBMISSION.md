# Aria2Chrome Chrome Web Store submission record

Captured from the Developer Dashboard on 18 Dec 2026, after the first submission was rejected.
Use this when filling in the second submission for the same item.

Item ID: `fmbniblpeiigibbfgljlholojpfjopca`
Dashboard: https://chromewebstore.google.com/devconsole

Tabs not captured in the screenshots: Access, Test instructions.
If those tabs have text, copy it before uploading a new package.

## Status

| Field | First submission |
|---|---|
| Draft / Published | Draft. Item is not published yet. |
| Version | 1.1.9 |
| Status | Rejection |
| Violation date | 8 Apr 2026 |
| Violation type | Use of permissions |
| Violation reference ID | Purple Potassium |
| Banner | This draft has been rejected. Once your draft complies with Chrome Web Store policies, you may resubmit a new draft. |

Rejection details:

- Violation: Requesting but not using the following permission(s):
  - webRequest
  - declarativeNetRequest
  - declarativeNetRequestWithHostAccess
- How to rectify: Perform a full review of your extension's permissions:
  - Remove the unused permission(s) listed above from your manifest file.
  - Audit all other permissions requested by your item. Ensure that every permission is actively used and necessary for your item's functionality.
  - A relevant section of the programme policy: Request access to the narrowest permissions necessary to implement your product's features or services. Don't attempt to "future proof" your product by requesting a permission that might benefit services or features that have not yet been implemented.

Policy references shown: Developer Terms of Service, Programme Policies, Branding guidelines.

## Package

| Field | First submission |
|---|---|
| Draft version | 1.1.9 |
| Published | This item is not published yet |
| Item type | Extension |
| Permissions on the uploaded package | storage, downloads, notifications, activeTab, contextMenus, cookies, webRequest, declarativeNetRequest, declarativeNetRequestWithHostAccess, host permission |
| CRX file | main.crx (download link on the Package tab) |
| Public key | View public key (key text was not copied) |
| Verified CRX uploads | Opt in button shown; not opted in on the screenshot |

Second submission: upload a new zip. Current local source is version 1.2.30. Its manifest permissions are storage, downloads, notifications, contextMenus, cookies, nativeMessaging, and host permission `<all_urls>`. It does not request activeTab, webRequest, declarativeNetRequest, or declarativeNetRequestWithHostAccess.

## Store listing

### Product details

| Field | First submission |
|---|---|
| Title from package | Aria2Chrome |
| Summary from package | Download manager using aria2c with automatic resume, smart retry, and accurate progress tracking |
| Description | Download manager using aria2c with automatic resume, smart retry, and accurate progress tracking |
| Description length shown | 96/16,000 |
| Category | Tools |
| Language | English |

The description is the same sentence as the summary. The listing hint says to explain what the item does and why users should install it. A longer description can be used on the second submission. The first-submission text is recorded above.

### Graphic assets

| Field | First submission |
|---|---|
| Store icon | 128 x 128 pixels. Rocket image on a white background. |
| Global promo video | Empty |
| Screenshots | Required. Four screenshots were uploaded. At least one is required. Allowed size: 1280 x 800 or 640 x 400. JPEG or 24-bit PNG, no alpha. |
| Small promo tile | Empty. 440 x 280. |
| Marquee promo tile | Empty. 1400 x 560. Optional. |

The original screenshot files were not in the dashboard screenshots. Reuse the local originals if you still have them. The store icon in the repo is `icons/store-icon-128.png` or `icons/chrome-web-store-icon128.png`. Confirm the uploaded icon matches the rocket image on the listing.

### Additional fields

| Field | First submission |
|---|---|
| Official URL | Empty. No verified site selected. |
| Homepage URL | Empty. 0/2,048 |
| Support URL | Empty. 0/2,048 |
| Mature content | Off |
| Item support visibility | Change visibility here. The chosen visibility was not shown in the screenshot. |

## Privacy

These values are from the first-submission Privacy screenshots.

### Single purpose

Enables managing and resuming of downloads.

### Permission justification

Host permission warning shown: Because of the host permission, your extension may require an in-depth review that will delay publishing.

storage justification:

```
Why needed: To save and read user settings (aria2 RPC URL, secret token, download directory) and extension state (download list, preferences, logs, backup data). All data persists across browser sessions using both chrome.storage.sync (synced across user's Chrome accounts) and chrome.storage.local (device only).
```

downloads justification:

```
Why needed: To show the user where downloaded files are saved in their file manager. Specifically used for:
chrome.downloads.show() - Opens file in native file manager (Finder on macOS, Explorer on Windows, Nautilus/Dolphin on Linux)
chrome.downloads.search() - Finds files in Chrome download history
chrome.downloads.download() and chrome.downloads.cancel() - Registers files with the browser for display in file manager
```

notifications justification:

```
Why needed: To alert users about important download events:
Download completion
Download failures and retry attempts
Configuration alerts (e.g., download directory not set)
Status updates (e.g., auto-resume, link updated)
```

activeTab justification:

```
Status: Not explicitly requested, but implicitly available through content script context
Usage: Content script can access active tab information when needed
```

contextMenus justification:

```
Why needed: To add right-click context menu items:
"Aria2Chrome: Download this link" - on link right-clicks
"Aria2Chrome: Download all files in directory" - on HTTP directory listings
Allows one-click downloads without opening popup
```

cookies justification:

```
Why needed: To access browser cookies when establishing downloads with aria2. Critical for:
Authenticated site downloads (e.g., sites requiring login)
Sites using cookies for access control (gofile.io, mega.nz, mediafire, etc.)
Session validation for file hosts
```

webRequest justification:

```
Status: Listed in manifest but NOT used in code
```

declarativeNetRequest justification:

```
Status: Listed in manifest but NOT used in code
```

declarativeNetRequestWithHostAccess justification:

```
Status: Listed in manifest but NOT used in code
```

Host permission justification:

```
Why needed:
Content script matching: The content script runs on all websites to detect file link clicks and trigger downloads
Cookie access: Must read cookies from any domain for authenticated downloads
Page context: Detects when pages contain HTTP directory listings for batch downloads
```

### Data usage

All of these were unchecked on the first submission:

- Personally identifiable information
- Health information
- Financial and payment information
- Authentication information
- Personal communications
- Location
- Web history
- User activity
- Website content

Certifications, all checked:

- I do not sell or transfer user data to third parties, apart from the approved use cases
- I do not use or transfer user data for purposes that are unrelated to my item's single purpose
- I do not use or transfer user data to determine creditworthiness or for lending purposes

Privacy policy URL: empty. 0/2,048. The field is marked required.

Remote code: not visible in the Privacy screenshots. Check that section on the dashboard before submitting.

### Privacy changes for the second submission

Do not paste the first-submission Privacy tab unchanged.

- After uploading 1.2.30, the activeTab, webRequest, declarativeNetRequest, and declarativeNetRequestWithHostAccess boxes should be gone. Do not add those justifications back.
- A nativeMessaging justification will be needed. The current code uses `chrome.runtime.connectNative` for reveal and rename.
- The downloads justification mentions `chrome.downloads.show()`. Current code does not call `show()`. It does use `chrome.downloads.download`, `search`, `cancel`, `erase`, `onDeterminingFilename`, and `onChanged`.
- Check Authentication information. The extension reads cookies and sends them to aria2.
- Check Web history. The extension stores download URLs, page URLs, and page titles, and sends the page URL to aria2 as the Referer.
- Check Website content if the directory feature should be disclosed. The content script reads file links from the page.
- Leave the other data-use boxes unchecked unless the code starts collecting that data.
- Keep the three certification boxes checked.
- Add a public HTTPS privacy policy URL. The policy must describe cookie and URL handling, and that the data is sent to the aria2 server the user configures.

Suggested nativeMessaging justification for the second submission:

```
Why needed: Optional local helper. When the user enables it in Options, the extension uses chrome.runtime.connectNative to ask a user-installed native host to reveal a downloaded file in the file manager or rename that file in the same folder. The helper is off until the user installs it and turns the option on.
```

Suggested downloads justification for the second submission:

```
Why needed: To intercept browser downloads and send them to aria2. chrome.downloads.onDeterminingFilename and onChanged detect the download and the filename from the Save dialog. chrome.downloads.cancel stops the browser download after aria2 takes it. chrome.downloads.search reads the download entry. chrome.downloads.erase removes the cancelled browser download from Chrome's download list. chrome.downloads.download is used to save an exported backup JSON file.
```

## Distribution

| Field | First submission |
|---|---|
| Payments | Free of charge |
| Visibility | Public |
| Private visibility group dropdown | None |
| Regions | All regions checked |
| Unlisted regions | All unlisted regions checked |

The Distribution screenshot ends at those two region checkboxes. If the page continues below that, copy the rest before submitting.

## Access and Test instructions

Not included in the screenshots. Open both tabs and copy any text before the second submission.

## Second submission paste sheet

Package to upload:

`/Users/deibhaid/ws/scriptdir/output/aria2chrome-1.2.30.zip`

That zip is version 1.2.30, which is newer than the rejected 1.1.9 package.

Privacy policy URL:

`https://github.com/deibhaid/aria2chrome/blob/main/PRIVACY.md`

Store listing: keep title Aria2Chrome, the existing summary and description, category Tools, language English, the current store icon, and the four screenshots already on the listing. Leave promo video, promo tiles, Official URL, Homepage URL, and Support URL empty unless you want to add them. Mature content stays off.

Privacy single purpose, reuse:

```
Enables managing and resuming of downloads.
```

storage justification, reuse the first-submission text.

downloads justification:

```
Why needed: To intercept browser downloads and send them to aria2. chrome.downloads.onDeterminingFilename and onChanged detect the download and the filename from the Save dialog. chrome.downloads.cancel stops the browser download after aria2 takes it. chrome.downloads.search reads the download entry. chrome.downloads.erase removes the cancelled browser download from Chrome's download list. chrome.downloads.download is used to save an exported backup JSON file.
```

notifications justification, reuse the first-submission text.

contextMenus justification, reuse the first-submission text.

cookies justification, reuse the first-submission text.

nativeMessaging justification:

```
Why needed: Optional local helper. When the user enables it in Options, the extension uses chrome.runtime.connectNative to ask a user-installed native host to reveal a downloaded file in the file manager or rename that file in the same folder. The helper is off until the user installs it and turns the option on.
```

Host permission justification, reuse the first-submission text.

Do not fill justifications for activeTab, webRequest, declarativeNetRequest, or declarativeNetRequestWithHostAccess. Those permissions are not in the 1.2.30 manifest.

Data usage, check:

- Authentication information
- Web history
- Website content

Leave the other data-use boxes unchecked.

Keep all three certification boxes checked.

Remote code: No, I am not using remote code.

Distribution: Free of charge, Public, All regions, All unlisted regions.

Test instructions:

```
Aria2Chrome does not include aria2. It sends downloads to an aria2c RPC server.

1. Install aria2 and start it with RPC enabled:
   aria2c --enable-rpc --rpc-listen-port=6800 --dir=/tmp/aria2chrome-test
2. Open the Aria2Chrome Options page.
3. Set RPC URL to http://localhost:6800/jsonrpc and leave the secret empty if aria2 was started without --rpc-secret.
4. Set Download directory to /tmp/aria2chrome-test and save.
5. Open a direct file link, or an HTTP directory listing, and use the extension to add the download.
6. Open the extension popup and confirm the download appears and progresses.

The optional reveal/rename helper is not required for this test.
```

## Second submission checklist

1. Confirm the privacy policy URL opens without signing in.
2. On the Package tab, upload `/Users/deibhaid/ws/scriptdir/output/aria2chrome-1.2.30.zip`.
3. Confirm the Package tab shows version 1.2.30 and these permissions: storage, downloads, notifications, contextMenus, cookies, nativeMessaging, host permission.
4. Update the Privacy tab from the paste sheet above.
5. Paste the test instructions.
6. Leave Distribution as Free of charge, Public, all regions.
7. Save draft.
8. Submit for review.
