# Case-Based Reasoning (CBR) System untuk Analisis Putusan Perkara Pencurian (Pidana)

Sistem **Case-Based Reasoning (CBR)** untuk menganalisis dan memprediksi putusan perkara hukum pada domain **pidana pencurian** berdasarkan dataset putusan pengadilan.

---

## Deskripsi Proyek

Sistem ini mengimplementasikan alur lengkap **Case-Based Reasoning (CBR)**:

1. **01_Case Base Construction** – pengumpulan data putusan
2. **02_Case Representation** – ekstraksi & struktur data
3. **03_Case Retrieval** – TF-IDF + cosine similarity
4. **04_Case Reuse** – pengambilan solusi dari kasus paling mirip
5. **05_Evaluation** – pengukuran performa model

---

## Struktur Project

![Struktur Project](imageStruktur/image.png)

---

## Instalasi Project

### 1. Clone Repository

- git clone `https://github.com/zahwanbl/TugasPenalaranKomputer-SUMCPMK3-CBR.git`
- **cd project_cbr**

### 2. Buat Virtual Environment

Windows

- `python -m venv venv`
- `venv\Scripts\activate`

Linux / Mac

- `python3 -m venv venv`
- `source venv/bin/activate`

### 3. Install Dependencies
- pip install -r requirements.txt
- Isi requirements.txt
    - `pandas`
    - `numpy`
    - `scikit-learn`
    - `pdfminer.six`
    - `beautifulsoup4`
    - `requests`
    - `tqdm`
    - `matplotlib`
    - `openpyxl`
    - `jupyter`
    - `notebook`

### Langkah-Langkah Pengerjaan

#### Tahap 1 – Case Base Construction

- Menentukan domain kasus yaitu pencurian (pidana)
- Mengumpulkan minimal 30 putusan pengadilan dalam bentuk PDF.
- Menyimpan file PDF ke folder data/pdf/.
- Mengonversi PDF ke teks menggunakan pdfminer.six.
- Menyimpan hasil konversi ke data/raw/ lalu melakukan cleaning data.

#### Tahap 2 – Case Representation
- Memuat data hasil tahap 1.
- Mengekstrak metadata (nomor perkara, jenis perkara, dll).
- Melakukan pembersihan lanjutan.
- Menyimpan dataset final ke:
    - `data/processed/cases.csv`

#### Tahap 3 – Case Retrieval
- Memuat dataset hasil tahap 2.
- Membentuk representasi vektor menggunakan TF-IDF.
- Menghitung kemiripan menggunakan cosine similarity.
- Menguji fungsi `retrieve()` untuk mencari kasus paling mirip.

#### Tahap 4 – Case Reuse
- Menambahkan kolom `amar_putusan` sebagai representasi solusi kasus.
- Mengambil top-k kasus hasil retrieval.
- Melakukan voting atau similarity weighting.
- Menghasilkan prediksi solusi untuk kasus baru.

#### Tahap 5 – Evaluation
- Menyiapkan data uji (query + ground truth).
- Menghitung metrik evaluasi:
- Accuracy
- Precision
- Recall
- F1-score
- Menyimpan hasil evaluasi ke:
    - `data/eval/retrieval_metrics.csv` dan
    - `data/eval/prediction_metrics.csv`
