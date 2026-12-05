---
name: geoscience-ai-5-journals
description: >-
  Runbook dan workflow terpadu untuk analisis, pemodelan fisika, simulasi komputasional,
  dan implementasi AI/ML dari lima jurnal geosains & geofisika (Petrofika AI, Konduktivitas
  Ionosfer Topside, Resolusi Seismik & Sesar, Tektonofisika Stress Tensor Himalaya-Karakoram-Tibet,
  dan Time Series GNSS Anatolia). Gunakan skill ini saat membangun simulasi, menguji persamaan
  fisika, melatih atau meniru model ML, serta memvalidasi pipeline interpretasi lintas domain.
---

# Geoscience & AI Multi-Journal Integration Skill

Skill ini mendefinisikan prosedur standar bagi AI agent maupun peneliti untuk mereproduksi persamaan inti, skema *preprocessing*, pemodelan numerik/ML, serta protokol validasi dari lima jurnal ilmiah berikut secara terpadu:

1. **Jurnal 1 (Petrophysics & AI):** Cuddy, S. (2021) — *The benefits and dangers of using artificial intelligence in petrophysics* (*Artificial Intelligence in Geosciences*, 2, 1–10).
2. **Jurnal 2 (Space Physics / Ionosphere):** Giannattasio, F., et al. (2021) — *Dependence of Parallel Electrical Conductivity in the Topside Ionosphere on Solar and Geomagnetic Activity* (*JGR: Space Physics*, 126, `e2021JA029138`).
3. **Jurnal 3 (Seismic Modelling & Structural Geology):** Faleide, T. S., et al. (2021) — *Impacts of seismic resolution on fault interpretation: Insights from seismic modelling* (*Tectonophysics*, 816, 229008).
4. **Jurnal 4 (Tectonophysics / Seismology):** Babu, V. G., Kumar, N., & Pal, S. K. (2024) — *Stress regimes in the Himalaya–Karakoram–Tibet, the western part of India–Eurasia collision* (*Geophys. J. Int.*, 239, 1380–1399).
5. **Jurnal 5 (Geodesy / Remote Sensing & ML):** Özbey, V., Ergintav, S., & Tarı, E. (2024) — *GNSS Time Series Analysis with Machine Learning Algorithms: A Case Study for Anatolia* (*Remote Sensing*, 16(17), 3309).

---

## Ringkasan Peta Workflow 5 Domain

| Modul | Domain | Persamaan / Model Inti | Metode Komputasi / AI | Metrik & Output Validasi |
| :--- | :--- | :--- | :--- | :--- |
| **M1** | Petrofisika | $\frac{1}{R_t} = \frac{\phi^m S_w^n}{R_w} + b V_{sh}^c$; $Dts = f(Dtc, Phit, Mlith)$ | Genetic Algorithm ($L_1$ MAE), Fuzzy Logic / Weighted $k$-NN | Error $L_1$ terhadap data core, preservasi distribusi bimodal $K$, AI Risk Check |
| **M2** | Ionosfer Topside | $\nu_{ei}(n_e, T_e)$, $\sigma_\parallel(n_e, T_e)$ (cgs) | Binning $1^\circ\times 1^\circ$ QD Lat–MLT, Savitzky-Golay, Bootstrap | Peta $\sigma_\parallel$, rasio $\sigma_{\parallel,N}/\sigma_{\parallel,S}$, $\sigma_{\parallel,\text{AE}>150}/\sigma_{\parallel,\text{AE}<50}$, residu Swarm–IRI |
| **M3** | Seismik Resolusi | $\lambda = v/f$, $\Delta z_{\text{sep}}=\lambda/4$, $\Delta z_{\text{vis}}\approx\lambda/30$, $\Delta x_{\text{mig}}\approx\lambda/2$ | Pemodelan konvolusi 2D PSF (filter PSDM dip $\le 45^\circ$) + U-Net | Penampang sintetik 40 Hz vs 150 Hz, *difference plots*, deteksi *apparent monocline* |
| **M4** | Tektonofisika | $R = \frac{\sigma_1-\sigma_2}{\sigma_1-\sigma_3}$, $\phi = 1-R$, $R' \in \{\phi, 2-\phi, 2+\phi\}$ | `FMC` (Kaverina), `STRESSINVERSE` (Mohr-Coulomb), $\text{SH}_{\max}$ | Stereogram $\sigma_1,\sigma_2,\sigma_3$, misfit $\le 45^\circ$, azimut $\text{SH}_{\max}$, indeks rezim $R'$ |
| **M5** | GNSS ML | $l(y,\hat{y})+\Omega(f_k)$ (XGBoost), Gate Eqs. A3–A8 (LSTM) | Dekomposisi 2-tahap, *sliding window* 21 hari (step 10), XGBoost & LSTM | MAE, RMSE, $R^2$ (Step 1) + Precision, Recall, F1, FPR, ROC-AUC 5/10/20 mm (Step 2) |

---

## Prasyarat Environment

* **Runtime terverifikasi:** `D:\conda_envs\srpy\python.exe` (Python 3.9.25).
* **Pustaka inti tersedia:** `numpy`, `scipy`, `matplotlib`, `PIL`, `jupyter_client`.
* Apabila menjalankan di environment baru dengan dukungan penuh, tambahkan `scikit-learn`, `xgboost`, `tensorflow`, `pandas`, dan `python-pptx`. Untuk eksekusi lokal tanpa koneksi/paket tambahan, seluruh pipeline dalam [program.ipynb](./program.ipynb) dirancang mandiri berbasis `numpy` + `scipy` + `matplotlib`.

---

## Prosedur Eksekusi Langkah-demi-Langkah

### Modul 1 — Petrofisika AI & Risk Assessment (Cuddy, 2021)
1. **Persiapkan input log sumur:** Bangun atau muat log $GR$, $RHOB$, $NPHI$, $Dtc$, $\phi$, $V_{sh}$, $R_t$, $R_w$, serta kalibrasi *core* ($S_w$, permeabilitas $K$).
2. **Definisikan *Fitness Function* berbasis $L_1$ (MAE):** Gunakan jumlah nilai absolut residual $\sum_i |1/R_{ti} - f(\phi_i, S_{wi}, V_{shi})|$ daripada *least squares* ($L_2$) agar outlier valid (lapisan batubara, *calcite stringers*, rekahan) tidak mendistorsi model secara kuadratik.
3. **Jalankan Genetic Algorithm (GA):**
   * Kromosom panjang 4 ($[m, n, b, c]$) untuk persamaan *shaly water saturation*, atau panjang 10 (3 operator biner $\bullet_1, \bullet_2, \bullet_3 \in \{+, \times\}$ + 7 koefisien real) untuk prediksi *shear transit time* ($Dts$).
   * Terapkan mutasi pengali adaptif (rentang awal $0.8\text{–}1.2$ yang menyusut seiring generasi), *linear ranking selection*, *cloning*, dan *coefficient merging*.
4. **Klasifikasi *Litho-facies*, Permeabilitas & LQC:** Terapkan *weighted Euclidean $k$-NN* berbasis *fuzzy logic* (bobot vektor proporsional terhadap korelasi fitur, mis. $GR$ terhadap *shaliness*) untuk memprediksi fasies, permeabilitas bimodal, dan mendeteksi zona *washout* pada log densitas untuk LQC.
5. **Wajib — Lakukan *AI Risk Assessment*:** Pastikan *Fitness Function* tidak ambigu (mencegah *Midas Function*) dan lingkungan eksekusi terisolasi tanpa kemampuan memodifikasi/menyebar ke jaringan secara otonom (mencegah *Runaway AI* pada sistem evolusioner).

### Modul 2 — Konduktivitas Paralel Ionosfer Topside (Giannattasio et al., 2021)
1. **Validasi asumsi plasma:** Asumsikan plasma kuasi-netral didominasi $\text{O}^+$ pada ketinggian $\sim 460\text{ km}$ dengan $m_e \ll m_i$ dan $\nu_{en} \ll \nu_{ei}$.
2. **Hitung $\nu_{ei}$ dan $\sigma_\parallel$ (satuan cgs):**
   * Gunakan $e \approx 4.8032\times 10^{-10}\text{ statC}$ dan $m_e \approx 9.1094\times 10^{-28}\text{ g}$.
   * Hitung $\nu_{ei} = n_e T_e^{-3/2} [34 + 4.18 \ln(T_e^3/n_e)]$ dan $\sigma_\parallel = \frac{e^2 T_e^{3/2}}{[34 + 4.18 \ln(T_e^3/n_e)] m_e}$ (orde hasil realistis $0.6\text{–}6.0 \times 10^{11}\text{ s}^{-1}$).
3. **Binning spasial & penyaringan:** Kelompokkan data ke grid $1^\circ \times 1^\circ$ (QD Latitude $\times$ MLT), hitung median per bin, terapkan filter *Savitzky-Golay* orde 4 dengan jendela 17 titik pada profil lintang, dan estimasi ketidakpastian via *bootstrap* 1.000 iterasi (masing-masing 60% sampel).
4. **Analisis pendorong eksternal & residu IRI:** Bandingkan rezim $\text{F10.7}$ tinggi vs rendah, rezim geomagnetik tenang ($\text{AE} < 50\text{ nT}$) vs terganggu ($\text{AE} > 150\text{ nT}$), serta isolasi kontribusi presipitasi partikel & pendinginan *trough* via $\Delta\sigma_\parallel = \sigma_{\parallel,\text{Swarm}} - \sigma_{\parallel,\text{IRI}}$.

### Modul 3 — Resolusi Seismik & Pemodelan Konvolusi 2D PSF (Faleide et al., 2021)
1. **Evaluasi batas resolusi teoretis:** Hitung $\lambda = v/f$, resolusi vertikal (limit separabilitas) $\Delta z_{\text{sep}} = \lambda/4$, limit visibilitas $\Delta z_{\text{vis}} \approx \lambda/30$, dan resolusi horizontal ter-migrasi 3D $\Delta x_{\text{mig}} \approx \lambda/2$ untuk skenario konvensional ($f_0 \approx 40\text{ Hz}$, $v \approx 2.2\text{–}3.2\text{ km/s}$) vs *P-Cable high-resolution* ($f_0 \approx 90\text{–}150\text{ Hz}$).
2. **Bangun model geologi berlapis 2D:** Definisikan geometri sesar normal (*imbricated fan*, *relay/splay*, *fault lens*) pada grid rapat (mis. $\Delta x = 1\text{ m}, \Delta z = 0.2\text{ m}$) dan tetapkan properti elastik $(V_p, V_s, \rho)$ tiap lapisan stratigrafi.
3. **Hitung reflektivitas & konvolusi 2D PSF:**
   * Hitung reflektivitas antar-lapisan (aproksimasi Shuey/Zoeppritz pada sudut datang $20^\circ$ konvensional vs $0^\circ$ P-Cable).
   * Susun filter PSDM di domain bilangan gelombang $(k_x, k_z)$ dengan batas sudut iluminasi maksimum $45^\circ$ dan spektrum wavelet Ricker/ekstraksi.
   * Transformasi balik ($\mathcal{F}^{-1}$) untuk memperoleh $\text{PSF}(x,z)$, lalu konvolusikan dengan model reflektivitas + *white noise* terfilter PSF.
4. **Audit artefak interpretasi:** Bandingkan penampang 40 Hz vs 150 Hz dan hitung *difference plot* antar-skenario untuk mengidentifikasi *apparent fault-tip monocline*, *footwall shadow zone*, dan sesar berimpedansi nol.

### Modul 4 — Inversi Tensor Tegangan Tektonofisika (Babu et al., 2024)
1. **Kurasi katalog FMS:** Pertahankan gempa $M > 3.0$ dengan $\ge 10$ stasiun, eliminasi duplikat, dan klasifikasikan menjadi 7 tipe sesar (`R`, `R-SS`, `SS-R`, `SS`, `SS-N`, `N-SS`, `N`).
2. **Inversi Tensor Tegangan Iteratif (`STRESSINVERSE`):**
   * Jalankan 20 iterasi pencarian ketidakstabilan sesar Mohr-Coulomb (*fault instability criterion*) untuk memecahkan ambiguitas bidang sesar vs bidang bantu.
   * Grid pencarian: $R \in [0, 1]$ (step `0.025`), koefisien friksi $\mu \in [0.2, 0.8]$ (step `0.05`).
   * Buang/tandai solusi dengan *misfit angle* $> 45^\circ$ sebagai indikator heterogenitas tegangan tinggi.
3. **Turunkan parameter rezim & $\text{SH}_{\max}$:**
   * Hitung $\phi = 1 - R$ dan tentukan indeks rezim $R'$ sesuai sumbu vertikal: $R' = \phi$ (Normal, $0\text{–}1$), $R' = 2-\phi$ (Strike-slip, $1\text{–}2$), atau $R' = 2+\phi$ (Reverse/Thrust, $2\text{–}3$).
   * Estimasi azimut $\text{SH}_{\max}$ menggunakan metode *rotational optimization* (Lund & Townend, 2007) untuk menghindari bias saat sumbu vertikal miring.

### Modul 5 — Analisis Time Series GNSS dengan ML (Özbey et al., 2024)
1. **Pra-pemrosesan deret waktu N/E/U:** Hilangkan *Common Mode Error* (CME), lakukan interpolasi linear untuk celah kecil, dan eliminasi segmen jendela dengan data hilang $> 10\%$.
2. **Segmentasi & ekstraksi fitur:** Gunakan *sliding window* berukuran **21 hari** dengan pergeseran/overlap **10 hari**, lalu ekstrak 5 kelompok fitur (Statistik, Frekuensi FFT, Tren Linear/Polinomial, Metrik Min/Max/Range, dan Fitur Ambang).
3. **Pipeline 2-Tahap:**
   * **Tahap 1 (Karakterisasi Sinyal Latar):** Latih model regresor (XGBoost: `n_estimators=200`, `lr=0.2`, `max_depth=7`, `min_child_weight=5`, `subsample=0.9`, `colsample_bytree=0.8`; dan 2-layer LSTM: 100 unit, dropout `0.3`, batch `64`, 50 epoch) untuk memprediksi tren linear + sinyal periodik tahunan/semi-tahunan, lalu ukur MAE, RMSE, dan $R^2$.
   * **Tahap 2 (Deteksi Diskontinuitas Residual):** Kurangi deret asli dengan prediksi Tahap 1, standardisasi residual ($\mu=0, \sigma=1$), dan klasifikasikan loncatan koseismik pada ambang **5 mm, 10 mm (optimal), dan 20 mm**.
4. **Evaluasi matriks konfusi berbasis jendela:** Hitung $TP$ (tepat waktu), $TP'$ (tepat dalam jendela 21 hari), $FP$, $FN$, Precision, Recall, F1, FPR, dan kurva ROC-AUC.

---

## Checklist Validasi & Guardrails

* [ ] **Validasi Fisika/Satuan:** Pastikan persamaan ionosfer menggunakan satuan cgs yang konsisten, resolusi seismik menggunakan $v$ dalam $\text{m/s}$ dan $f$ dalam $\text{Hz}$, dan sudut inversi sesar dalam derajat $[0^\circ, 360^\circ)$ / $[0^\circ, 90^\circ]$.
* [ ] **Anti-Data Leakage (GNSS):** Pemisahan *train/validation/test* harus kronologis (tidak acak) agar informasi masa depan tidak bocor ke *sliding window* sebelumnya.
* [ ] **Anti-Outlier Bias (Petrofisika):** Verifikasi bahwa fungsi objektif menggunakan $L_1$ (MAE) saat menangani data log sumur mentah yang berderau.
* [ ] **Verifikasi Output:** Setiap modul dalam `program.ipynb` wajib menghasilkan plot diagnostik dan angka metrik kuantitatif yang sesuai orde fisika jurnal aslinya.
