# Handover Dokumen Proyek: Sintesis & Implementasi 5 Jurnal Geosains–AI

**Tanggal Handover:** 2 Desember 2026  
**Direktori Kerja:** `d:\SEMESTER 3\AI\AI KESEKIAN`  
**Bahasa Dokumentasi:** Bahasa Indonesia (dengan istilah teknis bahasa Inggris)  
**Environment Python Terverifikasi:** `D:\conda_envs\srpy\python.exe` (Python `3.9.25`, paket terpasang: `numpy`, `scipy`, `matplotlib`, `PIL`, `jupyter_client`)

---

## 1. Tujuan & Status Deliverables

Sesuai instruksi pada [Perintah Tugas.txt](./Perintah%20Tugas.txt), seluruh tugas menuntut **masing-masing 1 file** yang menggabungkan ke-5 jurnal PDF di folder ini:

| No | Jenis File | Nama File | Status | Keterangan Ringkas |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Markdown (`skill`) | [SKILL.md](./SKILL.md) | Selesai | Runbook standar Antigravity untuk eksekusi & validasi 5 modul jurnal |
| 2 | Markdown (`handover`) | [handover.md](./handover.md) | Selesai | Dokumen serah terima status teknis, temuan audit, asumsi, & tindak lanjut |
| 3 | Markdown (`paper note`) | [paper_note.md](./paper_note.md) | Selesai | Catatan terstruktur + matriks komparasi + seluruh persamaan matematis 5 jurnal |
| 4 | Markdown (`implementasi plan`) | [implementasi_plan.md](./implementasi_plan.md) | Selesai | Cetak biru implementasi simulasi Python & roadmap pengembangan data riil |
| 5 | Jupyter Notebook (`.ipynb`) | `program.ipynb` | Tahap Berikutnya | Notebook 5 modul terintegrasi dengan simulasi data sintetis & output ter-eksekusi |
| 6 | Presentasi Akhir (`.pptx`) | `presentasi_5_jurnal.pptx` | Tahap Berikutnya | Dek presentasi PowerPoint profesional merangkum 5 jurnal & hasil `program.ipynb` |

---

## 2. Inventaris Sumber Jurnal & Fokus Integrasi

Kelima jurnal yang menjadi dasar proyek ini membentuk spektrum lengkap **Artificial Intelligence & Komputasi Geofisika**:

1. **[The benefits and dangers of using artificial intelligence in petrophysics.pdf](./The%20benefits%20and%20dangers%20of%20using%20artificial%20intelligence%20in%20petrophysics.pdf)** — *Steve Cuddy (2021), Artificial Intelligence in Geosciences*  
   *Fokus:* Evolusi AI generasi 1–3, Genetic Algorithms (persamaan *shaly water saturation* & *shear velocity*), Fuzzy Logic/$k$-NN (permeabilitas & LQC), fungsi objektif $L_1$ anti-*outlier*, serta *AI Risk Assessment* (*Midas Function* & *Runaway AI*).
2. **[Dependence of Parallel Electrical Conductivity in the TopsideIonosphere on Solar and Geomagnetic Activity.pdf](./Dependence%20of%20Parallel%20Electrical%20Conductivity%20in%20the%20TopsideIonosphere%20on%20Solar%20and%20Geomagnetic%20Activity.pdf)** — *F. Giannattasio et al. (2021), JGR: Space Physics*  
   *Fokus:* Pemetaan $\sigma_\parallel$ ionosfer topside ($\sim 460\text{ km}$) dari Swarm A (2014–2020), ketergantungan F10.7 dan AE, anomali *trough* lintang menengah akibat penurunan pendinginan kolisional elektron-ion, serta residu $\sigma_{\parallel,\text{Swarm}} - \sigma_{\parallel,\text{IRI}}$.
3. **[Impacts of seismic resolution on fault interpretation.pdf](./Impacts%20of%20seismic%20resolution%20on%20fault%20interpretation.pdf)** — *T. S. Faleide et al. (2021), Tectonophysics*  
   *Fokus:* Ketidakpastian objektif (resolusi $\lambda/4$, $\lambda/2$, $\lambda/30$, iluminasi dip maks $45^\circ$) vs subjektif (20 interpreter + 3D U-Net FaultSeg3D) pada sesar normal Hoop Fault Complex menggunakan pemodelan konvolusi 2D PSF (konvensional 40 Hz vs P-Cable 150 Hz).
4. **[Jurnal Tektonofisika.pdf](./Jurnal%20Tektonofisika.pdf)** — *V. G. Babu, N. Kumar, & S. K. Pal (2024), Geophysical Journal International*  
   *Fokus:* Inversi tensor tegangan (*Stress Tensor Inversion* `STRESSINVERSE`) pada 684 FMS (1962–2021) di 18 zona aktif tabrakan India–Eurasia barat (Sulaiman, Hindukush–Pamir hingga 280 km, Himalaya NW, Karakoram–Tibet), rotasi $\text{SH}_{\max}$ terhadap kedalaman, dan variasi rezim $R'$.
5. **[remotesensing-16-03309.pdf](./remotesensing-16-03309.pdf)** — *V. Özbey, S. Ergintav, & E. Tarı (2024), Remote Sensing*  
   *Fokus:* Pipeline ML dua tahap (XGBoost v.2.1.0 & 2-layer LSTM) pada deret waktu GNSS 15 stasiun TUSAGA/IGS di Anatolia (2009–2022) untuk karakterisasi tren/musiman ($R^2 = 0.84$ vs $0.81$) dan deteksi diskontinuitas koseismik ($M_w \ge 4.0$ presisi ~85%; $M_w > 6.0$ terdeteksi 100%) pada *window* 21 hari.

---

## 3. Catatan Audit Teknis & Inkonsistensi Sumber yang Ditemukan

Selama ekstraksi mendalam terhadap PDF sumber, ditemukan beberapa ketidaksesuaian minor internal dalam makalah asli yang **harus diketahui** oleh penerus proyek agar tidak membingungkan saat validasi:

1. **Babu et al. (2024) — Tektonofisika:**
   * **Zona 7 (Pamir 70–160 km):** Tabel 1 mencantumkan $R' = 2.1$ (*TransPression*), $\text{SH}_{\max} = 149^\circ$, sedangkan teks hal. 1387 menyebut rezim berubah ke *extensional* dengan $\text{SH}_{\max} = 145^\circ$; bagian kesimpulan menyebut rotasi searah jarum jam $21^\circ$ meski $166^\circ \to 149^\circ/145^\circ$ berlawanan arah jarum jam.
   * **Zona 13 & 14:** Tabel 1 mencatat $\text{SH}_{\max} = 55^\circ$ (Zona 13) dan $31^\circ$ (Zona 14), sedangkan teks hal. 1388 menyebut $40^\circ$ dan $34^\circ$.
   * **Zona 19 (GAFZ):** Jumlah FMS tercatat `24` di Tabel 1 tetapi `31` di teks hal. 1385.
   * **Notasi $R'$ pada teks hal. 1387:** Tercetak tanda hubung berlebih `–R' = 2 − φ` akibat *typesetting*, padahal sesuai Gambar 3b dan Tabel 1 rumus benarnya adalah $R' = 2 - \phi$.
2. **Özbey et al. (2024) — GNSS Anatolia:**
   * **Jumlah stasiun:** Teks Seksi 2.1 menyebut **15 stasiun** GNSS, namun peta Gambar 1 menampilkan **16 label stasiun** serta beberapa kode tambahan disebut pada pembahasan contoh lokasi (`BTMN`, `MARD`, `BEYS`, `RHIY`).
   * **Nilai ROC-AUC Gambar 8 vs Teks hal. 14:** Untuk ambang 10 mm konsisten (XGBoost `0.83`), namun untuk 5 mm dan 20 mm teks menyebut XGBoost `0.79 / 0.76` & LSTM `0.74 / 0.76`, sementara legenda Gambar 8 mencantumkan `0.78 / 0.72` & `0.75 / 0.68`.
   * **Sumbu x Gambar 4:** Label sumbu bertuliskan *Epochs* namun angka *tick* menampilkan tahun kalender (2009–2019), sementara teks menyebut pelatihan berlangsung selama **50 epoch**.
3. **Ketersediaan Dataset Mentah:**
   * Folder kerja hanya berisi 5 file PDF dan `Perintah Tugas.txt`. Dataset mentah eksternal (Swarm `EFIxLPI`, SEG-Y Barents Sea, Zenodo FMS `10.5281/zenodo.12671482`, TUSAGA GNSS) tidak disertakan di lokal.

---

## 4. Keputusan Desain & Keterbatasan Environment Lokal

1. **Simulasi Berbasis Data Sintetis Fisika-Realistis:** Karena tidak ada dataset mentah lokal dan lingkungan Python lokal (`srpy`) hanya memiliki `numpy`, `scipy`, `matplotlib`, `PIL`, dan `jupyter_client` (tanpa `pandas`, `scikit-learn`, `xgboost`, `tensorflow`, `python-pptx`), seluruh algoritma inti pada `program.ipynb` diimplementasikan secara transparan dan mandiri menggunakan `numpy` + `scipy` (termasuk GA, Fuzzy $k$-NN, Savitzky-Golay + Bootstrap, 2D PSF Convolution, Mohr-Coulomb Stress Tensor Inversion, serta Gradient Boosted Regression Trees / Sequence Regressor berbasis NumPy/SciPy untuk GNSS).
2. **Pembuatan `.pptx` Tanpa `python-pptx`:** File PowerPoint akhir disusun dengan menyematkan figur resolusi tinggi dari eksekusi aktual `program.ipynb` menggunakan generator OOXML (atau PowerPoint COM automation bila diperlukan) agar dapat langsung dibuka di Microsoft PowerPoint tanpa ketergantungan pustaka tambahan.

---

## 5. Langkah Lanjutan (Action Items Jika Melanjutkan ke Riset Data Riil)

1. **Modul 2:** Unduh produk ESA Swarm Level 1b `EFIxLPI` dan indeks F10.7/AE dari NASA OMNIWeb / Kyoto WDC, lalu jalankan model IRI (via `iri2016` / PyIRI) untuk menghitung residu $\sigma_{\parallel,\text{Swarm}} - \sigma_{\parallel,\text{IRI}}$ riil.
2. **Modul 3:** Bangun dataset latih 3D U-Net menggunakan volume sintetik hasil konvolusi 2D/3D PSF (menggantikan terminasi refleksi mendadak pada FaultSeg3D) untuk mengatasi segmentasi vertikal berlebih pada zona *relay* dan *monocline* semu.
3. **Modul 4:** Unduh katalog 684 FMS dari `https://doi.org/10.5281/zenodo.12671482`, lalu uji klasterisasi spasial-kedalaman otomatis (*HDBSCAN*) untuk menggantikan batas 19 zona manual dan menekan *misfit angle* $>40^\circ$.
4. **Modul 5:** Jalankan skrip pada environment dengan `xgboost` v2.1.0 & `tensorflow` penuh menggunakan data GNSS harian TUSAGA/IGS dan katalog gempa RCMT dengan strategi validasi kronologis.
