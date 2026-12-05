# Implementation Plan: Integrasi Komputasional 5 Jurnal Geosains–AI

Dokumen ini merinci rencana teknis implementasi gabungan lima jurnal ke dalam satu *executable Jupyter Notebook* ([program.ipynb](./program.ipynb)) berbasis data sintetis berparameter fisika nyata, beserta strategi verifikasi dan peta jalan pengembangan untuk data observasi riil.

---

## 1. Tujuan & Prinsip Arsitektur

* **Target Utama:** Membangun 1 file notebook terstruktur ([program.ipynb](./program.ipynb)) yang mengeksekusi simulasi numerik, algoritma AI/ML, dan visualisasi diagnostik untuk **seluruh 5 jurnal** secara *end-to-end* pada environment lokal (`D:\conda_envs\srpy\python.exe`).
* **Batasan Lingkungan & Solusi Reproduksibilitas:**
  * Environment lokal menyediakan Python `3.9.25` dengan pustaka ilmiah inti: `numpy`, `scipy`, `matplotlib`, `PIL`, dan `jupyter_client` (tanpa `pandas`, `scikit-learn`, `xgboost`, `tensorflow`).
  * **Strategi:** Seluruh algoritma diimplementasikan secara transparan menggunakan `numpy` + `scipy` (termasuk Genetic Algorithm, Fuzzy Weighted $k$-NN, Savitzky-Golay + Bootstrap, 2D FFT/PSF Convolution, Mohr-Coulomb Stress Tensor Inversion, serta Gradient Boosted Regression Trees & Sequence Harmonic/MLP Regressor untuk GNSS) sehingga notebook 100% dapat dijalankan ulang (*reproducible*) tanpa dependensi eksternal tambahan.

```text
[Setup & Seed Global]
   ├──► Modul 1: Petrophysics AI (GA Shaly Sw + GA Dts + Fuzzy k-NN Permeability/LQC + Risk Matrix)
   ├──► Modul 2: Topside Ionosphere (Eq. 3–4 cgs + 1°×1° Binning + Savitzky-Golay + Bootstrap + IRI Residual)
   ├──► Modul 3: Seismic Resolution (λ/4, λ/2, λ/30 + Model Sesar 2D + Konvolusi PSF 40 Hz vs 150 Hz)
   ├──► Modul 4: Tectonophysics STI (FMS Kaverina + STRESSINVERSE Mohr-Coulomb + R, φ, R', SHmax)
   └──► Modul 5: GNSS ML Time Series (N/E/U Sintetik + Window 21d + GBDT & Sequence Regressor + ROC 5/10/20 mm)
          │
          ▼
[Eksekusi Kernel & Ekspor Figur] ──► Kompilasi Presentasi Akhir (presentasi_5_jurnal.pptx)
```

---

## 2. Rancangan Teknis per Modul

### Modul 1 — Petrofisika AI & Risk Assessment (Cuddy, 2021)
* **Generator Data Sintetis:**
  * Simulasi 300 titik kedalaman log sumur ($GR$, $RHOB$, $NPHI$, $Dtc$, $Mlith$, $V_{sh}$, $\phi$, $R_w=0.05\ \Omega\cdot\text{m}$) dengan penambahan *geological outliers* (2 lapisan *coal/calcite stringers*) serta *washout zone* buatan pada $RHOB$.
  * Nilai *ground-truth* $R_t$ dihasilkan dengan $m_{\text{true}}=2.214, n_{\text{true}}=1.751, b_{\text{true}}=0.35, c_{\text{true}}=1.40$ + derau pengukuran.
  * Data permeabilitas $K$ bimodal (2 fasies utama + *core* acuan) untuk perbandingan AI vs *Least Squares*.
* **Algoritma yang Diimplementasikan:**
  1. *Genetic Algorithm* (populasi 60, 120 generasi, mutasi pengali adaptif $0.8\text{–}1.2$ menyusut, *linear ranking*, *cloning*, *coefficient merging*) meminimalkan *fitness function* $L_1$ (Eq. 1) untuk mengekstrak $[m, n, b, c]$.
  2. *Fuzzy Weighted Euclidean $k$-NN* untuk prediksi permeabilitas bimodal & deteksi/perbaikan zona *washout* $RHOB$ (LQC), dibandingkan dengan regresi *least squares* ($L_2$).
* **Verifikasi & Output:** Konvergensi error $L_1$, perbandingan $[m,n]$ hasil evolusi vs acuan paper ($2.214, 1.751$), histogram distribusi bimodal $K$, serta kurva LQC perbaikan $RHOB$.

### Modul 2 — Konduktivitas Paralel Ionosfer Topside (Giannattasio et al., 2021)
* **Generator Data Sintetis:**
  * Simulasi grid global QD Latitude ($-90^\circ$ s.d. $+90^\circ$) $\times$ MLT ($0\text{–}24\text{ h}$) beresolusi $1^\circ \times 1^\circ$ berisi medan $n_e(10^3\text{–}10^6\text{ cm}^{-3})$ dan $T_e(900\text{–}4500\text{ K})$ pada dua skenario: $\text{F10.7}$ Tinggi ($141.7\text{ sfu}$) vs Rendah ($69.7\text{ sfu}$), serta Tenang ($\text{AE}<50\text{ nT}$) vs Terganggu ($\text{AE}>150\text{ nT}$) termasuk efek *morning overshoot*, *polar cusp*, dan *mid-latitude trough* ($\sim 60^\circ$ QD Lat).
* **Algoritma yang Diimplementasikan:**
  1. Evaluasi analitik $\nu_{ei}$ (Eq. 3) dan $\sigma_\parallel$ (Eq. 4) dalam satuan cgs.
  2. *Median binning*, filter 1D *Savitzky-Golay* orde 4 dengan *window* 17 titik (`scipy.signal.savgol_filter`), dan estimasi ketidakpastian *bootstrap* 1.000 iterasi (60% subsample).
  3. Perhitungan rasio asimetri $\sigma_{\parallel, \text{AE}>150}/\sigma_{\parallel, \text{AE}<50}$ dan residu $\Delta\sigma_\parallel = \sigma_{\parallel,\text{Swarm}} - \sigma_{\parallel,\text{IRI}}$.
* **Verifikasi & Output:** Nilai $\sigma_\parallel$ berada pada rentang fisis $0.6\text{–}6.0\times 10^{11}\text{ s}^{-1}$; grafik membuktikan penguatan $\sigma_\parallel$ malam hari saat $\text{F10.7}$ rendah dan puncak residu di pita $\sim 60^\circ$ QD Lat.

### Modul 3 — Resolusi Seismik & Pemodelan 2D PSF (Faleide et al., 2021)
* **Generator Model Geologi 2D:**
  * Grid $950\text{ m} \times 160\text{ m}$ ($\Delta x = 2\text{ m}, \Delta z = 0.5\text{ m}$) berisi 6 lapisan stratigrafi ($V_p = 2200\text{–}3100\text{ m/s}$, $\rho = 2.05\text{–}2.45\text{ g/cm}^3$) yang terpotong dua segmen sesar normal berjarak rapat (*splay/relay* dengan *throw* bervariasi $4\text{–}35\text{ m}$ dan kemiringan $40^\circ\text{–}60^\circ$, mereplikasi F1a/F1b & F2a/F2b).
* **Algoritma yang Diimplementasikan:**
  1. Perhitungan otomatis $\lambda, \lambda/4, \lambda/2, \lambda/30$ pada $f_0 = 40\text{ Hz}$ (konvensional) vs $f_0 = 150\text{ Hz}$ (*P-Cable high-res*).
  2. Komputasi reflektivitas kontras impedansi akustik + filter PSDM 2D di domain $(k_x, k_z)$ dengan batas dip iluminasi $\le 45^\circ$ dan spektrum wavelet Ricker $40\text{ Hz}$ vs $150\text{ Hz}$.
  3. Transformasi $\text{PSF} = \mathcal{F}^{-1}\{\text{Filter}\}$ dan konvolusi 2D (`scipy.signal.fftconvolve`) + *coloured noise* + *difference plot*.
* **Verifikasi & Output:** Visualisasi jelas memperlihatkan dua sesar rapat melebur menjadi **apparent fault-tip monocline** pada $40\text{ Hz}$ ($\lambda/4 \approx 16\text{ m}$) tetapi terurai tajam pada $150\text{ Hz}$ ($\lambda/4 \approx 4.3\text{ m}$).

### Modul 4 — Inversi Tensor Tegangan Tektonofisika (Babu et al., 2024)
* **Generator Katalog FMS Sintetis:**
  * Simulasi 3 zona representatif dari makalah: (a) Hindukush Dangkal (`<70 km`, $\text{SH}_{\max}\approx 135^\circ$, kompresi), (b) Hindukush Dalam (`160–300 km`, $\text{SH}_{\max}\approx 176^\circ$, kompresi radial $R'\approx 2.7$), dan (c) Kaurik–Chango Rift (`KCFZ`, $\text{SH}_{\max}\approx 154^\circ$, ekstensi $R'\approx 0.2$), masing-masing 40–60 FMS dengan ambiguitas bidang nodal diacak + derau sudut slip $\pm 12^\circ$.
* **Algoritma yang Diimplementasikan:**
  1. Klasifikasi 7 tipe sesar (`R, R-SS, SS-R, SS, SS-N, N-SS, N`) & proyeksi diagram Kaverina.
  2. Inversi Tensor Tegangan Iteratif gaya `STRESSINVERSE` (20 iterasi, evaluasi kriteria ketidakstabilan Mohr-Coulomb pada kedua bidang nodal untuk memilih bidang sesar sejati, pencarian grid $R \in [0,1]$ step `0.025`, $\mu \in [0.2,0.8]$ step `0.05`).
  3. Perhitungan $\phi = 1-R$, $R'$ (normal/strike-slip/reverse), dan $\text{SH}_{\max}$ (Lund & Townend, 2007).
* **Verifikasi & Output:** Pemulihan sumbu utama $\sigma_1, \sigma_2, \sigma_3$, nilai $R'$, rotasi $\text{SH}_{\max} \sim 41^\circ\text{–}42^\circ$ antara Hindukush dangkal dan dalam, serta *misfit angle* rata-rata $< 25^\circ$.

### Modul 5 — Analisis Time Series GNSS dengan ML (Özbey et al., 2024)
* **Generator Data Sintetis:**
  * Simulasi 13,5 tahun data harian ($4.930$ hari) komponen N/E/U dengan tren tektonik linear ($+18\text{ mm/yr}$), harmonik tahunan & semi-tahunan, *Common Mode Error* (CME), *white/colored noise* ($\sigma \approx 1.8\text{ mm}$), 3% *missing data* (interpolasi linear), dan 14 event loncatan koseismik dengan magnitudo bervariasi ($4\text{–}28\text{ mm}$).
* **Algoritma yang Diimplementasikan:**
  1. Segmentasi *sliding window* **21 hari (step 10 hari)** dan ekstraksi fitur Tabel 1 (Mean, Std, Skew, Kurtosis, komponen FFT, slope linear/polinomial, Min, Max, Range).
  2. **Tahap 1:** Model regresi latar berbasis GBDT (*Gradient Boosted Decision Trees* murni `numpy`) dan model deret waktu periodik-sekuensial (*Ridge-Fourier + MLP Neural Net* `scipy/numpy`) dengan *chronological split* (70% Train / 15% Val / 15% Test), dievaluasi dengan MAE, RMSE, $R^2$ (Eqs. 1–3).
  3. **Tahap 2:** Standardisasi residual ($\mu=0, \sigma=1$), deteksi diskontinuitas pada ambang **5 mm, 10 mm, dan 20 mm**, komputasi matriks konfusi ($TP/TP'/FP/FN$), Precision, Recall, F1, FPR (Eqs. 4–7), dan kurva ROC-AUC.
* **Verifikasi & Output:** Perbandingan MAE/RMSE/$R^2$ Tahap 1, grafik dekomposisi tren–musiman–residual, kurva ROC-AUC tiga ambang yang membuktikan **10 mm sebagai ambang optimal**, serta tabel metrik deteksi.

---

## 3. Rencana Eksekusi & Kriteria Penerimaan (*Acceptance Criteria*)

| Fase | Aktivitas | Kriteria Penerimaan |
| :--- | :--- | :--- |
| **Fase 1** | Verifikasi runtime `srpy` dan dependensi | `numpy`, `scipy`, `matplotlib`, `jupyter_client` terverifikasi berjalan tanpa galat |
| **Fase 2** | Penulisan & eksekusi lengkap `program.ipynb` | Semua sel kode dieksekusi di kernel Jupyter nyata (`0` error), menghasilkan output numerik & figur tersemat di dalam `.ipynb` |
| **Fase 3** | Generasi figur komposit & kompilasi `presentasi_5_jurnal.pptx` | File `.pptx` terbuka valid, memuat 11–13 slide terstruktur mencakup sintesis 5 jurnal + grafik aktual hasil simulasi |
| **Fase 4** | Audit akhir kelengkapan tugas | Folder kerja bersih dan memuat tepat 6 file deliverables baru sesuai [Perintah Tugas.txt](./Perintah%20Tugas.txt) |
