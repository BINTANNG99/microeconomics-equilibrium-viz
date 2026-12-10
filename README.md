# Microeconomic Equilibrium Analysis
Visualisasi keseimbangan pasar menggunakan Python untuk menjelaskan hubungan antara willingness to pay, biaya penjual, kurva permintaan dan penawaran, consumer surplus, producer surplus, serta mekanisme *invisible hand*.

## Status Proyek
> **NEEDS_REVISION**
Notebook telah memuat pembahasan konsep dan enam visualisasi utama, tetapi belum dapat dianggap selesai sepenuhnya karena:
1. Sel pertama berisi teks Markdown, tetapi tersimpan sebagai sel kode. Menjalankan seluruh notebook dari awal (`Run all`) akan menghasilkan `SyntaxError`.
2. Arsiran **Consumer Surplus** pada Grafik 2, Grafik 4, dan Grafik 6 belum berada pada wilayah yang tepat. Consumer surplus seharusnya berada di bawah kurva permintaan dan di atas harga keseimbangan.
3. Pernyataan bahwa ekuilibrium selalu *Pareto efficient* dan total surplus selalu maksimum perlu disertai asumsi pasar kompetitif tanpa kegagalan pasar, seperti eksternalitas, kekuatan pasar, asimetri informasi, atau distorsi kebijakan.
4. Notebook belum menyertakan sumber atau referensi akademik untuk konsep ekonomi yang dijelaskan.
Kode visualisasi dapat menghasilkan grafik karena variabel antar-sel tersedia secara berurutan, tetapi beberapa bagian masih perlu dikoreksi sebelum notebook digunakan sebagai materi ilmiah formal atau portofolio final.

## Cakupan Analisis
Notebook membahas:
- willingness to pay dan kurva permintaan;
- biaya penjual dan kurva penawaran;
- consumer surplus dan producer surplus;
- titik keseimbangan pasar;
- surplus dan shortage pada harga di luar keseimbangan;
- mekanisme penyesuaian harga yang dikaitkan dengan *invisible hand*; dan
- total surplus pada ekuilibrium pasar.
Model linier yang digunakan:
```text
Demand: QD = 60 - 10P
Supply: QS = 10P
```
Titik keseimbangan:
```text
P* = 3
Q* = 30
```

## Struktur Repositori
```text
microeconomics-equilibrium-viz/
├── .gitignore
├── LICENSE
├── README.md
├── requirements.txt
└── micro_econ_analysis.ipynb
```
Folder `.git/` tidak disertakan karena akan dibuat secara otomatis ketika repositori diinisialisasi dengan `git init` atau dibuat langsung melalui GitHub.

## Menjalankan Notebook
### 1. Clone repositori
```bash
git clone <repository-url>
cd microeconomics-equilibrium-viz
```
### 2. Buat virtual environment
```bash
python -m venv .venv
```
Aktifkan environment:
```bash
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate
```
### 3. Instal dependensi
```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```
### 4. Buka notebook
```bash
jupyter notebook micro_econ_analysis.ipynb
```
Sebelum menggunakan `Run all`, ubah sel pertama dari tipe `Code` menjadi `Markdown`.

## Dependensi Utama
- Python 3.10 atau lebih baru
- NumPy
- Matplotlib
- Jupyter Notebook

## Catatan Interpretasi
Hasil efisiensi pada notebook berlaku dalam kerangka pasar kompetitif sederhana. Kesimpulan mengenai maksimalisasi total surplus tidak otomatis berlaku ketika terdapat eksternalitas, barang publik, kekuatan monopoli, asimetri informasi, atau bentuk kegagalan pasar lainnya.

## Rencana Perbaikan
- [ ] Mengubah sel pertama menjadi Markdown.
- [ ] Memperbaiki arsiran consumer surplus.
- [ ] Menambahkan perhitungan numerik CS, PS, dan total surplus.
- [ ] Menambahkan referensi akademik.
- [ ] Menjalankan ulang seluruh sel dari kernel yang bersih.
- [ ] Menghapus sel kosong terakhir dan merapikan penomoran bagian.

## Lisensi
NONE
## Merged experiments

Related experiments from earlier repositories were consolidated here. Each is preserved with its full commit history on its own branch:

- [`merged/economic-modeling-python`](https://github.com/BINTANNG99/microeconomics-equilibrium-viz/tree/merged/economic-modeling-python), formerly `BINTANNG99/economic-modeling-python`
- [`merged/microeconomics-equilibrium-analysis`](https://github.com/BINTANNG99/microeconomics-equilibrium-viz/tree/merged/microeconomics-equilibrium-analysis), formerly `BINTANNG99/microeconomics-equilibrium-analysis`
- [`merged/perfect-competition-simulation`](https://github.com/BINTANNG99/microeconomics-equilibrium-viz/tree/merged/perfect-competition-simulation), formerly `BINTANNG99/perfect-competition-simulation`
