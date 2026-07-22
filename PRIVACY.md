# Privacy Policy for WhatsApp Translation Lite

Effective date: July 22, 2026

## Overview

WhatsApp Translation Lite is a Chrome extension that translates WhatsApp Web message text, message drafts, and media captions. This policy explains what data the extension handles, why it handles it, where it is stored, and when it is shared.

## Data the Extension Handles

The extension may handle the following data:

- **WhatsApp Web content:** text in received message bubbles, text in a draft, and text in a media caption. This is personal communication content.
- **Translation settings:** selected translation provider, source and target language preferences, automatic-translation preference, shortcut preference, and confirmation that the user understands data is sent to a translation provider.
- **Authentication information:** the Google Cloud Translation API key or DeepL API key entered by the user.
- **Local usage data:** the number of characters translated during the current day and month when the optional usage-limit feature is enabled. The extension does not store the translated text in these counters.

The extension does not collect names, contact lists, phone numbers, attachments, call data, location data, payment information, browsing history outside WhatsApp Web, or analytics data.

## How Data Is Collected and Used

The extension reads WhatsApp Web text only on `https://web.whatsapp.com/*` and only to provide its translation features:

- Received-message text is read when automatic translation is enabled in the extension settings.
- Draft and media-caption text is read only when the user activates the translation button or configured shortcut.
- The text is used only to request and display a translation. It is not used for advertising, profiling, selling data, or any purpose unrelated to translation.

Before a translation can be sent to an external provider, the user must acknowledge in the extension settings that selected text will be sent to that provider. The user can withdraw this acknowledgement, disable automatic translation, remove the API key, or uninstall the extension at any time.

## Sharing and External Processing

WhatsApp Translation Lite does not operate a developer-controlled server. When the user requests a translation, the relevant text is sent directly from the user's browser over HTTPS to the provider selected by the user:

- **Google Cloud Translation API**, if Google is selected.
- **DeepL API**, if DeepL is selected.

The selected provider receives the text and the user's API key only as necessary to authenticate and process that translation. The provider's own terms and privacy practices apply to its processing of the text. Review [Google Cloud Privacy Notice](https://cloud.google.com/terms/cloud-privacy-notice) and [DeepL Privacy Policy](https://www.deepl.com/privacy).

Other than the selected translation provider, the extension does not sell, rent, disclose, or share WhatsApp content or other user data with third parties. It does not contain advertising, analytics, trackers, or data-broker integrations.

## Storage and Retention

- Translation text is kept only in browser memory long enough to display the result and is not saved by the extension as a message history.
- The API key, translation settings, and acknowledgement setting are stored in `chrome.storage.sync`, which is associated with the user's signed-in Chrome profile and may synchronize across that user's Chrome devices.
- Optional usage counters are stored in `chrome.storage.local` on the current device. They contain character totals only, not message text. Daily and monthly totals are replaced as their respective periods change.

The extension retains settings and counters until the user changes or clears them, or uninstalls the extension. Uninstalling the extension removes extension storage from Chrome. A user may also remove an API key by clearing it in the extension settings and saving the change.

## Security

The extension communicates with Google Cloud Translation and DeepL only through HTTPS endpoints. It does not intentionally transmit WhatsApp content to any other endpoint. Users should protect their Chrome profile and keep their translation API key private.

## Your Choices

Users can control data handling through the extension options page by choosing a provider, selecting languages, disabling automatic translation, withdrawing the data-transfer acknowledgement, removing the API key, and enabling or disabling local usage limits. Users can stop all extension processing by disabling or uninstalling the extension.

## Changes to This Policy

If this policy changes materially, the updated version will be posted at this URL with a revised effective date.

## Contact

For privacy questions or requests about this extension, contact the publisher at: **tuantuandaddy@gmail.com**.
