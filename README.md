# TOTP Authenticator

Generate 2FA codes for all your accounts - secrets never leave your browser.

Everything runs locally in your browser (WebCrypto HMAC-SHA1 for TOTP, AES-256-GCM for vault encryption, PBKDF2 key derivation, IndexedDB for local storage). No upload, no server, no tracking, no ads, no dependencies. Works fully offline once loaded.

## Security

Your TOTP secrets are encrypted with AES-256-GCM. The key is derived from your master password using PBKDF2 with 200,000 iterations and SHA-256. The password itself is never stored - only a cryptographic verifier. Without the correct password, the data is unreadable.

Download [`totp-authenticator.html`](./totp-authenticator.html) and open it in any modern browser. That is it - no install, no build step, no internet connection required after the initial load.

## Features

- Add accounts via QR code image or manual entry
- AES-256-GCM encrypted vault with master password
- Export and import encrypted backups
- Supports 6- and 8-digit codes, 30s and 60s periods
- Dark / light / system theme
- Works fully offline

## License

GNU General Public License v3.0 - see [LICENSE](./LICENSE).
