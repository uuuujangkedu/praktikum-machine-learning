# Praktikum Machine Learning

**Nama:** Muhammad Riszki Fadhillah  
**NIM:** 2023230047  

Kumpulan hasil praktikum dan tugas **Machine Learning / Artificial Intelligence** meliputi Unsupervised Learning (Clustering & Anomaly Detection), Text Classification (Spam Detection Bahasa Inggris & Indonesia), Penanganan Imbalanced Dataset (Credit Card Fraud Detection), serta Reinforcement Learning (Tabular Q-Learning).

---

## Daftar Isi & Ringkasan Proyek

| No | Folder | Topik | Algoritma / Metode | Ringkasan Hasil |
|---|---|---|---|---|
| 1a | [`01-clustering-and-anomaly-detection/kmeans-clustering`](01-clustering-and-anomaly-detection/kmeans-clustering) | Segmentasi Pelanggan (`Customer.csv`) | K-Means Clustering, Elbow Method, Silhouette Score | Evaluasi `k = 5` (optimal: WCSS `44448.46`, Silhouette `0.5539`) vs tugas `k = 3` (WCSS `154609.87`, Silhouette `0.3303`). |
| 1b | [`01-clustering-and-anomaly-detection/network-traffic-anomaly-detection`](01-clustering-and-anomaly-detection/network-traffic-anomaly-detection) | Deteksi Anomali Trafik Jaringan (KDD Cup 99) | Isolation Forest & Deep Autoencoder (TensorFlow/Keras) | Autoencoder utama `val_loss = 1.60e-05`; hyperparameter terbaik `hidden_units=(64, 32)`, `lr=0.001` (`loss = 3.05e-05`). |
| 2 | [`02-spam-mail-prediction`](02-spam-mail-prediction) | Prediksi Email/SMS Spam (EN & ID) | TF-IDF Vectorizer + Logistic Regression | Bahasa Inggris: Test Acc `96.68%`; Tugas Bahasa Indonesia (1.143 pesan): Test Acc `96.51%`, F1-score `0.97` (Spam) / `0.96` (Ham). |
| 3 | [`03-credit-card-fraud-detection`](03-credit-card-fraud-detection) | Deteksi Fraud Kartu Kredit (Imbalanced Dataset) | Random UnderSampling, SMOTE, Logistic Regression, Neural Network (Keras) + Laporan PDF 3 halaman | Evaluasi 6 kombinasi model pada 56.961 data uji asli; **SMOTE + Neural Network** mencapai Recall `72.45%` & Precision `81.61%` (hanya 16 FP). |
| 4 | [`04-reinforcement-learning-qlearning`](04-reinforcement-learning-qlearning) | Praktikum Reinforcement Learning (Grid World) | Tabular Q-Learning, Value Iteration (`Q*`), Eksperimen Hyperparameter & Reward | Tugas A–E lengkap + tantangan opsional Grid World 4×4 (6 langkah optimal, 14/14 state non-terminal mencapai goal tanpa trap). |

---

## Catatan Dataset Besar (Tidak Di-push ke GitHub)

Karena batas ukuran file GitHub (100 MB), dua dataset mentah berukuran besar tidak disertakan di repository ini. Untuk menjalankan ulang notebook terkait dari awal, unduh dataset dari tautan resmi berikut lalu letakkan sesuai path:

1. **KDD Cup 1999 Dataset** (untuk `01-clustering-and-anomaly-detection/network-traffic-anomaly-detection/`)
   - Sumber: [Kaggle — KDD Cup 1999 Data](https://www.kaggle.com/datasets/galaxyh/kdd-cup-1999-data)
   - Letakkan isi dataset di dalam folder `01-clustering-and-anomaly-detection/network-traffic-anomaly-detection/input/`.
2. **Credit Card Fraud Detection Dataset** (untuk `03-credit-card-fraud-detection/`)
   - Sumber: [Kaggle — Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
   - Letakkan file `creditcard.csv` di dalam folder `03-credit-card-fraud-detection/`.

*(Dataset ringan seperti `Customer.csv`, `mail_data.csv`, dan `dataset_sms_spam_indonesia.csv` sudah disertakan langsung di folder masing-masing.)*

---

## Kebutuhan Library

```bash
pip install numpy pandas scipy scikit-learn matplotlib seaborn imbalanced-learn tensorflow jupyter
```
