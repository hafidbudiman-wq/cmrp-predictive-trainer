# Audit Sumber CMRP — V2.4

Dokumen ini mendata sumber latihan yang pernah diberikan pengguna dan materi eksternal yang diperiksa. Tujuan audit: **pemetaan kompetensi, koreksi kesalahan, dan pembuatan soal baru**, bukan menyalin bank soal berhak cipta ke situs publik.

## Inventaris pengguna (diinspeksi dari berkas lokal yang terpasang)

| Sumber | Volume teramati | Catatan |
|---|---:|---|
| Gulati: *Maintenance and Reliability Best Practices*, 3rd ed. | 738 hlm PDF | Referensi konsep lintas 5 pilar; bab 1–12, Appendix B BoK |
| *Comprehensive CMRP Practice Questions and Explanations* | 55 halaman, 95 soal | Skenario LCC, OEE, risk, RCM, MOC, MRO, workforce, quantitative cases |
| *CMRP MOCKUP TEST – UDEMY* | 151 hlm gambar | Diinspeksi secara visual pada sampel halaman 2,3,4,9,16,31,71,111,141. Pemetaan topik: LORA, komunikasi, availability, flowchart, work order, backlog, Pareto |
| *Question from SMRP-1.pdf* | 4 hlm | Contoh soal BoK, fungsi, RCM, MTBF, hubungan tim & pemasok |
| File berjudul latihan 148 pertanyaan | 54 hlm | Dua file dengan isi sebagian besar duplikat; tidak dihitung ganda |
| File soal 120 halaman | 120 hlm | Latihan umum, beberapa kunci yang membutuhkan koreksi (lihat bawah) |
| Screenshot AhaSlides & latihan di browser | 13 screenshot lokal | Topik reliability, MTTR/MDT, OEE, culture/people/resources, MOC, continuous improvement, KPI, RCM |

**Cakupan inspeksi:** metadata dan ekstraksi teks PDF dapat dicek pada dokumen digital, tetapi seluruh 151 halaman mockup berbasis gambar **belum diaudit pilihan-per-pilihan**. Sebagian screenshot panjang atau resolusi rendah; soal yang tidak terbaca tidak diimpor secara verbatim.

## Kesalahan dan jebakan yang ditemukan

1. Salah satu soal latihan 120 halaman memberi ROA = revenue/total assets; secara definisi keuangan ROA lazimnya **net income/average total assets** (perhatikan kebijakan perhitungan).
2. Soal availability kadang menggunakan denominator ambigu; perlukan definisi waktu wajib beroperasi serta beda inherent dan operational availability.
3. MTTR aktif perbaikan berbeda dari MDT yang mencakup delay.
4. Dalam soal SPC, **control limits** bukan **specification limits**; Cpk perlu asumsi proses stabil.
5. Dokumen question bank tidak dapat membuktikan asal-usul soal sebagai item rahasia ujian CMRP. Tidak akan diklaim sebagai 'real exam questions'.
6. Dari contoh mockup visual, satu pertanyaan availability menguji proporsi waktu siap beroperasi; jawaban persis bergantung pada basis waktu yang ditetapkan di stem.

## Pemetaan tema ke latihan baru

- Business: life-cycle risk and cost, LORA, ROA/ROI/NPV, KPI, gap analysis, business cases.
- Process: OEE/TEEP, flowchart, TOC, 5S, quality, SPC/Cpk, MOC, Six Sigma.
- Equipment: MTBF/MTTR/MDT, reliability block, FMEA/RCA/RCM, vibration, oil/Karl Fischer, thermography, stator partial discharge, P–F interval.
- Organization: culture–people–resources, ADKAR, workforce capability, change agent, hybrid structure, leadership communications.
- Work: planning vs scheduling, work packages, wrench time, backlog, kitting, spares, WO closure and CMMS quality.

## Web / resmi

- [SMRP Body of Knowledge](https://smrp.org/learning-resources/smrp-library/body-of-knowledge/)
- [SMRPCO Official Practice Tests](https://smrp.org/certification/get-certified/official-smrpco-practice-tests/)
- [SMRP CMRP certification overview](https://smrp.org/certification/get-certified/)
- [SMRP Study Materials](https://smrp.org/certification/get-certified/study-materials/)
- [SMRP 110 questions / 2.5 hours](https://smrp.org/certification/get-certified/certification-offerings-process/)

Tidak menyalin halaman web atau soal komersial. Soal mock dibuat khusus untuk latihan dengan beberapa variasi terencana untuk memperkuat kompetensi.

## Pemisahan bukti

- **Gulati:** buku rujukan (parafrasa, chapter/page sebagai rute membaca).
- **User PDFs/screenshots:** pemetaan domain dan sumber contoh; teks tidak direpublikasikan massal.
- **SMRP web:** 5 pilar serta ketentuan format ujian dan official prep resources.
- **New original questions:** penilaian sintetis dengan angka dan konteks baru, bukan item autentik ujian rahasia.