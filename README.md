# Penjualan Harian — APK Android

Aplikasi pencatatan penjualan harian berbasis HTML yang dibungkus menjadi aplikasi Android dengan Capacitor.

## Fitur
- Pencatatan jumlah terjual untuk Wonton, Mie jebew jomblo, Mie jebew pangsit, Piscok, dan Esteh.
- Rekap pemasukan per hari, riwayat, dan total seluruh hari.
- Data disimpan lokal di perangkat melalui LocalStorage; tidak otomatis tersinkron ke perangkat lain.
- **Simpan cadangan** mengekspor data menjadi file JSON.
- **Pulihkan data** mengimpor file JSON cadangan. Pemulihan mengganti data yang sedang ada, setelah konfirmasi.

## Build APK melalui GitHub Actions
1. Buka tab **Actions** pada repository.
2. Pilih workflow **Build APK**. Workflow juga berjalan otomatis setiap ada push ke `main`.
3. Tunggu sampai workflow selesai.
4. Buka run yang berhasil, lalu unduh artifact **penjualan-harian-apk**.
5. Ekstrak ZIP artifact dan pasang `app-debug.apk` di Android.

## Catatan data
Data transaksi tidak disimpan di GitHub dan tidak ikut tertanam di APK. Sebelum menghapus aplikasi, membersihkan data aplikasi, atau berpindah HP, gunakan **Simpan cadangan** dan simpan file JSON di lokasi aman. Setelah memasang aplikasi kembali, gunakan **Pulihkan data**.

Package ID: `com.warung.penjualanharian`
