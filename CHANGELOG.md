# KURAI Legal Changelog

## [1.0.0] - 2026-12-13
- Established central proprietary license (`LicenseRef-KURAI-Proprietary` v1.0.0), copyright notice template, EULA, Terms of Service, Privacy Policy, Refund Policy (7200-second voluntary usage window + statutory carve-outs), and Subscription Agreement across `tr`, `en`, and `ru` locales.
- Added automated license compliance policy (`compliance/LICENSE_POLICY.toml`), cross-project audit scripts (`scripts/audit-licenses.mjs`, `generate-notices.mjs`, `sync-legal-files.mjs`, `verify-release.mjs`), and security reporting policy (`SECURITY.md`).
- Preserved all existing Web Legal Center HTML & domain verification files intact.

## [Unreleased] - 2026-12-15
- Moved internal compliance tooling out of this public repository to a private local archive on the maintainer machine: `docs/`, `compliance/`, `scripts/`, and `LICENSE_METADATA.json`. These files contained internal identifiers (a private spreadsheet ID, local filesystem paths, a full private project/dependency inventory, and internal signing/OTA policy detail) and do not belong in a public legal-documents repo. Public legal pages, locales, `LICENSE.txt`, `COPYRIGHT.txt`, and `SECURITY.md` are unchanged.
