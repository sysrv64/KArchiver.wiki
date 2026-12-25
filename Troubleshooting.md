# Troubleshooting & Verification

## Collecting Logs
Open **Settings -> About -> Save logs to Downloads/KArchiver**. This exports app warnings/errors together with the Rust core log to a single text file you can attach to a bug report.

## Verifying Official Releases
Official releases on GitHub are **immutable** and include `SHA256SUMS.txt` plus a GitHub Build Provenance Attestation:

```bash
sha256sum -c SHA256SUMS.txt
gh attestation verify KArchiver-*-release.apk --repo sysrv64/KArchiver
```

## Common Questions
- **Why does pull-to-refresh show `—` for folder size in `/` or `Android/`?** Recursive folder size calculation uses a `50,000`-entry limit and a `10 s` time budget so huge or restricted trees (such as `/storage/emulated/0/` or `Android/data`) stop cleanly instead of spinning forever. Unknown results are cached until you explicitly refresh or change access grants.
- **Why does an archive open with a wrong-password prompt?** KArchiver detects wrong or missing passwords across ZIP, 7Z, and RAR and lets you retry inline without restarting the operation.
- **Why can't Shizuku or Nightzuku open `/data/data`?** Shell-backed ADB Shizuku and Nightzuku run as UID `2000` (`shell`), which Android SELinux restricts from `/data/data` and `/data/user`. Root access (or root-backed Shizuku / Nightzuku) is required for app-private data.
- **Root prompt does not appear on Googlebook OS (HSUM)?** Magisk v31.1+ on Headless System User Mode devices uses pre-granted permissions instead of interactive pop-ups. Grant KArchiver access in Magisk's **Superuser** tab before enabling Root mode, or use **Nightzuku** which supports HSUM natively.
- **How do I reorder or restore drawer tabs?** Drag a tab from its right edge to reorder, long-press a tab to hide it, or long-press an empty space in the drawer to add hidden tabs back.
