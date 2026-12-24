# Praktikum 7: Segmentasi Citra

| Keterangan | Isi |
|---|---|
| Mata kuliah | Computer Vision |
| Studi kasus | SIMUTEH (deteksi bercak daun) |
| Nama | Siti Aisah Riski Amanda |
| NIM | 2330521007 |
| SEED | 1007 (4 digit terakhir NIM) |

## Deskripsi

Praktikum ini mempelajari segmentasi, yaitu memisahkan objek dari latar atau membagi citra menjadi wilayah. Metode yang dipelajari adalah ambang (global, Otsu, adaptif), region growing, watershed, dan K-means, lalu dievaluasi untuk segmentasi bercak daun.


## Berkas

- `P07_Segmentasi_2330521007.ipynb`: notebook utama
- `Kode_P07_2330521007.zip`: arsip folder kerja, dibuat oleh sel terakhir
- Laporan praktikum
- `README_P07.md`: dokumen ini

## Kebutuhan

- Python 3 di Google Colab atau Jupyter (dijalankan di Colab dengan OpenCV 5.1.0)
- `opencv-python`, `numpy`, `pandas`, `matplotlib`, `scikit-image`, `scikit-learn`

```bash
pip install opencv-python numpy pandas matplotlib scikit-image scikit-learn
```

## Cara Menjalankan

1. Buka notebook di Google Colab atau Jupyter.
2. Periksa variabel `NAMA` pada sel identitas.
3. Pilih **Runtime > Restart session and run all** (di Jupyter: **Restart Kernel and Run All Cells**).
4. Ambil berkas ZIP yang dibuat oleh sel terakhir.

## Daftar Tugas

| Tugas | Topik | Temuan utama |
|---|---|---|
| A1 | Otsu manual | Hasil manual sama dengan OpenCV (T = 107 pada citra koin). |
| A2 | Ambang pada cahaya tidak merata | IoU: adaptif Gaussian 0,964; adaptif mean 0,821; global 0,221; Otsu 0,170. |
| A3 | Region growing | Toleransi terlalu kecil membuat objek tidak lengkap, terlalu besar membuat wilayah bocor ke latar. |
| A4 | Watershed berpenanda | Menghitung 11 dari 11 objek, sedangkan pelabelan biasa hanya 6. |
| A5 | K-means | Kanal a dan b (Lab) memberi IoU 0,972 pada k=5, tetapi turun menjadi sekitar 0,73 pada k=6. |
| B1 | Evaluasi segmentasi bercak | Membandingkan empat metode dengan mask acuan memakai IoU, Dice, presisi, recall, dan waktu. |

## Metode pada B1

| Metode | Cara kerja singkat |
|---|---|
| Otsu 2 tahap | Memisahkan daun lewat saturasi (S), lalu bercak lewat kecerahan (V). |
| Adaptif Gaussian | Ambang lokal pada kanal V di dalam area daun. |
| K-means ab (k=3) | Mengambil klaster paling kemerahan pada ruang Lab. |
| Ambang HSV cokelat | Memilih piksel dalam rentang warna bercak. |

Sel B1 juga membuat `project/segmentasi.py`, yaitu rangkaian ambang HSV, pembersihan morfologi, dan watershed. Rangkaian ini belum termasuk dalam empat metode yang dievaluasi.

## Data

- A1–A5 memakai `skimage.data.coins()` dan adegan buatan.
- Secara bawaan, foto B1 adalah **foto sintetis** yang dibuat dari SEED (3 kondisi terkendali dan 3 kondisi alami), bukan foto daun asli.

### Memakai foto sendiri

1. Hapus isi `kerja_p07/data/raw` dan `kerja_p07/data/acuan`.
2. Gunakan awalan nama `terkendali_` atau `alami_`, dan sediakan keduanya.
3. Ubah `UNGGAH_FOTO_SENDIRI = True` (Colab), atau salin foto ke `kerja_p07/data/raw`.
4. Buat mask acuan untuk tiap foto dengan nama `data/acuan/<nama_foto>_mask.png`. Foto tanpa mask tidak dievaluasi.

## Hasil B1

| Metode | IoU | Dice | Presisi | Recall | Waktu (ms) |
|---|---|---|---|---|---|
| Adaptif Gaussian (V) | 0,789 | 0,873 | 0,885 | 0,878 | 7,483 |
| Ambang HSV cokelat | 0,777 | 0,873 | 1,000 | 0,777 | 1,800 |
| Otsu 2 tahap (S lalu V) | 0,522 | 0,544 | 0,522 | 0,996 | 3,467 |
| K-means ab (k=3) | 0,001 | 0,003 | 0,001 | 0,343 | 40,483 |

Metode terpilih adalah Adaptif Gaussian karena IoU rata-ratanya tertinggi. Hasilnya berbeda antarkondisi: pada foto terkendali Otsu 2 tahap mencapai 0,997 dan ambang HSV 0,844, sedangkan Adaptif Gaussian 0,750. Pada foto alami Adaptif Gaussian 0,829. Waktu bergantung pada mesin.

## Praproses

B1 memakai `project/praproses.py` bila ada. Berkas ini tidak dibuat oleh notebook P07. Untuk memakai praproses, salin berkas tersebut (misalnya dari `kerja_p06/project/`) ke `kerja_p07/project/`. Tanpa berkas itu, evaluasi berjalan pada citra asli.

## Struktur Keluaran

```
kerja_p07/
├── data/
│   ├── raw/        # foto masukan
│   └── acuan/      # mask acuan
├── project/
│   └── segmentasi.py
└── modul07/
    └── evaluasi_segmentasi.csv
```

## Keterbatasan

- Ambang warna disesuaikan untuk bercak cokelat pada daun hijau, sehingga belum tentu cocok untuk foto nyata.
- Hasil pada foto sintetis tidak menjamin hasil yang sama pada foto lapangan.
