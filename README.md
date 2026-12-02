# 🎨 GrafikaKu — Media Pembelajaran Interaktif Desain Grafis

**GrafikaKu** adalah media pembelajaran interaktif berbasis web (*Single Page Application*) untuk siswa **Kelas XI SMK jurusan Desain Komunikasi Visual (DKV)** pada Kurikulum Merdeka (Fase F). Aplikasi ini dirancang dengan gaya visual **Neo-Brutalism / Retro Pop** yang kontras dan responsif, serta dilengkapi **Dashboard Monitoring Guru** berbasis **Supabase** untuk memantau progres belajar, skor evaluasi, dan karya praktik siswa secara *real-time*.

---

## ✨ Fitur Utama

### 👨‍🎓 Halaman Siswa (`index.html`)
- **Identitas & Sesi Lab (`Ganti Siswa`):** Mendukung pengisian Nama Lengkap, Kelas, dan No. Absen, serta tombol *Ganti Siswa* agar komputer lab dapat dipakai bergantian tanpa mencampur progres antar siswa.
- **Beranda & Progres Belajar Dinamis:** Menghitung ketercapaian belajar siswa secara objektif (`0%–100%`) dengan bobot seimbang per modul (33,33% tiap modul).
- **CP & TP + Pemanasan (*Warmup*):** Menyajikan Capaian & Tujuan Pembelajaran (TP 1–TP 3) beserta aktivitas pencocokan istilah desain.
- **Modul 1 — 9 Prinsip Dasar Desain Grafis (TP 1):** Materi interaktif (Unity, Balance, Composition, Proportion, Rhythm, Emphasis, Simplicity, Clarity, Space), kanvas karya beranotasi (hotspot pin `1`, `2`, `3`), pengalih mode *Simetris/Asimetris*, *checkpoint* acak per prinsip, serta sistem penguncian bertahap (*gating*).
- **Latihan Interaktif:** Aktivitas menandai area penekanan (*Emphasis*) langsung pada kanvas SVG dan menyusun urutan prosedur SOP.
- **Kuis Evaluasi Akhir (10 Soal):** Pengacakan urutan soal dan opsi jawaban per sesi. Skor $\ge 75$ (KKTP) otomatis membuka akses ke Modul 2 dan Modul 3.
- **Modul 2 — SOP Adobe Photoshop (TP 2):** Eksplorasi antarmuka (Toolbox, Kanvas, Layer), video tutorial YouTube tertanam, panduan SOP langkah 1–6, unduh berkas latihan (`AS10`), serta unggah karya `.png` (`M2_Nama_Kelas.png`) beserta *checklist* rubrik mandiri.
- **Modul 3 — Komunikasi Visual (TP 3):** Simulasi diagram alur (*Komunikator → Pesan → Media → Komunikan*), tabel perbandingan media cetak vs digital, studi kasus, dan *checkpoint*.
- **Glosarium Desain Grafis:** Modal daftar istilah dengan *live search*, filter kategori modul, dan akordion interaktif.

### 👩‍🏫 Dashboard Monitoring Guru (`guru.html`)
- **Proteksi PIN:** Gerbang akses menggunakan PIN Guru (default: `2026`).
- **Statistik & Tabel Real-Time:** Menampilkan total siswa terdata, rata-rata skor kuis, jumlah tuntas KKTP, karya Modul 2 masuk, dan kelulusan Modul 3.
- **Filter & Pencarian:** Cari siswa berdasarkan nama atau saring per kelas.
- **Pratinjau & Unduh Karya:** Melihat dan mengunduh gambar PNG hasil tugas Modul 2 siswa langsung dari Supabase Storage.
- **Ekspor CSV & Hapus Data:** Mengunduh rekap nilai ke berkas `.csv` (Excel) dan menghapus data uji coba melalui modal konfirmasi.

---

## 🛠️ Teknologi yang Digunakan

- **Frontend:** HTML5, CSS3 (Neo-Brutalism / Retro Pop), Vanilla JavaScript (ES6+)
- **Tipografi:** Google Fonts (`Space Grotesk` & `Plus Jakarta Sans`)
- **Database & Storage:** Supabase (`@supabase/supabase-js` v2 — PostgreSQL & Storage Bucket `modul2-karya`) + `localStorage`
- **Media Video:** YouTube Embed
- **Hosting:** Vercel (`https://grafikaku.vercel.app/`)

---

## 📁 Struktur Direktori Inti

```text
grafikaku/
├── index.html                                  # Halaman utama siswa (SPA)
├── GrafikaKu — Web Alpha.html                  # Salinan sinkron halaman utama
├── guru.html                                   # Dashboard Monitoring Guru
├── assets/
│   ├── css/style.css                           # Stylesheet utama Neo-Brutalism
│   └── js/
│       ├── app.js                              # Logika utama SPA
│       ├── supabase_config.js                  # Konfigurasi URL, Publishable Key, & PIN Guru
│       ├── supabase_sync.js                    # Sinkronisasi progres & upload karya
│       └── data/
│           ├── principles.js                   # Data materi & checkpoint Modul 1
│           └── quiz_glossary.js                # Soal Kuis Akhir & data Glosarium
├── pages/                                      # Referensi potongan halaman modular
├── docs/
│   └── supabase_setup.sql                      # Skrip SQL skema tabel, RLS, & Storage Supabase
└── README.md
```

---

## 🚀 Cara Menjalankan & Konfigurasi

1. **Jalankan secara lokal:**
   Buka `index.html` menggunakan Live Server (VS Code) atau server statis lokal lainnya.
2. **Aktifkan Database Supabase (untuk Monitoring Guru):**
   - Buat project di [supabase.com](https://supabase.com).
   - Buka **SQL Editor → New Query**, jalankan seluruh isi skrip [`docs/supabase_setup.sql`](docs/supabase_setup.sql).
   - Buka **Project Settings → API Keys**, salin **Project URL** dan **Publishable key** ke file [`assets/js/supabase_config.js`](assets/js/supabase_config.js).
   - Ubah `teacherPin` pada `assets/js/supabase_config.js` bila diperlukan (default: `2026`).
3. **Akses Dashboard Guru:**
   Buka `guru.html` (atau klik tautan *Dashboard Guru* di footer halaman utama) dan masukkan PIN.

---

## 📚 Dokumentasi & Instrumen Terkait

- [`Buku_Penggunaan_Sistem_GrafikaKu.md`](Buku_Penggunaan_Sistem_GrafikaKu.md) — Buku panduan penggunaan sistem untuk siswa dan guru.
- [`STRUKTUR_DIREKTORI.md`](STRUKTUR_DIREKTORI.md) — Penjelasan rinci struktur berkas inti proyek.
- [`design_system.md`](design_system.md) — Panduan desain visual Neo-Brutalism.
- [`project_context.md`](project_context.md) — Ringkasan teknis dan status fitur.
- [`instrumen_test_case_functional_suitability.md`](instrumen_test_case_functional_suitability.md) — Instrumen *test case* ISO/IEC 25010 (*Functional Completeness* & *Correctness*).
- [`Instrumen_B_Validasi_Fungsi_Guru_GrafikaKu.docx`](Instrumen_B_Validasi_Fungsi_Guru_GrafikaKu.docx) — Lembar validasi fungsi media oleh guru.

---

## 👥 Tim Pengembang (Kelompok 6 Multimedia Pembelajaran 2026)

1. **Nur Hidayat**
2. **Nailha Dinda Aprilia**
3. **Islatul Adha**
4. **M. Abi Rafdi Alkhairi**
