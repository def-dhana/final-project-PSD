# Analisis Karakteristik Akustik Suara Menggunakan MFCC untuk Klasifikasi Tingkat Kelelahan Pengemudi

Repositori ini berisi kode sumber dan hasil eksperimen untuk Final Project Pengolahan Sinyal Digital (PSD) Program Studi Teknik Informatika, Universitas Darussalam Gontor (UNIDA Gontor).

## 📂 Struktur Repositori
- `dataset/` : Berisi sampel file audio `.wav` untuk pengujian.
- `output_images/` : Berisi file grafik hasil analisis (Spektrogram FFT dan Matriks MFCC).
- `src/` : Berisi *source code* program pemrosesan sinyal.
- `hasil_eksperimen.csv` : Tabel evaluasi performa ekstraksi fitur.

## ⚙️ Tahapan Eksperimen & Fitur
1. **Pre-processing & Filtering**: Membersihkan sinyal suara dari derau lingkungan menggunakan filter digital.
2. **FFT (Spektrum)**: Analisis domain frekuensi untuk melihat perubahan energi suara.
3. **Ekstraksi Ciri (MFCC)**: Ekstraksi 13 koefisien cepstral sebagai parameter utama pengenalan pola suara kelelahan.
4. **Evaluasi & Grafik**: Visualisasi hasil eksperimen dan tabel performa akurasi sistem.

## 🚀 Cara Menjalankan Program
1. Clone repositori ini atau buka file di Google Colab.
2. Install dependensi yang dibutuhkan:
   ```bash
   pip install -r requirements.txt
