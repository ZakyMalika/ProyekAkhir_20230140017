# ProyekAkhir_20230140017
# Prediksi Tingkat Keparahan Kecelakaan Lalu Lintas di Inggris Menggunakan PySpark

**Nama:** Muhammad Zaky Malika  
**NIM:** 20230140017  
**Kelompok:** 11  
**Program Studi:** Teknologi Informasi — Universitas Muhammadiyah Yogyakarta  
**Mata Kuliah:** Analisis Big Data  

---

## 1. Deskripsi Singkat Proyek
Proyek ini membangun *pipeline* Analisis Big Data secara *end-to-end* berbasis *cloud* (**Google Drive** dan **Google Colab**) menggunakan **Apache Spark (PySpark)** untuk mengolah **2.047.256 catatan kecelakaan lalu lintas di Inggris**. Alur kerja meliputi *data ingestion*, pembersihan *missing values* implisit, mitigasi kebocoran data (*data leakage*), rekayasa fitur waktu (*time feature engineering*), penyimpanan terkompresi dalam format **Apache Parquet**, pelatihan serta perbandingan tiga algoritma klasifikasi pada **Spark MLlib** (*Random Forest*, *Logistic Regression*, dan *Decision Tree*) dengan penanganan *class imbalance*, hingga penyajian *insight* dalam bentuk dashboard interaktif.

## 2. Sumber Dataset
* **Nama Dataset:** UK Road Safety: Traffic Accidents and Vehicles (`Accident_Information.csv`)
* **Penyedia:** Department for Transport (UK) melalui Kaggle
* **Tautan Dataset:** https://www.kaggle.com/datasets/tsiaras/uk-road-safety-accidents-and-vehicles
* **Karakteristik Dataset:** 2.047.256 baris mentah (2.047.063 baris bersih), 34 kolom awal, ukuran file ~705,45 MB (format CSV).

## 3. Kebutuhan & Dependensi
* **Lingkungan Eksekusi:** Google Colab (Runtime CPU standar, System RAM 12.7 GB)
* **Cloud Storage:** Google Drive
* **Bahasa & Library Utama:**
  * Python 3
  * Apache Spark / PySpark (`pyspark.sql`, `pyspark.ml`)
  * Pandas
* **Alat Visualisasi:** Tableau Public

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
