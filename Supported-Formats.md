# Supported Formats & Compression

All archive operations execute natively in the Rust core (`rust/`) using 256 KiB buffered streaming I/O, SIMD `zlib-rs` with `runtime_detection` for ARM64 hardware acceleration, `zesven` (pure Rust 7z with built-in zip-bomb and path-traversal limits), multi-threaded `zstdmt`, `tar` (`0.4.46`), and native `rars`.

## Capability Matrix

| Format | Extensions | Browse / Extract / Test | Create | In-Place Edit (Add / Rename / Delete) | Password / Encryption |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **ZIP** | `.zip`, `.cbz`, `.z01`, `.zip.001` | Yes (incl. split) | Yes (incl. split) | Yes (non-split) | AES-256 / ZipCrypto (`zeroize`) |
| **7Z** | `.7z` | Yes | Yes | Yes | AES-256 (`7zAES:19`) + Encrypt file list (headers) |
| **RAR** | `.rar`, `.cbr` | Yes (native) | Yes (native) | No | AES / RAR encryption |
| **TAR** | `.tar`, `.tar.gz`, `.tgz`, `.tar.bz2`, `.tbz2`, `.tbz`, `.tar.xz`, `.txz`, `.tar.zst`, `.tzst` | Yes | Yes | Yes | Not supported by TAR spec |
| **TAR + LZ4** | `.tar.lz4`, `.tlz4` | Yes | No | Yes | Not supported by TAR spec |
| **Single-stream** | `.gz`, `.bz2`, `.xz`, `.zst`, `.lz4` | Yes | No | No | Not supported |

## Compression Levels

Configure default archive format and per-format compression levels in **Settings -> Archive settings**:
- **ZIP:** `1` to `9` (default `6`).
- **7Z:** `0` to `9` (default `5`, multi-threaded LZMA2 via `zesven`).
- **TAR.GZ:** `0` (store) to `9` (default `6`, `zlib-rs`).
- **TAR.BZ2:** `1` to `9` (default `6`).
- **TAR.XZ:** `0` to `9` (default `6`).
- **TAR.ZST:** `1` to `22` (default `3`, multi-threaded `zstdmt`).
- **RAR:** `0` (store) to `5` (default `3`, native `rars`).
- **TAR:** uncompressed container (no level).

## Password & Header Encryption
- When creating or editing a password-protected **7Z** archive, KArchiver uses `zesven` with `7zAES:19` (`2^19 = 524,288` SHA-256 KDF rounds, matching desktop 7-Zip) and fresh random 16-byte salt and IV values.
- **Encrypt file list** is enabled by default for password-protected **7Z** archives so entry names cannot be listed without the password.
- Entering an incorrect password during extract, preview, archive explorer, or archive test displays an inline retry prompt instead of failing out of the dialog.

## Integrated Text Editor (`karchiver-text`)
- KArchiver embeds the `karchiver-text` module from [sysrv64/karchiver-tools](https://github.com/sysrv64/karchiver-tools).
- Open text, source code, JSON, Markdown, or log files directly from storage or inside editable archives (`ZIP`, `7Z`, `TAR` family) with syntax highlighting, search, BOM/encoding handling, undo/redo, and save-back directly into the archive.
