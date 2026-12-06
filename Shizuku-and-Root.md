# Shizuku & Root Access

Elevated access is **off by default**. Configure it under **Settings -> Elevation**.

## Modes

1. **Off** — Standard Android storage access (`MANAGE_EXTERNAL_STORAGE` / SAF).
2. **Shizuku** — Uses `IPrivilegedFS` v3 over Shizuku binder with automatic rebind retry, paginated directory listing, and rename/copy/mtime support.
   - Non-root ADB Shizuku (UID `2000`) can access `/storage/emulated/<uid>/Android/data` and `Android/obb`, but Android blocks UID `2000` from `/data/data` and `/data/user`.
   - Root-backed Shizuku (UID `0`) has full filesystem access.
3. **Root** — Uses a persistent interactive `su` shell (auto-discovers Magisk, KernelSU, and APatch `su` binaries).

## System Path Browsing

Enable **Browse system paths** in **Settings -> Elevation** to allow navigating above external storage into `/`, `/system`, `/vendor`, `/data`, and secondary user directories via the `..` parent row.
