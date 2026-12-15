# Dataset Card

## 1. Informasi Dataset

- **Nama Dataset:** Online Shoppers Purchasing Intention Dataset
- **Sumber:** UCI Machine Learning Repository
- **Jumlah Data:** 12.330 baris
- **Jumlah Fitur:** 17 fitur prediktor
- **Target:** Revenue
- **Jenis Data:** Data pengunjung situs e-commerce
- **Format:** CSV

## 2. Deskripsi Dataset

Dataset berisi informasi aktivitas pengunjung selama mengakses situs e-commerce. Dataset digunakan untuk memprediksi apakah pengunjung akan melakukan pembelian atau tidak berdasarkan aktivitas browsing mereka.

## 3. Variabel Target

- `Revenue = True`: Pengunjung melakukan pembelian.
- `Revenue = False`: Pengunjung tidak melakukan pembelian.

## 4. Sumber dan Cara Mengunduh

Dataset dapat diperoleh melalui UCI Machine Learning Repository:

https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset

File yang digunakan dalam penelitian ini adalah `online_shoppers_intention.csv`.

## 5. Lisensi

Dataset ini menggunakan lisensi Creative Commons Attribution 4.0 International (CC BY 4.0).

Dataset dapat digunakan, dibagikan, dan diadaptasi dengan tetap memberikan atribusi kepada pembuat dataset.

**Sitasi dataset:**

Sakar, C., & Kastro, Y. (2018). Online Shoppers Purchasing Intention Dataset. UCI Machine Learning Repository. https://doi.org/10.24432/C5F88Q

Sumber lisensi:
https://creativecommons.org/licenses/by/4.0/

## 6. Penggunaan dalam Penelitian

Dataset digunakan untuk:
1. Exploratory Data Analysis (EDA).
2. Preprocessing data.
3. Penerapan algoritma Machine Learning.
4. Evaluasi model.
5. Replikasi eksperimen penelitian terdahulu.

## 7. Struktur Data

Dataset terdiri dari 18 kolom, yaitu 17 fitur prediktor dan 1 variabel target (`Revenue`).

## 8. Catatan

File dataset asli disimpan pada folder `dataset/` di repository utama. Folder `data/` ini berisi dokumentasi dataset.

## 9. Indeks Data dan Verifikasi

**Nama file:** `online_shoppers_intention.csv`

**Lokasi:** `dataset/online_shoppers_intention.csv`

**Algoritma hash:** SHA-256

**Hash:**
```text
B3055EE355F59134D851D32641183CB4A8B45DEF7124D2F50442A042F358E0D9
```

Hash digunakan untuk memverifikasi integritas file dataset agar perubahan pada file dapat diketahui.

**Pembagian Data:**
- Training: 80% (9.864 baris).
- Testing: 20% (2.466 baris).
- Random State: 42.
- Stratifikasi: Menggunakan variabel target `Revenue`.

Pembagian data dilakukan menggunakan fungsi `train_test_split` dari Scikit-learn.

**Distribusi data target:**

| Revenue | Jumlah |
|---|---:|
| False | 10.422 |
| True | 1.908 |
| Total | 12.330 |