# Bridge Lab 19: Downloads ZIP

Bridge Lab 19 is an Android 9+ development preview. Ordinary extraction is unchanged by the preview, and the preview is not compiled into ordinary builds. It reclaims the space occupied by a member only after publishing and verifying that member and receiving a separate confirmation. A confirmed cut is irreversible.

## Build

With the project's Android SDK and NDK setup in place:

```sh
./gradlew -Pkarchiver.bridgeDownloadsLab19=true :app:assembleDebug
```

Install the separate `com.kerneldroid.karchiver.bridgedownloadslab19` debug application next to the normal app. Do not replace your regular installation. Run the app and choose **Downloads ZIP · one file at a time**.

## Try it with disposable data

1. Place a disposable ZIP directly in **Internal storage → Download**. Keep a reference copy elsewhere. Create a separate empty output subfolder on primary storage.
2. In the preview, choose the existing ZIP with Android Files and permit read/write access to that document. If the Downloads shortcut returns an unsupported ID, navigate through **Internal storage → Download** instead. Choosing a ZIP validates it and does not shorten it.
3. Choose the output folder and select **Extract and verify one file**. The preview writes the last member to a uniquely named file, reopens it, and checks its contents. At `VERIFIED`, the original has not been shortened for that member.
4. Close other apps that may change the ZIP, output folder, or files. **Shrink ZIP** (or **Resume interrupted cut** after an interrupted truncation) shows the size change and the verified member it will remove. Confirm only if you want to make that permanent. Repeat for the rest. At `DONE`, the remaining archive is a valid empty ZIP.
5. **Close job** forgets the job record and reconciles any persistable document/folder grants owned by Bridge Lab 19 without touching grants that already existed before the session.

## If a job is interrupted

Return to the same screen without moving the input or outputs, clearing app data, or losing the grants. The process-local UI session survives configuration changes and activity recreation, and pending temporary SAF document-access grants are tracked in an app-private marker and reconciled automatically on the next load.

- `OUTPUT`: resume a matching partial output.
- `VERIFIED`: the output was verified; a new cut still needs confirmation.
- `CUT_INTENT`: finish the cut that already started (including recovery of known trailer slices and interrupted truncation syncs). The archive may not open until that step is resolved.
- If the archive, prior results, or journal no longer match, stop. Do not force a cut or assume that removing the journal restores data. Closing a completed or unfinished job does not undo previous cuts, and partial outputs may remain.

## Limits

- Single-volume flat ZIP with STORE or DEFLATE, 1–128 regular members (in original index order), a maximum 1 GiB for both input and total decoded output and 512 MiB per member. Common ZIP64 metadata and admitted header variants are supported; no encryption, split archives, nested entries, cloud or SD targets.
- Android does not grant an exclusive lock. The preview assumes no other writer. It does not guarantee an immediate return of available blocks or recovery from power loss. There must still be room for the next decoded file and private journal.
- **Check space** in the normal extraction dialog is separate. It is read-only, reserves nothing, and does not grant permission to modify a ZIP.

## Host verification

```sh
python3 tests/downloads-lab/restart.py
python3 tests/downloads-lab/interoperability.py
bash tests/downloads-lab/ui.sh
```
