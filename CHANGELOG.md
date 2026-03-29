# Changelog

All notable changes to VaultMorph for **Android** will be documented in this file.  
This project follows **semantic versioning**.

---

## [1.0.0] - 2026-03-29

### 🚀 Initial Public Release

**VaultMorph v1.0.0 (Android)** is the first official public release of the offline password manager for mobile.

**Official Website:** [https://vaultmorph.org](https://vaultmorph.org)  
**Support Email:** [contact@vaultmorph.org](mailto:contact@vaultmorph.org)  

---

### ✨ Features

- Secure password storage with **AES-256-GCM encryption**
- **Argon2id**-based master password key derivation
- **100% offline vault** (no cloud sync)
- Secure notes storage
- Built-in **TOTP 2FA authenticator** (Google/Microsoft compatible)
- Encrypted backup and restore (`.vmb` format)
- CSV import/export support
- Password health analysis (weak/reused passwords)
- Auto-lock on inactivity or app background
- Mobile-optimized user interface

---

### 🔒 Security

- Industry-standard **AES-256-GCM encryption**
- **Argon2id** memory-hard key derivation
- Per-field encryption with unique nonce per entry
- Encrypted storage using **SQLite**
- Master key protected via **Android Keystore**
- Automatic memory cleanup on vault lock
- Zero telemetry or data collection
- **SHA256 checksum** available for APK verification

---

### ⚠️ Design Decisions

- Fully offline architecture (no cloud or sync support)
- Master password is never stored and **cannot be recovered**
- Security prioritized over convenience
- Community edition limited to 100 password entries

---

### 🚧 Known Limitations

- Android platform only (no iOS support yet)
- No Windows/macOS synchronization yet
- No browser extension support
- Limited to 100 password entries in free edition
- Backup/restore required for migration between devices

---

### ⚠️ Important Notes

- Loss of master password results in **permanent data loss**
- Users are responsible for maintaining **secure backups**
- Software is provided **"as is"** without warranty
- Verify APK using **SHA256 checksum** to ensure integrity

---

## [Unreleased]

### Planned

- Performance improvements
- UI/UX enhancements
- Additional security hardening
- Optional Android ↔ Windows vault migration
- Expanded platform support (iOS/macOS)
- Browser extension roadmap

---

✅ **Publisher Notes:**  
- Domain: [https://vaultmorph.org](https://vaultmorph.org)  
- Contact: [contact@vaultmorph.org](mailto:contact@vaultmorph.org)  
- SHA256 hashes will be provided for all APKs