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
Tiga model, masing-masing dalam `Pipeline` bersama preprocessing yang sama:
- Decision Tree (`max_depth=4`, `class_weight="balanced"`)
- Random Forest (`n_estimators=300`, `max_depth=6`, `class_weight="balanced"`)
- XGBoost (`n_estimators=100`, `max_depth=2`, `learning_rate=0.05`, `scale_pos_weight`)

## 6. Evaluasi
5-fold cross-validation pada data latih (dasar pemilihan model):

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Decision Tree | 0,745 | 0,332 | 0,547 | 0,410 |
| Random Forest | 0,857 | 0,590 | 0,379 | 0,455 |
| XGBoost | 0,798 | 0,424 | 0,647 | 0,508 |

Data uji (294 karyawan, 47 keluar):

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Decision Tree | 0,714 | 0,277 | 0,489 | 0,354 |
| Random Forest | 0,820 | 0,417 | 0,319 | 0,361 |
| XGBoost | 0,786 | 0,397 | 0,660 | 0,496 |
| Selalu tebak No | 0,840 | 0 | 0 | 0 |

![Confusion matrix](images/confusion_matrix.png)

**Accuracy vs recall:** selalu menebak "No" menghasilkan accuracy 0,840, lebih tinggi dari ketiga model, tetapi tidak menemukan satu pun karyawan yang keluar. XGBoost menemukan 31 dari 47 (recall 0,660). Harganya, ada 47 karyawan yang ditandai berisiko padahal bertahan.

**Overfitting (F1 latih vs uji):** Decision Tree 0,534 vs 0,354; Random Forest 0,839 vs 0,361; XGBoost 0,640 vs 0,496. Selisih XGBoost paling kecil. Sebagai pembanding, pohon tanpa batas kedalaman mendapat 1,000 vs 0,337.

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
- Model terbaik: **XGBoost**, karena recall (0,647) dan F1 (0,508) tertinggi pada 5-fold CV.
- Precision masih sekitar 0,4, jadi hasilnya dipakai untuk mengajak bicara, bukan untuk memberi keputusan atau sanksi.
