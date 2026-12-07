# D-GROOVE Control APK (GitHub Actions Builder)

Proyek Capacitor untuk mengompilasi aplikasi remote control **D-GROOVE LIVE PRO MAX** menjadi file `.apk` Android secara otomatis via GitHub Actions.

## Cara Build di GitHub
1. Ekstrak seluruh isi folder `D-GROOVE-ANDROID` dan unggah ke repositori GitHub Anda (pastikan folder tersembunyi `.github/workflows/build-apk.yml` ikut terunggah).
2. Buka tab **Actions** pada repositori GitHub Anda.
3. Tunggu workflow **Build D-GROOVE Control APK** selesai berjalan (±2–4 menit).
4. Buka hasil run tersebut, lalu unduh **D-GROOVE-Control-APK** pada bagian **Artifacts** untuk mendapatkan file `app-debug.apk`.
