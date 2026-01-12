<h1 align="center">🎓 Proyek: Belajar Machine Learning Pemula (Dicoding)</h1>

<div align="center">
   <img src="https://img.shields.io/badge/Python-3.13-blue?logo=python&logoColor=white" alt="Python" height="36"/>
   <img src="https://img.shields.io/badge/NumPy-1.23-013243?logo=numpy&logoColor=white" alt="NumPy" height="36"/>
   <img src="https://img.shields.io/badge/Pandas-2.0-150458?logo=pandas&logoColor=white" alt="Pandas" height="36"/>
   <img src="https://img.shields.io/badge/scikit--learn-1.2-orange?logo=scikit-learn&logoColor=white" alt="scikit-learn" height="36"/>
   <img src="https://img.shields.io/badge/Matplotlib-3.7-4B8BBE?logo=matplotlib&logoColor=white" alt="Matplotlib" height="36"/>
   <img src="https://img.shields.io/badge/Seaborn-0.12-4B8BBE?logo=seaborn&logoColor=white" alt="Seaborn" height="36"/>
</div>

<p align="center"><em>Proyek akhir kelas Belajar Machine Learning Pemula — kumpulan notebook, model, dan eksplorasi.</em></p>

<p align="center">
  ⭐ <strong>Proyek ini mendapatkan rating 4 dari 5 bintang</strong> pada penilaian tugas akhir Dicoding Indonesia.
</p>

---

## 📚 Table of Contents

1. [Deskripsi Proyek](#-deskripsi-proyek)
2. [Struktur Repository](#-struktur-repository)
3. [Setup & Instalasi](#-setup--instalasi)
4. [Menjalankan Notebook](#-menjalankan-notebook)
5. [Model yang Tersedia](#-model-yang-tersedia)
6. [Tips & Best Practices](#-tips--best-practices)
7. [Kontak & Referensi](#-kontak--referensi)

---

## 🧩 Deskripsi Proyek

Proyek ini berisi studi kasus **klasifikasi** dan **clustering** menggunakan dataset transaksi / contoh data, model yang dilatih (format `.h5`), serta notebook untuk eksplorasi dan tuning. 

Tujuan utama:
- Menerapkan langkah end-to-end machine learning untuk pemula: dari eksplorasi data, pembersihan, feature engineering, training model, hingga evaluasi.
- Menjadi portofolio awal yang rapi untuk menunjukkan pemahaman dasar machine learning dengan Python dan library populer.

**Highlights**:
- 💻 **Praktis**: notebook siap pakai untuk eksplorasi, preprocessing, training, dan evaluasi.
- 🧠 **Model tersimpan**: beberapa model HDF5 untuk klasifikasi dan clustering.
- 📊 **Visual menarik**: grafik performa model dan distribusi data.

> Disclaimer: Materi dibuat untuk tujuan pembelajaran dan sesuai tugas akhir dari Dicoding Indonesia.

---

## 📂 Struktur Repository

- `bank_transactions_data_edited.csv` – dataset utama (transaksi) yang digunakan untuk studi kasus.
- `data_clustering.csv`, `data_clustering_inverse.csv` – data olahan untuk eksperimen clustering.
- `[Klasifikasi]_Submission_Akhir_BMLP_ifanugrh.ipynb` – notebook utama untuk kasus klasifikasi.
- `[Clustering]_Submission_Akhir_BMLP_ifanugrh.ipynb` – notebook utama untuk kasus clustering.
- `decision_tree_model.h5` – model klasifikasi (Decision Tree).
- `explore_random_forest_classification.h5` – model eksplorasi Random Forest.
- `model_clustering.h5` – model clustering terlatih.
- `PCA_model_clustering.h5` – model clustering dengan PCA.
- `tuning_classification.h5` – hasil tuning model klasifikasi.
- `requirements.txt` – daftar dependensi Python.

---

## ⚙️ Setup & Instalasi

### 1. Prasyarat

- Python **3.10 atau lebih baru**.
- Pip sudah terpasang (`pip --version`).
- Direkomendasikan menggunakan **virtual environment** agar dependensi terisolasi.

### 2. Clone / Download Project

Jika menggunakan Git:

```bash
git clone https://github.com/ifwhy/belajar-ml-pemula-dicoding.git ML-Pemula-Dicoding
cd ML-Pemula-Dicoding
```

Atau download sebagai ZIP dari GitHub lalu ekstrak, kemudian masuk ke folder proyek.

### 3. Membuat Virtual Environment (opsional tapi disarankan)

```bash
python3 -m venv venv
source venv/bin/activate  # Linux / macOS

# Jika di Windows (PowerShell)
# .\venv\Scripts\Activate.ps1
```

### 4. Instal Dependensi

Jika file `requirements.txt` tersedia di root proyek:

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

Jika ingin menginstal manual (atau menambah), library utama yang digunakan:

```bash
pip install numpy pandas scikit-learn matplotlib seaborn jupyterlab
```

---

## 🚀 Menjalankan Notebook

1. Pastikan virtual environment sudah aktif.
2. Jalankan Jupyter Lab atau Jupyter Notebook:

```bash
jupyter lab
# atau
jupyter notebook
```

3. Dari interface Jupyter, buka salah satu notebook berikut:
   - `[Klasifikasi]_Submission_Akhir_BMLP_ifanugrh.ipynb`
   - `[Clustering]_Submission_Akhir_BMLP_ifanugrh.ipynb`

4. Jalankan cell secara berurutan (Run All atau satu per satu) untuk:
   - Melihat proses preprocessing data.
   - Melatih ulang model.
   - Melihat metrik evaluasi dan visualisasi.

**Contoh: Menjalankan training model (opsional)**
- Buka notebook klasifikasi lalu jalankan ulang cell training untuk menghasilkan model baru.
- Hasil model akan tersimpan sebagai file `.h5` (mis. `decision_tree_model.h5`).

---

## 🧠 Model yang Tersedia

Beberapa model yang telah dilatih dan disimpan di repository:

- `decision_tree_model.h5` – model dasar klasifikasi dengan Decision Tree.
- `explore_random_forest_classification.h5` – eksperimen model Random Forest.
- `model_clustering.h5` – model clustering dengan algoritma tertentu (mis. K-Means / lainnya sesuai notebook).
- `PCA_model_clustering.h5` – model clustering setelah reduksi dimensi dengan PCA.
- `tuning_classification.h5` – model hasil hyperparameter tuning.

---

## 💡 Tips & Best Practices

- Gunakan virtual environment untuk menghindari konflik versi library.
- Baca terlebih dahulu bagian **EDA/Explorasi Data** di notebook sebelum langsung ke bagian training.
- Catat konfigurasi hyperparameter yang memberikan performa terbaik.
- Simpan versi model yang baik dengan penamaan file yang jelas (mis. `model_rf_best_2026-01-12.h5`).

---

## 📬 Kontak & Referensi

- Pembuat: peserta kelas Belajar Machine Learning Pemula Dicoding (projek pribadi).
- Kursus: **Dicoding Indonesia — Belajar Machine Learning Pemula**.
- Referensi utama: dokumentasi resmi library (NumPy, Pandas, scikit-learn) dan modul pembelajaran dari Dicoding.

---

Terima kasih sudah melihat proyek ini! 🙌

Jika Anda merasa proyek ini bermanfaat, silakan beri bintang di repository GitHub Anda sendiri atau jadikan inspirasi untuk menyusun proyek akhir yang lebih kompleks.

