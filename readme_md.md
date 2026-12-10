# Tugas UAS Machine Learning: K-Means, PCA, & Q-Learning

Repositori ini berisi penyelesaian Tugas Ujian Akhir Semester (UAS) mata kuliah **Machine Learning** dengan implementasi algoritma secara mandiri (*from scratch*) menggunakan `NumPy`, `Pandas`, dan `Matplotlib`.

## 👤 Identitas Mahasiswa
* **Nama:** Obensius Baru
* **NIM:** 241011400377
* **Kelas:** Reg B 
* **Random State:** `77` (2 digit terakhir NIM)

---

## 📂 Struktur Repositori
```text
uas-machine-learning-241011400377/
├── README.md            # Identitas dan ringkasan hasil pengerjaan
├── tugas_UAS.ipynb      # Notebook utama yang sudah dijalankan lengkap (Run All)
├── Kopi_Data.csv        # Dataset segmentasi pelanggan kedai kopi (120 data, 2 fitur)
├── Smartphone_Data.csv  # Dataset spesifikasi smartphone (120 data, 7 fitur)
└── Maze_Map.csv         # Peta labirin 7x9 untuk Q-Learning
```

---

## 📊 Ringkasan Hasil Pengerjaan

### 1. Bagian A – K-Means Clustering (`Kopi_Data.csv`)
* **Scaling:** `mean_ = [13.125, 63.925]`, `std_ = [6.9935, 35.1006]`.
* **Jumlah Cluster Terpilih ($K$):** **$K = 4$** (konsisten berdasarkan patahan *Elbow Method* dengan inertia `23.6910` dan puncak tertinggi *Silhouette Score* sebesar **`0.6325`**).
* **Profil 4 Segmen Pelanggan:**
  * **Cluster 0 – Pelanggan Reguler Seimbang (31 pelanggan):** Rata-rata kunjungan `13,87` kali/bulan, belanja `Rp 75,81 ribu`.
  * **Cluster 1 – Sultan / High-Spender (24 pelanggan):** Rata-rata kunjungan `10,33` kali/bulan, belanja `Rp 121,79 ribu`.
  * **Cluster 2 – Pelanggan Harian Hemat (35 pelanggan):** Rata-rata kunjungan `21,80` kali/bulan, belanja `Rp 27,91 ribu`.
  * **Cluster 3 – Pelanggan Kasual / Jarang (30 pelanggan):** Rata-rata kunjungan `4,47` kali/bulan, belanja `Rp 47,37 ribu`.
* **Prediksi Pelanggan Baru:** `P1` $\rightarrow$ Cluster 2, `P2` $\rightarrow$ Cluster 3, `P3` $\rightarrow$ Cluster 1, `P4` $\rightarrow$ Cluster 0, `P5` $\rightarrow$ Cluster 1 *(posisi paling meragukan/borderline antara Cluster 1 dan Cluster 0)*.

### 2. Bagian B – PCA + K-Means (`Smartphone_Data.csv`)
* **Explained Variance Ratio:**
  * **PC1:** `44.52%` (merepresentasikan tingkat spesifikasi & harga: `Harga`, `RAM`, `Storage`, `Kamera`).
  * **PC2:** `34.43%` (merepresentasikan ukuran fisik & daya: `Berat`, `Baterai`, `Layar`).
  * **Kumulatif 2 Komponen:** **`78.95%`** (dibutuhkan **3 komponen** untuk mencapai $\ge 80\%$, yakni `85.81%`).
* **Jumlah Cluster Terpilih ($K$):** **$K = 4$** (*Silhouette Score* pada ruang PCA = **`0.7114`**, inertia = `57.9872`). Perbandingan dengan K-Means pada 7 fitur penuh menunjukkan **119 dari 120 data** terklaster secara identik.
* **Profil 4 Segmen Smartphone:**
  * **Cluster 0 – Mid-Range Ringkas / Camera-Centric (31 unit):** Harga rata-rata `Rp 4,94 juta`, bodi paling ringan (`177,65 g`), kamera `86,26 MP`.
  * **Cluster 1 – Flagship Premium (29 unit):** Harga rata-rata `Rp 14,51 juta`, RAM `14,48 GB`, kamera `127,59 MP`.
  * **Cluster 2 – Entry-Level / Budget (30 unit):** Harga rata-rata `Rp 1,56 juta`, RAM `3,23 GB`, storage `45,87 GB`.
  * **Cluster 3 – Gaming / Phablet Baterai Jumbo (30 unit):** Harga rata-rata `Rp 7,92 juta`, RAM `14,13 GB`, baterai `6228,33 mAh`, layar `6,79 inci`.
* **Prediksi Smartphone Baru:** `H1` $\rightarrow$ Cluster 2 (*Entry-Level*), `H2` $\rightarrow$ Cluster 1 (*Flagship*), `H3` $\rightarrow$ Cluster 3 (*Gaming/Phablet*), `H4` $\rightarrow$ Cluster 0 (*Mid-Range Ringkas*).

### 3. Bagian C – Reinforcement Learning: Q-Learning (`Maze_Map.csv`)
* **Performa Training (500 Episode, `mud_reward = -10`):** Rata-rata reward meningkat dari **`-44.90`** (50 episode awal) menjadi **`+10.32`** (50 episode akhir). Agent mulai konsisten mencapai `G` sejak **episode ke-201**.
* **Jalur Optimal yang Dipelajari (`agent.play()`):**
  * **Rute:** `[(0,0) → (1,0) → (2,0) → (2,1) → (2,2) → (3,2) → (4,2) → (4,1) → (4,0) → (5,0) → (6,0)]`
  * **Jumlah Langkah:** **10 langkah** (memutar menghindari lumpur di `(3,1)`).
  * **Total Reward:** **`+11`**.
* **Eksperimen Reward Lumpur:** Agent memilih melewati lumpur (8 langkah) saat `mud_reward = -1` (`reward = +13`) dan `-2` (`reward = +12`), lalu beralih memutar menghindari lumpur (10 langkah, `reward = +11`) saat `mud_reward = -5` dan `-10`.

### 4. Bonus – Perbandingan dengan `scikit-learn`
* Hasil implementasi `NumPy` **identik 100%** dengan `scikit-learn` pada nilai *inertia* (`23.691007`), *silhouette score* (`0.632517`), *explained variance ratio* (`[0.445208, 0.344265]`), serta pembagian anggota cluster.
