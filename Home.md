# KArchiver Wiki

KArchiver is an offline Android file manager, archive utility, and integrated text editor built with Jetpack Compose (Material 3 Expressive), a Rust archive core (`karchiver_rs` `0.9.0`) over JNI, and modular companion tools ([karchiver-tools](https://github.com/sysrv64/karchiver-tools)).

## Pages

- [[Supported-Formats]] — archive formats, compression levels, `7zAES:19` password & header encryption, in-place editing, batch extraction, and the integrated `karchiver-text` editor
- [[Low-Space-ZIP-Extract]] — Molt (`0.9.0`) beta low-space extraction (off by default behind Settings alert) and read-only space check across ZIP/ZIP64/CBZ, TAR, 7z (incl. BCJ2), RAR 4/5/7, and standalone streams
- [[Shizuku-and-Root]] — Nightzuku (`13.2.5`), Shizuku (`IPrivilegedFS` v10), and Root access setup, independent directory cursors, Glimpse authorized previews, HSUM / Googlebook OS notes, and boundaries
- [[Storage-and-Chromebooks]] — SD cards, USB OTG, SAF fallback, tablets, Android Desktop & Googlebook OS (HSUM), and legacy Chromebooks (ChromeOS ARCVM)
- [[Keyboard-Shortcuts]] — hardware keyboard navigation and shortcuts for tablets, Android Desktop / Googlebook OS, and Chromebooks
- [[Building-and-Testing]] — JDK 21 prerequisites, building Rust `.so` libs, Android APKs, sibling `karchiver-tools`, JVM / Python / Rust tests, and emulator verification & 8-screenshot workflow
- [[Troubleshooting]] — logs, P2R folder size timeouts on huge trees, common issues, HSUM / elevated access notes, and release signature/attestation verification
- [[Saving-and-Newer-Drafts]] — KArchiver Text save snapshot semantics, multi-window conflicts, palette-harmonized syntax status notifications, and viewport/selection behavior

## Quick Links

- **Repository:** [sysrv64/KArchiver](https://github.com/sysrv64/KArchiver)
- **Tools Submodule:** [sysrv64/karchiver-tools](https://github.com/sysrv64/karchiver-tools)
- **In-app Search (Sift):** [docs/SIFT.md](https://github.com/sysrv64/KArchiver/blob/dev/docs/SIFT.md)
- **Security Policy:** [SECURITY.md](https://github.com/sysrv64/KArchiver/blob/dev/SECURITY.md)
