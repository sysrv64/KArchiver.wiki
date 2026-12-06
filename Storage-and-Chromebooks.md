# Storage, Tablets & Chromebooks

## Storage Volumes & SAF Fallback
- On Android 11+, internal storage, SD cards, and USB OTG drives use direct native access when **All files access** is granted.
- **Settings -> Storage** manages Storage Access Framework (SAF) fallback grants per removable volume, including forcing SAF per drive or forgetting a grant.
- Extracted directories and newly created archives are automatically scanned via Android `MediaScannerConnection` so they appear immediately in external Files apps.

## Tablets & Large Screens
- On displays `>= 840 dp` wide (landscape tablets, foldables, desktop windows):
  - The navigation drawer docks permanently on the left (`PermanentNavigationDrawer`).
  - **Settings** opens in a two-pane List-Detail layout.
  - The file browser switches to a two-column adaptive card layout in list view and larger adaptive tiles (`144 dp`) in grid view.

## Chromebooks (ChromeOS ARCVM)
- KArchiver declares `android.hardware.touchscreen` and `android.hardware.type.pc` as `required="false"` and supports freeform resizable windows (`resizeableActivity="true"`).
- Incoming `content://` and `/proc/self/fd` path resolution dynamically normalizes **multi-user storage paths**, including ChromeOS ARCVM **`user 10`** (`/storage/emulated/10`, `/mnt/user/10/emulated/10/...`, `/data/media/10/...`).
- When `/mnt/chromeos/MyFiles` is mounted and readable, it appears in the volume picker as **My files (ChromeOS)**.
