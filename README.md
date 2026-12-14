# ProyekAkhir_20230140017
# Prediksi Tingkat Keparahan Kecelakaan Lalu Lintas di Inggris Menggunakan PySpark

**Nama:** Muhammad Zaky Malika  
**NIM:** 20230140017  
**Kelompok:** 11  
**Program Studi:** Teknologi Informasi — Universitas Muhammadiyah Yogyakarta  
**Mata Kuliah:** Analisis Big Data  
Link Colab: https://colab.research.google.com/drive/1HpOUzCm8AaJGCSTTsOrWvBUxIKWAUGRk?usp=sharing 
---

## 1. Deskripsi Proyek
Proyek ini mengimplementasikan *pipeline* Analisis Big Data secara *end-to-end* berbasis *cloud* (**Google Drive** dan **Google Colab**) menggunakan **Apache Spark (PySpark)** untuk mengolah **2.047.256 catatan kecelakaan lalu lintas di Inggris** (dataset *UK Road Safety: Traffic Accidents and Vehicles* dari Kaggle). Alur kerja mencakup *data ingestion*, pembersihan *missing values* implisit, mitigasi *data leakage*, rekayasa fitur waktu (*time feature engineering*), penyimpanan terkompresi dalam format **Apache Parquet**, pelatihan serta perbandingan tiga algoritma klasifikasi **Spark MLlib** (*Random Forest*, *Logistic Regression*, dan *Decision Tree*) dengan penanganan *class imbalance*, hingga ekspor data agregasi untuk visualisasi interaktif pada **Tableau Public**.

## 2. Dependensi
* **Lingkungan Eksekusi:** Google Colab (Runtime CPU standar, System RAM 12.7 GB)
* **Penyimpanan Cloud:** Google Drive
* **Bahasa & Library Python:**
  * Python 3
  * `pyspark` (`pyspark.sql`, `pyspark.ml`)
  * `pandas`
* **Visualisasi:** Tableau Public

## 3. Langkah Menjalankan
1. Simpan folder utama **`11_Final_Report`** ke direktori utama Google Drive (`MyDrive/11_Final_Report/`), dan pastikan dataset mentah `Accident_Information.csv` berada di dalam folder `11_Final_Report/data/raw/`.
2. Buka notebook `1_Source_Code/ProyekAkhir_20230140017.ipynb` menggunakan **Google Colab** dengan jenis runtime **CPU**.
3. Pastikan konfigurasi path direktori pada **Sel 1** sudah sesuai dengan lokasi folder di Google Drive:
   ```python
   BASE_DIR = "/content/drive/MyDrive/11_Final_Report"

## 4. Struktur Folder (`11_Final_Report`)
```text
11_Final_Report/
├── 1_Source_Code/
│   └── link github.txt                          # Dokumentasi panduan proyek (yang berisikan link github)
        ProyekAkhir_20230140017.ipynb            # Notebook utama end-to-end
        README.md                                # Dokumentasi panduan proyek
├── 2_Laporan/
│   └── ProyekAkhir_20230140017_Laporan.pdf      # Laporan akhir proyek format PDF
├── 3_Dashboard/
│   ├── Link_Dashboard_Tableau.txt               # Tautan publik dashboard Tableau Public
│   ├── Screenshot_Dashboard.png                 # Tangkapan layar penuh dashboard
└── data/
    ├── raw/
    │   └── Accident_Information.csv             # Dataset mentah dari Kaggle
    ├── dashboard_export/
    │   └──                                     # 6 file CSV agregasi & evaluasi model
    └── processed/
        └── accident_cleaned.parquet             # Dataset bersih hasil preprocessing PySpark
└── data/
