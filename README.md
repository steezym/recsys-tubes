# Tugas Besar Recommender System: Hybrid pada MovieLens 100K

| Bagian | Algoritma | Notebook | Status |
|---|---|---|---|
| Memory-based CF | User-based CF | `notebooks/01_user_based_cf.ipynb` | Selesai (Progress 1) |
| Model-based CF | SVD++ | `notebooks/02_svdpp.ipynb` | Belum |
| CBF | Structured attribute-based (genre) | `notebooks/03_cbf_genre.ipynb` | Belum |
| Hybrid | Parallelized + Weighted | `notebooks/04_hybrid.ipynb` | Belum |

## Cara menjalankan
1. Install: `pip install numpy pandas matplotlib jupyter`
2. Jalankan notebook dari folder `notebooks/`. Kalau folder `data/ml-100k` belum ada, notebook mengunduh dataset otomatis dari https://files.grouplens.org/datasets/movielens/ml-100k.zip
3. Dataset dan file `.npy` tidak diunggah ke GitHub (lihat `.gitignore`).

## Kesepakatan tim (supaya hasil bisa digabung di hybrid)
- **Pembagian data sama:** 5-fold resmi `u1`–`u5` (`.base` = latih, `.test` = uji).
- **Tuning per fold, hanya di data validasi:** tiap fold mengambil 20% acak dari data latihnya sendiri (`random_state=42`), memilih parameter di situ, lalu melatih ulang dengan seluruh data latih fold. Data uji tidak dipakai untuk memilih parameter.
- **Format hasil:** matriks prediksi rating 943 × 1682 (baris = `user_id - 1`, kolom = `item_id - 1`), skala 1–5, disimpan sebagai `outputs/<model>_pred_u{1..5}.npy`.
- **Metrik sama:** RMSE, MAE, Precision@10, Recall@10 (relevan = rating ≥ 4 di data uji, kandidat = film yang belum dirating user di data latih).
- Satu notebook dipegang satu orang, untuk menghindari konflik file `.ipynb`.

## Hasil Progress 1: User-based CF (rata-rata 5 fold)
| Model | RMSE | MAE | Precision@10 | Recall@10 |
|---|---|---|---|---|
| Baseline rata-rata user | 1.0437 | 0.8362 | - | - |
| Baseline popularitas | - | - | 0.1568 | 0.1361 |
| User-based CF (tuning per fold) | 0.9449 | 0.7380 | 0.1213 | 0.0839 |

Waktu jalan notebook 01: sekitar 20-30 menit di laptop (tuning 5 fold).
