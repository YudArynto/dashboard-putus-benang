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

<!-- Isi dengan angka nyata -->
- Input satu beam: dari **… kali pencatatan → 1 kali**
- Waktu rekap laporan putus benang: **… → otomatis / real-time**
- Data tercatat: **± … beam per bulan**
