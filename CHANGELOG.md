# Changelog

All notable public release changes for **NEXEVIO OS** are recorded here.

## [1.1.1] — 2026-12-31 (Stable)

### Added & Refined
- **Unified Visual Design Language:** Applied the refined, balanced NEXEVIO design system consistently across all first-party applications, popovers, Control Center, Notification Center, Application Launcher, SDDM login screens (Obsidian & Pearl), OOBE onboarding, and installer slides.
- **Improved Typography & Readability:** Raised small UI labels across first-party apps and popovers for cleaner readability while preserving the transparent top bar and bottom taskbar proportions.
- **Coordinated Theme Switching:** Full Obsidian Dark and Pearl Light synchronization across desktop wallpapers, panels, popovers, icons, GTK apps, and login screen themes.
- **Dual-Mode Settings:** Unified **Standard Settings** and **Advanced Settings** with integrated **Updates** management inside **NEXEVIO Settings → Updates**.
- **Shortcut Centre & Windows-Familiar Controls:** Centralized live shortcut reference (`Super+Shift+K`) with `Super+S` launcher search (auto-clearing on reopen) and taskbar CPU/RAM/GPU live monitoring popup.
- **AppStream OS Metadata:** Added distribution metadata so Discover identifies NEXEVIO OS cleanly without missing-component warnings.

### Fixed
- **Discover & System Update Reliability:** Resolved package-management locking conflicts between Discover/PackageKit and NEXEVIO Updates by switching APT lock detection to proper POSIX record locks, reporting active lock holders clearly, tuning PackageKit idle backend shutdown, disabling overlapping unattended background APT timers, and adding `apt-utils`.
- **Flatpak Repository Hygiene:** Cleaned leftover partial staging state from the live image and verified `flatpak repair --dry-run` passes cleanly.
- **UI & Encoding Polish:** Removed legacy visual mode switchers, corrected UTF-8 punctuation across Capture and OOBE, fixed text elisions in the Application Launcher, aligned SDDM Pearl button styling with Obsidian, and aligned all package versions consistently to `1.1.1`.

### Release Artifact
- **ISO:** `NEXEVIO_OS_1.1.1.iso` (`2,379,964,416` bytes, `x86-64`, Volume ID `NEXEVIO_OS_1_1_1`)
- **SHA-256:** `c3cfb3517a676a293d47014931cdd1055df81036172f17a795d822bbf163d5ed`
- **SHA-512:** `5eec63cc41c7dd04b70f1a06fd64417b2d250fd4d70bfbfa75242087cd2d7c44e0aba66569a7c2c7f11f9b1c67eca060b4e26c0896baf6ce96fbd5651dd2e0d3`

---

## [1.0.0] — 2026-12-30 (First Stable Release)

- Initial stable release built on **Ubuntu 26.04 LTS (`resolute`)**, **KDE Plasma 6 (Wayland-first)**, **Google Chrome Stable**, branded **GRUB 2 / Plymouth / SDDM / Calamares**, interactive first-run **OOBE onboarding**, **NEXEVIO Settings** (Standard & Advanced), **System Health**, **Driver Manager**, **Gaming Mode**, **Security & Recovery**, **Universal Search**, **Clipboard**, **Capture**, and **Shortcut Centre**.
