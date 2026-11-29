# Lotus Installer (Android APK)

Versi app Android dari `Lotus_Installer.sh` (Termux). Tidak butuh Termux, Python, atau binary `adb`:
ADB (pairing, connect, shell, install) dijalankan langsung di dalam app lewat libadb-android.

## Build
1. Buka folder ini di Android Studio (Koala atau lebih baru), tunggu Gradle sync.
2. Build > Build APK(s)  (atau `./gradlew assembleDebug` setelah Android Studio membuat gradle wrapper).
3. Hasil: app/build/outputs/apk/debug/app-debug.apk

## Pakai
1. HP dan TV di Wi-Fi yang sama. TV: Developer options > Wireless debugging (hidupkan).
2. Pairing: "Pair with code" di TV, lalu "Cari otomatis" > isi kode 6 digit > Pair. (sekali saja)
3. Connect: "Cari otomatis" > Connect.
4. Pilih APK Lotus dari penyimpanan > "Pasang + jadikan Home".
