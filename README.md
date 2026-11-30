# CMRP Predictive Trainer — V2.4

Aplikasi HTML statis untuk latihan **SMRP/CMRP** berdasarkan lima pilar Body of Knowledge, buku rujukan yang dipelajari pengguna, kasus PDF/screenshot yang diunggah, dan sumber resmi SMRP yang terbuka.

> **Bukan aplikasi resmi SMRP, bukan bank soal rahasia, dan pembuatnya tidak mengklaim sebagai pemegang sertifikasi CMRP.** Semua soal yang dipublikasikan ditulis sebagai latihan orisinal. Pembahasan merupakan parafrasa atau analisis; buku PDF/soal pihak ketiga tidak dipublikasikan di repo.

## Akses

- **Latihan:** https://hafidbudiman-wq.github.io/cmrp-predictive-trainer/
- **Knowledge Base:** https://hafidbudiman-wq.github.io/cmrp-predictive-trainer/materi.html
- **GitHub:** https://github.com/hafidbudiman-wq/cmrp-predictive-trainer

Situs dibangun otomatis melalui **GitHub Pages / GitHub Actions** saat `index.html`, `materi.html`, atau dokumen materi diperbarui.

## Bank latihan V2.4

| Kelompok | Jumlah | Desain |
|---|---:|---|
| Mock A | 110 | Versi orisinal awal, tiap pilar 22 |
| Mock B | 110 | Skenario BoK dan kasus unggahan, tiap pilar 22 |
| Mock C | 110 | Konsep, kasus dan perhitungan baru, tiap pilar 22 |
| Mock D | 110 | Variasi penerapan dan perhitungan, tiap pilar 22 |
| Mock E | 110 | Kasus dan hitungan lanjutan, tiap pilar 22 |
| Source Challenge | 50 | Topik dari screenshot dan PDF pengguna, 10 per pilar |
| **Total** | **600** | **120 per pilar** |

- **56 flashcard**, rumus, pencarian soal, pembahasan, simulasi 150 menit, skor, review per pilar dan riwayat browser.
- **Perlu dicatat:** sekitar 100 konsep baru memiliki variasi skenario untuk menguji pemahaman berulang, sehingga 600 soal tidak sama dengan 600 konsep unik.
- Progres disimpan di localStorage perangkat/browser; belum ada sinkron lintas perangkat.

## Sumber dan audit

- **Buku pengguna:** *Maintenance and Reliability Best Practices* (Ramesh Gulati, Third Edition, PDF 738 halaman). Referensi bab dan halaman digunakan sebagai **arah membaca**, tidak selalu mendukung setiap rincian soal hitungan.
- **PDF pengguna:** *Comprehensive CMRP Practice Questions and Explanations* (95 Q); *Question from SMRP-1* (4 halaman); mockup Udemy (151 halaman bergambar); latihan 148 pertanyaan (beberapa salinan duplikat); latihan PDF 120 halaman; tangkapan layar AhaSlides (13 file).
- **Resmi:** [SMRP Body of Knowledge](https://smrp.org/learning-resources/smrp-library/body-of-knowledge/), [SMRPCO Official Practice Tests](https://smrp.org/certification/get-certified/official-smrpco-practice-tests/), [SMRP Study Materials](https://smrp.org/certification/get-certified/study-materials/).
- Baca `docs/SOURCE_AUDIT.md` untuk keterbatasan inspeksi, duplikasi dan contoh kunci keliru.

**Format latihan 110 pertanyaan/150 menit mengikuti format ujian yang dipublikasikan SMRP; proporsi 22 per pilar adalah pilihan desain, bukan blueprint bobot resmi.**

## Panduan GitHub Pages

Buka Settings → Pages dan pilih **GitHub Actions** sebagai Build & Deployment source. Workflow `.github/workflows/deploy-pages.yml` menerbitkan HTML statis dari root repository.

Seluruh dokumen di sini adalah catatan belajar, bukan transkrip mentah percakapan.