# Nightzuku, Shizuku & Root Access

Elevated access is **off by default**. Configure it under **Settings → Elevation**.

## Modes

1. **Off** — Standard Android storage access (`MANAGE_EXTERNAL_STORAGE` / SAF).
2. **Nightzuku** — Recommended Shizuku-compatible Binder service using the [Nightzuku SDK 13.2.5](https://github.com/kerneldroid/nightzuku-api/releases/tag/v13.2.5) (which also supplies the Shizuku compatibility classes). Supports standard and stealth builds as well as **Headless System User Mode (HSUM)** devices such as **Googlebook OS**. Uses `IPrivilegedFS` **v10** over Binder with verified session/UID checks, independent `IDirectoryCursor` pagination, direct `stat`, FD-backed streaming (`openFile`), and safe non-replayed mutations.
3. **Shizuku** — Uses the same `IPrivilegedFS` **v10** service over Shizuku Binder.
   - Non-root ADB Shizuku / Nightzuku (UID `2000`) can access `/storage/emulated/<userId>/Android/data` and `Android/obb`, while Android SELinux blocks UID `2000` from `/data/data` and `/data/user`.
   - Root-backed Shizuku / Nightzuku (UID `0`) has full filesystem access and resolves `/storage/emulated/<userId>` through `/data/media/<userId>` when needed.
4. **Root** — Uses a persistent interactive `su` shell (auto-discovers Magisk, KernelSU, and APatch `su` binaries) with numeric `stat` metadata. Opening Settings alone stays passive and does **not** start a shell; selecting Root or tapping **Recheck** can prompt for superuser access.

## Authorized Previews (Glimpse)

When **APK, app folder, and SVG previews** are enabled, **Glimpse** reads protected `Android/data` and `Android/obb` previews through the currently selected authorized route (SAF, Shizuku, Nightzuku, or available Root), with regular-file/owner validation, bounded private scratch staging, and no shared cache leaks.

## Googlebook OS & HSUM Notes

- On **Headless System User Mode (HSUM)** platforms (such as **Googlebook OS / Aluminium OS** and multi-user Android Desktop), `user 0` is a headless background system user while interactive apps run under a secondary user (typically `user 10`).
- **Nightzuku** natively supports HSUM devices.
- **Magisk v31.1+** on HSUM removes interactive superuser pop-up prompts in favor of a pre-grant model: open the **Superuser** tab in Magisk and grant root access to KArchiver ahead of time before enabling Root mode.

## System Path Browsing

Enable **Browse system paths** in **Settings → Elevation** to allow navigating above external storage into `/`, `/system`, `/vendor`, `/data`, and secondary user directories via the `..` parent row.

## Acknowledgements

[Local1stDotApp/XFiles](https://github.com/Local1stDotApp/XFiles/tree/798d461c797cdf3ea1b0af7d63b3b06131a26e3a/app-common/src/main/java/app/local1st/files/core/fs) (GPL-3.0) informed passive Root checks, numeric file metadata, and Binder lifecycle handling. KArchiver implements these independently.
