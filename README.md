# Tugas Akhir Machine Learning — Replikasi Paper Sentiment Analysis (SVM + PSO)

Repository ini berisi implementasi **replikasi paper** untuk proyek kelompok Tugas Akhir mata kuliah Machine Learning:

> **Paper Referensi:**  
> Maylinna Rahayu Ningsih, Jumanto Unjung, Dwika Ananda Agustina Pertiwi, Budi Prasetiyo, & Much Aziz Muslim (2024).  
> _"Optimized Support Vector Machine with Particle Swarm Optimization to Improve the Accuracy Amazon Sentiment Analysis Classification"_.  
> KINETIK: Game Technology, Information System, Computer Network, Computing, Electronics, and Control, Vol. 9, No. 1, Februari 2024, hlm. 101–108.  
> URL: https://kinetik.umm.ac.id/index.php/kinetik/article/view/1888  
> File paper: [reference/docs/Optimized-support-vector-machine-with-particle-swarm-optimization-to-improve-the-accuracy-amazon-sentiment-analysis-classification.pdf](reference/docs/Optimized-support-vector-machine-with-particle-swarm-optimization-to-improve-the-accuracy-amazon-sentiment-analysis-classification.pdf)

---

## Anggota Kelompok

| No  | Nama Lengkap         | NIM        |
| :-: | :------------------- | :--------- |
|  1  | Riki Fauzia Nurjaman | 2428250061 |
|  2  | [Nama Anggota 2]     | [NIM 2]    |
|  3  | [Nama Anggota 3]     | [NIM 3]    |
|  4  | [Nama Anggota 4]     | [NIM 4]    |

---

## Struktur Proyek

```text
Tugas_akhir_ML/
├── data/
│   ├── raw/
│   │   └── amazon_alexa.tsv                        # Dataset mentah Amazon Alexa Reviews (3.150 ulasan)
│   └── pre-processed/                              # Dataset hasil pembersihan & text preprocessing
├── notebook/
│   └── Summary.ipynb                               # Notebook ringkasan, tabel perbandingan & visualisasi dari result/*.csv
├── reference/
│   └── docs/
│       └── Optimized-support-vector-machine-with-particle-swarm-optimization-to-improve-the-accuracy-amazon-sentiment-analysis-classification.pdf
├── result/
│   ├── *.csv                                       # Hasil evaluasi model (10-Fold CV, metrik, & perbandingan)
│   └── *.(joblib|md5)                              # Model SVM+PSO tersimpan & file checksum .md5
├── src/
│   ├── __init__.py
│   ├── config.py                                   # Konfigurasi path, kolom dataset, parameter CV & PSO-SVM
│   ├── preprocessing.py                            # Lowercase, cleaning (HTML/URL/simbol), stopword removal, lemmatization
│   ├── train.py                                    # Ekstraksi fitur TF-IDF & pelatihan SVM dengan optimasi PSO
│   └── evaluate.py                                 # 10-Fold Cross-Validation, Confusion Matrix, & ekspor ke result/*.csv
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Dataset

- **Nama Dataset:** Amazon Alexa Reviews (`data/raw/amazon_alexa.tsv`)
- **Sumber:** Kaggle — https://www.kaggle.com/datasets/sid321axn/amazon-alexa-reviews
- **Jumlah Data:** 3.150 ulasan pelanggan produk Amazon Alexa berbahasa Inggris
- **Kolom Utama:**
  - `rating`: nilai bintang ulasan (1–5)
  - `date`: tanggal ulasan
  - `variation`: varian produk Amazon Alexa (Echo, Echo Dot, Fire Stick, dll.)
  - `verified_reviews`: teks ulasan pengguna
  - `feedback`: label sentimen biner (`0` = negatif, `1` = positif)

---

## Ringkasan Metodologi Replikasi

Mengikuti alur penelitian pada paper referensi (Section 2 & 3):

1. **Text Preprocessing (`src/preprocessing.py` -> `data/pre-processed/`)**
   - **Lowercase (Case Folding):** mengubah seluruh teks menjadi huruf kecil.
   - **Text Cleaning:** menghapus tag HTML, URL, angka, dan karakter khusus/simbol.
   - **Stopwords Removal:** menghapus kata umum berbahasa Inggris yang kurang bermakna.
   - **Lemmatization & Tokenization:** mengubah kata ke bentuk dasar dan memecah teks menjadi token.
2. **Feature Extraction (`src/train.py`)**
   - Ekstraksi dan pembobotan fitur teks menggunakan **TF-IDF** (*Term Frequency–Inverse Document Frequency*).
3. **Modeling & Optimization (`src/train.py`)**
   - Klasifikasi sentimen menggunakan **Support Vector Machine (SVM)** yang dioptimasi dengan **Particle Swarm Optimization (PSO)** untuk mencari kombinasi hyperparameter terbaik (pada paper diperoleh parameter optimal `C = 10.0` dan `gamma = 0.186`).
4. **Validasi & Evaluasi (`src/evaluate.py` -> `result/*.csv` -> `notebook/Summary.ipynb`)**
   - Validasi model menggunakan **10-Fold Cross-Validation**.
   - Evaluasi performa menggunakan **Confusion Matrix**, **Accuracy**, **Precision**, **Recall**, dan **F1-Score**.
   - Visualisasi **Word Cloud** (ulasan positif & negatif) serta grafik hasil optimasi di `notebook/Summary.ipynb`.

---

## Cara Menjalankan

### 1. Clone Repository & Buat Virtual Environment

```bash
git clone https://github.com/RikiFauziaNurjaman/Tugas_akhir_ML.git
cd Tugas_akhir_ML
python -m venv .venv
```

Aktifkan virtual environment:

- **Windows (PowerShell):**
  ```powershell
  .\.venv\Scripts\Activate.ps1
  ```
- **Linux / macOS:**
  ```bash
  source .venv/bin/activate
  ```

### 2. Install Dependensi

```bash
pip install -r requirements.txt
```

### 3. Jalankan Pipeline Eksperimen

```bash
python src/preprocessing.py
python src/train.py
python src/evaluate.py
```

### 4. Buka Notebook Ringkasan

```bash
jupyter notebook notebook/Summary.ipynb
```

---

## Target Pembanding (Tabel 3 Paper Referensi)

| Metode / Algoritma | Accuracy (%) |
| :--- | :---: |
| **SVM + PSO *(Proposed Method)*** | **94.92%** |
| Multilayer Perceptron (MLP) | 88.00% |
| GloVe & Word2Vec + CNN | 84.87% |
| Naive Bayes + Chi Square + TF-IDF | 83.00% |
| VADER Sentiment + SVM | 80.00% |
| SVM (tanpa optimasi) | 59.00% |
