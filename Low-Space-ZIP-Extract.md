# Low-space ZIP extract (Beta)

Low-space ZIP extract is built into both debug and release builds of KArchiver and is **disabled by default**. It requires Android 9+ and lets you extract an eligible local ZIP one file at a time, verifying each output before asking whether to permanently shrink the source archive.

## Enable it

1. Open **Settings → Archive settings → Beta**.
2. Toggle **Low-space ZIP extract** on.
3. Read and accept the beta warning dialog.
4. Tap **Open Low-space ZIP extract** in Settings, or tap **Low-space extract (Beta)** inside the regular ZIP extraction dialog.

## Try it with disposable data

1. Place a disposable copy of a flat ZIP anywhere on internal storage (outside `Android/`). Keep a backup elsewhere. Create a separate empty output subfolder on primary storage.
2. Choose the existing ZIP with Android Files and permit read/write access. Choosing a ZIP validates it and does not shorten it.
3. Choose the output folder and select **Extract and verify one file**. KArchiver writes the last member to a uniquely named file, reopens it, and checks its contents. At `VERIFIED`, the original has not been shortened for that member.
4. Close other apps that may change the ZIP, output folder, or files. **Shrink ZIP** (or **Resume interrupted cut** after an interrupted truncation) shows the size change and the verified member it will remove. Confirm only if you want to make that permanent. Repeat for the rest. At `DONE`, the remaining archive is a valid empty ZIP.
5. **Close job** forgets the job record and reconciles any persistable document/folder grants acquired by the session without touching grants that already existed beforehand.

## If a job is interrupted

Return to the same screen without moving the input or outputs, clearing app data, or losing the grants. The process-local UI session survives configuration changes and activity recreation, and pending temporary SAF document-access grants are tracked in an app-private marker and reconciled automatically on the next load.

- `OUTPUT`: resume a matching partial output.
- `VERIFIED`: the output was verified; a new cut still needs confirmation.
- `CUT_INTENT`: finish the cut that already started (including recovery of known trailer slices and interrupted truncation syncs). The archive may not open until that step is resolved.
- If the archive, prior results, or journal no longer match, stop. Do not force a cut or assume that removing the journal restores data. Closing a completed or unfinished job does not undo previous cuts, and partial outputs may remain.

## Limits

- Single-volume flat ZIP with STORE or DEFLATE, 1–4,096 regular members (in original index order), up to ~2 GiB per archive/member (within signed 32-bit offsets), and 16 GiB total decoded output. Filenames up to 255 UTF-8 bytes with common safe punctuation are accepted; common ZIP64 metadata and admitted header variants are supported. No encryption, split archives, nested entries, cloud or SD targets.
- Android does not grant an exclusive lock. The feature assumes no other writer. It does not guarantee an immediate return of available blocks or recovery from power loss. There must still be room for the next decoded file and private journal.
- **Check space** in the normal extraction dialog is separate. It is read-only, reserves nothing, and does not grant permission to modify a ZIP.

## Host verification

```sh
python3 tests/bridge/restart.py
python3 tests/bridge/interoperability.py
bash tests/bridge/ui.sh
```
