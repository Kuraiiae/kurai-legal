# KURAI APPS Security & Vulnerability Disclosure Policy

**Draft Notice:** Review operational contacts prior to public enterprise launch.

## 1. Reporting Security Issues
Please report suspected vulnerabilities, credential leaks, license bypasses, or packaging integrity issues confidentially to:
- Email: `support@kuraiapps.qd.je`
- Subject prefix: `[SECURITY] KURAI APPS Vulnerability Report`

Do not disclose unpatched vulnerabilities publicly or share exploit payloads containing live user tokens or private keys.

## 2. Cryptographic Signing & Update Verification Notice
- Desktop application packages distributed via KURAI Manager or Tauri 2 updaters verify **SHA-256** checksums and **Ed25519** release signatures against public verifying keys embedded in client configuration.
- **Important Notice:** Tauri updater Ed25519 signatures are **NOT** Windows Authenticode certificates and do **NOT** replace Microsoft SmartScreen / EV code-signing certificates or Linux GPG repository keys.
- Signing private keys (`LICENSE_SIGNING_PRIVATE_KEY`, release signing keys) reside strictly on server/CI infrastructure and are never shipped inside desktop executables, repositories, SBOMs, or diagnostics logs.

## 3. Credential Storage & Secrets Handling
- User OAuth tokens and platform credentials are stored locally in operating system credential vaults (Windows Credential Manager / Linux Secret Service) isolated by `app_id`.
- Portable backups, diagnostic reports, Google Sheets administrative summaries, and legal/compliance reports exclude plaintext tokens, OTP codes, session cookies, and private keys.
