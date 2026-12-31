# NEXEVIO OS Signed APT Repository

This directory is reserved for the signed static APT repository serving first-party `nexevio-*` `.deb` packages (`resolute` / `amd64`) over HTTPS via GitHub Pages.

**Current Status (`v1.1.1`):** Pending offline GPG archive signing key provisioning and repository activation.

- Official **Ubuntu 26.04 LTS (`resolute`)** and **Flathub** updates work out of the box in `NEXEVIO OS 1.1.1`.
- First-party `nexevio-*` updates require an offline OpenPGP signing key, mandatory `Signed-By` verification (`/usr/share/keyrings/nexevio-archive-keyring.gpg`), HTTPS (`Enforce HTTPS`), and APT pinning restricting this origin to `nexevio-*` packages only.
- **No private keys are ever committed to this repository.**
