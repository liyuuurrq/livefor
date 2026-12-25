# Livefor

Livefor — aplikasi Rencana Anggaran Biaya (RAB) dan Tracking Proyek untuk arsitektur & konstruksi, by liyuuu_4.

Versi live: https://livefor-rab.vercel.app

## Fitur

- **A-01 RAB** — susun RAB per kelompok pekerjaan, master harga bahan/upah/alat, generate otomatis, cetak/simpan PDF.
- **B-02 Tracking Proyek** — 12 tahap berbobot, biaya vs anggaran, jadwal pelaksanaan, foto progres (kamera/galeri), unduh laporan PDF A3/A4.
- **Jadwal & Kurva S** — rencana vs realisasi, Gantt, bobot mingguan.
- Bahasa Indonesia / English (ID|EN).

Data tersimpan di browser masing-masing pengguna (localStorage), tanpa server dan tanpa akun.

## Menjalankan

Repo ini berisi hasil build statis yang sama dengan versi live di Vercel. Cukup sajikan folder ini sebagai situs statis, misalnya:

```bash
npx serve .
```

atau deploy langsung ke Vercel / GitHub Pages.

## Struktur

- `index.html` — halaman utama
- `assets/main.js` — aplikasi (bundle; gambar blob & hero tertanam di dalamnya)
- `assets/main.css` — gaya utama
- `assets/kurva-s.css` — gaya tab Jadwal & Kurva S
- `assets/tracking-pdf.js` — pembuat PDF laporan B-02 (dimuat saat unduh PDF)
