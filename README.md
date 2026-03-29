# 🔐 VaultMorph - Secure Offline Password Manager for Android

**100% Offline • Zero-Trust • AES-256-GCM Encryption • Privacy-First**

VaultMorph is a professional, privacy-first password manager for Android that **keeps all your credentials and sensitive data local**, encrypted with industry-standard AES-256-GCM + Argon2id.

No cloud. No telemetry. Full control over your data.

Official website: [https://vaultmorph.org](https://vaultmorph.org)
Support email: [contact@vaultmorph.org](mailto:contact@vaultmorph.org)

---

## 🚀 Download & Install

**Latest Android APK / Play Store Release:**

1. Download the **VaultMorph APK** from [https://vaultmorph.org/downloads](https://vaultmorph.org/downloads)
2. Allow installation from **unknown sources** (if sideloading APK)
3. Install and launch the app
4. Create your **Master Password** (never stored in plaintext)
5. Start managing passwords and secure notes

**System Requirements:**

* Android 9.0 (Pie) or higher
* 50 MB free storage
* Offline-first operation (internet not required for core functionality)

**Pro-Tip:** Verify APK integrity using SHA256 checksum for trust.

```powershell id="apk-hash"
certutil -hashfile VaultMorph_v1.0.0.apk SHA256
```

---

## ✨ Key Features

* 🔒 **AES-256-GCM Encryption** with Argon2id key derivation
* 💾 **100% Offline Vault** – No cloud sync
* 🔐 **Zero-Trust Architecture** – Everything encrypted at rest
* 📝 **Secure Notes** – Store sensitive text securely
* 🔑 **Built-in TOTP 2FA** – Compatible with Google/Microsoft Authenticator
* 📤 **Encrypted Backup & Restore** – `.vmb` format
* 📊 **Password Health Analysis** – Weak or reused passwords detection
* 🚀 **Fast & Lightweight** – Native Android performance

---

## 🔒 Security Overview

VaultMorph follows **industry-standard cryptographic practices**:

* AES-256-GCM for field-level encryption
* Argon2id memory-hard key derivation (64MB, 3 iterations)
* Encrypted local storage (SQLite)
* Master password never stored in plaintext
* TOTP secrets encrypted and isolated
* Automatic memory cleanup on app background or lock

**Your data never leaves your device.**

---

## ⚠️ Important Notes

* **Master password cannot be recovered** if lost
* Maintain **secure backups** of your vault
* Application is **offline by design**
* Android version currently **does not sync with Windows**

---

## 🚧 Limitations (Free Edition)

* Maximum **100 password entries per account**
* No cloud synchronization or browser extensions

---

## 📋 Changelog

See [`CHANGELOG.md`](CHANGELOG.md) for detailed version history.

**Version 1.0.0 – Initial Public Release**

* Official website: [https://vaultmorph.org](https://vaultmorph.org)
* SHA256 checksum available for APK verification

---

## 🔐 Security Reporting

VaultMorph takes security seriously. If you discover a vulnerability:

* **Do NOT create a public issue**
* Report directly via email: [contact@vaultmorph.org](mailto:contact@vaultmorph.org)
* See [`SECURITY.md`](SECURITY.md) for responsible disclosure guidelines

---

## 📄 License

VaultMorph is free for **personal, non-commercial use only**.
See [`LICENSE`](LICENSE) for details.

For commercial use or redistribution inquiries, contact: [contact@vaultmorph.org](mailto:contact@vaultmorph.org)

---

## 📞 Support

* Website: [https://vaultmorph.org](https://vaultmorph.org)
* Email: [contact@vaultmorph.org](mailto:contact@vaultmorph.org)

---

## ⚠️ Disclaimer

VaultMorph is provided **"as is"**, without warranty of any kind.
The author is **not responsible** for data loss, security breaches, or device incompatibilities.

---

**VaultMorph v1.0.0 • Android APK • Official Release**
**Publisher:** VaultMorph.org