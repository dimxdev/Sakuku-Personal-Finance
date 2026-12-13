[English](README.md) | **Bahasa Indonesia**

# SakuKu: Prototipe Aplikasi Keuangan Pribadi

SakuKu adalah prototipe aplikasi keuangan pribadi bergaya aplikasi seluler untuk pelajar dan profesional muda. Pengguna dapat mencatat pemasukan dan pengeluaran, menetapkan target tabungan, melihat laporan bulanan, dan mengelola pengingat, semuanya dalam antarmuka yang bersih dan sederhana. Aplikasi ditampilkan di dalam bingkai ponsel di tengah layar, sehingga terasa seperti aplikasi seluler meskipun dibuka di peramban desktop.

Aplikasi ini adalah prototipe sisi depan untuk mata kuliah Interaksi Manusia dan Komputer, dengan fokus pada desain UI dan UX. Tidak ada backend: login, registrasi, dan seluruh data disimulasikan di peramban, data dimulai dari nilai contoh (seed), dan akan kembali ke awal ketika halaman dimuat ulang.

## Tangkapan layar

<p align="center">
  <img src="docs/screenshots/sakuku-1.webp" width="100%" alt="SakuKu" />
</p>
<p align="center">
  <img src="docs/screenshots/sakuku-2.webp" width="49%" alt="SakuKu" />
</p>

## Fitur

- Layar splash, onboarding, login, dan registrasi.
- Dasbor beranda berisi saldo, pemasukan, pengeluaran, dan target tabungan utama.
- Menambah pemasukan atau pengeluaran dengan keypad numerik dan kategori bergambar ikon.
- Target tabungan: buat, ubah, dan hapus.
- Pengingat: buat, ubah, aktifkan atau nonaktifkan, dan hapus.
- Riwayat transaksi dengan pencarian dan filter berdasarkan tipe, tanggal, dan kategori.
- Laporan bulanan dengan grafik pemasukan dibanding pengeluaran dan rincian per kategori.
- Metode pembayaran (rekening bank dan dompet digital): tambah, ubah, dan hapus.
- Layar profil: ubah profil, ubah kata sandi, privasi dan data, pusat bantuan, bantuan dan dukungan, tentang aplikasi.
- Mode terang dan gelap, dialihkan dengan satu ketukan.
- Antarmuka dwibahasa, Indonesia dan Inggris, yang dapat diganti seketika.

## Teknologi

- React 18 dan TypeScript
- Vite 6
- Tailwind CSS 4 dan komponen shadcn/ui (Radix UI)
- Motion untuk transisi antarlayar
- Recharts untuk grafik
- Sonner untuk notifikasi toast
- next-themes untuk pengalih tema, Lucide untuk ikon

## Cara kerja

`src/app/App.tsx` menyimpan layar yang sedang aktif di state dan menampilkan komponen layar yang sesuai, dengan transisi animasi antarlayar. Tidak ada perutean berbasis URL. `src/app/data/store.tsx` menyimpan transaksi, target tabungan, pengingat, dan pengguna di state React, dimulai dari data contoh, sedangkan `src/app/data/i18n.tsx` menyimpan teks bahasa Indonesia dan Inggris.

## Struktur proyek

```
src/
  app/
    App.tsx             pergantian layar di dalam bingkai ponsel
    components/         komponen bersama (BottomNav, TransactionRow, ...)
      screens/          satu berkas per layar
      ui/               komponen shadcn/ui
    data/               store.tsx (state dan data contoh), i18n.tsx (terjemahan)
  styles/               gaya Tailwind dan tema
docs/screenshots/
```

## Memulai

Prasyarat: Node.js dan npm (atau pnpm).

```bash
npm install
npm run dev       # biasanya http://localhost:5173
npm run build     # build produksi
```

## Konteks

Proyek mata kuliah Interaksi Manusia dan Komputer, dikerjakan oleh tim beranggotakan tiga orang, dengan fokus pada desain UI dan UX.

| Nama | GitHub |
|---|---|
| Dimas | [@dimxdev](https://github.com/dimxdev) |
| Nabila | [@nabilaasn](https://github.com/nabilaasn) |
| Safril | [@fril08](https://github.com/fril08) |
