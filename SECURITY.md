# Security Policy

## Scope

This repository hosts official **NEXEVIO OS** public release notes, brand assets, checksums, and release downloads.

Security updates for underlying **Ubuntu 26.04 LTS (`resolute`)**, Linux kernel, KDE Plasma 6, Qt 6, and third-party packages are delivered directly from upstream signed Ubuntu security archives (`resolute-security`) and coordinated upstream advisories.

## Verifying Downloads & Updates

- Always verify the **SHA-256** or **SHA-512** checksum of any downloaded `NEXEVIO_OS_*.iso` against the checksums published in the official GitHub Release before flashing or installing.
- Remote NEXEVIO package repositories require **HTTPS** and mandatory **`Signed-By`** OpenPGP keyring verification (`apt-key` and `trusted=yes` are never used).
- Private signing keys are never stored in Git repositories, build runners, or OS images.

## Reporting a Vulnerability

Please do **not** open public issues containing live exploit payloads, credentials, or private keys.

Report NEXEVIO-specific security concerns privately to the maintainer with:
- Affected NEXEVIO OS release or package version.
- Minimal reproduction steps (ideally inside an isolated VM).
- Expected vs. actual security impact.
