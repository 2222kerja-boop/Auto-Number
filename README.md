# AutoNumber AI Global

Aplikasi Android Kotlin + Jetpack Compose untuk mengelola antrean nomor telepon internasional.

## Nomor internasional
- Mendukung kode panggilan negara secara dinamis melalui Google libphonenumber.
- Masukkan nomor dalam format internasional E.164, contohnya `+628123456789`, `+14155552671`, atau `+447911123456`.
- Awalan internasional `00` juga dinormalisasi menjadi `+`.
- Nomor lokal tanpa kode negara tidak diterima karena negara asalnya tidak dapat ditentukan dengan aman.
- Nomor divalidasi dan ditampilkan dalam format internasional.

## Build
Build melalui GitHub Actions pada workflow `.github/workflows/build-apk.yml` atau buka proyek dengan Android Studio.

Fitur antrean hanya mengelola dan memformat nomor yang diberikan pengguna. Penggunaan layanan pihak ketiga harus mengikuti ketentuan dan proses verifikasi resmi masing-masing layanan.
