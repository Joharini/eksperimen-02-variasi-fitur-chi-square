# Eksperimen 2: Variasi Jumlah Fitur Chi-Square

## Identitas
- Nama: Joharini
- NIM: 14250008
- Universitas Nusa Mandiri
- Notebook: Joharini_02_Variasi_Fitur_ChiSquare.ipynb

## Tujuan
Mengevaluasi pengaruh jumlah fitur Chi-square terhadap kinerja
dan efisiensi Logistic Regression serta Linear SVM untuk
klasifikasi laporan isu perangkat lunak.

## Dataset
Dataset: NLBSE 2023.
Label: bug, feature, question, documentation.

Data pengembangan: 50.000 laporan, digunakan kembali dari
eksperimen pertama.

Test resmi: 142.320 laporan.
Sebanyak 416 laporan memiliki overlap ID atau teks dengan
data pengembangan dan dikecualikan dari evaluasi utama.
Test utama: 141.904 laporan.

Berkas test resmi tetap dipertahankan.
Audit ID dan teks identik belum menjamin tidak adanya
kemiripan semantik atau keterkaitan antarproyek.

## Pembagian Data
- Seed: 42, 52, dan 62.
- Setiap seed: 40.000 laporan latih dan 10.000 validasi.
- Metode: repeated stratified holdout.
- Sampel pengembangan sama, pembagian latih-validasi berbeda.
- Prosedur ini bukan 3-fold cross-validation.

## Fitur dan Model
TF-IDF menggunakan maksimal 20.000 fitur.
Kosakata TF-IDF dipelajari hanya dari data latih saat tuning.
Selektor Chi-square dipelajari hanya dari fitur dan label latih.

Pengaturan:
- chi2_1000: 1.000 fitur
- chi2_2500: 2.500 fitur
- chi2_5000: 5.000 fitur
- chi2_10000: 10.000 fitur
- all: tanpa seleksi Chi-square, 20.000 fitur pada eksperimen ini

Model:
- Logistic Regression
- Linear SVM

Laporan dengan vektor fitur kosong tidak dihapus.

## Tuning dan Pelatihan Ulang
Kandidat C: 0.01, 0.1, 1, 10, 100.

Total kandidat:
3 seed x 5 pengaturan x 2 model x 5 kandidat C = 150.

Pemilihan menggunakan Macro-F1 validasi.
Satu nilai C ditetapkan untuk setiap pasangan model dan
pengaturan fitur berdasarkan rata-rata validasi lintas seed.

Sepuluh pipeline akhir dilatih ulang pada seluruh 50.000
laporan pengembangan. TF-IDF dan selektor dipelajari ulang
pada data pengembangan tersebut.

Test tidak digunakan untuk tuning atau seleksi fitur.

## Konfigurasi Akhir
| Pengaturan | C Logistic Regression | C Linear SVM |
|---|---:|---:|
| chi2_1000 | 100 | 10 |
| chi2_2500 | 10 | 1 |
| chi2_5000 | 10 | 1 |
| chi2_10000 | 10 | 1 |
| all | 10 | 1 |

C=100 pada Logistic Regression dengan 1.000 fitur berada
di batas atas grid, bukan bukti optimum global.

## Hasil Test Utama
Macro-F1 berikut dibulatkan menjadi empat angka desimal.

| Jumlah fitur | Logistic Regression | Linear SVM |
|---|---:|---:|
| 1.000 | 0.6543 | 0.6414 |
| 2.500 | 0.6533 | 0.6451 |
| 5.000 | 0.6509 | 0.6472 |
| 10.000 | 0.6489 | 0.6463 |
| 20.000 | 0.6416 | 0.6443 |

Hasil test berasal dari sepuluh pipeline akhir.
Hasil ini bukan rata-rata tiga model test per konfigurasi.

Rata-rata dan SD lintas seed pada hasil validasi berbeda
dari hasil test akhir.

Perbedaan skor tidak diklaim signifikan secara statistik
tanpa analisis inferensial yang mendukung.

## Metrik
- Macro-F1 sebagai metrik utama
- Accuracy
- Balanced accuracy
- Matthews Correlation Coefficient (MCC)
- F1 per kelas

## Efisiensi
Waktu fit akhir mencakup TF-IDF, seleksi fitur jika ada,
dan pelatihan classifier. Pengukuran dilakukan sekali
per pipeline dan tidak mencakup penyimpanan berkas.

Waktu inferensi pipeline lengkap dilaporkan sebagai
rata-rata dan SD dari tiga pengukuran pada 141.904 laporan.

SD waktu mengukur variasi eksekusi, bukan variasi
kualitas model antar-seed.

Ukuran berkas model bukan penggunaan RAM puncak.
Waktu pipeline lengkap tidak dapat langsung dibandingkan
dengan waktu prediksi classifier saja pada eksperimen pertama.

## Cara Menjalankan
1. Buka notebook di Google Colab.
2. Hubungkan runtime dan Google Drive.
3. Siapkan artefak masukan eksperimen pertama.
4. Sesuaikan lokasi berkas pada notebook.
5. Jalankan sel sesuai urutan protokol.
6. Untuk reproduksi lengkap, gunakan seed 42, 52, dan 62.

Artefak masukan yang diperlukan mencakup:
- protocol.json dari eksperimen pertama
- latih.jsonl.gz
- validasi.jsonl.gz
- berkas test resmi NLBSE 2023

Nama berkas test yang digunakan:
nlbse23-issue-classification-test.csv

Struktur lokasi lengkap mengikuti kode notebook.
Notebook saja belum cukup tanpa artefak masukan tersebut.

Lokasi keluaran asli:
 /content/drive/MyDrive/Joharini_02_Variasi_Fitur_ChiSquare

## Dependensi
Jika diperlukan, instal dengan perintah:
    pip install -r requirements.txt

google.colab tersedia di lingkungan Google Colab.
pathlib, json, hashlib, time, dan zipfile merupakan
modul standar Python.

## Versi Lingkungan
Versi persis pustaka pada runtime eksperimen asli
belum diverifikasi dalam dokumentasi ini.

requirements.txt berisi dependensi tanpa penguncian versi
dan belum diaudit terhadap seluruh impor notebook.

Versi runtime baru tidak boleh dianggap sebagai versi
runtime eksperimen lama. Lengkapi versi dari log asli
apabila tersedia.

## Berkas Repositori
- README.md
- requirements.txt
- .gitignore
- Joharini_02_Variasi_Fitur_ChiSquare.ipynb
- results/ untuk ringkasan hasil
- figures/ untuk grafik

Notebook, hasil, dan grafik ditambahkan secara terpisah.
Paket ZIP dokumentasi tidak otomatis menyertakannya.

Jangan mengunggah token, kredensial, atau data mentah
berukuran besar ke repositori.

## Keterbatasan
- Satu sampel pengembangan tetap berukuran 50.000 laporan.
- Tiga pembagian data belum mewakili semua variasi.
- Belum ada evaluasi generalisasi lintas proyek atau waktu.
- Benchmark digunakan kembali dari penelitian sebelumnya.
- Waktu komputasi bergantung pada kondisi runtime.
