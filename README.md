# Klasifikasi Performa Akademik Mahasiswa Menggunakan Naïve Bayes

## Deskripsi Project

Project ini merupakan implementasi algoritma **Naïve Bayes** untuk mengklasifikasikan ketepatan waktu kelulusan mahasiswa Universitas Perjuangan Tasikmalaya. Research ini dikembangkan sebagai bagian dari skripsi berjudul:

**"Klasifikasi Performa Akademik Mahasiswa Universitas Perjuangan Tasikmalaya Menggunakan Algoritma Naïve Bayes"**

Dataset yang digunakan berisi informasi akademik mahasiswa dari berbagai program studi di Universitas Perjuangan Tasikmalaya.

## Tujuan Penelitian

Tujuan penelitian ini adalah untuk:

1. Mengembangkan model klasifikasi yang dapat memprediksi ketepatan waktu kelulusan mahasiswa.
2. Mengidentifikasi faktor-faktor akademik yang paling berpengaruh terhadap ketepatan waktu kelulusan.
3. Membandingkan performa model pada berbagai kombinasi fitur untuk menemukan model terbaik.
4. Memahami pola akademik mahasiswa yang lulus tepat waktu versus terlambat.

## Dataset

- **Nama File**: `data/dataset_skripsi.xlsx`
- **Jumlah Data**: 1.473 mahasiswa (setelah cleaning)
- **Pembagian Data**: 
  - Training: 1.175 data (79.80%)
  - Testing: 298 data (20.20%)
- **Sumber**: Data akademik Universitas Perjuangan Tasikmalaya

### Catatan Privasi Data

Dataset asli memuat kolom identitas mahasiswa seperti NIM dan nama, namun:
- Kolom identitas **tidak digunakan sebagai fitur** dalam model.
- Kolom identitas **tidak ditampilkan pada output notebook**.
- Jika data pribadi perlu diakses, repository dapat dijadikan private.

## Variabel Penelitian

### Fitur (Input)

Variabel independen yang digunakan dalam penelitian:

1. **Gender** (L/P)
2. **Organisasi** (Aktif/Tidak Aktif)
3. **Sertifikasi TOEFL** (1X, 2X, 3X)
4. **Cuti** (Yes/No)
5. **Kategori IPK** (Dengan Pujian, Memuaskan, Sangat Memuaskan)
6. **Sertifikasi Seni Budaya** (Cukup, Baik, Baik Sekali)

### Target (Output)

Variabel dependen (label klasifikasi):

- **TEPAT**: Mahasiswa lulus tepat waktu
- **TERLAMBAT**: Mahasiswa lulus terlambat

## Algoritma

### Model yang Digunakan

**Naïve Bayes kategorikal** dengan perhitungan prior, likelihood, dan posterior yang mengikuti Excel acuan.

Alasan pemilihan algoritma:
- Semua fitur bersifat kategorikal.
- Naïve Bayes cocok untuk klasifikasi data kategorikal.
- Model ini mudah diinterpretasi karena setiap probabilitas dapat dilacak dari tabel frekuensi.
- Performa baik pada dataset dengan ukuran moderate.

### Metrik Evaluasi

Model dievaluasi menggunakan metrik berikut:

- **Accuracy**: Proporsi prediksi yang benar dari total prediksi.
- **Precision**: Proporsi prediksi positif (TEPAT) yang benar.
- **Recall**: Proporsi data positif (TEPAT) yang berhasil diidentifikasi.
- **F1-Score**: Harmonic mean dari precision dan recall.
- **Confusion Matrix**: Visualisasi prediksi benar dan salah per kelas.

## Struktur Folder

```
klasifikasi-adel-skripsi/
├── README.md                          # Dokumentasi project (file ini)
├── CLAUDE.md                          # Instruksi revisi project
├── naive_bayes.ipynb                  # Notebook utama dengan analisis lengkap
├── data/
│   └── dataset_skripsi.xlsx           # Dataset akademik mahasiswa
├── hasil_excel/
│   ├── hasil_metrics.xlsx             # Tabel hasil evaluasi X1-X4
│   ├── hasil_encoding.xlsx            # Data hasil label encoding dan mapping kategori
│   ├── probabilitas_prior.xlsx        # Probabilitas prior kelulusan
│   ├── probabilitas_likelihood_X1.xlsx # Probabilitas likelihood fitur X1
│   ├── probabilitas_posterior_X1.xlsx # Probabilitas posterior data testing X1
│   ├── contoh_posterior.xlsx          # Contoh posterior 1 data uji
│   ├── X1_pengaruh.xlsx               # Analisis pengaruh fitur X1
│   ├── X2_pengaruh.xlsx               # Analisis pengaruh fitur X2
│   ├── X3_pengaruh.xlsx               # Analisis pengaruh fitur X3
│   └── X4_pengaruh.xlsx               # Analisis pengaruh fitur X4
├── cf_ke_1.png                        # Confusion matrix X1
├── cf_ke_2.png                        # Confusion matrix X2
├── cf_ke_3.png                        # Confusion matrix X3
├── cf_ke_4.png                        # Confusion matrix X4
├── cf_gabungan.png                    # Gabungan confusion matrix X1-X4
├── encoding.png                       # Preview hasil label encoding
├── distribusi_target.png              # Grafik distribusi target kelulusan
├── distribusi_variabel.png            # Grafik distribusi variabel berdasarkan kelulusan
├── distribusi.png                     # Visualisasi perbandingan metrik
└── variabel.png                       # Visualisasi distribusi variabel
```

## Cara Menjalankan Notebook

### Prasyarat

Pastikan Anda memiliki lingkungan Python dengan library berikut:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter openpyxl
```

### Langkah-langkah Eksekusi

1. **Clone atau buka repository**:
   ```bash
   cd klasifikasi-adel-skripsi
   ```

2. **Jalankan Jupyter Notebook**:
   ```bash
   jupyter notebook naive_bayes.ipynb
   ```

3. **Eksekusi notebook dari atas ke bawah**:
   - Tekan `Shift + Enter` untuk menjalankan setiap cell secara berurutan.
   - Atau gunakan menu `Cell > Run All`.

4. **Output yang dihasilkan**:
   - Tabel-tabel hasil evaluasi akan ditampilkan di notebook.
   - File Excel akan disimpan di folder `hasil_excel/`.
   - Grafik visualisasi akan disimpan sebagai file PNG.

### Keterangan Notebook

Notebook `naive_bayes.ipynb` terdiri dari 14 section utama:

1. **Import Library** – Mengimpor semua library yang digunakan.
2. **Load Dataset** – Membaca data dari file Excel.
3. **Cek Jumlah Data Awal** – Verifikasi jumlah dan completeness data.
4. **Cleaning Data** – Proses pembersihan dan validasi data.
5. **Cek Jumlah Data Setelah Cleaning** – Verifikasi hasil cleaning.
6. **Seleksi Fitur** – Mendefinisikan 4 skenario kombinasi fitur (X1-X4).
7. **Encoding Data Kategorikal** – Konversi data kategorikal ke numerik.
8. **Splitting Data** – Pembagian data training dan testing.
9. **Penerapan Naïve Bayes** – Training model untuk setiap skenario.
10. **Evaluasi Model X1-X4** – Perhitungan metrik evaluasi dan classification report.
11. **Confusion Matrix** – Visualisasi confusion matrix untuk setiap skenario.
12. **Tabel Perbandingan** – Tabel ringkas hasil evaluasi semua skenario.
13. **Analisis Singkat Hasil** – Analisis pengaruh fitur dan interpretasi hasil.
14. **Kesimpulan Model Terbaik** – Ringkasan model terbaik dan rekomendasi.

## Hasil Evaluasi Terbaik

### Model Terbaik: X1 (Kombinasi Fitur Lengkap)

Fitur yang digunakan:
- Organisasi
- Sertifikasi TOEFL
- Cuti
- Kategori IPK
- Gender
- Sertifikasi Seni Budaya

**Hasil Evaluasi:**

| Metrik | Nilai |
|--------|------:|
| Accuracy | 81.54% |
| Precision | 81.45% |
| Recall | 95.73% |
| F1-Score | 88.02% |

**Interpretasi:**
- Model X1 mampu mengidentifikasi 95.73% mahasiswa yang lulus tepat waktu (recall tinggi).
- Dari prediksi positif (lulus tepat waktu), 81.45% di antaranya benar (precision).
- Akurasi keseluruhan sebesar 81.54% menunjukkan performa model yang baik.
- F1-Score 88.02% menunjukkan keseimbangan yang baik antara precision dan recall.

### Perbandingan Semua Skenario

| Skenario | Accuracy | Precision | Recall | F1-Score | Fitur |
|----------|-----------|-----------|--------|----------|-------|
| X1 | 81.54% | 81.45% | 95.73% | 88.02% | 6 fitur (lengkap) |
| X2 | 75.17% | 76.65% | 93.36% | 84.19% | 5 fitur (tanpa Organisasi) |
| X3 | 74.16% | 74.10% | 97.63% | 84.25% | 4 fitur (tanpa Organisasi & TOEFL) |
| X4 | 74.16% | 78.39% | 87.68% | 82.77% | 3 fitur (tanpa Organisasi, TOEFL & Cuti) |

**Kesimpulan Perbandingan:**
- Model X1 memberikan performa terbaik dengan kombinasi fitur lengkap.
- Penghapusan fitur secara progresif pada X2, X3, dan X4 menyebabkan penurunan performa.
- Fitur **Organisasi** adalah faktor paling dominan (20.30% pengaruh pada X1).
- Fitur **Cuti** dan **Sertifikasi TOEFL** juga berkontribusi signifikan (masing-masing 18.60%).

## Kesimpulan

1. **Model Terbaik**: Naïve Bayes dengan kombinasi 6 fitur (X1) menghasilkan model terbaik.

2. **Faktor Dominan**: 
   - Organisasi menjadi faktor paling berpengaruh terhadap ketepatan waktu kelulusan.
   - Sertifikasi TOEFL dan keikutsertaan cuti juga memiliki pengaruh yang signifikan.

3. **Performa Model**: Dengan accuracy 81.54% dan recall 95.73%, model ini dapat mendeteksi mayoritas mahasiswa yang lulus tepat waktu, meskipun dengan beberapa false positives.

4. **Rekomendasi**:
   - Fitur Organisasi perlu dipertimbangkan dalam strategi akademik universitas.
   - Program sertifikasi TOEFL dan pengelolaan cuti dapat mempengaruhi ketepatan kelulusan.
   - Model ini cocok untuk identifikasi dini mahasiswa yang berisiko terlambat lulus.

## Catatan Teknis

- **Preprocessing**: Data dibersihkan dan dinormalisasi sebelum perhitungan probabilitas.
- **Encoding**: Label encoding disediakan untuk kebutuhan laporan pada `hasil_excel/hasil_encoding.xlsx` dan `encoding.png`.
- **Metode Validasi**: Prior dan probabilitas kondisional Naive Bayes mengikuti Excel acuan, yaitu dihitung dari total data bersih.
- **Catatan Rumus Excel**: Fitur `CUTI` mengikuti formula sel pada Excel acuan yang memakai koreksi `+1`, sehingga contoh posterior `NO = 1177` sinkron dengan workbook.
- **Evaluasi**: Confusion matrix dan metrik dihitung pada data `TESTING` menggunakan label positif `TEPAT`.
- **Reprodusibilitas**: Pembagian training-testing tetap dilaporkan dari kolom `Splitting` yang sudah ada di dataset.
- **Tidak Ada Hardcoding**: Semua metrik evaluasi dihitung secara otomatis dari model, bukan diisi manual.

## Catatan Privasi Data

- Dataset berisi informasi akademik mahasiswa dari Universitas Perjuangan Tasikmalaya.
- Kolom identitas (NIM, nama mahasiswa) ada dalam file dataset tetapi **tidak ditampilkan pada output notebook**.
- File `naive_bayes.ipynb` dirancang untuk menjaga privasi dengan hanya menampilkan data akademik yang relevan.
- Jika data mentah dengan identitas perlu disimpan, pertimbangkan untuk menjadikan repository sebagai **private**.

## Lisensi

Project ini dibuat untuk keperluan akademik (skripsi) di Universitas Perjuangan Tasikmalaya.

## Kontak & Referensi

Untuk pertanyaan atau informasi lebih lanjut, silakan hubungi penulis skripsi atau dosen pembimbing.

---

*Last Updated: 2026-07-06*
*Status: Revisi Sesuai Draft Skripsi*
