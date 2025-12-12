# 📧 Spam Email Classifier: Decision Tree Approach

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat&logo=python)
![Library](https://img.shields.io/badge/Library-Scikit--Learn%20%7C%20NLTK%20%7C%20Pandas-orange)
![Status](https://img.shields.io/badge/Status-Research%20%26%20Evaluation-yellow)

Repositori ini berisi proyek Machine Learning untuk mendeteksi dan mengklasifikasikan email spam menggunakan algoritma **Decision Tree**. Proyek ini berfokus pada analisis teks (NLP) dengan pendekatan ekstraksi fitur TF-IDF.

---

## 📋 Tentang Proyek

Tujuan utama proyek ini adalah membangun model yang dapat membedakan antara pesan yang sah (**Ham**) dan pesan sampah/penipuan (**Spam**).

### Alur Kerja (Pipeline):
1.  **Data Cleaning:** Pembersihan data yang mendalam meliputi:
    * Case folding (huruf kecil).
    * Menghapus karakter HTML, URL, dan Emoji.
    * **Menghapus Angka/Nominal** (Analisis kritis: lihat bagian Kesimpulan).
    * Menghapus tanda baca dan *Stopwords*.
2.  **Feature Extraction:** Menggunakan **TF-IDF** (Term Frequency-Inverse Document Frequency) untuk mengubah teks menjadi representasi numerik.
3.  **Modeling:** Melatih model menggunakan algoritma **Decision Tree Classifier**.
4.  **Evaluasi:** Mengukur performa menggunakan Akurasi, Presisi, Recall, dan uji coba data baru.

---

## 📊 Hasil Evaluasi (Performance)

Berdasarkan pengujian pada dataset validasi (Data Test), model menunjukkan angka statistik yang cukup tinggi:

| Metrik | Skor |
| :--- | :--- |
| **Akurasi** | **95.93%** |
| **Presisi** | **91.23%** |
| **Recall** | **76.47%** |

---

## 📝 Kesimpulan & Analisis Kritis

> *Bagian ini merupakan hasil analisis mendalam terhadap perilaku model pada data dunia nyata.*

Proyek ini berhasil mengembangkan model klasifikasi email spam menggunakan algoritma Decision Tree dengan tahapan preprocessing teks yang sangat mendalam (termasuk penghapusan angka dan stopwords). Secara statistik pada data uji, model menunjukkan performa yang mengesankan dengan akurasi mencapai 95,93% dan presisi 91,23%.

**Namun, model terbukti memiliki kelemahan fatal dalam generalisasi data nyata.**

Meskipun akurasi tinggi, nilai Recall yang hanya 76,47% mengindikasikan model sering gagal mengenali spam yang sebenarnya. Hal ini terkonfirmasi saat uji coba pada 10 kalimat baru, di mana model memprediksi seluruhnya sebagai "Bukan Spam" (Ham), termasuk kalimat yang jelas-jelas berisi penipuan.

**Akar Masalah:**
Kegagalan ini kemungkinan besar disebabkan oleh:
1.  **Ketidakseimbangan Data (Imbalance):** Dataset didominasi oleh kelas Ham, membuat model bias.
2.  **Preprocessing Terlalu Agresif:** Keputusan untuk **menghapus angka/nominal** ternyata menghilangkan ciri khas utama spam (contoh: "Win $1000", "Claim 50000 IDR").

---

## 🚀 Pengembangan Selanjutnya (Future Work)

Berdasarkan analisis di atas, perbaikan berikut akan dilakukan pada iterasi selanjutnya:
* [ ] **Revisi Preprocessing:** Mempertahankan angka/digit dalam teks karena sering menjadi indikator kuat spam (uang, nomor undian).
* [ ] **Handling Imbalance:** Menerapkan teknik *Oversampling* (SMOTE) atau *Undersampling* untuk menyeimbangkan kelas data.
* [ ] **Upgrade Model:** Mencoba algoritma *ensemble* seperti **Random Forest** atau **XGBoost** untuk generalisasi yang lebih baik.

---

## 💻 Cara Menjalankan (How to Run)

1.  **Clone repositori ini:**
    ```bash
    git clone [https://github.com/USERNAME_ANDA/NAMA_REPO_ANDA.git](https://github.com/USERNAME_ANDA/NAMA_REPO_ANDA.git)
    ```
2.  **Masuk ke direktori:**
    ```bash
    cd NAMA_REPO_ANDA
    ```
3.  **Jalankan Notebook:**
    Buka file `.ipynb` menggunakan Jupyter Notebook, Google Colab, atau VS Code.

---

**Author:** [Nama Anda]
