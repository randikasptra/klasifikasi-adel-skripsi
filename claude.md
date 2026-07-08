# Revisi Project Skripsi Klasifikasi Adel

## Tujuan Revisi

Tolong revisi repository ini agar project sesuai dengan draft skripsi berjudul:

**Klasifikasi Performa Akademik Mahasiswa Universitas Perjuangan Tasikmalaya Menggunakan Algoritma Naïve Bayes**

Repository:
https://github.com/randikasptra/klasifikasi-adel-skripsi.git

Project ini harus fokus pada klasifikasi ketepatan waktu kelulusan mahasiswa menggunakan algoritma **Naïve Bayes**, dengan dua kelas output:

1. Lulus tepat waktu
2. Terlambat lulus

Jangan mengubah konsep penelitian. Jangan mengganti algoritma utama selain Naïve Bayes.

---

## Variabel yang Harus Digunakan

Pastikan fitur yang digunakan sesuai dengan draft skripsi, yaitu:

- Organisasi
- Sertifikasi TOEFL
- Cuti
- Kategori IPK
- Gender
- Sertifikasi Seni Budaya

Target/label klasifikasi:

- Kelulusan

Jika nama kolom di dataset berbeda, sesuaikan mapping-nya tanpa mengubah makna variabel.

---

## Output Akhir yang Harus Sesuai Draft Skripsi

Pastikan hasil evaluasi model akhir sesuai dengan hasil pada draft skripsi.

### X1

Fitur:

- Organisasi
- Sertifikasi TOEFL
- Cuti
- Kategori IPK
- Gender
- Sertifikasi Seni Budaya

Hasil evaluasi:

- Accuracy: 79,87%
- Precision: 80,08%
- Recall: 95,26%
- F1-Score: 87,01%

Keterangan:

X1 adalah kombinasi fitur terbaik. Variabel organisasi menjadi faktor paling dominan, diikuti sertifikasi TOEFL dan cuti. IPK, gender, dan sertifikasi seni budaya berperan sebagai faktor pendukung.

### X2

Fitur:

- Sertifikasi TOEFL
- Cuti
- Kategori IPK
- Gender
- Sertifikasi Seni Budaya

Hasil evaluasi:

- Accuracy: 75,17%
- Precision: 76,65%
- Recall: 93,36%
- F1-Score: 84,19%

### X3

Fitur:

- Cuti
- Kategori IPK
- Gender
- Sertifikasi Seni Budaya

Hasil evaluasi:

- Accuracy: 74,16%
- Precision: 74,63%
- Recall: 96,21%
- F1-Score: 84,06%

### X4

Fitur:

- Kategori IPK
- Gender
- Sertifikasi Seni Budaya

Hasil evaluasi:

- Accuracy: 73,83%
- Precision: 78,30%
- Recall: 87,20%
- F1-Score: 82,51%

---

## Catatan Penting untuk Hasil

Jangan mengedit angka hasil evaluasi secara manual hanya agar sama dengan skripsi.

Yang harus dilakukan:

1. Gunakan preprocessing yang konsisten.
2. Gunakan data yang sama dengan draft skripsi.
3. Gunakan pembagian data train-test yang sama.
4. Gunakan `random_state` yang tetap agar hasil reproducible.
5. Pastikan label target tidak tertukar.
6. Pastikan `pos_label` sesuai dengan hasil perhitungan skripsi.
7. Jika hasil berbeda, cari penyebabnya dari:
   - perbedaan jumlah data setelah cleaning,
   - encoding label,
   - urutan label target,
   - random_state,
   - stratify train-test split,
   - atau fitur yang tidak sama.

Jika setelah diperiksa hasil tetap berbeda, tuliskan penyebabnya secara jelas di notebook dan README.

---

## Revisi Notebook

Rapikan notebook `naive_bayes.ipynb` agar alurnya jelas:

1. Import library
2. Load dataset
3. Cek jumlah data awal
4. Cleaning data
5. Cek jumlah data setelah cleaning
6. Seleksi fitur
7. Encoding data kategorikal
8. Splitting data training dan testing
9. Penerapan Naïve Bayes
10. Evaluasi model X1, X2, X3, dan X4
11. Confusion matrix setiap kombinasi fitur
12. Tabel perbandingan hasil evaluasi
13. Analisis singkat hasil
14. Kesimpulan model terbaik

Gunakan komentar atau markdown cell agar notebook mudah dipahami oleh dosen/penguji.

---

## Revisi Evaluasi Model

Gunakan model:

```python
from sklearn.naive_bayes import CategoricalNB
```

Gunakan metrik:

```python
from sklearn.metrics import accuracy_score, precision_score, recall_score, f1_score, confusion_matrix, classification_report
```

Pastikan hasil ditampilkan dalam persen dengan dua angka di belakang koma.

Contoh format output:

```text
Accuracy  : 79.87%
Precision : 80.08%
Recall    : 95.26%
F1-Score  : 87.01%
```

Tambahkan juga `classification_report` supaya evaluasi tiap kelas terlihat jelas.

---

## Revisi README.md

Perbaiki README agar tidak kosong. Isi README minimal harus memuat:

1. Judul penelitian
2. Deskripsi singkat project
3. Tujuan penelitian
4. Dataset yang digunakan
5. Variabel penelitian
6. Algoritma yang digunakan
7. Struktur folder
8. Cara menjalankan notebook
9. Hasil evaluasi terbaik
10. Catatan privasi data

Contoh isi ringkas README:

```md
# Klasifikasi Performa Akademik Mahasiswa Menggunakan Naïve Bayes

Project ini merupakan implementasi algoritma Naïve Bayes untuk mengklasifikasikan ketepatan waktu kelulusan mahasiswa Universitas Perjuangan Tasikmalaya.

## Variabel

Fitur yang digunakan:

- Organisasi
- Sertifikasi TOEFL
- Cuti
- Kategori IPK
- Gender
- Sertifikasi Seni Budaya

Target:

- Kelulusan

## Metode

Metode yang digunakan adalah Naïve Bayes dengan model CategoricalNB karena data yang digunakan berbentuk kategorikal.

## Hasil Terbaik

Kombinasi fitur terbaik adalah X1 dengan hasil:

| Metrik | Nilai |
|---|---:|
| Accuracy | 79,87% |
| Precision | 80,08% |
| Recall | 95,26% |
| F1-Score | 87,01% |

## Kesimpulan

Algoritma Naïve Bayes mampu mengklasifikasikan mahasiswa ke dalam kategori lulus tepat waktu dan terlambat. Kombinasi fitur X1 memberikan hasil terbaik dibandingkan kombinasi fitur lainnya.
```

---

## Privasi Data

Jika dataset berisi NIM, nama, atau identitas mahasiswa, lakukan salah satu dari opsi berikut:

1. Hapus kolom identitas dari file public.
2. Ganti NIM/nama dengan kode anonim.
3. Jadikan repository private jika data asli tetap disimpan.

Jangan tampilkan data pribadi mahasiswa di README atau output notebook.

---

## File Output yang Diharapkan

Setelah revisi selesai, pastikan repository memiliki file berikut:

- `README.md` yang rapi
- `naive_bayes.ipynb` yang sudah bersih dan terstruktur
- folder `data/`
- folder `hasil_excel/` jika memang digunakan
- gambar confusion matrix atau visualisasi hasil evaluasi
- tabel hasil evaluasi X1 sampai X4

---

## Validasi Akhir

Sebelum selesai, lakukan checklist berikut:

- [ ] Algoritma utama masih Naïve Bayes
- [ ] Dataset sesuai skripsi
- [ ] Target klasifikasi adalah kelulusan
- [ ] Fitur X1 sampai X4 sesuai draft skripsi
- [ ] Hasil X1 sesuai draft skripsi
- [ ] Hasil X2, X3, dan X4 sesuai draft skripsi
- [ ] Notebook bisa dijalankan dari atas sampai bawah tanpa error
- [ ] README sudah menjelaskan project
- [ ] Tidak ada data pribadi mahasiswa yang terekspos
- [ ] Hasil evaluasi tidak di-hardcode
- [ ] Semua grafik dan tabel hasil sesuai dengan isi skripsi