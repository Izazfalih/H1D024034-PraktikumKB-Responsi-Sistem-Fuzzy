# Sistem Fuzzy – Kelayakan Kredit

Sistem penilaian kelayakan kredit berbasis **Fuzzy Logic Mamdani** yang diimplementasikan sebagai web statis murni (HTML + CSS + JavaScript).

---

## Cara Menjalankan

Cukup buka file di browser:
```
open fuzzy_kredit.html
```
Tidak perlu instalasi, server, atau koneksi internet (kecuali fitur Lihat Grafik MF).

---

## Variabel Input

| Variabel | Rentang | Himpunan Fuzzy |
|----------|---------|----------------|
| Pendapatan Bulanan | 0 – 20 juta Rp | Rendah, Sedang, Tinggi |
| Jumlah Tanggungan | 0 – 8 orang | Sedikit, Sedang, Banyak |
| Skor Riwayat Kredit | 0 – 100 | Buruk, Cukup, Baik |
| Rasio Utang/Pendapatan | 0.00 – 1.00 | Kecil, Sedang, Besar |

## Variabel Output

| Variabel | Rentang | Himpunan Fuzzy |
|----------|---------|----------------|
| Kelayakan Kredit | 0 – 100 | Tidak Layak, Perlu Pertimbangan, Layak |

---

## Fungsi Keanggotaan

Menggunakan kombinasi **trimf** (segitiga) dan **trapmf** (trapesium), diimplementasikan manual di JavaScript setara dengan `skfuzzy.trimf` / `skfuzzy.trapmf`.

---

## Rule Base (14 Rules)

**LAYAK (4 rules)**
- Pendapatan Tinggi AND Riwayat Baik AND Rasio Kecil → Layak
- Pendapatan Tinggi AND Riwayat Baik AND Tanggungan Sedikit → Layak
- Pendapatan Sedang AND Riwayat Baik AND Rasio Kecil AND Tanggungan Sedikit → Layak
- Pendapatan Tinggi AND Riwayat Cukup AND Rasio Kecil → Layak

**PERLU PERTIMBANGAN (5 rules)**
- Pendapatan Sedang AND Riwayat Cukup → Pertimbangan
- Pendapatan Tinggi AND Riwayat Cukup AND Rasio Sedang → Pertimbangan
- Pendapatan Sedang AND Riwayat Baik AND Rasio Sedang → Pertimbangan
- Pendapatan Rendah AND Riwayat Baik AND Rasio Kecil → Pertimbangan
- Pendapatan Tinggi AND Riwayat Buruk AND Rasio Kecil → Pertimbangan

**TIDAK LAYAK (5 rules)**
- Pendapatan Rendah AND Riwayat Buruk → Tidak Layak
- Rasio Besar AND Riwayat Buruk → Tidak Layak
- Tanggungan Banyak AND Pendapatan Rendah → Tidak Layak
- Pendapatan Rendah AND Rasio Besar → Tidak Layak
- Riwayat Buruk AND Rasio Besar → Tidak Layak

---

## Defuzzifikasi

Metode **Weighted Average of Centroids** dengan titik pusat:

| Kategori | Centroid |
|----------|----------|
| Tidak Layak | 20 |
| Perlu Pertimbangan | 50 |
| Layak | 80 |

```
skor = Σ(firing[k] × centroid[k]) / Σ(firing[k])
```

## Interpretasi Skor

| Skor | Hasil |
|------|-------|
| ≥ 65 | ✅ LAYAK |
| 40 – 64 | ⚠️ PERLU PERTIMBANGAN |
| < 40 | ❌ TIDAK LAYAK |

---

## Dependensi

- **Chart.js 4.4.1** (CDN) — untuk popup grafik fungsi keanggotaan
- **Google Fonts** (CDN) — Space Mono, DM Sans

Fitur hitung utama berjalan sepenuhnya offline.
