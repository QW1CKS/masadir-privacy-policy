# Privacy Policy for Masadir (مصادر)

**Effective Date:** June 12, 2026

## Introduction

Masadir (مصادر) is an academic book catalog application designed for Iraqi university students. This Privacy Policy explains how we handle information when you use our application.

## Information We Collect

### Account Information
- **Phone number:** Used solely for account identification and activation.
- **Device identifier (APP_ID):** Used for device binding to prevent unauthorized account sharing.
- **PIN code:** A 10-digit numeric code used for authentication. Stored as a bcrypt hash — we never store your PIN in plain text.

### Usage Data
- **Downloaded book metadata:** We track which books you download for offline reading.
- **Bookmarks:** Stored locally on your device.

### What We Do NOT Collect
- We do not collect your name, email address, or personal identity information.
- We do not track your location.
- We do not collect browsing history outside the app.
- We do not use analytics or tracking SDKs.
- We do not collect payment or financial information.

## How We Use Your Information

- **Phone number and device ID:** Used only to verify your activation and prevent unauthorized access.
- **PIN code:** Used only for authentication. Never transmitted in plain text.

## Data Storage

- Account data is stored securely in our Supabase database with row-level security policies.
- PIN codes are stored as bcrypt hashes and cannot be reversed to plain text.
- Downloaded books are stored in the app's private storage on your device and are not accessible to other applications.
- Bookmarks are stored locally on your device using encrypted storage.

## Data Sharing

We do not sell, trade, or share your personal information with any third parties.

## Data Retention

- Account data is retained as long as your activation is active.
- When your subscription expires or your account is deactivated, your data may be removed from our servers.
- Downloaded books remain on your device until you manually delete them or uninstall the app.

## Security

We implement industry-standard security measures:
- PIN codes are hashed using bcrypt with salt.
- All API communication uses HTTPS encryption.
- Database access is protected by row-level security policies.
- Rate limiting is applied to prevent brute-force attacks.

## Children's Privacy

Masadir is designed for university students and is not intended for children under 13.

## Changes to This Policy

We may update this Privacy Policy from time to time. We will notify users of any significant changes through the application.

## Contact Us

If you have questions about this Privacy Policy, please contact us via Telegram:
- **Telegram:** [Contact the developer through the app's "Contact Developer" feature]

## Third-Party Services

- **Supabase:** Used for secure database hosting and authentication. [Supabase Privacy Policy](https://supabase.com/privacy)
- **Google Drive:** Used for hosting downloadable book files. [Google Privacy Policy](https://policies.google.com/privacy)
