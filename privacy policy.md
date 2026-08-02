# Privacy Policy for Masadir (مصادر)

**Effective Date:** August 2, 2026

## Introduction

Masadir (مصادر) is an academic book catalog application designed for Iraqi university students. This Privacy Policy explains how we handle information when you use our application.

## Information We Collect

### Account Information
- **Phone number:** Used solely for account identification and activation.
- **Device identifier (APP_ID):** Used for device binding to prevent unauthorized account sharing. On Android, this is derived from hardware-backed Widevine MediaDrm identifiers when available, with Android ID as fallback.
- **PIN code:** A 10-digit numeric code used for authentication. Stored as a bcrypt hash — we never store your PIN in plain text.

### Device Security Information
- **Hardware fingerprint:** A composite hash of device properties (board, hardware, device, manufacturer, model, brand, SOC manufacturer) used to prevent trial abuse and unauthorized device switching.
- **Widevine MediaDrm ID:** A hardware-backed device identifier used for trial abuse prevention. This identifier survives factory resets and app reinstalls.
- **Security threat signals:** Our security system (freeRASP by Talsec) detects rooted devices, emulators, hooking frameworks, and app tampering. These signals are used to protect your account and are logged for security monitoring.

### Trial Information (if applicable)
- **Trial activation date and expiry:** Stored to enforce the 3-day trial period.
- **Download count:** The number of books downloaded during the trial period (maximum 2).

### Usage Data
- **Downloaded book metadata:** We track which books you download for offline reading.
- **Bookmarks:** Stored locally on your device.

### What We Do NOT Collect
- We do not collect your email address.
- We do not track your location.
- We do not collect browsing history outside the app.
- We do not use analytics or advertising SDKs.
- We do not collect payment or financial information.
- We do not collect your browsing history or search queries.

> **Note on form-collected data:** When you submit the optional in-app Registration, Contact Support, or Book Suggestion forms, the data you enter (name, phone number, Telegram handle, device ID, and issue description) is transmitted to a private Telegram channel for developer review. This data is **only** collected when you actively submit a form — it is not collected automatically.

### Notifications
- **Firebase Cloud Messaging (FCM):** Used to deliver download progress notifications. No personal data is collected by FCM beyond the device token required for push notification delivery.

## How We Use Your Information

- **Phone number and device ID:** Used only to verify your activation and prevent unauthorized access.
- **PIN code:** Used only for authentication. Never transmitted in plain text.
- **Hardware identifiers:** Used to prevent trial abuse — ensuring each device can only activate one free trial.
- **Security threat signals:** Used to protect accounts from unauthorized access on compromised devices.
- **Download count:** Used to enforce trial download limits (2 books maximum during trial period).

## Data Storage

- Account data is stored securely in our Cloudflare D1 database with server-side access controls.
- PIN codes are stored as bcrypt hashes and cannot be reversed to plain text.
- Downloaded books are stored in the app's private storage on your device and are not accessible to other applications.
- Bookmarks are stored locally on your device using encrypted storage.
- Book files stored in Cloudflare R2 are obfuscated (XOR-encoded) and served through randomized paths to prevent unauthorized access.

## Data Sharing

We do not sell, trade, or share your personal information with any third parties.

## Data Retention

- Account data is retained as long as your activation is active.
- When your subscription expires or your account is deactivated, your data may be removed from our servers.
- Trial data (device identifiers, download counts) is retained for 90 days for abuse prevention.
- Security event logs are retained for 90 days.
- Rate limiting logs are retained for 2 hours.
- Downloaded books remain on your device until you manually delete them or uninstall the app.
- You may request full data deletion by contacting the developer through the in-app support form.

## Security

We implement industry-standard security measures:
- PIN codes are hashed using bcrypt with salt.
- All API communication uses HTTPS encryption.
- Database access is protected by server-side access controls.
- Rate limiting is applied to all API endpoints to prevent brute-force attacks.
- Book files are obfuscated (XOR-encoded) before storage and served through randomized paths.
- HMAC watermarks are embedded in downloaded files for anti-piracy traceability.
- Runtime Application Self-Protection (freeRASP) detects compromised devices.
- Error tracking (Sentry) is configured to automatically scrub personally identifiable information.

## Children's Privacy

Masadir is designed for university students and is not intended for children under 13.

## Changes to This Policy

We may update this Privacy Policy from time to time. We will notify users of any significant changes through the application.

## Contact Us

If you have questions about this Privacy Policy, you can contact the developer through the in-app Contact Support form, available from the Profile screen and login page.

## Third-Party Services

- **Cloudflare (D1, R2, Workers, KV):** Used for database, file storage, API server, and caching. [Cloudflare Privacy Policy](https://www.cloudflare.com/privacypolicy/)
- **Firebase Cloud Messaging (FCM):** Used for delivering download progress notifications. [Google Privacy Policy](https://policies.google.com/privacy)
- **Telegram Bot API:** Used for processing registration, support, and book suggestion submissions. When you submit a form (registration, contact support, or book suggestion), your form data (name, phone number, Telegram handle, device ID, and issue description) is transmitted to a Telegram channel via the Bot API for review by the developer. No personal developer accounts are involved. [Telegram Privacy Policy](https://telegram.org/privacy)
- **Sentry:** Used for error tracking and crash reporting. Phone numbers and device identifiers are automatically scrubbed from error reports. [Sentry Privacy Policy](https://sentry.io/privacy/)
- **freeRASP (Talsec):** Used for runtime application security (root detection, emulator detection, hook detection). Processes device security signals locally on your device. [Talsec Privacy Policy](https://talsec.com/privacy-policy)
