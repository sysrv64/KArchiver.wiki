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
- **Why does an archive open with a wrong-password prompt?** KArchiver detects wrong or missing passwords across ZIP, 7Z, and RAR and lets you retry inline without restarting the operation.
- **Why can't Shizuku open `/data/data`?** Standard ADB Shizuku runs as UID `2000` (`shell`), which Android restricts from `/data/data` and `/data/user`. Root access (or root-backed Shizuku) is required for app private data.
- **How do I reorder or restore drawer tabs?** Drag a tab from its right edge to reorder, long-press a tab to hide it, or long-press an empty space in the drawer to add hidden tabs back.
