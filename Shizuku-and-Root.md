# Nightzuku, Shizuku & Root Access

Elevated access is **off by default**. Configure it under **Settings -> Elevation**.

## Modes

1. **Off** — Standard Android storage access (`MANAGE_EXTERNAL_STORAGE` / SAF).
2. **Nightzuku** — Recommended Shizuku-compatible Binder service supporting standard and stealth (randomized package name) builds, as well as **Headless System User Mode (HSUM)** devices such as **Googlebook OS**. Uses `IPrivilegedFS` v5 over Binder with automatic rebind retry, FD-backed streaming (`openFile`), paginated directory listing, and rename/copy/delete/mode/mtime support.
3. **Shizuku** — Uses the same `IPrivilegedFS` v5 service over Shizuku Binder.
   - Non-root ADB Shizuku / Nightzuku (UID `2000`) can access `/storage/emulated/<userId>/Android/data` and `Android/obb`, while Android SELinux blocks UID `2000` from `/data/data` and `/data/user`.
   - Root-backed Shizuku / Nightzuku (UID `0`) has full filesystem access and resolves `/storage/emulated/<userId>` through `/data/media/<userId>` when needed.
4. **Root** — Uses a persistent interactive `su` shell (auto-discovers Magisk, KernelSU, and APatch `su` binaries).

## Googlebook OS & HSUM Notes

- On **Headless System User Mode (HSUM)** platforms (such as **Googlebook OS / Aluminium OS** and multi-user Android Desktop), `user 0` is a headless background system user while interactive apps run under a secondary user (typically `user 10`).
- **Nightzuku** natively supports HSUM devices.
- **Magisk v31.1+** on HSUM removes interactive superuser pop-up prompts in favor of a pre-grant model: open the **Superuser** tab in Magisk and grant root access to KArchiver ahead of time before enabling Root mode.

## System Path Browsing

Enable **Browse system paths** in **Settings -> Elevation** to allow navigating above external storage into `/`, `/system`, `/vendor`, `/data`, and secondary user directories via the `..` parent row.
