<div align="center">

# DocuVault

### Important papers. One private vault.

A fully offline, encrypted document safe for Android — for passports, policies,
deeds, prescriptions, certificates and everything else you would rather not
leave lying around in Downloads.

**No account · No cloud · No sync · No analytics · No `INTERNET` permission**

### [⬇ Download the latest APK](../../releases/latest)

<sub>Current build: v1.0 · Android 8.0+ · no account required</sub>

[All releases](../../releases) · [Report a bug or request a feature](../../issues)

</div>

---

> **About this repository**
> This is the public release and project page for DocuVault. The application
> source is maintained in a private repository. Installable APKs are published
> under the **Releases** tab.

## What is DocuVault?

DocuVault is a small Android app that keeps photos and PDFs of important papers
inside an encrypted vault on your phone. It is built around one rule: **the
documents never leave the device**.

There is no login, no subscription and no cloud. The app does not even ask for
the `INTERNET` permission, so it cannot talk to a server even if it wanted to.
Everything — documents, thumbnails and the document index — is encrypted before
it is written to app-private storage.

## Why another document app?

Most "safe" apps sync your passport scan to a server and hope you trust their
security team. DocuVault takes the opposite approach:

- **The file manager sees ciphertext.** Every document is AES-256-GCM encrypted
  with a fresh random IV before it touches disk.
- **The key is tied to the phone.** The vault master key is wrapped with keys
  held in the Android Keystore, which cannot be exported.
- **No account exists.** There is nothing to sign up for and nothing to breach.
- **No network code exists.** The manifest has no `INTERNET` permission at all.

## Features

| Feature | What it does |
|---|---|
| **Encrypted vault** | AES-256-GCM for every document, thumbnail and the index |
| **PIN + biometrics** | 6-digit PIN always available; fingerprint/face as a faster unlock |
| **Search** | Titles, tags, categories, people, notes and original filenames |
| **Organise** | Categories, tags, favourites, notes and expiry dates |
| **Import** | Multi-select images and PDFs through Android's system picker |
| **Read** | Full-screen images with pinch-to-zoom and a built-in PDF viewer |
| **Export** | Save a PDF, the original image, or a PDF page as an image |
| **Auto-lock** | Locks after leaving the app; configurable delay |
| **Screenshot blocking** | `FLAG_SECURE` hides the app from screenshots, recording and Recents |
| **New phone** | One encrypted `.dvbackup` file moves the whole vault to another phone |
| **Clean reset** | PIN-confirmed *Delete everything* wipes the vault and Keystore keys |

## Security design

| Layer | What it does |
|---|---|
| File encryption | AES-256-GCM, random 96-bit IV per file, authenticated with a per-document AAD |
| Vault master key | 32 random bytes, never written in plaintext; zeroed when the vault locks |
| PIN protection | PBKDF2-HMAC-SHA256 (210,000 iterations) mixed with an HMAC key held in the Android Keystore |
| Biometrics | The master key is wrapped by an auth-per-use Keystore key passed to `BiometricPrompt` as a `CryptoObject` |
| Storage | App-private internal storage only — no external storage, no media-scanner visibility |
| Backups | `allowBackup=false`; cloud backup and device-transfer domains are excluded |
| Screen capture | `FLAG_SECURE` is set before the UI is created |
| Transfer file | Existing ciphertext plus the master key wrapped with the 6-digit code (PBKDF2-SHA256, 600,000 iterations) |

### Permissions

DocuVault requests only:

- `USE_BIOMETRIC` — fingerprint/face unlock
- `USE_FINGERPRINT` — the same thing on Android 8.1 and older
- `HIDE_OVERLAY_WINDOWS` — hides tap-jacking overlays on Android 12+

There is **no** `INTERNET`, storage, contacts, location or analytics permission.

## Moving to a new phone

1. On the old phone: **Settings → Move to a new phone → Create transfer file**.
2. Enter your 6-digit PIN, then **Share** the file (Quick Share, USB, SD card)
   or **Save** it.
3. On the new phone: install DocuVault, tap **Restore a transfer file**, pick the
   `.dvbackup` file and enter the same code.

The document bytes are never decrypted during the move. The transfer code
becomes the PIN on the new phone, and you can change it afterwards.

> **Keep it short-lived.** The transfer file is protected only by a 6-digit code.
> Anyone who obtains it can try all 1,000,000 codes offline. Send it straight to
> the new phone, restore it, then delete it. It is not a long-term backup.

Before selling or resetting a phone, use **Settings → Reset → Delete everything**.
That erases the vault, preferences and both Keystore keys. It does **not** delete
a `.dvbackup` you saved elsewhere, so remove that separately.

## Installation

1. Open the [Releases](../../releases) tab and download the latest `.apk`.
2. On the phone, allow installing from this source when prompted.
3. Open DocuVault and create your vault.

**Requirements:** Android 8.0 (API 26) or newer. No Google account is needed.
The app is distributed as a direct APK so it needs no store account.

If Play Protect shows a warning for a sideloaded app, choose **Install anyway**.
Each release notes its SHA-256 so you can verify the download.

## FAQ

**Does DocuVault upload my documents?**
No. The app has no `INTERNET` permission and contains no network code.

**Can I use it without a fingerprint?**
Yes. The 6-digit PIN always works. Biometrics are optional and require an
enrolled fingerprint or face.

**What happens if I forget my PIN?**
There is no recovery and no backdoor. If biometric unlock is also unavailable,
the vault cannot be opened. This is deliberate — a recovery mechanism would be
another way in.

**How do I move everything to a new phone?**
Use the transfer file described above. It carries the whole vault, not just the
files: categories, tags, notes, favourites and expiry dates are preserved.

**Why isn't it on the Play Store?**
DocuVault is distributed directly to keep the app free of store accounts,
tracking and network dependencies.

**Is the source code public?**
The source is currently private. This repository hosts releases and project
information.

**Can it open Word documents or spreadsheets?**
Not yet. DocuVault supports images (JPEG, PNG, WebP, GIF and HEIC where the phone
can decode it) and PDFs.

## Limitations

- No OCR, no cloud sync and no multi-device sharing yet.
- Importing copies a file into the vault; the original stays where it was.
  Delete the plaintext original yourself if you do not want it there.
- Exported PDFs and images are decrypted copies and are no longer protected by
  DocuVault once saved elsewhere.
- A rooted or fully compromised phone with the app unlocked is outside the
  threat model, as is a camera pointed at the screen.
- One vault per installation.

## Release notes

### v1.0 — first public build

- Encrypted vault with 6-digit PIN and optional biometric unlock
- Search, categories, tags, people, favourites, notes and expiry dates
- Image and PDF import, in-app viewers, PDF/image export
- Offline transfer file for moving the whole vault to a new phone
- PIN-confirmed *Delete everything* reset
- No internet permission, no account, no analytics

APKs and hashes are attached to each GitHub release.

## Built with

Kotlin · Jetpack Compose · Material 3 · Android Keystore · AES-256-GCM ·
PBKDF2-HMAC-SHA256 · encrypted file storage · minSdk 26 · targetSdk 35

## Verification

- 12 JVM crypto/transfer tests and 3 instrumented Android tests pass.
- Full export → wipe → restore round trip verified on an Android 15 emulator.
- `lint` reports 0 errors.
- Screenshot blocking, biometric unlock, PIN fallback and the transfer flow have
  been exercised manually.

## Security

Please use GitHub's **private vulnerability reporting** (Security tab) for
potential security issues rather than a public issue. Include the Android
version, the app version and clear reproduction steps.

## License

The source code is not published in this repository. The application binaries
are provided for personal use. All rights reserved.
