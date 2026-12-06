# Supported Formats & Compression

All archive operations execute natively in the Rust core (`rust/`) using 256 KiB buffered streaming I/O, SIMD `zlib-rs` deflate/inflate, multi-threaded `zstdmt`, and parallel `rars`.

## Capability Matrix

| Format | Extensions | Browse / Extract | Create | In-Place Edit (Add / Rename / Delete) | Password / Encryption |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **ZIP** | `.zip`, `.z01`, `.zip.001` | Yes (incl. split) | Yes | Yes (non-split) | AES-256 / ZipCrypto (`zeroize`) |
| **7Z** | `.7z` | Yes | Yes | Yes | AES-256 + Encrypt file list (headers) |
| **RAR** | `.rar`, `.cbr` | Yes (native) | Yes (native) | No | AES / RAR encryption |
| **TAR** | `.tar`, `.tar.gz`, `.tgz`, `.tar.bz2`, `.tar.xz`, `.tar.zst`, `.tar.lz4` | Yes | Yes | Yes | Not supported by TAR spec |
| **Single-stream** | `.gz`, `.bz2`, `.xz`, `.zst`, `.lz4` | Yes | Yes | No | Not supported |

## Compression Levels

Configure default archive format and per-format compression levels in **Settings -> Archive settings**:
- **ZIP / GZIP:** `0` (store) to `9` (strongest).
- **7Z / XZ:** `0` to `9` (multi-threaded LZMA2).
- **ZSTD:** `1` to `19` (multi-threaded `zstdmt`).
- **BZIP2:** `1` to `9`.
- **RAR:** `0` to `5`.
- **TAR:** uncompressed container (no level).

## Password & Header Encryption
- When creating a password-protected **7Z** archive, **Encrypt file list** is enabled by default so entry names cannot be listed without the password.
- Entering an incorrect password during extract, preview, archive explorer, or archive test displays an inline retry prompt instead of failing out of the dialog.
