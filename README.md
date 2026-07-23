# Economic Modeling and Market Dynamics
**Equilibrium, Surplus, and PPC Analysis with Python**  
*Pemodelan Ekonomi dan Dinamika Pasar: Analisis Ekuilibrium, Surplus, dan PPC dengan Python*

## Project Status
> **FINISHED**
Seluruh fungsi utama dalam notebook telah selesai dibuat dan dapat dijalankan secara berurutan, meliputi perhitungan ekuilibrium, pergeseran permintaan, visualisasi surplus dan defisit pasar, serta pemodelan *Production Possibility Curve* (PPC).

Status `FINISHED` menunjukkan bahwa fungsi inti proyek telah lengkap. Notebook ini masih merupakan draf lengkap sebelum memasuki tahap:
- **FINAL**: dokumentasi, struktur notebook, dan penyajian telah diperiksa untuk terakhir kali; atau
- **PUBLISHED**: proyek telah dipublikasikan secara resmi sebagai materi akademik, edukasi, atau portofolio.

## Project Overview
Proyek ini menggunakan Python untuk memodelkan sejumlah konsep dasar ekonomi mikro secara numerik dan visual. Analisis berfokus pada interaksi permintaan dan penawaran, perubahan titik keseimbangan setelah pergeseran permintaan, kondisi surplus dan defisit, serta biaya peluang konstan melalui PPC.

## Analysis Coverage
Notebook mencakup:
1. verifikasi skedul permintaan menggunakan fungsi linear;
2. visualisasi *consumer surplus* dan *producer surplus*;
3. simulasi pergeseran kurva permintaan;
4. perhitungan harga dan kuantitas keseimbangan baru;
5. visualisasi surplus dan defisit pada tingkat harga tertentu;
6. perhitungan kombinasi output pada keterbatasan waktu; dan
7. visualisasi PPC dengan biaya peluang konstan.

## Economic Models
### Original Demand
```text
QD = 60 - 10P
```
Fungsi tersebut menghasilkan skedul permintaan dari `QD = 60` ketika `P = 0` hingga `QD = 0` ketika `P = 6`.
### Demand Shift and Supply
Setelah terjadi pergeseran permintaan:
```text
QD' = 80 - 10P
QS  = 10P
```
Keseimbangan pasar baru diperoleh ketika:
```text
QD' = QS
80 - 10P = 10P
P* = 4
Q* = 40
```
Pada `P = 6`, jumlah penawaran melebihi jumlah permintaan sehingga terjadi surplus. Pada `P = 2`, jumlah permintaan melebihi jumlah penawaran sehingga terjadi defisit.
### Production Possibility Curve
Model PPC menggunakan asumsi:
```text
Economics reading rate = 50 pages/hour
Sociology reading rate = 40 pages/hour
Total available time   = 10 hours
```
Kombinasi output bergerak dari:
```text
(0 economics pages, 400 sociology pages)
```
hingga:
```text
(500 economics pages, 0 sociology pages)
```
Karena tingkat produktivitas dianggap tetap, PPC berbentuk garis lurus dan menggambarkan biaya peluang konstan.

## Visualizations
Notebook menghasilkan visualisasi berikut:
- kurva permintaan dan penawaran;
- area *consumer surplus* dan *producer surplus*;
- pergeseran permintaan dari `QD` menjadi `QD'`;
- titik keseimbangan pasar baru;
- surplus pada harga di atas keseimbangan;
- defisit pada harga di bawah keseimbangan; dan
- *Production Possibility Curve*.

## Requirements
Proyek menggunakan:
- Python 3.10 atau lebih baru;
- NumPy;
- Pandas;
- Matplotlib; dan
- Jupyter Notebook atau JupyterLab.
Isi `requirements.txt` yang disarankan:
```text
numpy
pandas
matplotlib
notebook
```

## Installation
Clone repositori:
```bash
git clone <repository-url>
cd economic-modeling-python
```
Buat dan aktifkan virtual environment:
```bash
python -m venv .venv
```
Windows:
```bash
.venv\Scripts\activate
```
macOS atau Linux:
```bash
source .venv/bin/activate
```
Instal dependensi:
```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Usage
Jalankan notebook menggunakan:
```bash
jupyter notebook "Economic_Modeling_and_Market_Dynamics_Equilibrium,_Surplus,_and_PPC_Analysis_with_Python.ipynb"
```
Setelah notebook terbuka, gunakan **Restart Kernel and Run All Cells** agar seluruh variabel dan visualisasi dibuat kembali secara berurutan dari kondisi kernel yang bersih.

## Validation
Seluruh delapan sel kode telah diperiksa dan dapat dijalankan secara berurutan tanpa kesalahan runtime menggunakan Python dengan:
- validasi skedul permintaan yang seluruhnya menghasilkan `True`;
- keseimbangan baru pada `P* = 4` dan `Q* = 40`;
- perhitungan surplus dan defisit;
- sebelas kombinasi titik PPC; dan
- seluruh visualisasi berhasil dibuat.

## Interpretation Notes
Model dalam proyek ini bersifat deterministik dan disederhanakan untuk tujuan pembelajaran. Hasilnya bergantung pada asumsi fungsi linear, *ceteris paribus*, produktivitas tetap, dan tidak adanya kegagalan pasar. Oleh sebab itu, model tidak dimaksudkan sebagai estimasi langsung terhadap kondisi pasar nyata.