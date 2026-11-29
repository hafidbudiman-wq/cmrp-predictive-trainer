# CMRP Predictive Trainer

Aplikasi latihan CMRP/SMRP interaktif berbasis HTML statis. Dibuat untuk membantu belajar lima pilar SMRP, **bukan** produk resmi SMRP dan **bukan** bocoran soal sertifikasi.

## Jalankan

- Buka **`index.html`** melalui GitHub Pages, atau unduh `index.html` dan `materi.html` dalam folder yang sama.
- Klik **📚 Knowledge Base** untuk membuka kumpulan materi dari diskusi pembelajaran.
- Mulai **Diagnostic 25 soal**, latihan per pilar, atau **Mock 110 soal / 150 menit**.
- Setelah selesai, baca alasan jawaban, penjelasan Gulati, dan hasil per pilar.

## Materi

- `index.html`: aplikasi latihan interaktif (220 soal orisinal, timer, pembahasan, progres lokal).
- `materi.html`: panduan belajar yang dapat dicari dari browser.
- `docs/KNOWLEDGE_BASE.md`: catatan terstruktur hasil pembelajaran SMRP/CMRP, termasuk rumus, organisasi, MOC, TPM, dan audit kunci latihan.

## Status dan batasan

- Progres tersimpan di **localStorage browser**, bukan database online. Tidak otomatis sinkron antar perangkat.
- Pembagian 22 soal per pilar adalah **desain latihan seimbang**, bukan distribusi resmi soal ujian.
- Rujukan Gulati ditulis dalam bentuk **parafrasa**; nomor halaman merujuk ke PDF 738 halaman yang digunakan saat belajar.
- Buku dan soal pihak ketiga **tidak dimasukkan** ke repository publik.
- Periksa syarat dan kebijakan ujian melalui [SMRP](https://smrp.org/) yang resmi.

## GitHub Pages

Di repository: **Settings → Pages → Deploy from a branch → main → /(root) → Save**. Setelah GitHub menyatakan Pages aktif, situs akan berada pada `https://hafidbudiman-wq.github.io/cmrp-predictive-trainer/`.

## Catatan

Ringkasan pengetahuan di repo bukan transkrip penuh seluruh percakapan. Ini merangkum poin pembelajaran yang relevan agar dapat diteruskan pada pengembangan berikutnya.


## Update V2.3 — 29 November 2026
- **220 soal orisinal:** 110 Mock A + **110 Mock B baru** (22 per pillar), 34 kartu hafalan.
- Pilih tombol **Mock B — 110 soal baru** pada beranda, lalu lihat pembahasan di hasil ujian.
- Knowledge Base diperluas menjadi **21 modul** dengan review referensi unggahan dan batas prediksi soal asli.
- Soal sumber PDF dipakai sebagai pemetaan topik dan pengujian kualitas; **tidak disalin langsung** ke repository publik.
- Semua rujukan Gulati pada topik yang tidak dibahas secara eksplisit ditandai sebagai **pengayaan terkait**.