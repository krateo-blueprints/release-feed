## 0.4.0 — 2026-12-31

## 0.4.0

*   **Privacy Notice Link:** You can now add an optional privacy notice link to all sign-in pages. Set the realm attribute `krateoPrivacyNotice` to an HTTPS address to enable it. The attribute supports different URLs per language with a default fallback. The link displays under the login card and opens in a new tab. Existing installations without this attribute are unaffected.

*   Documentation updated in `docs/configuration.md` and `docs/usage.md`.

*   Added E2E and unit tests for the privacy notice feature.


## 0.3.3 — 2026-12-29

### Italian Localization and TOTP Setup

*   **Complete Italian Translation:** All texts and names on Italian pages now display in Italian. Previously, some elements remained in English.
*   **TOTP Setup Field Order:** The authenticator app setup page now prompts for the device name first, followed by the code.
*   **i18n Key Verification:** Added tests to scan pages for used internationalization keys to prevent future regressions.


## 0.3.2 — 2026-12-25

## 0.3.2

*   The "Try another way" link now displays only when alternative authentication methods are available. Previously, this link could appear when no other options existed.
*   This logic applies to the sign-in template and the one-time code page.
*   The authenticator selection page lists only available authentication methods.
*   Added shared function to determine link visibility across templates.


## 0.3.1 — 2026-12-24

### UI Improvements

- **Authenticator set-up page:** Spacing is tighter to fit small windows. In a 520-pixel wide window, the button ends at 778 pixels or less (previously 846 pixels) in English and Italian. The QR code stays 160 pixels.

### Tests and Maintenance

- Added end-to-end test to verify QR code readability and layout.
- Updated documentation and dependencies.


## 0.3.0 — 2026-12-24

## 0.3.0

### Features

*   **Italian Localization:** Sign-in pages and email templates now support Italian alongside English.
*   **Incomplete First Sign-in Message:** A plain sentence is displayed when a first sign-in through a provider cannot be completed. This message is available in both English and Italian.

### Tests

*   Added end-to-end tests for Italian browser configurations and invitation flows for users who have never signed in.
*   Verified consistency of keys, placeholders, and apostrophes between languages.
*   Added tests for one-time-code refusals and message types.

### Documentation

*   Updated documentation to reflect language support.


## 0.2.2 — 2026-12-23

## User Interface

*   **Expired session handling:** Leaving a sign-in page open now correctly displays an expired session page. Previously, this scenario showed an error page without navigation links.
*   **One-time code navigation:** Users accessing the one-time code page from the account page now have a "Back to <application>" link inside the card. In the step-up popup, the "Cancel and close this window" link is moved inside the card for easier access.

## Documentation and Tests

*   Updated documentation for API, images, logs, step-up, and usage.
*   Added end-to-end tests for expired sessions, MFA, and theme behavior.


## 0.2.1 — 2026-12-22

# 0.2.1

## Email Templates
- Fixed setup emails to correctly address invited users.
- Added authenticator app name to setup emails.

## Documentation
- Updated `README.md`, `overview.md`, `usage.md`, `image.md`, and `log.md`.

## Dependencies
- Updated `package.json` and `package-lock.json`.


## 0.2.0 — 2026-12-22

## Account Console and Theme Expansion

The Keycloak account console now uses Krateo's theme styling. Security notices, expired pages, profile forms, and pages for external sign-in systems are rendered with theme components.

## Messaging and Usability

*   **One-time codes:** Refused codes now explain that each code works only once. Locked account messages match wrong code messages to prevent enumeration.
*   **Emails:** Account lines added to all mail templates. Subject lines updated for account requests.
*   **UI:** The username line reads "Signing in as <name>. Not you?". Setup page banners are informational. Links have visible keyboard focus.

## Fixes

*   Fixed overlapping lines in the security key list.
*   Security key list handles absent transports correctly.

## Technical

*   CI updated to write release notes with OVHcloud AI Endpoints (shared CI 3.11.0).
*   End-to-end tests run in a real browser with virtual security keys.
*   Various TypeScript and CSS updates to support new pages and layouts.


