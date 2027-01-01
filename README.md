# Perbandingan Akurasi Model SARIMA, GRU, dan *Hybrid* SARIMA-GRU dalam Peramalan Permintaan Listrik Harian di *Great Britain* serta Analisis Risiko Kesalahan Ramalan

Repositori ini berisi kode skripsi untuk meramal permintaan listrik harian (*National Demand*, ND) di
*Great Britain*. Tiga model dibandingkan: SARIMA, GRU, dan hybrid SARIMA-GRU. Model hybrid mengikuti pola
Zhang (2003): SARIMA menangkap pola linear, lalu GRU mempelajari sisa (residual) yang belum tertangkap
SARIMA. Ketiganya menerima informasi kalender yang setara, termasuk penanda hari libur.

Setiap notebook dijalankan berurutan dari atas ke bawah. Konfigurasi (path, proporsi data, orde,
ruang hyperparameter, seed) dikumpulkan di sel awal. Langkah analisis dibungkus dalam fungsi dan kelas
kecil yang menerima semua masukannya lewat parameter (tanpa variabel global di dalam fungsi), dilengkapi
anotasi tipe dan docstring format Google. Kode mengikuti PEP 8 (diperiksa dengan flake8, pep8-naming,
dan flake8-docstrings; panjang baris 79 karakter).

## Data

- Sumber: NESO, *Historic Demand Data* (https://www.neso.energy/data-portal/historic-demand-data).
- `data/ND_Harian_Penelitian_2019-01-01_2026-09-30.csv`: rata-rata ND harian selama 2.830 hari. Seluruh
  model dibangun dari data ini.
- `data/ND_Harian_Aktual_Oktober_2026.csv`: ND aktual 1 sampai 31 Oktober 2026. File ini baru dibaca
  setelah ramalan Oktober selesai dibuat, dan hanya dipakai untuk menilai ramalan tersebut.

Pembagian data mengikuti urutan waktu:

| Model | Train | Validation | Test |
|---|---|---|---|
| SARIMA | 80% (1 Jan 2019 s.d. 13 Mar 2025) | tidak ada | 20% (14 Mar 2025 s.d. 30 Sep 2026) |
| GRU dan hybrid | 70% | 10% (bagian akhir train) | 20% (periode yang sama dengan SARIMA) |

SARIMA tidak memerlukan data validation karena ordenya dipilih dengan AICc pada data train. GRU memerlukan
data validation untuk memilih hyperparameter dan menentukan kapan pelatihan dihentikan. Data test ketiga
model sama persis, sehingga hasilnya dapat dibandingkan secara adil.

## Isi repositori

| Folder | Isi |
|---|---|
| `data/` | Data harian yang sudah bersih |
| `pembersihan/` | Cara data mentah per setengah jam dari NESO dibersihkan dan dirata-ratakan menjadi data harian |
| `sarima/` | SARIMA(5,0,1)(2,1,2)<sub>7</sub> + Fourier tahunan K = 19 + penanda hari libur dan periode Natal pada log ND. Orde dan K dipilih bersama dengan AICc terkecil pada data train: 144 orde (p, q ≤ 3; P, Q ≤ 2) × K = 1 sampai 25, lalu p, q diperluas secara terarah sampai 5 karena pemenang awal berada di p = 3: 180 orde baru diestimasi pada K = 19, dan hanya orde yang AICc-nya dekat dengan pemenang yang dicari lagi pada K = 1 sampai 25. Totalnya 3.900 model (`pencarian_menyeluruh.csv`). Jadi, pencarian menyeluruh hanya berlaku pada ruang awal. Orde terpilih berada di batas ruang pencarian (p = 5, P = 2, Q = 2) |
| `gru/` | GRU tunggal (2 lapis × 16 unit, 55 *epoch*, *ensemble* 5 *seed*) dengan input ND 14 hari sebelumnya, suku Fourier pekanan dan tahunan, serta penanda hari libur dan periode Natal. *Hyperparameter* dipilih lewat *random search* 60 kombinasi, masing-masing dinilai dengan rata-rata RMSE *validation* dari 5 *seed* |
| `hybrid/` | Hybrid SARIMA-GRU: SARIMA di atas ditambah GRU pada residualnya (masukan residual 28 hari sebelumnya, 1 lapis × 128 unit, 64 *epoch*). Susunan masukan dan *hyperparameter* dipilih dengan cara yang sama seperti GRU tunggal. Memuat juga analisis risiko model hybrid (hasilnya di `hasil_risiko/`) |
| `perbandingan/` | Perbandingan akurasi ketiga model, patokan sederhana (`patokan_sederhana.csv`), uji Diebold-Mariano, selang 95% selisih MAE, uji bias ramalan (`uji_bias.csv`), serta risiko ketiga model (`risiko_tiga_model.csv` dan `backtest_var_tiga_model.csv`) |
| `tambahan/` | Uji ablasi yang tidak dimuat di naskah: ketiga model dengan orde dan konfigurasi yang sama, tetapi tanpa suku Fourier, penanda hari libur, dan penanda periode Natal |

Setiap folder juga memuat README singkat tentang isinya.

Pencarian orde SARIMA memakan waktu sekitar 25 jam. Notebook `sarima` tidak mengulanginya selama
`JALANKAN_PENCARIAN = False` (bawaan): hasilnya dibaca dari `pencarian_menyeluruh.csv`, dan parameter
kandidat terbaik dibaca dari `hasil_sarima/cache/kandidat_cepat/`.

Setiap folder model berisi satu notebook dan satu folder `hasil_*` untuk tabel serta grafik. Folder
`cache/` dan `model/` menyimpan model yang sudah dilatih. Dengan begitu, notebook GRU dan hybrid dapat
dijalankan ulang dalam beberapa menit tanpa melatih ulang dari awal.

Gambar yang dimuat di naskah skripsi dibuat oleh bagian terakhir notebook ("Gambar pada naskah skripsi")
dan disimpan di subfolder `gambar_naskah/`:

| Gambar naskah | Notebook | File |
|---|---|---|
| Gambar 6 sampai 11 | `sarima/` | `hasil_sarima/gambar_naskah/gambar_06_*.png` sampai `gambar_11_*.png` |
| Gambar 12 | `gru/` | `hasil_gru/gambar_naskah/gambar_12_*.png` |
| Gambar 13, 15, 16, dan 17 | `hybrid/` | `hasil_hybrid/gambar_naskah/gambar_13_*.png`, `gambar_15_*.png`, `gambar_16_*.png`, `gambar_17_*.png` |
| Gambar 14 dan 18 | `perbandingan/` | `hasil_perbandingan/gambar_naskah/gambar_14_*.png` dan `gambar_18_*.png` |

Gambar 1 sampai 4 (arsitektur GRU) diambil dari Zhang et al. (2023), dan Gambar 5 adalah diagram alur
penelitian, sehingga keduanya tidak dibuat oleh kode.

## Cara menjalankan

Jalankan notebook dengan urutan ini: `sarima`, `gru`, `hybrid`, lalu `perbandingan`. Notebook
`perbandingan` membaca hasil dari ketiga notebook sebelumnya, jadi harus dijalankan sesudahnya. Notebook
`tambahan` memakai fungsi dan hasil keempat notebook itu, jadi dijalankan terakhir.

**Google Colab (tanpa Google Drive).** Klik tautan di bawah ini. Sel pertama setiap notebook mengunduh
repositori publik ini ke `/content` di Colab, sehingga data, cache model, dan hasil notebook lain langsung
tersedia. Tidak perlu mengunggah file atau menghubungkan Google Drive.

| Notebook | Buka di Colab |
|---|---|
| SARIMA + Fourier | [SARIMA_Fourier_NESO.ipynb](https://colab.research.google.com/github/rifahannabilah11-art/perbandingan-sarima-gru-hybrid/blob/main/sarima/SARIMA_Fourier_NESO.ipynb) |
| GRU tunggal | [GRU_NESO.ipynb](https://colab.research.google.com/github/rifahannabilah11-art/perbandingan-sarima-gru-hybrid/blob/main/gru/GRU_NESO.ipynb) |
| Hybrid SARIMA-GRU dan analisis risiko | [Hybrid_SARIMA_GRU_NESO.ipynb](https://colab.research.google.com/github/rifahannabilah11-art/perbandingan-sarima-gru-hybrid/blob/main/hybrid/Hybrid_SARIMA_GRU_NESO.ipynb) |
| Perbandingan dan uji Diebold-Mariano | [Perbandingan_Model_NESO.ipynb](https://colab.research.google.com/github/rifahannabilah11-art/perbandingan-sarima-gru-hybrid/blob/main/perbandingan/Perbandingan_Model_NESO.ipynb) |
| Percobaan tambahan | [Percobaan_Tambahan_NESO.ipynb](https://colab.research.google.com/github/rifahannabilah11-art/perbandingan-sarima-gru-hybrid/blob/main/tambahan/Percobaan_Tambahan_NESO.ipynb) |

Setelah notebook terbuka, pilih *Runtime > Run all*. Sel kedua memasang versi pustaka yang dipakai dalam
penelitian (sama dengan `requirements.txt`) melalui `%pip install`. Jika ada paket yang terpasang ulang, pilih
*Runtime > Restart session*, lalu jalankan notebook dari awal; langkah ini cukup sekali. Peringatan pip
tentang `google-colab` atau `numba` boleh diabaikan. Hasil yang dibuat di Colab hilang ketika sesi Colab
berakhir; hasil resmi penelitian tetap tersimpan di repositori ini.

**Komputer sendiri.**

```bash
pip install -r requirements.txt
jupyter notebook
```

Kedua notebook di `pembersihan/` membutuhkan file mentah dari portal NESO. Notebook data penelitian
memakai `demanddata_2019-2026.csv`, dan notebook data Oktober memakai `demanddata_oktober_2026.csv`.
Kedua file itu tidak disertakan dalam repositori. Hasil bersihnya sudah tersedia di `data/`, jadi
notebook pembersihan tidak perlu dijalankan ulang.

## Hasil (MAPE, %)

| Model | Train | Test (1 langkah) | Oktober 2026 (31 hari) |
|---|---|---|---|
| SARIMA | 3,12 | 3,66 | 4,89 |
| GRU | 2,97 | 3,60 | 4,62 |
| Hybrid SARIMA-GRU | 2,95 | 3,71 | 4,97 |

*Test (1 langkah)* berarti setiap hari diramal memakai data aktual sampai hari sebelumnya.
*Oktober 2026* berarti ramalan 31 hari sekaligus, dibuat dari data sampai 30 September 2026.

Pada data test, hybrid kurang akurat daripada GRU tunggal (uji Diebold-Mariano dengan varians
Newey-West lag 7, taraf 5%: nilai-p 0,023 untuk loss kuadrat dan 0,047 untuk loss absolut). Pasangan
lain tidak berbeda signifikan. Penggabungan SARIMA dan GRU dengan demikian tidak terbukti lebih akurat
daripada model tunggalnya.

Ketiga model lebih akurat daripada tiga patokan sederhana pada data test (nilai-p < 0,001). MAPE
patokan: ND hari sebelumnya 6,21%, ND 7 hari sebelumnya 6,51%, dan ND 364 hari sebelumnya 5,92%.

Sebagai evaluasi tambahan (tidak dipakai di naskah), ramalan 31 hari juga diuji secara bergulir di
seluruh data test: setiap awal bulan model meramal sampai akhir bulan itu. MAPE-nya SARIMA 4,74%,
GRU 5,11%, dan hybrid 4,75%, dan selisihnya tidak signifikan. Rinciannya ada di bagian akhir setiap notebook dan di
notebook `perbandingan`.

## Analisis risiko kesalahan ramalan

Rincian untuk model hybrid ada di notebook `hybrid`, dan perbandingan ketiga model ada di notebook
`perbandingan`. Galat dihitung sebagai e = aktual - ramalan. Nilai e positif
berarti *underforecast* (ramalan terlalu rendah, sehingga pasokan berisiko kurang). Nilai e negatif
berarti *overforecast* (ramalan terlalu tinggi, sehingga pasokan berlebih).

- Galat yang dianalisis adalah galat ramalan 1 langkah pada data test (566 hari).
- VaR dan Expected Shortfall (ES) 95% dan 99% dihitung untuk kedua arah pada ketiga model. Untuk
  model hybrid, keduanya juga dirinci menurut musim dingin (Desember sampai Februari) dan Maret sampai November. Penaksirnya statistik terurut menurut
  Acerbi & Tasche (2002): w = floor(n(1 - p)), VaR adalah kerugian terbesar ke-w, dan ES adalah rata-rata
  w kerugian terbesar.
- Batas VaR harian dihitung dari galat yang sudah diketahui sampai hari sebelumnya. Batas ini kemudian
  diuji dengan uji Kupiec (1995) dan uji Christoffersen (1998).
  Hasilnya, ke-12 batas VaR (3 model × 95%/99% × *underforecast*/*overforecast*) tidak ditolak oleh
  kedua uji pada taraf 5%.
