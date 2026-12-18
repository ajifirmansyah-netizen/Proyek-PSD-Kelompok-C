# Proyek-PSD_-Kelompok-C
## Deskripsi proyek

Proyek ini adalah tugas mata kuliah Pengantar Sains Data. Tujuan dari proyek kami yaitu menganalisis klasifikasi varietas beras Cammeo dan Osmancik berdasarkan karakteristik morfologi menggunakan algoritma KNN dan Decision Tree. Kami menganalisis data dengan Python di Colab Notebook melalui tahapan pengumpulan data, eksplorasi data (Exploratory Data Analysis), validasi dan pembersihan data, seleksi fitur dan pengodean label, pembagian dan transformasi data, pemodelan, evaluasi model, dan penarikan kesimpulan.

## Anggota kelompok

1. Sekar Sandy Setiawan (K1D025004)
2. Erga Selviana Dewi (K1D025018)
3. Sabrina Nastiti Aulia Kinasih (K1D025024)
4. Muhamad Aji Firmansyah (K1D025041)

## Struktur repository

```
Proyek-PSD-Kelompok-C/
│
├── data/
│   └── Rice_Cammeo_Osmancik.xlsx
│
├── File .ipynb/
│   │
│   ├── 1. Eksplorasi dan Preprocessing Data
│   │
│   ├── 2. Pemodelan K-Nearest Neighbors
│   │
│   ├── 3. Pemodelan Decision Tree
│   │
│   ├── 4. Evaluasi Model
│   │
│   └── Proyek_Pengantar_Sains_Data_Kelompok_C (1)
│
├── Presentasi/
│   └── Presentasi kelompok C.pdf
│
└── README.md
```

* `Data/`: dataset yang digunakan dalam analisis.
* `Laporan akhir/`: berisi hasil laporan analisis.
* `File .ipynb/`: notebook python yang berisi kode dan proses analisis.
* `Presentasi/`: gambar hasil visualisasi.
* `README.md`: informasi dan petunjuk penggunaan proyek.

## Petunjuk Menjalankan Notebook di Google Colab

Untuk menjalankan notebook pada proyek ini, pengguna dapat menggunakan Google Colab tanpa perlu menginstal Python atau Jupyter Notebook secara lokal.

Berikut langkah-langkah untuk menjalankan notebook:

# 1. Buka Repository GitHub
- Kunjungi repository GitHub proyek PSD Kelompok C.
- Buka folder File .ipynb/.
- Pilih notebook yang ingin dijalankan.

# 2. Buka Notebook di Google Colab
- Buka Google Colab.
- Pilih menu File → Open notebook.
- Pilih tab GitHub.
- Masukkan URL repository GitHub proyek.
- Pilih notebook yang ingin dijalankan.

# 3. Persiapkan Dataset
- Pastikan dataset yang digunakan tersedia.
- Jika dataset disimpan di Google Drive, hubungkan Google Drive dengan Google Colab menggunakan kode berikut:
 from google.colab import drive
 drive.mount('/content/drive')
- Sesuaikan lokasi atau path dataset dengan lokasi penyimpanan dataset.

# 4. Jalankan Notebook
- Setelah notebook terbuka di Google Colab, klik menu Runtime → Run all.
- Tunggu hingga seluruh cell selesai dijalankan.
- Pastikan tidak terdapat error selama proses eksekusi.

# 5. Lihat Hasil Analisis
- Hasil setiap tahapan analisis akan ditampilkan pada notebook.
- Hasil tersebut meliputi eksplorasi data, preprocessing, pemodelan, serta evaluasi model.
