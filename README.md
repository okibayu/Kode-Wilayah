# Eksplorasi Kode Wilayah Administrasi Indonesia

Aplikasi web interaktif berbasis satu berkas (*single-file*) HTML, Tailwind CSS, dan Vanilla JavaScript untuk melakukan pencarian, pemfilteran bertingkat (*cascading*), dan penelusuran puluhan ribu data **Kode Wilayah Administrasi Indonesia (Permendagri 72_2019)** secara cepat langsung di peramban (*client-side*).

---

## Sumber Data

Aplikasi ini mengambil data secara *real-time* melalui Fetch API dari repositori GitHub:
- **URL CSV:** [`https://raw.githubusercontent.com/okibayu/Kode-Wilayah/refs/heads/main/kodewilayah.csv`](https://raw.githubusercontent.com/okibayu/Kode-Wilayah/refs/heads/main/kodewilayah.csv)

---

## Fitur Utama

1. **Pengindeksan Hierarki Otomatis & Cepat**
   - Mem-parsing puluhan ribu baris CSV dalam hitungan milidetik menggunakan struktur `Map` untuk pemetaan relasi induk (*parent lookup*).
   - Mengklasifikasikan tingkat wilayah secara otomatis berdasarkan struktur panjang kode:
     - **Provinsi** (`XX` — 2 karakter)
     - **Kabupaten / Kota** (`XX.XX` — 5 karakter)
     - **Kecamatan** (`XX.XX.XX` — 8 karakter)
     - **Kelurahan / Desa** (`XX.XX.XX.XXXX` — 13 karakter)

2. **Pencarian Cerdas (*Instant Search & Highlighting*)**
   - Mendukung pencarian berdasarkan **nama wilayah** (contoh: `Gambir`, `Bandung`) maupun **kode wilayah** baik menggunakan tanda titik (`31.71`) maupun tanpa titik (`3171`).
   - Dilengkapi *debounce* 150 ms dan penyorotan (*highlight*) otomatis pada teks yang cocok.

3. **Filter Bertingkat (*Cascading Dropdowns*) & Tab Tingkat Wilayah**
   - Filter berurutan dari **Provinsi &rarr; Kabupaten/Kota &rarr; Kecamatan**.
   - Tab filter cepat untuk menyaring hasil berdasarkan tingkat wilayah tertentu lengkap dengan penghitung jumlah entitas secara *real-time*.

4. **Paginasi Ringan, Salin Cepat & Ekspor CSV**
   - Navigasi halaman yang responsif (pilihan 25, 50, atau 100 baris per halaman) agar peramban tetap ringan.
   - Tombol salin instan untuk menyalin **Kode Wilayah** atau **Informasi Lengkap** (kode, nama, tingkat, dan jalur hierarki induk) ke papan klip (*clipboard*).
   - Fitur **Export CSV** untuk mengunduh seluruh hasil pencarian/filter aktif ke dalam berkas `.csv`.

---

## Struktur Berkas

```text
.
├── index.html   # Aplikasi utama (HTML, styling Tailwind CSS, dan logika JavaScript)
└── README.md    # Dokumentasi ringkasan dan panduan penggunaan aplikasi
```

---

## Cara Menjalankan

Karena aplikasi ini bersifat *standalone* tanpa memerlukan proses *build* atau dependensi server:

1. Unduh atau simpan berkas `index.html`.
2. Buka berkas `index.html` secara langsung menggunakan peramban modern (Chrome, Firefox, Edge, Safari) atau jalankan melalui server lokal seperti VS Code **Live Server**.
3. Pastikan perangkat terhubung ke internet untuk memuat data CSV dari GitHub dan CDN Tailwind CSS.
