# Perhitungan Manual Klasifikasi Decision Tree (CART)

**Sistem:** RERIGIPREDICT  
**Algoritma:** Classification and Regression Trees (CART) dengan Kriteria *Gini Impurity*  
**Konfigurasi Model:** `CART-GINI-D4` (`maxDepth = 4`, `minSamplesSplit = 5`, `seed = 42`)  
**Dataset Aktif:** `dataset_mahasiswa.csv` ($n = 2.340$ baris valid; Split Train $1.755$ / Test $585$)

---

## 1. Formula Matematis Algoritma CART

### A. Gini Impurity pada Node $t$
$$G(t) = 1 - \sum_{i=1}^{C} p_i^2 = 1 - \left(p_{\text{Lulus}}^2 + p_{\text{Tidak Lulus}}^2\right)$$

dengan:
- $p_{\text{Lulus}} = \frac{N_{\text{Lulus}}}{N_{\text{total}}}$
- $p_{\text{Tidak Lulus}} = \frac{N_{\text{Tidak Lulus}}}{N_{\text{total}}}$

### B. Weighted Gini Impurity Setelah Pembelahan (*Split*)
$$\text{Gini}_{\text{split}}(A, \theta) = \frac{N_{\text{kiri}}}{N_{\text{total}}} G(t_{\text{kiri}}) + \frac{N_{\text{kanan}}}{N_{\text{total}}} G(t_{\text{kanan}})$$

### C. Gini Gain ($\Delta G$)
$$\Delta G = G(t_{\text{induk}}) - \text{Gini}_{\text{split}}(A, \theta)$$

Algoritma memilih pasangan fitur $A$ dan titik potong (*threshold*) $\theta$ yang menghasilkan nilai $\Delta G$ terbesar.

---

## 2. Contoh Perhitungan Pembelahan Node (*Splitting*)

Misalkan pada sebuah node pelatihan terdapat $N = 10$ sampel mahasiswa dengan komposisi **5 Lulus** dan **5 Tidak Lulus**, serta kandidat *threshold* fitur **IPK** $\le 2.85$:

1. **Gini Impurity Node Induk:**
   $$G(t_{\text{induk}}) = 1 - \left(\left(\frac{5}{10}\right)^2 + \left(\frac{5}{10}\right)^2\right) = 1 - (0.25 + 0.25) = 0.5000$$

2. **Cabang Kiri ($\text{IPK} \le 2.85$):** terdapat $5$ sampel (**0 Lulus**, **5 Tidak Lulus**)
   $$G(t_{\text{kiri}}) = 1 - \left(\left(\frac{0}{5}\right)^2 + \left(\frac{5}{5}\right)^2\right) = 1 - (0 + 1) = 0.0000$$

3. **Cabang Kanan ($\text{IPK} > 2.85$):** terdapat $5$ sampel (**5 Lulus**, **0 Tidak Lulus**)
   $$G(t_{\text{kanan}}) = 1 - \left(\left(\frac{5}{5}\right)^2 + \left(\frac{0}{5}\right)^2\right) = 1 - (1 + 0) = 0.0000$$

4. **Weighted Gini & Gini Gain:**
   $$\text{Gini}_{\text{split}} = \frac{5}{10}(0.0000) + \frac{5}{10}(0.0000) = 0.0000$$
   $$\Delta G = 0.5000 - 0.0000 = 0.5000$$

Karena $G(t_{\text{kiri}}) = 0$ dan $G(t_{\text{kanan}}) = 0$ (*pure leaf*), pembelahan berhenti dan menghasilkan aturan keputusan:
- **JIKA** $\text{IPK} \le 2.85$ **MAKA** Prediksi = `Tidak Lulus` ($p_{\text{Lulus}} = 0.00$)
- **JIKA** $\text{IPK} > 2.85$ **MAKA** Prediksi = `Lulus` ($p_{\text{Lulus}} = 1.00$)

---

## 3. Perhitungan Manual Metrik Evaluasi Aktual (*Confusion Matrix* Seed 42)

Berdasarkan hasil pengujian pada data uji ($N_{\text{test}} = 585$: `Lulus` = $399$, `Tidak Lulus` = $186$) yang tercatat pada menu **Evaluasi & Validasi**:

- **True Positive ($TP$):** $381$ (Aktual `Lulus`, Prediksi `Lulus`)
- **True Negative ($TN$):** $122$ (Aktual `Tidak Lulus`, Prediksi `Tidak Lulus`)
- **False Positive ($FP$):** $64$ (Aktual `Tidak Lulus`, Prediksi `Lulus`)
- **False Negative ($FN$):** $18$ (Aktual `Lulus`, Prediksi `Tidak Lulus`)

### Perhitungan Manual:

1. **Accuracy:**
   $$\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN} = \frac{381 + 122}{381 + 122 + 64 + 18} = \frac{503}{585} = 0.8598 \quad (\mathbf{85.98\%})$$

2. **Precision (Kelas Lulus):**
   $$\text{Precision}_{\text{Lulus}} = \frac{TP}{TP + FP} = \frac{381}{381 + 64} = \frac{381}{445} = 0.8562 \quad (\mathbf{85.62\%})$$

3. **Recall / Sensitivity (Kelas Lulus):**
   $$\text{Recall}_{\text{Lulus}} = \frac{TP}{TP + FN} = \frac{381}{381 + 18} = \frac{381}{399} = 0.9549 \quad (\mathbf{95.49\%})$$

4. **F1-Score (Kelas Lulus):**
   $$\text{F1-Score}_{\text{Lulus}} = \frac{2 \times \text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}} = \frac{2 \times 0.8562 \times 0.9549}{0.8562 + 0.9549} = \frac{1.6352}{1.8111} = 0.9028 \quad (\mathbf{90.28\%})$$

5. **Perbandingan dengan Majority Baseline (5 Random Seed: `42, 7, 21, 99, 123`):**
   - **Majority Baseline:** Accuracy = $68.21\% \pm 0.00\%$, F1-Score = $81.10\% \pm 0.00\%$
   - **Decision Tree (`CART-GINI-D4`):** Accuracy = $86.46\% \pm 0.96\%$, F1-Score = $90.54\% \pm 0.62\%$
   - **Selisih Peningkatan Akurasi:** $+18.25\%$ di atas baseline (Model tervalidasi unggul).

---

## 4. Verifikasi 6 Kasus Uji Manual (*Test Oracle* – Bagian V.A Tabel 2)

Perbandingan antara ekspektasi aturan batas teoritis (*manual oracle*) dengan keluaran pohon keputusan terlatih (`CART-GINI-D4`) pada dataset `dataset_mahasiswa.csv`:

| No | Kasus Uji | IPK | Total SKS | Nilai Rata-Rata | Kehadiran (%) | MK Mengulang | Ekspektasi Teoritis | Hasil Program (`CART-GINI-D4`) | Status |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | Sampel Uji 1 (Kuat Lulus) | $3.75$ | $144$ | $88$ | $96\%$ | $0$ | **Lulus** | **Lulus** | Sesuai |
| 2 | Sampel Uji 2 (Lulus Moderat) | $3.18$ | $134$ | $76$ | $85\%$ | $1$ | **Lulus** | **Lulus** | Sesuai |
| 3 | Sampel Uji 3 (Batas Bawah Lulus) | $3.05$ | $130$ | $73$ | $82\%$ | $2$ | **Lulus** | **Lulus** | Sesuai |
| 4 | Sampel Uji 4 (Batas Atas Tidak Lulus) | $2.65$ | $115$ | $66$ | $75\%$ | $3$ | **Tidak Lulus** | **Lulus** | Selisih\* |
| 5 | Sampel Uji 5 (Risiko Tinggi) | $2.25$ | $96$ | $59$ | $66\%$ | $5$ | **Tidak Lulus** | **Lulus** | Selisih\* |
| 6 | Sampel Uji 6 (Kritis) | $1.90$ | $86$ | $54$ | $60\%$ | $6$ | **Tidak Lulus** | **Tidak Lulus** | Sesuai |

> **\*Catatan Analisis Error (Bagian V.D):** Pada dataset riil UCI ($n = 2.340$), ambang batas (*threshold*) kelulusan pada skala nilai akademik Portugal berada pada rentang IPK $\approx 2.00\text{–}2.20$ dan SKS $\approx 90\text{–}100$, sehingga sampel batas sintetis nomor 4 dan 5 masih masuk ke daun klasifikasi `Lulus` oleh pohon terlatih.