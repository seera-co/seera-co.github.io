# Seera.co — Dashboard Analitik & Optimasi Database

Dashboard web interaktif untuk **Final Project Manajemen Basis Data 2026 — Kelompok 7 (3B)**.
Dashboard ini menampilkan hasil **10 query bisnis** dari database PostgreSQL Seera.co (brand fashion muslim) beserta hasil **optimasi query dengan indexing** (EXPLAIN ANALYZE sebelum vs sesudah index).

**Demo:** https://seera-co.github.io

## Fitur

| Halaman | Isi | Interaksi |
|---|---|---|
| **Ringkasan** | KPI omzet, laba kotor, pesanan, pelanggan · tren omzet · platform · status pesanan · produk terlaris | Angka KPI beranimasi, sparkline, insight otomatis |
| **Tren Penjualan** (Q1) | Omzet & pesanan bulanan Jan 2024 – Okt 2026 | Filter tahun, ganti metrik (omzet/pesanan/rata-rata), garis ⇄ batang, rata-rata bergerak 3 bulan, perbandingan antar tahun, heatmap |
| **Produk & Kategori** (Q2, Q3, Q5) | 60 produk, 6 kategori, laba kotor | Product explorer (metrik, Top-N slider, pencarian), bubble chart harga vs volume, klik kategori → filter, tabel bisa diurutkan |
| **Pelanggan & Wilayah** (Q6, Q7) | 10 pelanggan teratas, 15 kota | Podium top-3, rekomendasi loyalitas, kota per pesanan/pelanggan/rasio, treemap pangsa pesanan |
| **Operasional** (Q4, Q8, Q9, Q10) | Platform, status pesanan, ekspedisi, pembayaran | Toggle jumlah ⇄ nominal, grafik kombinasi omzet + pesanan |
| **Optimasi Query** | Benchmark 10 query × 3 skenario (tanpa index, B-tree FK, covering index) | Toggle ms ⇄ %, klik batang/kartu → modal SQL, DDL index & EXPLAIN ANALYZE dengan highlight scan, tombol salin |

Fitur umum: mode gelap/terang (tersimpan), unduh grafik sebagai **PNG**, unduh data **CSV**, mode **layar penuh** per grafik, responsif (HP/tablet), pintasan keyboard `1`–`6` pindah halaman, `T` ganti tema, `Esc` tutup, `←/→` pindah query di modal.

## Teknologi

- HTML + CSS + JavaScript murni (tanpa framework, tanpa build step)
- [Chart.js 4](https://www.chartjs.org/) untuk grafik
- Data: hasil query PostgreSQL 16 (data dummy generatedata.com, 50.000 pesanan) disimpan langsung di dalam `index.html`

## Struktur

```
index.html   # seluruh dashboard dalam satu file (tampilan, data hasil query, dan logika)
```

## Menjalankan

Buka `index.html` langsung di browser (butuh internet untuk memuat Chart.js & font).
