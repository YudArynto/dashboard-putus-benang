# Sistem Input & Dashboard Produksi dan Putus Benang

Spreadsheet terintegrasi yang menggantikan pencatatan berulang di beberapa file. Satu form input mengisi satu database, lalu dua dashboard menghitung semuanya secara otomatis.

> Versi portofolio. Nama mesin, supplier, kode produksi, dan seluruh data sudah diganti dengan **304 baris data dummy** (Oktober–November 2026).
> Versi Google Sheets (rumus dan grafik tetap hidup) ada di Google Drive, folder **PORTOFOLIO YUDA (DEMO)**.

## Masalah

Satu beam yang selesai harus dicatat berkali-kali: di laporan produksi, di catatan putus benang, dan di rekap per grup/shift. Akibatnya pekerjaan dobel, angka sering berbeda antarfile, dan analisis penyebab putus benang sulit dilakukan.

## Solusi

**1 transaksi = 1 baris.** Operator atau admin cukup mengisi satu form, dan semua laporan mengambil data dari sumber yang sama.

| Sheet | Isi |
|---|---|
| `INPUT UTAMA` | Form input: tanggal, mesin, IKT, supplier, helai, panjang, 22 jenis penyebab putus, produksi tambur per grup/shift |
| `DATABASE` | Database terintegrasi (59 kolom) |
| `DASHBOARD PUTUS BENANG` | KPI N/10 juta yard terhadap standar per supplier, tren harian, penyebab terbesar, beam terburuk, serta mesin, IKT, dan supplier dengan putus terbanyak |
| `DASHBOARD PRODUKSI` | Total panjang beam, produksi tambur per grup (A/B/C) dan shift (1/2/3), kode produksi dan mesin terbesar, rincian harian |
| `STANDAR` | Standar putus benang per supplier (bisa diubah) |
| `CALC`, `LIST DASHBOARD` | Sheet bantu perhitungan dan daftar filter otomatis |

## Fitur utama

- Filter dinamis berdasarkan rentang tanggal, IKT, mesin, supplier, jenis benang, dan kode produksi.
- Rumus standar industri: **N/10 jt yds = putus × 10.000.000 × 0,9144 ÷ (helai × panjang)**.
- Status otomatis terhadap standar (sesuai atau di atas standar), dihitung dengan bobot yard.
- 20 grafik dan conditional formatting.
- Dropdown input terhubung ke master data, sehingga salah ketik berkurang.

## Teknologi

Google Sheets · rumus lanjutan (`FILTER`, `UNIQUE`, `SORT`, `LET`, `SUMIFS`, `COUNTIFS`, `INDEX/MATCH`) · Data Validation · Conditional Formatting · Charts

## Dampak

Time study admin produksi: sebelum (21–30 September 2026, file lama) vs sesudah (19–31 Oktober 2026, sistem ini).

| Indikator | Sebelum | Sesudah | Perubahan |
|---|---|---|---|
| File input untuk satu proses | 5 file, 23 sheet | 1 file | 1 sumber data |
| Waktu input per beam | ±34,3 menit | ±1,06 menit | **−97%** |
| Laporan harian | ±30 menit | ±2,8 menit | **−91%** |
| Laporan bulanan | ±4 jam | ±8 menit | **−97%** |
| Transaksi tercatat ganda | 95% | 0% | **hilang** |
| Jam kerja admin yang dihemat | | | **±117 jam/bulan** |

- Total putus benang dalam satu bulan kini satu angka dari satu database (sebelumnya berbeda di tiap file).
- Penamaan supplier dan jenis benang seragam lewat dropdown data master.
- Langkah input ke sistem ini masuk ke **instruksi kerja resmi** entry data sectional warping.
