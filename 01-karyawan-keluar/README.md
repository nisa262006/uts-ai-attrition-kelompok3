# Prediksi Karyawan Keluar (IBM HR Attrition)

[Buka notebook](attrition.ipynb)

## 1. Masalah Bisnis
HR ingin mendeteksi lebih awal karyawan yang berpotensi resign. Ini klasifikasi biner dengan target `Attrition`. Metrik yang diperhatikan adalah recall kelas Yes.

## 2. Data
1.470 baris, 35 kolom, tanpa missing value dan duplikat. Hanya 237 karyawan (16,1%) yang keluar, jadi data tidak seimbang.

## 3. EDA
- Lembur: 30,5% keluar, tidak lembur: 10,4%.
- Sales Representative paling tinggi: 39,8%.
- Sering dinas: 24,9%, tidak pernah dinas: 8,0%.
- Median yang keluar: umur 32 (vs 36), gaji 3.202 (vs 5.204), masa kerja 3 tahun (vs 6).

![Distribusi Attrition](images/distribusi_attrition.png)

![Lembur](images/keluar_overtime.png)
![Jabatan](images/keluar_jobrole.png)
![Perjalanan dinas](images/keluar_businesstravel.png)
![Status pernikahan](images/keluar_maritalstatus.png)

## 4. Cleaning dan Preprocessing
- Dibuang: `EmployeeCount`, `Over18`, `StandardHours` (konstan) dan `EmployeeNumber` (ID).
- Ordinal encoding untuk `BusinessTravel`, one-hot untuk kategori nominal, scaling untuk angka.
- Split 80/20 dengan `stratify`; preprocessing di-fit hanya pada data latih.

## 5. Model
[diisi Orang 2: Decision Tree, Random Forest, XGBoost]

## 6. Evaluasi
[diisi Orang 2: confusion matrix, accuracy vs recall kelas Yes, precision, F1, 5-fold CV, cek overfitting]

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Decision Tree | | | | |
| Random Forest | | | | |
| XGBoost | | | | |

## 7. Segmentasi K-Means (K=5)
| Segmen | Jumlah | Umur | Gaji bulanan | Masa kerja | Keluar |
|---|---|---|---|---|---|
| Muda bergaji awal | 520 | 28,9 | 3.431 | 3,3 | 26,5% |
| Karier menengah stabil | 387 | 34,3 | 6.578 | 9,9 | 9,0% |
| Senior bergaji menengah-bawah | 318 | 44,9 | 4.708 | 4,6 | 14,2% |
| Veteran loyal bergaji tinggi | 113 | 45,8 | 15.389 | 22,7 | 9,7% |
| Senior bergaji tinggi, relatif baru | 132 | 49,4 | 15.103 | 5,8 | 6,1% |

K=5 dipilih karena setelahnya penurunan inertia mengecil. Silhouette tertinggi ada di K=2, tetapi dua kelompok terlalu kasar untuk tindakan HR.

![Elbow](images/elbow.png)
![Segmen](images/segmen.png)

## 8. Kesimpulan
- Prioritas HR: segmen Muda bergaji awal, dengan jalur karier dan peninjauan kompensasi.
- [diisi Orang 2: model terbaik dan alasannya]
