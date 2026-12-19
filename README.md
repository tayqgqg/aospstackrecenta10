
# Stack Recents A10

Modul LSPosed/Vector untuk recents bertumpuk gaya iOS di launcher Android 10 (NexusLauncher / Launcher3 Quickstep).

Port Android 10 oleh **ardyy**.
Berdasarkan [AOSPStackingRecent](https://github.com/C70246247/AOSPStackingRecent) oleh BuildSession (khusus Android 12+).

## Pasang
1. Unduh APK dari tab Actions (artifact `StackRecentsA10-debug`) lalu install.
2. Di Vector/LSPosed aktifkan modul, scope: `com.google.android.apps.nexuslauncher`.
3. Buka aplikasi modul sekali, lalu matikan paksa launcher.

## Beda dengan modul asli
- Tidak memakai kelas yang hanya ada di Android 12+ (PagedOrientationHandler dan sejenisnya).
- Saat kartu ditutup (dismiss), tumpukan dijeda selama animasi.
- Fitur warna handle navigasi tidak ada di Android 10.

## Kredit
- Port Android 10: ardyy
- Ide dan rumus tumpukan asli: BuildSession, https://github.com/C70246247/AOSPStackingRecent
- AOSP dan LSPosed
