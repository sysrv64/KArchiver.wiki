# Saving and newer drafts

A save writes a snapshot of the text, encoding, line-ending style, and BOM. If you type another edit before **Save** or **Save as…** finishes, the newer draft stays in the editor. Save again to write it. **Save & close** does not discard newer edits, and moving the cursor alone does not cancel a requested close.

If the editor says the document was saved or reloaded in another window, keep your edits using **Save as…** before reloading. An Android document can be read-only if its provider did not grant write access; save a separate copy to edit it. Whether changes can be saved back into an archive depends on the host KArchiver app and archive format.

## Repeat the regression checks

1. Open a disposable text file, edit it, and use **Save as…**. Make another edit while a slow write is in progress. Verify that the saved document contains the original snapshot and the later change remains unsaved in the editor.
2. Repeat using **Save & close**; the editor should stay open if the latest draft differs.
3. Open the same disposable document in two windows. Save in one, then try to save the stale draft in the other. Confirm it is rejected without discarding the draft, and preserve it under a different name.
4. In a long file, position the caret above the keyboard, then move a selection handle toward the edge. Scroll follows the handle's movement; keeping it stationary is not supported for continuous scrolling.

The standalone JVM tests cover the save lifecycle. The optional Compose/Robolectric suite in `tests/ui` covers the actual editor screen with synthetic storage and simulated viewport changes. These tests do not certify physical keyboards, OEM document providers, process-death recovery, or every archive backend.
