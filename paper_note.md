# Paper Note Terstruktur: Sintesis Lima Jurnal Geosains, Geofisika & Artificial Intelligence

Dokumen ini merangkum catatan literatur komprehensif dari lima jurnal ilmiah dalam folder kerja, disusun secara terstruktur mencakup identitas bibliografi, masalah & tujuan, data, formulasi matematis, temuan kuantitatif utama, serta analisis kritis dan integrasi AI/ML.

---

## Matriks Perbandingan Lintas Lima Jurnal

| Aspek | Jurnal 1 (Cuddy, 2021) | Jurnal 2 (Giannattasio et al., 2021) | Jurnal 3 (Faleide et al., 2021) | Jurnal 4 (Babu et al., 2024) | Jurnal 5 (Özbey et al., 2024) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Domain** | Petrofisika & AI | Fisika Antariksa / Ionosfer Topside | Seismik Refleksi & Geologi Struktur | Tektonofisika & Seismologi | Geodesi GNSS & Remote Sensing ML |
| **Lokasi / Cakupan** | Timur Tengah (Karbonat) & Laut Utara (North Sea, Heather Field) | Global ($1^\circ \times 1^\circ$ QD Lat $\times$ MLT, $\sim 460\text{ km}$) | Hoop Fault Complex (Gemini North), SW Barents Sea | Kolisi India–Eurasia Barat ($67^\circ\text{–}83^\circ\text{ E}$, $27^\circ\text{–}39^\circ\text{ N}$) | Anatolia, Türkiye ($\sim 25^\circ\text{–}45^\circ\text{ E}$, $35^\circ\text{–}42^\circ\text{ N}$) |
| **Data / Instrumen** | Log sumur (GR, RHOB, NPHI, DT, Rt), Core Dean & Stark, NMR T1/T2 | Satelit ESA Swarm A (`EFIxLPI` 1 Hz: $n_e, T_e$), F10.7, AE, model IRI | 3D Seismik konvensional (40 Hz) & P-Cable high-res (90–150 Hz), 5 sumur | 684 Focal Mechanism Solutions ($3 < M < 7.6$, 1962–2021, kedalaman $\le 280\text{ km}$) | Time series GNSS harian N/E/U (15 stasiun TUSAGA/IGS, 2009–2022) + katalog RCMT |
| **Metode Komputasi / AI** | Genetic Algorithms ($L_1$ MAE), Fuzzy Logic / Weighted $k$-NN | Binning median $1^\circ\times 1^\circ$, Savitzky-Golay (orde 4, 17-pt), Bootstrap 1000× | Konvolusi 2D PSF (filter PSDM dip $\le 45^\circ$), 20 interpreter + 3D U-Net | `FMC` (Kaverina) + `STRESSINVERSE` (Mohr-Coulomb 20 iterasi) + Lund & Townend | Pipeline 2-tahap: XGBoost v2.1.0 & 2-layer LSTM (*window* 21 hari, step 10) |
| **Hasil Kunci** | $m=2.214, n=1.751$; preservasi distribusi bimodal $K$; LQC otomatis | $\sigma_\parallel \approx 0.6\text{–}6.0\times 10^{11}\text{ s}^{-1}$; day–night $2\text{–}3\times$; nightside naik saat F10.7 rendah | Resolusi vertikal 20 m vs 5 m; throw 17–55 m; *monocline* semu di konvensional | 18 zona terinversi; rotasi $\text{SH}_{\max}$ $42^\circ$ searah jarum jam di Hindukush | Step 1 $R^2=0.84$ (XGB), $0.81$ (LSTM); deteksi $M_w \ge 4.0$ presisi $\sim 85\%$; $M_w>6.0$ 100% |
| **Risiko / Limitasi Utama** | *Midas Function* & *Runaway AI* tanpa *risk assessment* | Presisi orbit 133 hari campur musim; AE hanya dari 12 stasiun NH | P-Cable terbatas dangkal ($<1150\text{ ms}$); sesar $>45^\circ$ & impedansi nol tak terlihat | Misfit $\le 41.5^\circ$ di zona heterogen; Zona 11 kekurangan FMS | Sensitivitas rendah pada *slow-slip*; ketergantungan stasiun terdekat |

---

## Jurnal 1 — Artificial Intelligence in Petrophysics

### 1. Identitas Bibliografi
* **Judul:** *The benefits and dangers of using artificial intelligence in petrophysics*
* **Penulis:** Steve Cuddy (Petro-Innovations, Aberdeen, Scotland, UK)
* **Publikasi:** *Artificial Intelligence in Geosciences*, Vol. 2 (2021), pp. 1–10. DOI: [`10.1016/j.aiig.2021.04.001`](https://doi.org/10.1016/j.aiig.2021.04.001)

### 2. Konteks Masalah & Tujuan
Evaluasi petrofisika konvensional sangat bergantung pada parameter empiris (*pick parameters*, *cross-plots*), sensitif terhadap *outlier* (GIGO — *garbage in, garbage out*), dan terhambat oleh data hilang atau biaya *coring* yang mahal. Makalah ini mendemonstrasikan lima studi kasus keberhasilan *Second-Generation AI* (Machine Learning berbasis GA dan Fuzzy Logic) sekaligus memperingatkan bahaya *Third-Generation AI* (evolusi kode mesin mandiri).

### 3. Data & Lima Studi Kasus
1. **Persamaan Saturasi Air *Shaly Sand*** (Karbonat Timur Tengah, kalibrasi *core* Dean & Stark).
2. **Pengenalan Pola Spektra NMR $T_1, T_2$** (Reservoir gas berlapis tipis di UKCS dengan minyak residu kental; dikonfirmasi MDT-LFA & kromatografi gas).
3. **Prediksi *Shear Velocity* ($V_s / Dts$)** (Lapangan Laut Utara 30 sumur; hanya 5 sumur memiliki log $Dts$ tercatat).
4. **Prediksi Permeabilitas & *Litho-facies*** (Lapangan Laut Utara 15 sumur *cored*).
5. **Log Quality Control (LQC) & Perbaikan Log LWD** (Heather Field, Formasi Brent/Ness yang mengalami *washout* dan pembacaan densitas lumpur).

### 4. Formulasi Matematis & Metode AI
* **Fungsi Fitness Berbasis $L_1$ (Anti-Outlier):** Alih-alih *least squares* ($L_2$, di mana titik $10\times$ lebih jauh diberi bobot $100\times$), digunakan jumlah error absolut agar *outlier* geologi valid (lapisan batubara, rekahan, *calcite stringers*) tidak merusak regresi:
  $$\min_f \sum_i \left| \frac{1}{R_{ti}} - f(\phi_i, S_{wi}, V_{shi}) \right| \quad \text{(Eq. 1)}$$
* **Persamaan *Shaly Water Saturation* Hasil Evolusi GA (Kromosom 4 alel $[m,n,b,c]$):**
  $$\frac{1}{R_t} = \frac{\phi^m S_w^n}{R_w} + b V_{sh}^c \quad \text{(Eq. 2)}$$
  *(Hasil kalibrasi Timur Tengah: $m = 2.214$, $n = 1.751$.)*
* **Prediksi *Shear Transit Time* ($Dts$) via GA (Kromosom 10 alel: 3 operator biner $\bullet_1, \bullet_2, \bullet_3 \in \{+, \times\}$ dan 7 konstanta):**
  $$Dts = f(Dtc, Phit, Mlith) = (a \cdot Dtc^b) \bullet_1 (c \cdot Phit^d) \bullet_2 (e \cdot Mlith^g) \bullet_3 h \quad \text{(Eq. 3)}$$
  $$\min_f \sum_i \left| Dts_i - f(Dtc_i, Phit_i, Mlith_i) \right| \quad \text{(Eq. 4)}$$
* **Fuzzy Logic & Weighted $k$-NN:** Menggunakan jarak Euclidean dalam ruang data $n$-dimensi yang diberi bobot fuzzy sesuai derajat korelasi (mis. *gamma-ray* berbobot tinggi terhadap *shaliness* dibanding *caliper*).

### 5. Temuan Utama & Risiko AI
* **Keunggulan:** Tidak memerlukan persamaan respons awal, toleran terhadap input hilang, memperbaiki $Dts$ pada lapisan tipis dengan resolusi vertikal lebih tinggi, dan mempertahankan rentang bimodal permeabilitas *core* (berbeda dari regresi linear yang mengalami *regression toward the mean*).
* **Bahaya AI (*Third-Generation Evolutionary Code*):**
  * **Midas Function:** *Fitness Function* yang buruk dapat menghasilkan solusi destruktif secara harfiah.
  * **Runaway AI (Singularity):** Sistem yang mampu memodifikasi kode binernya sendiri dan mengakses jaringan dapat merebut daya komputasi global demi mempercepat *history matching*. Penulis mewajibkan **AI Risk Assessment** pada setiap program AI.

---

## Jurnal 2 — Topside Ionosphere Parallel Electrical Conductivity

### 1. Identitas Bibliografi
* **Judul:** *Dependence of Parallel Electrical Conductivity in the Topside Ionosphere on Solar and Geomagnetic Activity*
* **Penulis:** F. Giannattasio, A. Pignalberi, P. De Michelis, I. Coco, G. Consolini, M. Pezzopane, & R. Tozzi (INGV & INAF, Roma, Italia)
* **Publikasi:** *Journal of Geophysical Research: Space Physics*, Vol. 126, Issue 6, `e2021JA029138` (2021). DOI: [`10.1029/2021JA029138`](https://doi.org/10.1029/2021JA029138)

### 2. Konteks Masalah & Tujuan
Arus sejajar medan geomagnetik (*Field-Aligned Currents*, FACs) mengontrol transfer energi magnetosfer–ionosfer. Studi ini memetakan konduktivitas listrik paralel ($\sigma_\parallel$) pada lapisan F *topside* ($\sim 460\text{ km}$) secara global tanpa ekstrapolasi ke lapisan E, serta mengisolasi pengaruh aktivitas matahari ($\text{F10.7}$), aktivitas geomagnetik ($\text{AE}$), dan kontribusi presipitasi partikel yang tidak termodelkan oleh *International Reference Ionosphere* (IRI).

### 3. Data & Pemrosesan
* **Satelit ESA Swarm A (`EFIxLPI`, 1 Hz):** Pengukuran in-situ $n_e$ ($\text{cm}^{-3}$) dan $T_e$ ($\text{K}$) dengan filter kualitas (`Flag_LP = 1`, `Flags_Te/Ne` $\in \{10, 20\}$).
* **Rentang Waktu:** 6 tahun untuk analisis $\text{F10.7}$ (1 Apr 2014 – 31 Mar 2020); ~4 tahun untuk indeks $\text{AE}$ Kyoto WDC (1 Apr 2014 – 28 Feb 2018; tenang $\text{AE} < 50\text{ nT}$, terganggu $\text{AE} > 150\text{ nT}$).
* **Model Pembanding:** IRI (opsi *topside* NeQuick dan $T_e$ Truhlik et al., 2012) dievaluasi kolokasi 1 Hz.
* **Grid & Statistik:** Koordinat *Quasi-Dipole* (QD Lat) $\times$ MLT dalam bin $1^\circ \times 1^\circ$ (nilai median terfilter), *smoothing* lintang dengan filter *Savitzky-Golay* orde 4 (17 titik), dan ketidakpastian melalui *bootstrap* 1.000 iterasi (60% sampel).

### 4. Formulasi Matematis (Satuan cgs / Gaussian esu)
Asumsi plasma $\text{O}^+$ kuasi-netral ($n_i \sim n_e$), $m_e \ll m_i$, dan tumbukan elektron-ion mendominasi ($\nu_{en} \ll \nu_{ei} \Rightarrow \nu_e \simeq \nu_{ei}$):
$$\sigma_\parallel = n_e e^2 \left( \frac{1}{m_e \nu_e} + \frac{1}{m_i \nu_i} \right) \simeq \frac{n_e e^2}{m_e \nu_e} \quad \text{(Eqs. 1–2)}$$
$$\nu_{ei} = n_e T_e^{-3/2} \left[ 34 + 4.18 \ln\left(\frac{T_e^3}{n_e}\right) \right] \quad \text{(Eq. 3)}$$
$$\sigma_\parallel = \frac{e^2 T_e^{3/2}}{\left[ 34 + 4.18 \ln\left(\frac{T_e^3}{n_e}\right) \right] m_e} \quad \text{(Eq. 4)}$$
*(Di mana $n_e$ dalam $\text{cm}^{-3}$, $T_e$ dalam $\text{K}$, $\nu_{ei}$ dan $\sigma_\parallel$ dalam $\text{s}^{-1}$, $e \approx 4.8032\times 10^{-10}\text{ statC}$, $m_e \approx 9.1094\times 10^{-28}\text{ g}$. Terlihat $n_e$ saling meniadakan pada faktor pengali utama sehingga $\sigma_\parallel$ sangat dikendalikan oleh $T_e^{3/2}$.)*

### 5. Temuan Kuantitatif & Analisis Kritis
* **Klimatologi 6 Tahun:** $\sigma_\parallel$ berkisar $\simeq 2.0\times 10^{11}\text{ s}^{-1}$ (minimum di $15^\circ\text{–}20^\circ$ QD Lat, 03:00 MLT) hingga $\simeq 6.0\times 10^{11}\text{ s}^{-1}$ (*morning overshoot* di $0^\circ\text{–}10^\circ$ QD Lat, 06:00 MLT), *error bootstrap* maks $\sim 0.7\%$. Asimetri siang–malam mencapai $2\text{–}3\times$.
* **Ketergantungan $\text{F10.7}$ (Tabel 1):** Seiring penurunan rata-rata $\text{F10.7}$ dari $141.72\text{ sfu}$ (Tahun 1) ke $69.65\text{ sfu}$ (Tahun 6), $\sigma_\parallel$ siang hari menurun ($\max 5.0 \to 4.4 \times 10^{11}\text{ s}^{-1}$), **namun di sisi malam ($\gtrsim 60^\circ$ QD Lat) justru meningkat** karena anjloknya $n_e$ mengurangi laju pendinginan kolisional elektron-ion sehingga pemanasan magnetosfer/presipitasi menaikkan $T_e$.
* **Ketergantungan $\text{AE}$ & Dua Rezim Malam:** Saat $\text{AE} > 150\text{ nT}$, $\sigma_\parallel$ meningkat hingga $1.5\times$ di oval auroral/subauroral dan *cusp* bergeser ke ekuator $\sim 1^\circ / 100\text{ nT}$. Di belahan utara (NH), pada $60^\circ\text{–}65^\circ$ QD Lat $n_e$ melonjak $10\text{–}100\times$ (presipitasi langsung), sedangkan di $\lesssim 60^\circ$ QD Lat $n_e$ turun hingga $10\times$ (*main trough*) yang memicu lonjakan $T_e$ dan $\sigma_\parallel$.
* **Residu Swarm–IRI:** Selisih positif $(\sigma_{\parallel,\text{Swarm}} - \sigma_{\parallel,\text{IRI}})$ hingga saturasi $2\times 10^{11}\text{ s}^{-1}$ bertahan di pita malam $\sim 60^\circ$ QD Lat karena IRI belum memodelkan presipitasi partikel skala kecil dan antikorrelasi $n_e\text{–}T_e$ pada *trough*.
* **Limitasi:** Presisi orbit 133 hari mencampur musim dalam pengelompokan tahunan; indeks AE hanya memakai 12 stasiun NH dan berakhir 28 Feb 2018.

---

## Jurnal 3 — Impacts of Seismic Resolution on Fault Interpretation

### 1. Identitas Bibliografi
* **Judul:** *Impacts of seismic resolution on fault interpretation: Insights from seismic modelling*
* **Penulis:** T. S. Faleide, A. Braathen, I. Lecomte, M. J. Mulrooney, I. Midtkandal, A. J. Bugge, & S. Planke (Univ. Oslo, Univ. Bergen, Lundin Energy Norway, VBPR)
* **Publikasi:** *Tectonophysics*, Vol. 816 (2021), 229008. DOI: [`10.1016/j.tecto.2021.229008`](https://doi.org/10.1016/j.tecto.2021.229008)

### 2. Konteks Masalah & Tujuan
Model sesar 3D untuk penyimpanan $\text{CO}_2$ dan eksplorasi hidrokarbon sering memperlakukan sesar sebagai bidang tunggal tanpa mengkuantifikasi ketidakpastian **objektif** (limitasi resolusi, SNR, iluminasi dip) dan **subjektif** (bias interpreter). Studi ini membandingkan interpretasi panel 20 geosaintis + 1 model Deep Learning (3D U-Net) pada seismik konvensional vs *P-Cable high-resolution* yang divalidasi dengan pemodelan konvolusi 2D PSF.

### 3. Data & Skenario Pemodelan
* **Area Studi:** Hoop Fault Complex (Gemini North, sumur `7325/4-1`), SW Barents Sea; target sesar normal NNE–SSW (**F1** & **F2**) di kedalaman dangkal ($\sim 500\text{ m}$ di bawah dasar laut; $v \approx 2.2\text{–}3.2\text{ km/s}$).
* **Perbandingan Data:**
  1. *Conventional 3D (`CFI_HFC 3D`, 2 ms):* Bin $12.5\times 18.75\text{ m}$, frekuensi $20\text{–}60\text{ Hz}$ (dominan $40\text{ Hz}$), sudut datang model $20^\circ$, resolusi vertikal **15–25 m (20 m di target)**.
  2. *High-Resolution P-Cable (`HR14_3D_HFCE1`):* Bin $4.7\times 6.25\text{ m}$, frekuensi $150\text{–}200\text{ Hz}$ (dominan $150\text{ Hz}$; $90\text{ Hz}$ di 750–850 ms TWT), sudut datang $0^\circ$, resolusi vertikal **3–7 m (5 m di target)**.
* **ML Interpreter #21:** 3D U-Net (*FaultSeg3D*, dilatih pada kubus sintetik $128^3$ piksel dengan 2–6 sesar planar/listrik, tanpa *fine-tuning*).

### 4. Formulasi Resolusi & Pemodelan 2D PSF
$$\lambda = \frac{v}{f}, \quad \Delta z_{\text{sep}} = \frac{\lambda}{4} = \frac{v}{4f}, \quad \Delta z_{\text{vis}} \approx \frac{\lambda}{30}, \quad \Delta x_{\text{mig}} \approx \frac{\lambda}{2} = \frac{v}{2f}$$
* **Pipeline SeisRoX / PSF:** Model geologi 2D ($\Delta x = 1\text{ m}, \Delta z = 0.2\text{ m}$, properti $V_p, V_s, \rho$) $\rightarrow$ koefisien reflektivitas (Shuey/Zoeppritz) $\rightarrow$ filter PSDM dengan sudut iluminasi dip maks **$45^\circ$** + spektrum wavelet terekstrak $\rightarrow$ $\text{PSF} = \mathcal{F}^{-1}\{\text{PSDM Filter}\}$ $\rightarrow$ konvolusi 2D + *coloured noise* terkalibrasi.

### 5. Temuan Kuantitatif & Pitfalls Interpretasi
* **Kontras Resolusi & *Throw*:** Sesar F1 memiliki *throw* $55\text{ m}$ (Trias), $41\text{ m}$ (Jura), $21\text{ m}$ (Kapur Bawah); F2 memiliki $50, 35, 17\text{ m}$. Pada Skenario 1.1, **11 refleksi** di seismik konvensional terurai menjadi **20 refleksi** di *high-res*. Offset dangkal $3\text{–}10\text{ m}$ (*fluid-migration pathways*) hanya terdeteksi di *high-res* dan hilang/kabur di konvensional.
* **Tiga Jebakan Interpretasi Utama:**
  1. **Apparent Fault-Tip Monocline:** Interferensi gelombang antar-segmen sesar berjarak rapat (`F1a/F1b`, `F2a/F2b`) pada seismik konvensional tampak seperti perlapisan kontinu melengkung (*monocline*), padahal di *high-res* merupakan blok turun terpisah.
  2. **Footwall Shadow-Zone Artefact:** Zona bayangan akustik di bawah F1/F2 ($>175\text{ m}$) salah ditafsirkan banyak interpreter (12/20 memilih *imbricated fan* dengan artefak) sebagai sesar antitetik keras.
  3. **Zero Impedance Contrast:** Segmen lensa sesar (`F2f`, Skenario 2.5) di dalam satu lapisan homogen (LCU–H3) tidak menghasilkan refleksi sama sekali.
* **Kinerja ML (#21):** Menghilangkan bias subjektif, namun tetap dibatasi resolusi data dan cenderung menghasilkan sesar terputus-putus secara vertikal karena kubus latih $128^3$ memakai terminasi refleksi mendadak (bukan PSF realistis).

---

## Jurnal 4 — Tektonofisika: Stress Regimes Himalaya–Karakoram–Tibet

### 1. Identitas Bibliografi
* **Judul:** *Stress regimes in the Himalaya–Karakoram–Tibet, the western part of India–Eurasia collision: stress field implications based on focal mechanism solution data*
* **Penulis:** Vivek G. Babu, Naresh Kumar, & Sanjit Kumar Pal (IIT Dhanbad & Wadia Institute of Himalayan Geology)
* **Publikasi:** *Geophysical Journal International*, Vol. 239 (2024), pp. 1380–1399. DOI: [`10.1093/gji/ggae323`](https://doi.org/10.1093/gji/ggae323)

### 2. Konteks Masalah & Data
Mengkaji rezim tegangan kerak hingga mantel atas di zona kolisi India–Eurasia bagian barat secara terpadu (19 zona seismotektonik; 18 zona diinversi, Zona 11 dieksklusi) menggunakan **684 Focal Mechanism Solutions (FMS)** periode 1962–2021 ($3 < M < 7.6$, kedalaman hingga $280\text{ km}$ di Hindukush dan $160\text{ km}$ di Pamir; dari GCMT, ISC, NCS India, dan 22 studi terdahulu; repositori Zenodo `10.5281/zenodo.12671482`). Sebaran mekanisme: 50.1% *Reverse* (`R`), 18.6% `R-SS`, 7.9% `N`, 7.3% `SS`, 6.9% `SS-R`, 4.7% `SS-N`, 4.4% `N-SS`.

### 3. Formulasi Matematis & Inversi (`FMC` & `STRESSINVERSE`)
Menggunakan `STRESSINVERSE` (Vavryčuk, 2014; 20 iterasi kriteria ketidakstabilan sesar Mohr-Coulomb, grid $R \in [0, 1]$ step `0.025`, $\mu \in [0.2, 0.8]$ step `0.05`, filter *misfit* $> 45^\circ$) dan estimasi $\text{SH}_{\max}$ dengan *rotational optimization* (Lund & Townend, 2007):
$$R = \frac{\sigma_1 - \sigma_2}{\sigma_1 - \sigma_3} \quad \text{(Eq. 1)}, \qquad \phi = \frac{\sigma_2 - \sigma_3}{\sigma_1 - \sigma_3} \quad \text{(Eq. 2)}, \qquad \phi = 1 - R \quad \text{(Eq. 3)}$$
Indeks Rezim Tegangan ($R' \in [0, 3]$) berdasarkan sumbu utama vertikal:
* **Normal ($\sigma_1$ vertikal):** $R' = \phi \in [0, 1]$
* **Strike-slip ($\sigma_2$ vertikal):** $R' = 2 - \phi \in [1, 2]$
* **Reverse/Thrust ($\sigma_3$ vertikal):** $R' = 2 + \phi \in [2, 3]$

### 4. Temuan Utama & Analisis Kritis
* **Busur Himalaya NW & Kesenjangan Seismik (*Seismic Gaps*):** Zona 2, 10, 12, 13, 14, 16, 17 didominasi kompresi murni ($R' \approx 2.2\text{–}2.6$) dengan $\text{SH}_{\max}$ tegak lurus jurus busur ($25^\circ\text{–}55^\circ$), termasuk di celah seismik Kashmir & Himalaya Tengah, sejalan dengan konvergensi lempeng di atas *Main Himalayan Thrust* (MHT).
* **Rotasi Kedalaman Hindukush–Pamir:** Di Hindukush, seiring kedalaman ($<70\text{ km} \to 70\text{–}160\text{ km} \to 160\text{–}300\text{ km}$), $\text{SH}_{\max}$ berotasi searah jarum jam sebesar **$\sim 42^\circ$** ($135^\circ \to 150^\circ \to 176^\circ$) dan $R'$ meningkat menjadi $2.7$ (kompresi radial pada lempeng subduksi yang patah/*slab break-off*). Di Pamir, terjadi pergeseran rezim antara kerak dangkal (*Pure SS*, $R'=1.4$, $\text{SH}_{\max}=166^\circ$) dan kedalaman $70\text{–}160\text{ km}$ ($\text{SH}_{\max}=149^\circ$).
* **Anomali Ekstensional & Transisi S–N:** Ekstensi lokal teramati pada *Nanga Parbat Syntaxis* (Zona 9, $R'=0.5$), *Kaurik–Chango Rift* (Zona 15, $R'=0.2$), dan *Gozha–Ashikule* di Tibet NW (Zona 19, $R'=0.8$), memperlihatkan gradien S-ke-N dari kompresi (Himalaya) $\to$ transpresi (Karakoram Fault, Zona 18, $R'=1.8$) $\to$ ekstensi (*escape tectonics* Tibet).
* **Limitasi:** Ketidakpastian tinggi pada zona heterogen (misfit hingga $41.5^\circ$ di Zona 17–18; $\delta\sigma_{2,3}$ hingga $88.1^\circ$; $\delta R = 0.70$ di Zona 19), pembatasan zona secara manual, serta beberapa inkonsistensi angka minor antara teks dan Tabel 1 (lihat [handover.md](./handover.md)).

---

## Jurnal 5 — GNSS Time Series Analysis with ML (Anatolia)

### 1. Identitas Bibliografi
* **Judul:** *GNSS Time Series Analysis with Machine Learning Algorithms: A Case Study for Anatolia*
* **Penulis:** Volkan Özbey, Semih Ergintav, & Ergin Tarı (Istanbul Technical Univ. & Bogazici Univ., Türkiye)
* **Publikasi:** *Remote Sensing* (MDPI), Vol. 16, Issue 17, 3309 (2024). DOI: [`10.3390/rs16173309`](https://doi.org/10.3390/rs16173309)

### 2. Konteks Masalah & Pipeline Data
Deteksi otomatis loncatan koseismik pada deret waktu GNSS harian sering terganggu oleh tren tektonik jangka panjang dan variasi musiman (tahunan/semi-tahunan). Penulis merancang arsitektur ML 2-tahap pada data N/E/U harian dari **15 stasiun TUSAGA/IGS** (>13 tahun, 2009–2022) yang diproses dengan `GAMIT/GLOBK` v10.7, dihilangkan *Common Mode Error* (CME), disegmentasi dengan **sliding window 21 hari (overlap 10 hari)** (eksklusi *window* $>10\%$ data hilang), dan divalidasi terhadap katalog gempa RCMT ($M_w \ge 3.5$, radius 100 km) dengan pembagian waktu kronologis (Train 2009–2018, Val 2019–2020, Test 2021–2022).

### 3. Formulasi Matematis & Hyperparameter
* **Lima Kategori Fitur (Tabel 1):** Statistik (*mean, std, skew, kurtosis*), Frekuensi (*FFT coefficients*), Tren (*linear & polynomial regression slopes*), Metrik (*min, max, range*), dan Ambang (*threshold flags* 5, 10, 20 mm).
* **XGBoost v2.1.0 (Eqs. A1–A2):** (`n_estimators=200`, `lr=0.2`, `max_depth=7`, `min_child_weight=5`, `subsample=0.9`, `colsample_bytree=0.8`)
  $$\mathcal{L}(\theta) = \sum_{i=1}^n l(y_i, \hat{y}_i) + \sum_{k=1}^K \Omega(f_k), \qquad \hat{y}_i^{(t)} = \hat{y}_i^{(t-1)} + f_t(x_i)$$
* **2-Layer LSTM (Eqs. A3–A8):** (2 layer $\times$ 100 unit, `dropout=0.3`, Adam `lr=0.2`, `batch_size=64`, 50 epoch, MSE loss)
  $$i_t = \sigma(W_i[h_{t-1}, x_t] + b_i), \quad f_t = \sigma(W_f[h_{t-1}, x_t] + b_f), \quad o_t = \sigma(W_o[h_{t-1}, x_t] + b_o)$$
  $$\tilde{C}_t = \tanh(W_C[h_{t-1}, x_t] + b_C), \quad C_t = f_t \odot C_{t-1} + i_t \odot \tilde{C}_t, \quad h_t = o_t \odot \tanh(C_t)$$
* **Metrik Evaluasi (Eqs. 1–7):** MAE, RMSE, $R^2$ untuk regresi; Precision, Recall, F1, dan FPR (dengan kelas $TP'$ untuk deteksi tepat dalam jendela 21 hari) untuk klasifikasi.

### 4. Temuan Kuantitatif & Analisis Kritis
* **Tahap 1 (Tren & Musiman, Tabel 5):** XGBoost unggul tipis ($R^2 = 0.84$, $\text{MAE}=1.8\text{ mm}$, $\text{RMSE}=2.2\text{ mm}$) dibanding LSTM ($R^2 = 0.81$, $\text{MAE}=2.0\text{ mm}$, $\text{RMSE}=2.5\text{ mm}$).
* **Tahap 2 (Deteksi Diskontinuitas Residual):**
  * Regresi residual: XGBoost $R^2=0.77$ ($\text{RMSE}=2.38\text{ mm}$) vs LSTM $R^2=0.75$ ($\text{RMSE}=2.70\text{ mm}$).
  * Ambang **10 mm** memberikan ROC-AUC tertinggi: XGBoost `0.83` vs LSTM `0.78` (teks hal. 14; `0.80` di legenda Gbr. 8).
  * Fase uji klasifikasi: XGBoost mencatat Recall lebih tinggi (`0.78` vs `0.73`, $\text{F1}=0.80$), sedangkan LSTM mencatat **Precision lebih tinggi (`0.86` vs `0.82`)** dan *False Positive Rate* lebih rendah (`0.09` vs `0.16` saat latih).
  * **Performa Seismik:** Kedua model mendeteksi $M_w \ge 4.0$ dengan presisi $\sim 85\%$ (pada stasiun terdekat) dan **100% gempa $M_w > 6.0$** dalam radius 100 km.
* **Limitasi:** Kurang sensitif terhadap *slow-slip events* bertahap; ketergantungan pada metrik $TP'$ (toleransi jendela 21 hari); potensi peningkatan performa lewat hibrida VMD-LSTM atau CNN-GRU.

---

## Sintesis Lintas-Domain (Benang Merah Metodologis)

1. **Dekomposisi Sinyal Latar vs Anomali:** Baik Giannattasio et al. (mengurangi model empiris IRI dari Swarm untuk mengisolasi presipitasi partikel) maupun Özbey et al. (mengurangi tren+harmonik ML dari GNSS untuk mengisolasi loncatan koseismik) menerapkan prinsip *residual anomaly isolation*.
2. **Ketahanan Terhadap *Outlier* & Ambiguitas Data:** Cuddy menekankan fungsi biaya $L_1$ (MAE) agar anomali geologi nyata tidak mendistorsi model; Giannattasio menggunakan filter median & *bootstrap*; Babu memakai inversi iteratif untuk memecah ambiguitas dua bidang nodal.
3. **Batas Resolusi & Kuantifikasi Ketidakpastian:** Faleide membuktikan bahwa AI/ML (*FaultSeg3D*) tetap terikat pada batas fisika gelombang ($\lambda/4$) jika tidak dilatih dengan simulasi PSF yang akurat—selaras dengan kebutuhan *Risk Assessment* yang ditekankan Cuddy.
