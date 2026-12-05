# Sparepost Privacy Policy

Last updated December 5, 2026

This policy describes how the Sparepost Chrome extension handles information when you use disposable email, verification codes, and sign-up autofill.

## What Sparepost handles

- **Disposable inboxes.** Sparepost stores inbox addresses, labels, credentials, authorization tokens, and inbox state in your browser profile. It reads messages from your selected provider to display them in the toolbar and find verification codes or confirmation links.
- **Saved sign-up details.** If you choose to save details, Sparepost stores your name, username, email address, password, and date of birth in your browser profile. Saved sign-up passwords are encrypted with AES-GCM using a key kept in the browser. When you use the fill button, the selected details are placed into the destination site's form. The site receives the information when you submit the form and may process information you enter under its own privacy policy.
- **Sign-up pages.** Sparepost checks form labels and fields in your browser to find email and verification controls. After filling a disposable address, it keeps the site origin, tab, and address in browser session storage so the verification button can use the right inbox.
- **Preferences.** Your theme, autofill choices, verification settings, and email retention preferences are stored in your browser profile.

## When information goes to another service

- **Mail providers.** Your browser connects directly to [mail.tm](https://docs.mail.tm/) or [DropMail](https://dropmail.me/api/) to create and manage inboxes, authenticate, and retrieve mail. The selected provider receives the inbox requests and stores incoming messages. If you connect DropMail, it also handles your authorization and issues an access token.
- **Feedback.** If you open Send feedback, Sparepost loads a form hosted by Tally. The publisher receives the information you choose to submit through that form. Sparepost loads the form without attaching your saved sign-up details or inbox information. [Tally privacy notice](https://tally.so/help/privacy-policy)
- **Donations.** The Donate link opens Ko-fi, where Ko-fi handles the information you provide.

Sparepost uses this information to provide and support its disposable email, verification, and autofill features. Its use of user data adheres to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/policies), including the Limited Use requirements.

## Retention and deletion

You can clear saved sign-up details in Settings and manage or remove inboxes from the toolbar. Uninstalling Sparepost clears its browser-local data. Existing messages and accounts at the mail provider follow that provider's retention and deletion practices.

Automatic message cleanup defaults to 20 minutes. You can change the interval or turn cleanup off in Settings. Cleanup deletes mail.tm messages and hides DropMail messages in Sparepost. DropMail addresses expire in Sparepost after 10 minutes, when Sparepost requests deactivation. The provider controls server-side retention and when remote deletion takes effect.

## Contact

For privacy questions or requests about feedback you submitted, use the [Sparepost feedback form](https://tally.so/r/OQ5xOY), also available in Settings.
