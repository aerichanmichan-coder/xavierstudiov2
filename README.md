# XavierStudio™

Aplikasi Android (Kotlin + Jetpack Compose), minSdk 21, targetSdk 36.

## Build APK (tanpa workflow bawaan)
1. Buat repo baru di GitHub, upload seluruh isi folder ini.
2. Pakai workflow milikmu sendiri. Proyek ini tidak punya gradlew, jadi jalankan `gradle assembleDebug` dengan Gradle 8.11.1 + JDK 17 (mis. lewat gradle/actions/setup-gradle dengan gradle-version: 8.11.1).
3. APK ada di app/build/outputs/apk/debug/


## Menambah fitur
1. Buat `features/NamaTool.kt` berisi `@Composable fun NamaTool()`.
2. Daftarkan satu baris di `features/Registry.kt` (kategori, judul, minSdk).
