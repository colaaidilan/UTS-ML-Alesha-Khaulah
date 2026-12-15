# Analisis Perbandingan Algoritma Machine Learning untuk Prediksi Keputusan Pembelian Pengunjung pada Online Shopping

## 1. Deskripsi Proyek

Proyek ini bertujuan untuk menganalisis dan membandingkan performa beberapa algoritma Machine Learning dalam memprediksi keputusan pembelian pengunjung pada situs e-commerce menggunakan Online Shoppers Purchasing Intention Dataset.

Penelitian ini menerapkan beberapa algoritma klasifikasi dan melakukan evaluasi performa model berdasarkan sejumlah metrik untuk mengetahui algoritma yang memberikan hasil terbaik.

## 2. Dataset

Dataset yang digunakan adalah **Online Shoppers Purchasing Intention Dataset** dari UCI Machine Learning Repository.

Informasi dataset:
- Jumlah data: 12.330 baris.
- Jumlah kolom: 18.
- Jumlah fitur prediktor: 17.
- Variabel target: `Revenue`.
- Format file: CSV.

Variabel target:
- `True`: Pengunjung melakukan pembelian.
- `False`: Pengunjung tidak melakukan pembelian.

Sumber dataset:
https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset

Dokumentasi dataset dapat dilihat pada folder `data/README.md`.

## 3. Algoritma Machine Learning

Algoritma yang digunakan dalam eksperimen utama:
1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Support Vector Machine (SVM)

Selain eksperimen utama, dilakukan replikasi eksperimen penelitian terdahulu menggunakan algoritma Random Forest dan SVM.

## 4. Tahapan Penelitian

Tahapan yang dilakukan dalam proyek ini meliputi:

1. Pengumpulan dan pemahaman dataset.
2. Exploratory Data Analysis (EDA).
3. Preprocessing data.
4. Implementasi algoritma Machine Learning.
5. Evaluasi performa model.
6. Cross Validation.
7. Confidence Interval.
8. Uji statistik perbandingan model.
9. Replikasi eksperimen penelitian terdahulu.
10. Analisis dan pembahasan hasil.

## 5. Hasil Eksperimen Utama

Hasil evaluasi menggunakan Cross Validation:

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 85,14% | 51,74% | 75,51% | 61,38% |
| Decision Tree | 86,08% | 55,57% | 55,12% | 55,31% |
| Random Forest | 89,18% | 63,32% | 73,27% | 67,91% |
| SVM | 86,82% | 55,78% | 75,91% | 64,30% |

Berdasarkan hasil evaluasi, Random Forest memperoleh F1-Score tertinggi sebesar 67,91%.

## 6. Replikasi Penelitian Terdahulu

Replikasi dilakukan dengan menggunakan algoritma Random Forest dan Support Vector Machine (SVM).

Referensi penelitian:
Alamsyah, R., & Wahyuni, S. (2024). Using Random Forest and Support Vector Machine Algorithms to Predict Online Shopper Purchase Intention from E-Commerce Session Data. International Journal for Applied Information Management, 4(2), 84–96.

DOI: https://doi.org/10.47738/ijaim.v4i2.81

Hasil yang disajikan pada tabel merupakan hasil eksperimen ulang yang dilakukan dalam proyek ini, sehingga dapat berbeda dari hasil penelitian asli.

Hasil evaluasi pada data testing:

| Metrik | Random Forest | SVM |
|---|---:|---:|
| Accuracy | 89,54% | 87,55% |
| Precision | 75,08% | 74,30% |
| Recall | 55,72% | 38,69% |
| F1-Score | 63,97% | 50,88% |
| ROC-AUC | 92,42% | 84,42% |

Berdasarkan hasil tersebut, Random Forest memperoleh performa lebih baik dibandingkan SVM pada seluruh metrik evaluasi.

## 7. Struktur Repository

```text
UTS-Online-Shoppers/
├── data/
│   └── README.md
├── dataset/
│   └── online_shoppers_intention.csv
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_model.ipynb
│   ├── 03_analisis.ipynb
│   └── 04_replikasi_paper.ipynb
├── hasil/
│   ├── hasil_evaluasi_awal.csv
│   ├── hasil_cross_validation.csv
│   ├── hasil_paired_test.csv
│   ├── skor_f1_per_fold.csv
│   └── hasil_replikasi_paper.csv
├── README.md
├── AI-USAGE.md
└── requirements.txt
```

## 8. Cara Menjalankan Proyek

1. Clone repository:

```bash
git clone https://github.com/colaaidilan UTS-ML-Alesha-Khaulah.git
```

2. Masuk ke folder proyek:

```bash
cd UTS-ML-Alesha-Khaulah
```

3. Install library yang dibutuhkan:

```bash
py -m pip install -r requirements.txt
```

4. Jalankan Jupyter Notebook:

```bash
py -m jupyter notebook
```

5. Buka folder `notebooks/` dan jalankan notebook sesuai urutan:

- `01_eda.ipynb`
- `02_model.ipynb`
- `03_analisis.ipynb`
- `04_replikasi_paper.ipynb`

Pastikan file dataset tersedia di folder `dataset/`.

## 9. Dokumentasi Penggunaan AI

Dokumentasi penggunaan AI selama pengerjaan proyek dapat dilihat pada file `AI-USAGE.md`.

## 10. Pembagian Tugas Kelompok

| No. | Nama Anggota | NIM | Pembagian Tugas |
|---|---|---|---|
| 1 | Alesha Ezzahtanissa | 251552010006 | Menyusun laporan penelitian berdasarkan hasil pengolahan data, implementasi model, dan analisis evaluasi. |
| 2 | Khaulah Aidilan Affah | 251552010013 | Melakukan pengolahan dan analisis dataset, implementasi model Machine Learning, evaluasi performa, uji statistik, dan dokumentasi hasil penelitian. |

## 11. Kesimpulan

Berdasarkan hasil eksperimen, Random Forest memperoleh performa terbaik dibandingkan algoritma lainnya berdasarkan nilai F1-Score pada eksperimen utama.

Pada eksperimen replikasi, Random Forest juga menunjukkan performa lebih baik dibandingkan SVM. Hasil ini menunjukkan bahwa Random Forest menjadi algoritma dengan performa terbaik dalam eksperimen yang dilakukan pada dataset Online Shoppers Purchasing Intention.