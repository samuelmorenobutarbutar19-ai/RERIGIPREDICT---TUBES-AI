# RERIGIPREDICT – Sistem Prediksi Kelulusan Mahasiswa

**RERIGIPREDICT** (*Decision Tree Analytics*) adalah aplikasi web interaktif berbasis **Decision Tree Classifier (CART – Gini Impurity)** untuk memprediksi potensi kelulusan mahasiswa, mengelola data akademik, melakukan audit kualitas dataset otomatis, mengevaluasi performa model terhadap *Majority Class Baseline* pada 5 *random seed*, serta mencetak laporan evaluasi akademik.

---

## Struktur Repository

```text
RERIGIPREDICT/
├── dataset/
│   └── dataset_mahasiswa.csv      # Dataset akademik mahasiswa (n = 2.340 baris valid)
├── hasil/
│   ├── laporan_evaluasi.pdf       # Luaran cetak PDF dari menu Laporan ("Laporan Evaluasi Model & Baseline")
│   └── perhitungan_manual.pdf     # Dokumen perhitungan manual rumus Gini Impurity, Confusion Matrix, & Test Oracle
├── index.html                     # Kode sumber utama aplikasi web RERIGIPREDICT
└── README.md                      # Dokumentasi proyek
```

---

## Fitur & Menu Utama pada Aplikasi Web (`index.html`)

Aplikasi web memiliki 8 menu navigasi utama di *sidebar* kiri serta tombol pintasan **Prediksi Cepat** di *header*:

1. **Dashboard**
   - Menampilkan 4 kartu ringkasan KPI (*Total Mahasiswa*, *Prediksi Lulus*, *Prediksi Tidak Lulus*, dan *Akurasi Model CART*).
   - Menyediakan grafik interaktif **Chart.js** dengan 3 mode pilihan: *Perbandingan Lulus & Tidak Lulus*, *Distribusi IPK Mahasiswa*, dan *Statistik per Program Studi*.
   - Menampilkan panel **Aktivitas Prediksi Terbaru**.
2. **Data Mahasiswa**
   - Manajemen data mahasiswa lengkap (**+ Tambah Mahasiswa**, **Edit**, **Hapus**), filter berdasarkan **NIM/Nama**, **Program Studi**, dan **Semester**.
   - Setiap penambahan/penyuntingan mahasiswa maupun klik tombol **Prediksi Semua** otomatis menjalankan klasifikasi model CART dan mencatat hasilnya ke **Riwayat Prediksi**.
3. **Prediksi Kelulusan**
   - Form prediksi individu yang dapat diisi manual maupun dipilih langsung dari daftar **Mahasiswa Terdaftar**.
   - Menggunakan 5 fitur utama: `IPK (0.00–4.00)`, `Total SKS`, `Nilai Rata-Rata (0–100)`, `Kehadiran (%)`, dan `Jumlah Mata Kuliah Mengulang`.
   - Menampilkan hasil klasifikasi (`Lulus` / `Tidak Lulus`), **Probabilitas Lulus vs Tidak Lulus**, serta **Decision Path (Jalur Keputusan Aktual)** langkah demi langkah.
4. **Dataset**
   - Mendukung unggah file CSV (**Upload CSV**) baik format standar `RERIGIPREDICT` maupun CSV mentah **UCI Dataset ID 697** (pemisah `,` maupun `;`).
   - Melakukan **Audit Kualitas Data & Anti-Leakage** secara otomatis (*Total Baris Mentah*, *Baris Valid*, *Baris Invalid / Disaring*, *Duplikat Dihapus*, *Kelas Lulus*, dan *Kelas Tidak Lulus*) sebelum melakukan *stratified train/test split* ($75\% : 25\%$).
5. **Evaluasi & Validasi**
   - **Perbandingan Performa Model vs Baseline (5 Random Seed):** Membandingkan `Decision Tree (CART-GINI-D4)` terhadap `Baseline (Majority Class)` pada 5 *seed* (`42, 7, 21, 99, 123`) dengan metrik `Mean ± SD`.
   - **Confusion Matrix & Metrik Per Kelas:** Menampilkan tabel `TN`, `FP`, `FN`, `TP` beserta *Precision*, *Recall*, dan *F1-Score* untuk kelas *Lulus* maupun *Tidak Lulus*.
   - **Verifikasi Kasus Uji Manual (Test Oracle):** Menguji otomatis 6 sampel representatif (`ORACLE_TEST_CASES`) dan membandingkan status kesesuaiannya (`Sesuai` / `Selisih`).
6. **Riwayat Prediksi**
   - Mencatat seluruh riwayat prediksi (baik dari form individu, tambah/edit mahasiswa, maupun *Prediksi Semua*) lengkap dengan pencarian, filter hasil (`Lulus`/`Tidak Lulus`), filter tanggal, pengurutan (`Terbaru`/`Terlama`), dan pop-up **Detail** jalur keputusan.
7. **Laporan**
   - Menyediakan 4 tombol ekspor dan cetak dokumen:
     - **Export Data Mahasiswa (CSV)**
     - **Export Dataset Aktif (CSV)**
     - **Export Riwayat Prediksi (CSV)**
     - **Laporan Evaluasi Model & Baseline (PDF)** dengan jendela cetak A4 khusus (*Cetak / Simpan PDF*).
8. **Pengaturan**
   - Menampilkan identitas aplikasi (`Versi 1.1.0`), ringkasan konfigurasi model aktif (`CART-GINI-D4`), serta tombol **Reset Semua Data & Kosongkan Penyimpanan** (`localStorage`).

---

## Ringkasan Hasil Evaluasi Model (`dataset_mahasiswa.csv`)

Hasil pengujian aktual pada `dataset_mahasiswa.csv` ($n = 2.340$ baris valid; *Split* Train $1.755$ [Lulus $1.198$, Tidak Lulus $557$] / Test $585$ [Lulus $399$, Tidak Lulus $186$]):

| Model | Accuracy (Mean ± SD) | Precision (Mean ± SD) | Recall (Mean ± SD) | F1-Score (Mean ± SD) |
| :--- | :---: | :---: | :---: | :---: |
| **Baseline (Majority Class)** | `68.21% ± 0.00%` | `68.21% ± 0.00%` | `100.00% ± 0.00%` | `81.10% ± 0.00%` |
| **Decision Tree (`CART-GINI-D4`)** | **`86.46% ± 0.96%`** | **`86.52% ± 1.37%`** | **`94.99% ± 1.34%`** | **`90.54% ± 0.62%`** |

- **Confusion Matrix (Seed Utama 42):** `TN = 122`, `FP = 64`, `FN = 18`, `TP = 381`
- **Metrik Seed 42 (Kelas Lulus):** Accuracy = **`85.98%`**, Precision = **`85.62%`**, Recall = **`95.49%`**, F1-Score = **`90.28%`**
- **Metrik Seed 42 (Kelas Tidak Lulus):** Precision = **`87.14%`**, Recall = **`65.59%`**, F1-Score = **`74.85%`**

---

## Cara Menjalankan Aplikasi

1. **Secara Online (GitHub Pages):** Buka tautan GitHub Pages repository ini langsung melalui browser (Google Chrome, Microsoft Edge, atau Firefox).
2. **Secara Lokal (Offline):**
   - Unduh repository ini atau jalankan:
     ```bash
     git clone https://github.com/USERNAME_ANDA/RERIGIPREDICT.git
     ```
   - Buka file **`index.html`** di browser.
   - Masuk ke menu **Dataset** $\rightarrow$ klik **Upload CSV** $\rightarrow$ pilih file `dataset/dataset_mahasiswa.csv` agar model aktif dan seluruh statistik serta evaluasi langsung tampil.