# Simulasi Keseimbangan Pasar dan Maksimisasi Laba pada Struktur Pasar Persaingan Sempurna

Simulasi Python untuk memvisualisasikan keseimbangan pasar persaingan sempurna pada tingkat industri dan perusahaan.

## Status

**FINISHED: Core Functionality Complete**

Visualisasi permintaan, penawaran, keseimbangan pasar, biaya marjinal (MC), biaya total rata-rata (ATC), dan posisi perusahaan sebagai *price taker* telah tersedia. Notebook masih memerlukan pembersihan akhir sebelum publikasi formal.

## Fitur

- Kurva permintaan dan penawaran industri.
- Perhitungan harga dan kuantitas keseimbangan pasar.
- Perbandingan keseimbangan industri dan perusahaan.
- Visualisasi MC, ATC, AR, dan MR.
- Ilustrasi keputusan output perusahaan dalam persaingan sempurna.

## Struktur Repositori

```text
simulasi-pasar-persaingan-sempurna/
├── .gitignore
├── LICENSE
├── README.md
├── requirements.txt
└── notebooks/
    └── simulasi_ekonomi.ipynb
```

## Instalasi

```bash
python -m venv .venv
```

Aktifkan virtual environment, lalu instal dependensi:

```bash
pip install -r requirements.txt
```

## Menjalankan Notebook

```bash
jupyter notebook notebooks/simulasi_ekonomi.ipynb
```

Jalankan seluruh sel secara berurutan menggunakan **Restart Kernel and Run All Cells**.

## Catatan

Proyek ini menggunakan parameter matematis untuk simulasi dan tidak membaca dataset eksternal. Hasil visualisasi bersifat ilustratif, bukan estimasi kondisi pasar nyata.

Nilai output optimal pada sebagian visualisasi ditetapkan sebagai parameter manual. Sebelum publikasi formal, nilai tersebut sebaiknya diverifikasi kembali menggunakan kondisi `MC = P`.

## Lisensi

Kode tersedia dengan MIT License. Lisensi ini tidak mencakup dataset atau materi pihak ketiga. Lihat [LICENSE](LICENSE).
