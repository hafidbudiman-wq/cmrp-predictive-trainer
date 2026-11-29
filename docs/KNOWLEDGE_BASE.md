# CMRP / SMRP — Knowledge Base Belajar

**Edisi:** 2.2 · 19 November 2026  
**Tujuan:** Mengabadikan pokok pembelajaran dan koreksi yang telah dibahas di Project SMRP dalam bentuk yang dapat dicari, dikembangkan, dan digunakan ulang. **Ini adalah ringkasan pengetahuan, bukan transkrip kata demi kata.**

## 1. Sumber, status, dan batas penggunaan

**Sumber utama yang dibahas:**

1. *Maintenance and Reliability Best Practices*, Third Edition — Ramesh Gulati (e-book pengguna, 738 halaman PDF). Acuan untuk terminologi dan penjelasan; nomor halaman yang disebut di bawah merujuk ke **nomor halaman PDF**, bukan halaman cetakan.
2. SMRP/CMRP Body of Knowledge (BoK) dan Candidate Handbook resmi — kerangka kompetensi yang perlu dikuasai. Gunakan versi resmi terbaru sebelum ujian karena ketentuan dapat berubah.
3. PDF latihan CMRP, mock test, dan *Comprehensive CMRP Practice Questions and Explanations* yang pernah diunggah — **bahan latihan**, bukan otoritas kunci mutlak; sejumlah soal/kunci pernah dipersoalkan.
4. Diskusi kasus, screenshot, dan studi kasus yang dilakukan selama persiapan CMRP — sumber contoh penerapan, bukan informasi resmi ujian.

**Klasifikasi isi:** `Rujukan Gulati` = ditopang bagian buku yang disebut; `Analisis/contoh` = penjelasan dan aplikasi turunan; `Catatan audit` = koreksi yang harus ditinjau ulang bila ada data soal tambahan. **Jangan menerbitkan isi lengkap buku atau bank soal pihak ketiga di repository publik.**

## 2. Pemetaan lima pilar SMRP

| Pilar | Fokus kompetensi | Bahasan penting dalam diskusi |
|---|---|---|
| 1 — Business & Management | Strategi M&R, risiko, analisis biaya, tujuan bisnis, KPI | ROA, ROI/NPV, LCC, indikator leading dan lagging, business alignment |
| 2 — Manufacturing Process Reliability | Kinerja proses dan eliminasi losses | OEE, TEEP, Cpk/SPC, TPM, Six Sigma/Lean, TOC dan MOC proses |
| 3 — Equipment Reliability | Fungsi dan failure mode aset, strategi menjaga keandalan | MTBF, MTTR, MDT, availability, reliability specification, RCM/FMEA/RCA, CBM, reliability growth |
| 4 — Organization & Leadership | Mengelola orang, struktur, perubahan, budaya | Culture–People–Resources, ADKAR, Lewin, Kotter, change agent, hybrid M&R organization |
| 5 — Work Management | Mengelola siklus pekerjaan maintenance | Planning/scheduling, wrench time, work order closure, PM compliance, backlog, material/parts |

**Catatan:** Ujian menguji semua pilar. Pembagian 110 soal orisinal di aplikasi publik adalah **22 soal per pilar secara sengaja untuk latihan seimbang** — bukan klaim bobot resmi ujian.

## 3. Reliability: fungsi, spesifikasi dan MTBF

- **Reliability** = probabilitas aset/sistem melaksanakan fungsi yang disyaratkan, selama waktu tertentu, pada kondisi tertentu. Tidak rusak saja belum cukup jika flow, head, pressure atau kualitas kerja sudah tidak memenuhi standar fungsi.
- Elemen spesifikasi reliability menurut Gulati: probabilitas performa berhasil; ekspektasi failure rate; **fungsi/mission**; mission time; operating conditions; environment; serta keterampilan operator/maintainer. Referensi Gulati Bab 6, PDF hlm. 246–247.
- **MTBF** mengukur rata-rata *operating time* antarkegagalan pada aset repairable: `MTBF = total operating hours / number of failures` (ikuti definisi failure dan exposure). MTBF adalah **measurement**, bukan keseluruhan *reliability specification*.
- Dalam asumsi laju kegagalan konstan: `λ = 1/MTBF` dan `R(t) = exp(-λt)`. Jangan otomatis menggunakan rumus eksponensial bila failure rate berubah menurut usia.
- **MTTR** adalah rata-rata waktu aktif memperbaiki aset: `MTTR = total active repair time / number of repairs`; **MDT** mencakup repair + delay (izin, akses, logistik, tunggu operasi, dll.). Gulati Bab 6, PDF hlm. 220–221.
- **Inherent availability** pada asumsi yang sesuai: `Ai = MTBF/(MTBF + MTTR)`. **Operational availability** memperhitungkan total downtime termasuk administrative/logistic delays; definisi penyebut harus diperjelas.
- **Reliability growth** bukan sekadar MTTR turun. Pantau tren kegagalan dan *failure intensity* terhadap exposure; Duane / Crow-AMSAA merupakan model analisis pertumbuhan. Untuk Crow-AMSAA `E[N(t)] = λt^β`: `β<1` penurunan failure intensity, `β=1` konstan, `β>1` meningkat (parameter ini jangan disamakan begitu saja dengan beta Weibull).

**Contoh:** Pompa perlu memasok 500 m³/jam pada differential head tertentu. Pompa belum tentu memenuhi fungsi apabila kapasitas aktual turun walau belum pernah trip. **Rujukan Gulati:** Bab 6, PDF hlm. 218–223, 246–247.

## 4. RCM, FMEA, RCA, defect elimination

- RCM berpusat pada **preserve system function**, identifikasi functional failure dan failure modes, evaluasi konsekuensi, lalu pilih task yang applicable & effective. Bukan sekadar meningkatkan jumlah PM.
- PM/PdM task harus dikaitkan dengan failure mode dan kemampuan deteksi/pencegahannya; untuk beberapa failure mode diperlukan redesign, run-to-failure yang dapat dibenarkan, atau tindakan lain.
- FMEA/FMECA bertujuan menstrukturkan failure modes, effects, risk, dan prioritas. Dalam FMEA konvensional **RPN = Severity × Occurrence × Detection**; *criticality* bukan faktor keempat rumus RPN.
- **RCA** mencari akar penyebab fisik, manusia, dan sistem/proses untuk mencegah recurrence. **Defect and Error Elimination (DEE)** menargetkan penghilangan defect sejak sumbernya.
- RCM **dan** DEE sama-sama mendukung maintenance excellence. Bila sebuah soal menyatakan satu pasti salah, lihat konteks serta keseluruhan opsi.

**Contoh:** Seal pompa bocor berulang. Mengganti seal mengembalikan fungsi sementara, tetapi penyelidikan flush, operasi, alignment, workmanship dan desain membantu menurunkan kejadian berulang. **Rujukan Gulati:** Bab 3, Bab 6, Bab 11.

## 5. KPI, Leading vs Lagging, dan measurement traps

| KPI | Rumus / makna | Klasifikasi umum |
|---|---|---|
| MTBF | Operating hours / failures | Lagging reliability |
| MTTR | Active repair hours / repairs | Lagging maintainability |
| MDT | Total downtime / downtime events | Lagging downtime |
| Ai | MTBF / (MTBF + MTTR) | Lagging availability, model-specific |
| OEE | Availability × Performance × Quality | Lagging equipment effectiveness |
| Wrench Time | Direct maintenance work time / available craft labor time × 100% | Umumnya proses / leading work management |
| Planned Work % | Porsi kerja yang direncanakan menurut definisi organisasi | Umumnya leading |
| Schedule Compliance | Pekerjaan sesuai jadwal / pekerjaan terjadwal menurut definisi | Umumnya leading |
| PM Compliance | PM yang selesai sesuai kriteria / PM yang jatuh tempo | Leading untuk reliability, dapat lagging pada proses eksekusi PM |
| Maintenance cost / RAV | Annual maintenance cost / replacement asset value × 100% | Umumnya financial result |

**Leading** = memantau driver/proses yang memengaruhi hasil ke depan. **Lagging** = hasil yang sudah terjadi. Perspektif menentukan klasifikasi, contoh: PM compliance adalah lagging bagi eksekusi PM bulan lalu, tetapi leading bagi future reliability. **Rujukan Gulati:** Bab 9, PDF hlm. 391–395.

**Koreksi penting Availability:** Jika satu mesin tersedia/beroperasi 16 jam dari total waktu yang menjadi denominator **24 jam**, availability = `16/24 = 66,67%`, bukan `50%`. Namun periksa apakah downtime terencana dikeluarkan dari denominator atau ada definisi lain dalam soal.

**ROA:** Umumnya `Net Income / Average Total Assets` (atau Total Assets sesuai definisi soal). **Revenue / Total Assets** adalah *asset turnover*, bukan ROA. Kunci pada salah satu PDF latihan yang menyatakan sebaliknya perlu dibetulkan.

## 6. Wrench Time & Work Management

Gulati menyebut wrench time sebagai *tool touch time*. **Wrench time (%) = direct maintenance craft labor hours ÷ total available craft labor hours × 100%**. Contoh 4 jam repair langsung pada shift kerja 8 jam = 50%. Waktu menunggu spare part/permit dan berjalan untuk mencari alat bukan wrench time. Book benchmark pada Bab 4 berkisar 25–65% dalam data historis yang dikutip, **bukan standar universal untuk semua kilang**. Rujukan: Bab 4, PDF hlm. 132 dan 152–153.

Siklus standar: Work Request → Authorize/Prioritize → Plan → Agree Schedule → Release Kit → Execute → Review/Close → Feed Learning. Langkah pembelajaran meliputi pencatatan *as-found/as-left*, failure coding, parts, waktu aktual, kualitas hasil dan pembaruan job plan/PM. Emergency work boleh memakai jalur khusus yang tetap terkontrol.

**Bedakan:** `Log what happened` menciptakan histori; `Capture/Feed learning` mengubah histori menjadi reliability improvement. **Rujukan Gulati:** Bab 4, PDF hlm. 136–140, 152–162; Appendix A, PDF hlm. 693–694.

## 7. TPM: delapan pilar menurut Gulati

1. **Autonomous Maintenance (Jishu Hozen)** — operator melakukan inspeksi dan perawatan dasar sesuai kompetensi dan kewenangan.
2. **Focused Improvement / Kaizen (Kobetsu)** — eliminasi losses dan defect berulang.
3. **Planned Maintenance** — pekerjaan maintenance spesialis yang terencana.
4. **Quality Maintenance** — mencegah cacat produk yang dipengaruhi kondisi aset.
5. **Training & Development** — peningkatan keterampilan operator dan maintainer.
6. **Design & Early Equipment Management** — lessons learned diintegrasikan sejak desain, build, commissioning.
7. **Office Improvement** — eliminasi waste dalam proses admin, perencanaan, logistik dan HR.
8. **Safety, Health & Environment** — keselamatan, kesehatan dan lingkungan.

**5S** ialah fondasi kuat, namun dalam klasifikasi 8 pilar Gulati bukan pilar kesembilan. Gulati menyajikan enam kelompok losses versi buku; jangan otomatis menganggap identik dengan semua klasifikasi *Six Big Losses* OEE yang lain. **Rujukan:** Bab 7, PDF hlm. 268–273.

## 8. Reliability Culture, Organization & Leadership (Pillar 4)

**Reliability Culture** = perilaku bersama lintas Operations, Maintenance, Engineering, Projects, Finance, HR, dan Supply Chain untuk menjaga fungsi, mencegah kerusakan, mengelola risiko dan belajar dari kegagalan. Perubahan dari “repair hero” menjadi “defect prevention” membutuhkan komitmen manajemen, keterlibatan semua fungsi dan reward yang selaras.

**Pertanyaan bank soal:** *What are the three most significant constraints when developing an M&R organization?* **Pilihan terbaik: Culture / People / Resources.** Ini kunci dari PDF latihan, didukung secara konsep oleh Bab 2 dan 10, tetapi bukan daftar universal yang ditetapkan oleh standar SMRP.

- **Culture — mau berubah?** Nilai, kebiasaan, komitmen, trust, respons terhadap anomali, silo antar fungsi.
- **People — mampu berubah?** Ketersediaan kompetensi, kepemimpinan, roles, training, engagement, succession.
- **Resources — punya sarana?** Waktu, dana, tools, access, teknologi, data, material, man-hour.

Tiga struktur yang dibandingkan Gulati: **centralized** (spesialisasi/standardisasi), **decentralized** (ownership/respons cepat), dan **hybrid** (menggabungkan keunggulan keduanya). Tidak ada struktur tunggal yang wajib bagi setiap organisasi. **Rujukan Gulati:** Bab 2, PDF hlm. 46–75; Bab 10, PDF hlm. 459–469.

## 9. Change Management & MOC — dua konteks penting

**Organizational Change Management** — perubahan perilaku/proses/organisasi: stakeholder involvement, komunikasi, training, leadership commitment, reinforcement. Model yang disebut Gulati: **ADKAR**, **Kotter 8-step**, **Lewin (unfreeze-change-refreeze)**, **McKinsey 7-S**, dan **Covey 7 Habits**. ADKAR: Awareness, Desire, Knowledge, Ability, Reinforcement. **Rujukan Gulati:** Bab 2, PDF hlm. 72–75.

Soal tentang penurunan *resistance to change* biasanya lebih tepat memilih **early involvement / participation** daripada hanya menawarkan insentif. Apresiasi bisa mendukung, tetapi keterlibatan memberi ownership.

**Technical / Process Safety MOC** — alur umum: `Define proposed change → Evaluate impacts/hazards → Review & approve → Plan → Implement → Verify (PSSR bila wajib) → Document & close`. Ini adalah **ringkasan praktik industri**, bukan kutipan tujuh tahap wajib universal dari Gulati. Jangan mencampur otomatis Organizational Change dengan pengendalian perubahan konfigurasi proses di kilang.

## 10. OEE, SPC/Cpk, Process Improvement, dan constraints

- `OEE = Availability × Performance × Quality`, faktor harus dalam bentuk desimal saat dikalikan. OEE tinggi tidak otomatis membuktikan semua business KPI tinggi.
- **Cpk** mengevaluasi kemampuan proses memenuhi batas spesifikasi dengan memperhitungkan posisi mean dan variasi. Rumus umum `Cpk = min((USL−μ)/(3σ), (μ−LSL)/(3σ))`. Cpk bisa lebih besar dari 1,33 bahkan lebih dari 2 untuk proses sangat capable; bukan persentase dan bukan dibatasi 0–1. Cpk tidak menguji stabilitas proses sendirian; cek control charts.
- **SPC** memonitor variasi dan sinyal *special cause*, bukan menghilangkan defect hanya dengan menggambar chart.
- **TOC (Theory of Constraints)** membatasi throughput sesuai bottleneck yang sedang aktif. Contoh seri 150 → 90 → 120 ton/jam; menaikkan kapasitas unit pertama tidak menaikkan batas throughput dari 90 ton/jam. **Ini beda dari constraints dalam pengembangan M&R organization (Culture, People, Resources).** Gulati Bab 11, PDF hlm. 547.
- **Six Sigma** DMAIC: Define, Measure, Analyze, Improve, Control. Bedakan pengukuran baseline vs analisis akar penyebab.

## 11. Standards & compliance

- ISO **9000** = fundamentals/vocabulary QMS; ISO **9001** = persyaratan QMS yang dapat diaudit untuk sertifikasi; ISO **9004** = panduan sustained success. Soal yang hanya menyebut “ISO 9000” terkadang memakai nama keluarganya, tetapi saat ditanya persyaratan sertifikasi yang lebih spesifik adalah ISO 9001.
- **Documented procedures** diperlukan agar ada kontrol versi dan standar yang dapat diaudit, tetapi **tidak cukup** menjamin compliance. Karyawan juga harus paham, terlatih, menjalankan pekerjaan dengan benar, serta ada verifikasi/audit. Rujukan Gulati Bab 12, PDF hlm. 568–569, 608–609.

## 12. Electrical reliability: insulation / partial discharge

- Stator insulation melindungi winding dari short antar-turn/fasa/ground dan harus tahan terhadap electrical, thermal, mechanical, environmental stress.
- **Partial discharge** adalah discharge lokal yang hanya menjembatani sebagian isolasi, dapat mengikis insulasi secara progresif. Jawaban “high resistance to partial discharge” merupakan karakteristik yang diinginkan pada pertanyaan material isolasi motor tegangan tinggi.
- Material juga memerlukan abrasion resistance yang baik, moisture/oil resistance sesuai aplikasi, serta kemampuan membuang panas memadai.

## 13. Soal dengan kunci yang perlu diaudit

| Tema | Kunci bermasalah / jebakan | Interpretasi yang benar / catatan |
|---|---|---|
| Return on Assets | Salah satu PDF memberi `Revenue/Total Assets` sebagai ROA | ROA lazimnya Net Income/Assets; Revenue/Assets = asset turnover |
| Availability | 16 jam available dari 24 jam = “50%” | `16/24 = 66.67%` bila total 24 jam adalah denominator yang berlaku |
| FMEA RPN | Criticality dikalikan sebagai faktor keempat | RPN konvensional `S × O × D`; criticality adalah konsep terkait tetapi tidak faktor keempat |
| Reliability specification | MTBF dianggap seluruh spesifikasi | Fungsi, waktu, kondisi dan probability sama pentingnya; MTBF hanya ukuran |
| RCM vs DEE | Menilai RCM mutlak salah untuk maintenance excellence | Keduanya relevan; pilihan “best” tergantung konteks dan opsi soal |
| Compliance | “Documented procedures” menjamin compliance | Dokumentasi penting, namun perlu pelatihan, implementasi, dan audit |
| Organizational constraints | TOC bottleneck dikira sama dengan constraint M&R organization | Khusus pengembangan M&R: Culture, People, Resources |
| PM Compliance | Selalu leading atau selalu lagging | Perspektif proses yang menentukan |

## 14. Strategi latihan dan pedoman review

1. Gunakan **soal orisinal 110** sebagai *diagnostic/mocked practice* untuk menghindari hafalan kunci dari soal latihan pihak ketiga.
2. Mulai **25 soal diagnostik**, evaluasi kesalahan per pilar, lalu ulang area lemah. Lanjutkan mock exam 110 soal dengan 150 menit sesuai format latihan yang digunakan dalam diskusi ini; verifikasi ketentuan terkini ke SMRP resmi.
3. Saat ada kata **BEST / MOST / FIRST / NEXT**, prioritaskan konteks, risiko, dan urutan langkah; beberapa jawaban mungkin sama-sama berguna tetapi satu paling cocok.
4. Saat hitungan, cek **basis waktu, definisi numerator/denominator, unit, model reliability, dan apakah ada exclusion**.
5. Gunakan **Bab/halaman PDF Gulati** yang ditampilkan aplikasi sebagai rute belajar, bukan sebagai klaim setiap kalimat berasal langsung dari buku.
6. Target internal 80% simulasi dapat dipakai untuk latihan; itu **bukan passing score resmi SMRP**.
7. Progres aplikasi tersimpan lokal di browser. Situs pada dua perangkat **belum** melakukan sinkronisasi otomatis.

---

**Prinsip akhir:** CMRP mengukur kemampuan mengambil keputusan yang tepat untuk bisnis, proses, aset, orang, dan pelaksanaan maintenance. Belajar konsep dan menguji alasan tiap pilihan lebih penting daripada menghafal kunci. 


## Tambahan V2.3 — Mock B, 29 November 2026

Aplikasi kini menyediakan **Mock A (110)** dan **Mock B (110 soal orisinal baru)**, masing-masing 22 soal per pilar untuk diagnostic cross-pillar yang seimbang, serta 34 flashcard. Semua soal bersifat latihan, bukan soal SMRP nonpublik. Lihat `materi.html` modul 15–21 untuk penjelasan tambahan.

### Audit sumber belajar yang diunggah

- Gulati ed. 3, 738 halaman: rujukan utama; penjelasan diparafrasekan, tidak didistribusikan sebagai PDF.
- Comprehensive CMRP Practice Questions and Explanations, 95 soal: digunakan untuk memetakan advanced topics (LCC, OEE, Cpk, TOC, Weibull, ROP, work management).
- Question from SMRP-1 (4 halaman): sampel tipe kompetensi; tidak disalahartikan sebagai bank ujian nonpublik.
- File latihan 148 soal, file latihan 120 halaman, dan Udemy mock: inspirasi cakupan dan distraktor, kunci soal tidak dipercaya tanpa verifikasi.
- Screenshot pengguna: temuan availability, MOC, wrench time, Pillar 4, electrical insulation, SOP compliance.

### Rumus dan jebakan baru

- NPV mempertimbangkan waktu cash flow; simple payback tidak.
- Reliability series mengalikan komponen wajib, parallel `1−∏(1−Ri)` membutuhkan asumsi independensi.
- Weibull β<1 menurun, β=1 konstan, β>1 meningkat (hazard).
- Mean downtime (MDT) mencakup tunggu logistik/administrasi; berbeda dengan active repair MTTR.
- SPC control limits ≠ process specifications; Cpk menilai centering dan spread dengan asumsi proses stabil.
- ROP menggabungkan lead-time demand dan safety stock, bukan semata rata-rata pemakaian.
- Ready backlog weeks = planned/ready maintenance man-hours / effective weekly capacity.

Untuk detail lihat `materi.html` yang menyertakan batas sumber Gulati versus pengayaan teknis.