# YogiMoo YM-1 — Temperature Control

Aplikasi web satu halaman untuk memantau suhu dan mengontrol simulasi proses yogurt otomatis serta pemanasan manual. Seluruh HTML, CSS, JavaScript, dan ilustrasi yang ditanamkan ada di `index.html`.

## Menjalankan lokal

Buka `index.html` menggunakan browser modern. Untuk menjalankan sebagai situs, unggah folder ini ke hosting statis atau push ke repository GitHub.

## Push ke GitHub

1. Buat repository baru di GitHub.
2. Upload `index.html` dan `README.md` ke direktori utama (root) repository.
3. Commit dan push ke branch utama, biasanya `main`.
4. Untuk GitHub Pages, buka **Settings → Pages**, pilih **Deploy from a branch**, pilih branch `main` dan folder `/ (root)`, lalu simpan.

## Pengaturan `db` dan `ov`

Pengaturan ini tersedia di web melalui sidebar **Pengaturan → Pengaturan perangkat → Selisih kontrol suhu (otomatis dan manual)**.

- `db` (*deadband bawah*): selisih di bawah target yang membuat pemanas hidup kembali.
- `ov` (*deadband atas*): selisih di atas target yang membuat pemanas mati.

Contoh target 30°C, `db = 2°C`, dan `ov = 2°C`:

- Pemanas hidup kembali ketika suhu turun ke 28°C atau lebih rendah.
- Pemanas mati ketika suhu mencapai 32°C atau lebih tinggi.

Jadi 28°C bukan batas penghentian proses atau timer; 28°C adalah ambang untuk menghidupkan pemanas kembali. Proses manual tetap berjalan sampai hitung mundur mencapai nol.

Nilai bawaan kode ada di objek `S` pada `index.html` (`db:2, ov:2`). Batas slider web didefinisikan di array `SET` (`db` dan `ov`, rentang 0,5–5°C, langkah 0,5°C). Nilai pengaturan web disimpan di `localStorage` browser dengan key `yg_cfg`.

**Catatan penting:** pada versi ini `db` dan `ov` adalah pengaturan bersama; perubahan nilai berlaku untuk mode otomatis maupun manual. Jika ingin toleransi berbeda per mode, perlu ditambahkan parameter terpisah pada aplikasi dan diselaraskan dengan firmware ESP32.

## Simulasi dan perangkat fisik

Secara bawaan `CONFIG.SIMULASI` bernilai `true`, sehingga pembacaan sensor dan perubahan suhu disimulasikan oleh browser. Integrasi perangkat fisik memerlukan firmware ESP32 yang menerapkan endpoint dan logika pengaman yang didokumentasikan di bagian konfigurasi pada `index.html`. Mengubah `SIMULASI` menjadi `false` saja tidak cukup tanpa API dan firmware yang sesuai.

## Penyimpanan

Pengaturan dan riwayat disimpan pada `localStorage` browser. Data tidak otomatis tersinkron antarperangkat atau antarbrowser.
