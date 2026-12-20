# KArchiver Wiki

KArchiver is an offline Android file manager, archive utility, and integrated text editor built with Jetpack Compose (Material 3 Expressive), a Rust archive core over JNI, and modular companion tools ([karchiver-tools](https://github.com/sysrv64/karchiver-tools)).

## Pages

- [[Supported-Formats]] — archive formats, compression levels, `7zAES:19` password & header encryption, in-place editing, and the integrated `karchiver-text` editor
- [[Shizuku-and-Root]] — Nightzuku, Shizuku (`IPrivilegedFS` v5), and Root access setup, HSUM / Googlebook OS notes, capabilities, and boundaries
- [[Storage-and-Chromebooks]] — SD cards, USB OTG, SAF fallback, tablets, Android Desktop & Googlebook OS (HSUM), and legacy Chromebooks (ChromeOS ARCVM)
- [[Keyboard-Shortcuts]] — hardware keyboard navigation and shortcuts for tablets, Android Desktop / Googlebook OS, and Chromebooks
- [[Building-and-Testing]] — building Rust `.so` libs, Android APKs, sibling `karchiver-tools`, JVM / Python / Rust tests, and emulator AndroidTest workflows
- [[Troubleshooting]] — logs, common issues, HSUM / elevated access notes, and release signature/attestation verification
- [[Low-Space-ZIP-Extract]] — beta low-space ZIP extraction (off by default behind Settings alert) and read-only ZIP space estimate notes
- [[Saving-and-Newer-Drafts]] — KArchiver Text save snapshot semantics, multi-window conflicts, and viewport/selection behavior
