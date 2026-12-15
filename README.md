# Catatan Driver

Web app ringan untuk driver online, ojol, dan kurir (Lalamove, Gojek, Grab, Maxim, dan lainnya) buat mencatat order dan menghitung **penghasilan bersih** harian, mingguan, dan bulanan.

Tanpa akun, tanpa server, tanpa iklan. Semua data disimpan di browser HP kamu.

## Fitur

- Catat pendapatan kotor, jumlah order, bensin, tol/parkir, dan biaya lain
- Hitung pendapatan bersih otomatis (hari ini, 7 hari terakhir, bulan ini)
- Riwayat per hari
- Tanggal shift otomatis: kalau dibuka sebelum jam 09:00, dihitung shift malam sebelumnya (cocok untuk driver malam)
- Ekspor CSV, backup dan pulihkan JSON
- Tampilan gelap/terang mengikuti pengaturan HP

## Cara pakai

1. Buka halaman web-nya (lihat bagian GitHub Pages di bawah)
2. Di browser HP, pilih **Tambahkan ke layar utama** supaya terasa seperti aplikasi
3. Isi catatan setiap selesai narik atau di akhir shift

## Jalankan sendiri

Tidak perlu build. Cukup buka `index.html` di browser.

## Aktifkan GitHub Pages

1. Buka **Settings > Pages** di repo ini
2. Source: **Deploy from a branch**, branch `main`, folder `/ (root)`
3. Simpan, lalu tunggu satu sampai dua menit. Alamatnya biasanya `https://<username>.github.io/catatan-driver/`

## Ide pengembangan

- [ ] Target pendapatan harian dan progress bar
- [ ] Kalkulator layak-tidaknya sebuah order (jarak, tarif, biaya BBM)
- [ ] Pengingat servis dan ganti oli berdasarkan odometer
- [ ] Grafik penghasilan mingguan
- [ ] Catatan titik ramai order, SPBU, dan bengkel langganan
- [ ] PWA supaya bisa dipakai offline penuh

Saran dan kontribusi dari sesama driver sangat diterima, silakan buka Issue atau Pull Request.

## Lisensi

MIT
