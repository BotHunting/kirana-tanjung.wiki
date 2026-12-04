# Natala Studio (`kirana-tanjung`)

Dokumentasi ringkas proyek **Natala Studio** di bawah **CV. Kirana Tanjung Pelakar** (Kabupaten Gresik, Jawa Timur).

## Layanan & Divisi
- **IT & Web**
- **Percetakan**
- **Konveksi & Boutique**
- **Fashion Ready**
- **Biro Jasa & Surat**

## Arsitektur Sistem
- **CMS / Database:** Google Sheets (`Orders`, `Biro jasa`, `Surat`, `Pengaturan`, `Boutique`, dll.) terhubung dengan endpoint Google Apps Script / web serta aplikasi mobile Flutter di `flutter/`.
- **Batasan Direktori Mobile:** Perubahan spesifik aplikasi Flutter dikelola di dalam folder `flutter/` (`pubspec.yaml`, `pubspec.lock`, `flutter/lib/`, dan konfigurasi di dalamnya).

## Fitur Utama Aplikasi Flutter
- **Beranda Gaya Marketplace:** Pencarian ringkas, promo banner berdasarkan `siteConfig` (`Pengaturan`), *chip* kategori & *sort*, *grid* 2 kolom dengan *badge* diskon (`-n%`), status `Tersedia`/`Habis`, harga coret & final, serta *bottom sheet* detail produk.
- **Katalog & Lacak Berkas:** Dukungan katalog **Surat** dan **Fashion** di beranda, biro jasa, dan dashboard admin, serta pelacakan berkas **Biro Jasa** (`Diterima → Diproses → Selesai`).
- **Dashboard & Tata Kelola Order:**
  - Tombol **Dashboard** di `AppBar` berbasis peran, *KPI strip* ringkas (`Orders`, `Omzet`, `Selesai`, `Katalog`), tombol **+ Tambah**, dan *TabBar* yang dirapikan (`ClipRRect`, *divider* bersih, *padding* konsisten, label `Order`).
  - Filter status (`SEMUA`, `BARU`, `DIPROSES`, `SELESAI`, `DIBATALKAN`), filter divisi, pencarian, ubah status, edit/hapus, tautan WhatsApp, serta cetak/bagikan **kwitansi PDF lokal** (`pdf` + `printing`).

## Toolchain Build & Dependensi (`v1.2.3`)
- **Rantai Build Android:** **JDK 27 + Gradle 9.9.3 + AGP 9.3.1 + Built-in Kotlin**.
- **Dependensi & Kompatibilitas:**
  - Seluruh paket *direct* & *dev* telah diperbarui tanpa paket *discontinued* (`flutter_markdown_plus 1.0.12`, `intl 0.20.3`, `google_fonts 9.0.0`, `cached_network_image 4.1.1`, `csv 8.0.0`, `fl_chart 1.3.2`, `material_ui ^1.12.0`, `flutter_lints 6.0.0`, `flutter_launcher_icons 0.14.4`).
  - Paket transitif/override (`equatable 3.0.0`, `qr 4.0.1`, `cross_file 0.4.0`, `material_color_utilities 0.13.1`, `cli_util 0.6.2`, `test_api 0.7.15`) selaras dengan *patch* pada `barcode` dan *plugin* `file_picker` di *Pub cache*.

## Artefak Rilis APK `v1.2.3`
Lokasi keluaran: `flutter\build\app\outputs\flutter-apk\`
- `Natala-Studio-Kentang-v1.2.3.apk` (`armeabi-v7a` — 18,7 MB)
- `Natala-Studio-Medium-v1.2.3.apk` (`arm64-v8a` — 20,6 MB)
- `Natala-Studio-Super-Universal-v1.2.3.apk` (`universal` — 59,3 MB)

## Catatan Operasional
- *Patch* kompatibilitas `qr 4.0.1` dan `cross_file 0.4.0` berada di *Pub cache* lokal dan perlu diperiksa/diterapkan ulang bila *Pub cache* dibersihkan atau *plugin* induknya diperbarui.
- Pastikan *endpoint* tulis data `Orders` pada backend aktif saat melakukan pencatatan atau perubahan pesanan dari aplikasi.