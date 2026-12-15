# Hitung Cicilan

Kalkulator cicilan untuk kredit motor, mobil, KPR, dan pinjaman tunai. Isi harga, uang muka, tenor, dan bunga dari penawaran dealer, bank, atau leasing. Hasilnya langsung muncul.

## Fitur

- **Tiga jenis bunga**: flat (leasing, KTA), anuitas (KPR, bank), dan efektif (pokok tetap). Ada tabel perbandingan ketiganya dengan angka yang sama.
- **Bunga flat dikonversi ke bunga efektif**, jadi penawaran leasing bisa dibandingkan langsung dengan penawaran bank.
- **Bunga berjenjang**: bunga fix selama beberapa bulan, lalu floating. Cicilan anuitas dihitung ulang dari sisa pokok saat bunga berubah, seperti cara bank menghitung KPR.
- **Uang muka** dalam persen atau rupiah, plus biaya admin, provisi, dan asuransi yang dibayar di awal.
- **Cek kemampuan bayar**: rasio cicilan terhadap penghasilan (batas aman 30%), plafon pinjaman maksimal, dan harga barang maksimal dengan DP yang sama.
- **Pelunasan dipercepat**: sisa pokok, denda pelunasan, dana yang perlu disiapkan, dan bunga yang dihemat.
- **Tabel angsuran** per bulan atau per tahun, ekspor CSV (bisa dibuka di Excel atau Google Sheets).
- **Salin link** simulasi untuk dibagikan, dan **cetak** atau simpan sebagai PDF lengkap dengan ringkasan input.
- Contoh cepat untuk motor, mobil, KPR, dan pinjaman tunai.
- Input terakhir tersimpan otomatis di browser.

## Rumus

| Jenis | Pokok per bulan | Bunga per bulan |
| --- | --- | --- |
| Flat | pinjaman ÷ tenor | pinjaman × bunga ÷ 12 |
| Anuitas | cicilan − bunga | sisa pinjaman × bunga ÷ 12 |
| Efektif | pinjaman ÷ tenor | sisa pinjaman × bunga ÷ 12 |

Cicilan anuitas: `P × i ÷ (1 − (1 + i)^−n)` dengan `i` bunga per bulan.

## Menjalankan

Cukup buka `index.html` di browser. Tidak perlu build, server, atau koneksi internet selain untuk font.

## Catatan

Hasil ini simulasi. Angka resmi bisa sedikit berbeda karena pembulatan, cara hitung tiap lembaga, asuransi, dan biaya lain. Selalu minta tabel angsuran resmi sebelum tanda tangan. Semua hitungan berjalan di browser, tidak ada data yang dikirim ke mana pun.
