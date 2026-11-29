# CMRP Predictive Trainer V3.0

Aplikasi latihan CMRP independen (tidak berafiliasi/di-endorse SMRP).

**Live:** https://hafidbudiman-wq.github.io/cmrp-predictive-trainer/

## Fitur
- **220 soal pilihan ganda orisinal** (2×110): Mock A & Mock B (masing-masing 150 menit), diagnostic 25, drill per pilar dan fungsi BoK.
- **33 fungsi** dari 5 pilar SMRP sesuai Exam Outline 2026, tag BoK untuk setiap soal Mock B.
- Pembahasan Bahasa Indonesia dilengkapi rujukan buku *Ramesh Gulati, Maintenance and Reliability Best Practices, 3rd ed.*; parafrasa, bukan kutipan.
- Kalkulator OEE, MTBF, MTTR, availability, wrench time, Cpk, RPN, EOQ, ROP, reliability series/parallel.
- Dashboard riwayat belajar tersimpan secara lokal per browser, tanpa akun atau server.
- `materi.html`: materi ringkasan; `blueprint.html`: blueprint 33 fungsi + pemeriksaan sumber + latihan spesifik.

## Batasan
- Bukan kumpulan soal rahasia/ujian asli, dan skor simulasi bukan peluang lulus atau cut-score resmi.
- Dokumen PDF yang pengguna unggah tidak disalin ke repository publik.
- **Kunci PDF pihak ketiga tidak dianggap sudah benar**. Simulasi mengutamakan soal orisinal yang diperiksa, tetapi tetap merupakan bahan belajar nonresmi.
- Jika data browser dihapus, progres dapat hilang; tidak disinkronkan lintas perangkat.

## Struktur
- `index.html` — aplikasi latihan
- `materi.html` — knowledge base
- `blueprint.html` — BoK function guide dan latihan terarah
- `docs/KNOWLEDGE_BASE.md` — ringkasan konsep
- `docs/SOURCE_AUDIT.md` — sumber, provenance, batasan penggunaan

[Handbook SMRP (official)](https://smrp.org/wp-content/uploads/2026/10/SMRP-Candidate-Handbook.pdf) | [Official SMRPCO practice tests](https://smrp.org/certification/get-certified/official-smrpco-practice-tests/)