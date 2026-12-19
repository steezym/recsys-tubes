# Tugas Besar Recommender System: Hybrid pada MovieLens 100K

| Bagian | Algoritma | Notebook | Status |
|---|---|---|---|
| Memory-based CF | User-based CF | `notebooks/01_user_based_cf.ipynb` | Selesai (Progress 1) |
| Model-based CF | SVD++ | `notebooks/02_model_based_svdpp.ipynb` | Selesai (Progress 2) |
| CBF | Structured attribute-based (genre) | `notebooks/03_cbf_genre.ipynb` | Selesai (Progress 3) |
| Hybrid | Parallelized + Weighted | `notebooks/04_hybrid.ipynb` | Selesai (Progress 4) |

## Cara menjalankan
1. Install: `pip install numpy pandas matplotlib jupyter`
2. Untuk notebook 02 (SVD++), install juga: `pip install --only-binary=scikit-surprise scikit-surprise==1.1.5`
3. Jalankan notebook dari folder `notebooks/` secara berurutan: **01 → 02 → 03 → 04**. Notebook 01–03 menyimpan matriks prediksi uji (`*_pred_u{1..5}.npy`) dan, lewat sel tambahan di akhir notebook, matriks prediksi validasi (`*_valpred_u{1..5}.npy`) ke folder `outputs/`. Notebook 04 (hybrid) memakai keduanya.
4. Kalau folder `data/ml-100k` belum ada, notebook mengunduh dataset otomatis dari https://files.grouplens.org/datasets/movielens/ml-100k.zip. Jika unduhan gagal (misalnya error sertifikat SSL di Windows), unduh manual lalu ekstrak sehingga file `u.data` berada di `data/ml-100k/u.data`.
5. Dataset dan file `.npy` tidak diunggah ke GitHub (lihat `.gitignore`).


## Hasil Progress 1: User-based CF (rata-rata 5 fold)
| Model | RMSE | MAE | Precision@10 | Recall@10 |
|---|---|---|---|---|
| Baseline rata-rata user | 1.0437 | 0.8362 | - | - |
| Baseline popularitas | - | - | 0.1568 | 0.1361 |
| User-based CF (tuning per fold) | 0.9449 | 0.7380 | 0.1213 | 0.0839 |

## Hasil Progress 2: SVD++ (rata-rata 5 fold)
| Model | RMSE | MAE | Precision@10 | Recall@10 |
|---|---|---|---|---|
| Baseline rata-rata user | 1.0437 | 0.8362 | - | - |
| Baseline popularitas | - | - | 0.1568 | 0.1361 |
| SVD++ (tuning per fold) | 0.9221 | 0.7251 | 0.1045 | 0.0621 |

## Hasil Progress 3: CBF genre (rata-rata 5 fold)
| Model | RMSE | MAE | Precision@10 | Recall@10 |
|---|---|---|---|---|
| Baseline rata-rata user | 1.0437 | 0.8362 | - | - |
| Baseline popularitas | - | - | 0.1568 | 0.1361 |
| CBF genre (tuning per fold) | 1.0331 | 0.8220 | 0.0275 | 0.0146 |

## Hasil Progress 4: Hybrid weighted (rata-rata 5 fold)
Bobot dipilih per fold di data validasi (grid langkah 0,1, kriteria RMSE). Bobot terpilih: UserCF 0.2 / SVD++ 0.7 / CBF 0.1 (fold u1–u4), UserCF 0.3 / SVD++ 0.6 / CBF 0.1 (fold u5).

| Model | RMSE | MAE | Precision@10 | Recall@10 |
|---|---|---|---|---|
| Baseline popularitas | - | - | 0.1568 | 0.1361 |
| User-based CF | 0.9449 | 0.7380 | 0.1213 | 0.0839 |
| SVD++ | 0.9221 | 0.7251 | 0.1045 | 0.0621 |
| CBF genre | 1.0331 | 0.8220 | 0.0275 | 0.0146 |
| **Hybrid (weighted)** | **0.9181** | **0.7230** | 0.1075 | 0.0660 |