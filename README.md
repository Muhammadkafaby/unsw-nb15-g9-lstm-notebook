# G9 — Deteksi Intrusi UNSW-NB15 dengan LSTM (Zero-day Worms)

**Kelompok G9** · Tugas Besar Sistem Keamanan Cerdas

Repo ini berisi notebook reproduksi, dataset yang dipakai, metadata hasil, dan gambar hasil pelatihan untuk perbandingan **LSTM vs Decision Tree** pada dataset **UNSW-NB15**. Worms diperlakukan sebagai kategori *held-out* (zero-day): tidak pernah dilatih, hanya diuji.

## Isi repo

| Bagian | Isi |
|---|---|
| `g9/notebooks/G9_UNSW_NB15_LSTM.ipynb` | Notebook lengkap: audit data, pelatihan Decision Tree dan LSTM, evaluasi, zero-day, importance, ablation |
| `unsw_test.csv` | Partisi **training** resmi UNSW-NB15 (175.341 baris) |
| `unsw_testing_official.csv` | Partisi **testing** resmi UNSW-NB15 (82.332 baris) |
| `g9/artifacts/data.npz` | Dataset terenkode siap latih: 59 fitur, split train/val/test, label Task A dan Task B |
| `g9/artifacts/audit.json` | Hasil audit data mentah dan protokol pembersihan |
| `g9/results/state.json` | Metrik lengkap hasil pelatihan yang dijadikan pembanding notebook |
| `g9/figures/`, `g9/notebooks/figures/` | Gambar hasil pelatihan dan evaluasi |

Repo ini **tidak** menyertakan model terlatih (`.pt`/`.pkl`) maupun skrip pipeline `prep.py`/`train_eval.py`; notebook melatih ulang model dari `data.npz`.

## Dataset

Sumber: [UNSW-NB15](https://research.unsw.edu.au/projects/unsw-nb15-dataset), dataset intrusi jaringan publik dari UNSW Canberra. Kedua CSV memakai 45 kolom yang sama: `id`, 39 fitur numerik, 3 fitur kategorikal (`proto`, `service`, `state`), `attack_cat`, dan `label` biner.

> **Perangkap penamaan.** `unsw_test.csv` **bukan** data uji. Berkas itu adalah partisi **training** resmi. Partisi testing resmi ada di `unsw_testing_official.csv`. Notebook memakai keduanya sesuai peran tersebut, sehingga tidak ada data uji yang bocor ke pelatihan.

### Komposisi mentah

| Kelas (`attack_cat`) | Training | Testing |
|---|---:|---:|
| Normal | 56.000 | 37.000 |
| Generic | 40.000 | 18.871 |
| Exploits | 33.393 | 11.132 |
| Fuzzers | 18.184 | 6.062 |
| DoS | 12.264 | 4.089 |
| Reconnaissance | 10.491 | 3.496 |
| Analysis | 2.000 | 677 |
| Backdoor | 1.746 | 583 |
| Shellcode | 1.133 | 378 |
| Worms (held-out) | 130 | 44 |
| **Total** | **175.341** | **82.332** |

Label biner: training 56.000 Normal / 119.341 Attack; testing 37.000 Normal / 45.332 Attack. Tidak ada sel kosong atau nilai tak hingga. Duplikat baris dengan mengabaikan `id`: 67.601 di training, 26.387 di testing.

## Protokol preprocessing

Semua langkah pembersihan dan statistik hanya di-fit pada partisi training:

1. **Deduplikasi level fitur** pada training (bukan pada testing): 74.301 baris duplikat dihapus, menyisakan 100.919 baris.
2. **Worms dikeluarkan dari training**: 121 baris dihapus. Kelas ini hanya muncul di testing (44 baris).
3. **Split 80/20 stratified** berdasarkan `attack_cat`: 80.735 train, 20.184 validation. Partisi testing resmi tetap utuh 82.332 baris.
4. **One-hot encoding** untuk `proto`/`service`/`state`, `min_frequency=100`; kategori langka digabung.
5. **Clipping persentil 0,1/99,9** untuk fitur numerik, lalu **StandardScaler**.
6. Hasil: **59 fitur** = 39 numerik + 20 one-hot, disimpan sebagai `float32` di `data.npz`.

`data.npz` berisi `X_train` (80.735×59), `X_val` (20.184×59), `X_test` (82.332×59), label biner `y_*_a`, label 9 kelas `y_*_b` (Worms = `-1`), `test_cat`, `feature_names`, dan `classes`.

## Model dan pelatihan

- **Task A — deteksi biner** (Normal vs Attack): Decision Tree baseline (`min_samples_leaf=5`) dan LSTM.
- **Task B — klasifikasi 9 kelas** (Normal + 8 kategori serangan, tanpa Worms): Decision Tree dan LSTM.
- **LSTM**: sinyal tabular 59 fitur diubah menjadi sekuens `T=8` langkah waktu; hidden size 64; hidden state terakhir dipakai untuk klasifikasi; dropout 0,2.
- **Pelatihan**: Adam (`lr=1e-3`), batch 512, maksimum 40 epoch, early stopping patience 5 berdasarkan validation loss.
- **Penanganan imbalance**: varian `none`, `class_weight`, dan `oversample` dibandingkan pada Task B; Task A memakai `none` dan `class_weight`.
- Konfigurasi `T=8`, `hidden=64` dipilih dari tuning pada validation split (macro-F1 0,9181), bukan dari test set.

## Hasil

### Task A — deteksi biner (test 82.332 baris)

| Model | Strategi | Accuracy | Macro-F1 | Weighted-F1 | Precision (macro) | Recall (macro) | FPR | FNR | Latih (s) |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Decision Tree | — | 0,8698 | 0,8648 | 0,8674 | 0,8867 | 0,8591 | 0,2469 | 0,0349 | 2,6 |
| LSTM | none | 0,8654 | 0,8587 | 0,8618 | 0,8921 | 0,8521 | 0,2788 | 0,0169 | 111,1 |
| LSTM | class_weight | 0,8634 | 0,8565 | 0,8597 | 0,8902 | 0,8500 | 0,2820 | 0,0180 | 110,5 |

LSTM menekan FNR (lebih sedikit serangan lolos) tetapi menaikkan FPR (lebih banyak trafik benign salah ditandai). Pada macro-F1, Decision Tree tetap sedikit lebih tinggi.

### Task B — klasifikasi 9 kelas (test 82.288 baris; 44 Worms dikecualikan)

| Model | Strategi | Accuracy | Macro-F1 | Weighted-F1 | Precision (macro) | Recall (macro) | FPR (Normal) | FNR (macro) | Latih (s) |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Decision Tree | none | 0,7287 | 0,4784 | 0,7610 | 0,4702 | 0,5204 | 0,2424 | 0,4796 | 2,9 |
| Decision Tree | class_weight | 0,6987 | 0,4834 | 0,7472 | 0,4907 | 0,5856 | 0,3065 | 0,4144 | 3,3 |
| LSTM | none | 0,7355 | 0,4765 | 0,7639 | 0,4577 | 0,5427 | 0,2660 | 0,4573 | 108,4 |
| LSTM | class_weight | 0,6240 | 0,4024 | 0,6902 | 0,4424 | 0,5413 | 0,4221 | 0,4587 | 101,6 |
| LSTM | oversample | 0,6795 | 0,4494 | 0,7338 | 0,4861 | 0,5653 | 0,3426 | 0,4347 | 143,5 |

Task B jauh lebih sulit daripada Task A. Kelas minoritas (Analysis, Backdoor, DoS, Shellcode) tumpang tindih secara fitur dan sangat sedikit di test. Class weighting menaikkan recall minoritas tetapi mengorbankan presisi dan FPR Normal.

### Zero-day — Worms (44 baris, tidak pernah dilatih)

| Model | Ditandai attack | Detection rate | Prediksi Task B | Benign FPR |
|---|---|---:|---|---:|
| Decision Tree | 42 / 44 | 95,45% | Exploits 26, DoS 10, Generic 6, Reconnaissance 1, Shellcode 1 | 24,69% |
| LSTM | 44 / 44 | 100,00% | Exploits 23, Shellcode 7, DoS 7, Generic 4, Reconnaissance 3 | 28,20% |

Angka ini **bukan** bukti model memahami morfologi Worms. Task B tidak memiliki kelas Worms, sehingga deteksi hanya berarti trafik tersebut tampak anomali bagi classifier biner. Pembanding base rate:

| Model | Attack base rate (seluruh test) | Recall attack non-Worms | Worms detection |
|---|---:|---:|---:|
| Decision Tree | 64,23% | 96,51% | 95,45% |
| LSTM | 66,74% | 98,20% | 100,00% |

Kedua model menandai sekitar dua pertiga partisi test sebagai attack, sehingga detection rate Worms mendekati attack rate umumnya. Detection rate tinggi mudah dicapai oleh classifier agresif dan harus dibaca bersama FPR benign serta base rate.

### Feature importance

Permutation importance LSTM pada subset test seimbang 8.000 baris (4.000 benign + 4.000 attack), metrik macro-F1:

| Rank | LSTM (Δ macro-F1) | Fitur | Decision Tree (gini) | Fitur |
|---:|---:|---|---:|---|
| 1 | 0,1434 | swin | 0,6765 | sttl |
| 2 | 0,0668 | sttl | 0,0645 | ct_srv_dst |
| 3 | 0,0498 | tcprtt | 0,0318 | sbytes |
| 4 | 0,0486 | ct_state_ttl | 0,0270 | ct_state_ttl |
| 5 | 0,0414 | dttl | 0,0199 | smean |
| 6 | 0,0399 | ct_dst_src_ltm | 0,0168 | ct_dst_src_ltm |
| 7 | 0,0369 | synack | 0,0148 | service=dns |
| 8 | 0,0275 | dwin | 0,0115 | ct_srv_src |
| 9 | 0,0259 | ct_dst_ltm | 0,0100 | synack |
| 10 | 0,0248 | ct_srv_dst | 0,0098 | tcprtt |

### Ablation sepuluh fitur teratas

Hanya 10 fitur importance teratas LSTM (`swin`, `sttl`, `tcprtt`, `ct_state_ttl`, `dttl`, `ct_dst_src_ltm`, `synack`, `dwin`, `ct_dst_ltm`, `ct_srv_dst`):

| Model | Accuracy | Macro-F1 10 fitur | Macro-F1 59 fitur | Δ macro-F1 |
|---|---:|---:|---:|---:|
| LSTM | 0,8190 | 0,8042 | 0,8565 | −0,0523 |
| Decision Tree | 0,8055 | 0,7992 | 0,8648 | −0,0656 |

## Gambar

### Kurva pelatihan LSTM

Kurva loss training dan validation selama 40 epoch.

![Kurva loss pelatihan LSTM](g9/figures/training_curve.png)

### Distribusi kelas

Sebaran kelas pada partisi training dan testing.

![Distribusi kelas](g9/figures/class_balance.png)

### Confusion matrix Task A

Deteksi biner Normal vs Attack pada partisi testing resmi.

![Confusion matrix Task A](g9/figures/confusion_taskA.png)

### Confusion matrix Task B

Klasifikasi 9 kelas; Worms tidak termasuk kelas model.

![Confusion matrix Task B](g9/figures/confusion_taskB.png)

### Feature importance

Perbandingan permutation importance LSTM dengan gini importance Decision Tree.

![Perbandingan feature importance](g9/figures/importance.png)

### Hasil yang dihitung ulang notebook

Notebook menghitung ulang importance dan confusion matrix Task B; kedua gambar ini ditulis ke `g9/notebooks/figures/`.

![Feature importance hasil hitung ulang notebook](g9/notebooks/figures/feature_importance.png)

![Confusion matrix Task B hasil hitung ulang notebook](g9/notebooks/figures/task_b_confusion_matrices.png)

## Struktur repo

```text
.
├── README.md
├── unsw_test.csv                  # partisi training resmi
├── unsw_testing_official.csv      # partisi testing resmi
└── g9
    ├── artifacts
    │   ├── audit.json
    │   └── data.npz
    ├── figures
    │   └── *.png
    ├── notebooks
    │   ├── G9_UNSW_NB15_LSTM.ipynb
    │   └── figures
    │       └── *.png
    └── results
        └── state.json
```

## Menjalankan notebook

Prasyarat: Python 3.12 dengan `numpy`, `pandas`, `scikit-learn`, `matplotlib`, `torch`, dan Jupyter.

```bash
jupyter notebook g9/notebooks/G9_UNSW_NB15_LSTM.ipynb
```

Notebook mencari `g9/artifacts/data.npz` dengan menelusuri direktori kerja ke atas, lalu memuat CSV dari root repo, `g9/results/state.json`, dan `g9/artifacts/audit.json` — semuanya sudah disertakan. Notebook melatih ulang Decision Tree dan LSTM, mencetak metrik, dan menulis gambar ke `g9/notebooks/figures/`.

Waktu eksekusi bergantung pada CPU. Sebagai gambaran, satu pelatihan LSTM pada 8 thread CPU memakan sekitar 110 detik; total notebook beberapa menit.

## Keterbatasan

- Deduplikasi level fitur menghapus 74.301 baris training; split train/validation dilakukan setelah deduplikasi.
- Worms hanya tersedia 44 baris di testing dan tidak ada di training, sehingga klaim generalisasi zero-day sangat terbatas.
- Partisi test didominasi serangan (45.332 dari 82.332 baris), sehingga accuracy dan detection rate mudah terlihat tinggi.
- Hasil terikat pada protokol pembersihan dan hyperparameter di repo ini; jangan digeneralisasi ke lalu lintas jaringan lain tanpa validasi ulang.
