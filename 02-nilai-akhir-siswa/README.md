# Prediksi Nilai Akhir Siswa (Student Performance)

## 1. Masalah Bisnis
Sekolah ingin mendeteksi sejak awal semester siswa yang berisiko mendapat nilai akhir rendah, supaya bisa diberi bimbingan tambahan. Target: `G3` (skala 0 sampai 20).

## 2. Data
File `student-por.csv`, 649 baris dan 33 kolom: https://huggingface.co/datasets/scikit-learn/student-alcohol-consumption/resolve/main/student-por.csv

## 3. EDA
[isi temuan dan grafik]

## 4. Cleaning dan Preprocessing
- [encoding untuk kolom yes/no dan kategori]
- [keputusan untuk siswa dengan G3 = 0 dan alasannya]

## 5. Model
- [dua skenario: dengan dan tanpa G1 dan G2; mana yang realistis di awal semester]
- [versi klasifikasi "lulus" (G3 minimal 10)]

## 6. Evaluasi
[MAE, RMSE, 5-fold CV untuk regresi; perbandingan dengan evaluasi klasifikasi]

## 7. Segmentasi K-Means
Fitur: `studytime`, `absences`, `goout`, `Walc`.
[elbow, profil, dan nama segmen]

## 8. Kesimpulan
[isi]
