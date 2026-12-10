# Storage, Tablets, Android Desktop (Googlebook OS / HSUM) & Chromebooks

## Storage Volumes & SAF Fallback
- On Android 11+, internal storage, SD cards, and USB OTG drives use direct native access when **All files access** is granted.
- **Settings -> Storage** manages Storage Access Framework (SAF) fallback grants per removable volume, including forcing SAF per drive or forgetting a grant.
- Extracted directories and newly created archives are automatically scanned via Android `MediaScannerConnection` so they appear immediately in external Files apps.

## Tablets & Large Screens
- On displays `>= 840 dp` wide (landscape tablets, foldables, desktop windows):
  - The navigation drawer docks permanently on the left (`PermanentNavigationDrawer`).
  - **Settings** opens in a two-pane List-Detail layout.
  - The file browser switches to a two-column adaptive card layout in list view and larger adaptive tiles (`144 dp`) in grid view.

## Android Desktop & Googlebook OS (HSUM)
- KArchiver declares `android.hardware.type.pc` and `android.hardware.touchscreen` as `required="false"`, supports freeform resizable windows (`resizeableActivity="true"`), and detects native Android Desktop PC form factors (`PackageManager.FEATURE_PC` / `android.hardware.type.pc` via `isDesktopPcDevice`).
- **Headless System User Mode (HSUM)** is supported across Googlebook OS (Aluminium OS), Android 17 Desktop, and multi-user Android devices where `user 0` is headless and interactive sessions run as `user 10` (or higher):
  - KArchiver never hardcodes `/storage/emulated/0`; primary storage is resolved dynamically for the active user.
  - `IncomingUriResolver` normalizes multi-user paths from `content://` and `/proc/self/fd` across `/storage/emulated/<userId>`, `/mnt/user/<userId>/emulated/<userId>`, `/mnt/pass_through/<userId>/emulated/<userId>`, `/mnt/installer/<userId>/emulated/<userId>`, `/mnt/runtime/(write|read|default)/emulated/<userId>`, and `/data/media/<userId>`.
  - Protected-path checks (`DirectoryAccessDiagnostics`, `RootEngine`, `PrivilegedFSService`) handle arbitrary `<userId>` paths rather than assuming `user 0`.
- For elevated access on Googlebook OS / HSUM, see [[Shizuku-and-Root]] (Nightzuku HSUM support and Magisk v31.1+ pre-grant root).

## Legacy Chromebooks (ChromeOS ARCVM)
- Detects ChromeOS ARCVM / ARC++ containers via `org.chromium.arc` and `org.chromium.arc.device_management` (`isChromeOsArcvm`).
- Normalizes ChromeOS ARCVM `user 10` storage paths automatically.
- When `/mnt/chromeos/MyFiles` is mounted and readable, it appears in the volume picker as **My files (ChromeOS)**.
