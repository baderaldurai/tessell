# Tessell

A calm, offline-first email client for Android.

This repository is the **release channel only**: signed APKs, checksums and
release notes. No source code.

## Install

1. Download the newest `Tessell-<version>.apk` from [Releases](../../releases/latest).
2. Open it on the phone and allow installing from this source when prompted.

Or let [Obtainium](https://github.com/ImranR98/Obtainium) do the work:

- Add app → `https://github.com/baderaldurai/tessell`
- Filter APKs by regex: `^Tessell-.*\.apk$`
- Enable background updates in Obtainium and grant it "install unknown apps"

Updates install over the existing app; no uninstall needed.

## Build facts

| | |
|---|---|
| Package | `com.tessell.mail` |
| Min / target SDK | 26 / 35 (Android 8.0+) |
| Size | 18,212,848 bytes (~17.4 MiB), universal (arm64-v8a, armeabi-v7a, x86_64), 16 KB page-aligned |
| Signature | APK Signature Scheme v2 + v3, RSA 4096, `CN=Tessell Mail` |

## What it does

- **Offline by default:** read, search and write without a connection; recent
  mail is mirrored on the device (raw MIME cached, SQLite FTS5 search).
- **One unified inbox:** Gmail, Outlook & Hotmail, Yahoo Mail, iCloud Mail,
  Fastmail, or custom IMAP/SMTP servers with TLS/STARTTLS.
- **Sign-in that fits the provider:** browser OAuth 2.0 with PKCE for Google,
  Microsoft personal and Yahoo, app passwords where supported; credentials are
  sealed with the Android Keystore.
- **Queued sending:** press Send offline and close the app; the outbox drains
  automatically when connectivity returns.
- Background sync and notifications, conversation threads, local drafts,
  attachments up to 25 MB, archive/trash/star/read state, reply and forward.
- Rendered mail has JavaScript disabled, remote images blocked by default and
  a strict Content-Security-Policy.
- No ads, no trackers, no analytics; backups disabled.
