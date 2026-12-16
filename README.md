# Jaring Website

**Website profil perusahaan PT Jaring Solusi Aplikasi (Net2Software)**

> Commitment, Integrity, Future.

![Next.js](https://img.shields.io/badge/Next.js-15.5.5-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19.1.0-20232A?logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)

**[Lihat Live Demo](https://jaring-website.vercel.app/)**

## Daftar Isi

- [Tentang Proyek](#tentang-proyek)
- [Fitur](#fitur)
- [Teknologi](#teknologi)
- [Memulai](#memulai)
- [Struktur Proyek](#struktur-proyek)
- [Panduan Pengembangan](#panduan-pengembangan)
- [Deployment](#deployment)
- [Keterbatasan dan Rencana Pengembangan](#keterbatasan-dan-rencana-pengembangan)
- [Kontribusi Saya](#kontribusi-saya)

## Tentang Proyek

Jaring Website memperkenalkan PT Jaring Solusi Aplikasi, sebuah *software house* di Jakarta, beserta model bisnis, layanan, portofolio proyek, sertifikasi, dan informasi kontaknya. Antarmuka website menggunakan Bahasa Indonesia, dengan sebagian istilah layanan dalam Bahasa Inggris.

Proyek ini berfokus pada sisi *frontend*. Seluruh konten ditulis langsung di dalam kode, tanpa *backend*, basis data, atau CMS.

## Fitur

### Halaman

| Rute | Halaman | Isi |
|---|---|---|
| `/` | Beranda | Hero, profil singkat, model bisnis, layanan, sertifikasi ISO, dan kontak |
| `/aboutUs` | Tentang Kami | Profil perusahaan dan enam fokus bisnis |
| `/ourServices` | Layanan Kami | Tujuh kategori layanan beserta portofolio proyek dalam bentuk akordeon |
| `/contactUs` | Kontak Kami | Alamat, email, telepon, jam kerja, dan formulir pesan (tampilan saja) |

### Interaksi Antarmuka

- **Navbar adaptif:** tampilan berubah saat halaman digulir, dan menjadi menu *hamburger* pada layar kecil.
- **Tautan langsung ke layanan:** kartu layanan di Beranda membuka kategori terkait di halaman Layanan, lalu menggulir ke posisinya.
- **Desain responsif:** tata letak menyesuaikan perangkat seluler dan desktop.
- **Kontak cepat:** alamat, email, dan nomor telepon dapat diklik.

### Kategori Layanan

| ID | Layanan | Contoh Proyek |
|:-:|---|---|
| 1 | Automatic Fare Collection | DAMRI, TransJakarta, Suroboyo, Biskita, Trans Koetaradja |
| 2 | Intelligent Transportation System | Smart Traffic Light, Fleet Management System |
| 3 | Solusi Perbankan | SCMS, NOBU, E-Wallet |
| 4 | Elektronifikasi & Otomatisasi | E-Ticketing, Parking System, Vending Machine |
| 5 | Platform Digitalisasi | SIGNAL, E-KIR, MaterialDigital |
| 6 | E-Commerce & Marketplace | AkuJual, AkuTitip |
| 7 | Retail Solution | Manajemen Grosir |

ID dipakai pada parameter URL. Contoh: `/ourServices?open=2` membuka Intelligent Transportation System.

## Teknologi

| Teknologi | Versi | Kegunaan |
|---|---|---|
| [Next.js](https://nextjs.org/) | 15.5.5 | Framework dengan App Router dan Turbopack |
| [React](https://react.dev/) | 19.1.0 | Pembuatan antarmuka |
| [TypeScript](https://www.typescriptlang.org/) | 5.x | Pengetikan statis pada halaman (komponen masih `.jsx`) |
| [Tailwind CSS](https://tailwindcss.com/) | 4.x | Styling dan responsivitas |
| [Lucide React](https://lucide.dev/) | 0.546 | Ikon menu |
| [ESLint](https://eslint.org/) | 9.x | Pemeriksaan kualitas kode |

## Memulai

### Prasyarat

- [Node.js](https://nodejs.org/) versi 20 atau lebih baru
- npm
- Koneksi internet saat *build*, karena font Geist diambil dari Google Fonts

### Instalasi

1. *Clone* repositori (ganti `<URL-REPOSITORI>` dengan alamat repositori ini):

   ```bash
   git clone <URL-REPOSITORI> jaring-website
   cd jaring-website
   ```

2. Pasang dependensi:

   ```bash
   npm ci
   ```

3. Jalankan server pengembangan:

   ```bash
   npm run dev
   ```

4. Buka [http://localhost:3000](http://localhost:3000).

Proyek ini tidak memerlukan *environment variable*.

### Perintah yang Tersedia

| Perintah | Fungsi |
|---|---|
| `npm run dev` | Menjalankan server pengembangan |
| `npm run build` | Membuat *build* produksi |
| `npm run start` | Menjalankan hasil *build* (jalankan `build` lebih dulu) |
| `npm run lint` | Memeriksa kode dengan ESLint |

## Struktur Proyek

```text
.
├── public/
│   └── img/
│       ├── icons/             # Ikon layanan, sertifikasi, dan media sosial
│       ├── ourServices/       # Gambar portofolio proyek
│       └── ...                # Logo dan gambar latar
├── src/
│   ├── app/
│   │   ├── aboutUs/page.tsx
│   │   ├── contactUs/page.tsx
│   │   ├── ourServices/page.tsx
│   │   ├── globals.css        # Style global
│   │   ├── layout.tsx         # Layout utama, font, dan metadata
│   │   └── page.tsx           # Beranda
│   └── components/
│       ├── Footer.jsx
│       └── Navbar.jsx
├── next.config.ts
├── eslint.config.mjs
├── postcss.config.mjs
├── tsconfig.json
└── package.json
```

Alias `@/` mengarah ke folder `src/`.

## Panduan Pengembangan

### Mengubah Konten

| Konten | Lokasi |
|---|---|
| Kartu layanan di Beranda | Array `ourServices` di `src/app/page.tsx` |
| Fokus bisnis | Array `fokusBisnis` di `src/app/aboutUs/page.tsx` |
| Kategori dan portofolio | Array `services` di `src/app/ourServices/page.tsx` |
| Menu navigasi | `src/components/Navbar.jsx` |
| Informasi footer | `src/components/Footer.jsx` |

Informasi kontak ditulis di tiga tempat: Beranda, halaman Kontak, dan Footer. Perbarui ketiganya agar tetap konsisten.

### Menambah Proyek Portofolio

1. Simpan gambar di `public/img/ourServices/`.
2. Tambahkan entri ke array `projects` pada kategori yang sesuai:

   ```ts
   { img: "/img/ourServices/nama-file.png", name: "NAMA PROYEK" }
   ```

Jika menambah kategori layanan baru, samakan urutannya dengan kartu di Beranda. Tautan `?open=` dihitung dari urutan kartu.

### Warna Utama

| Warna | Kode | Penggunaan |
|---|---|---|
| Oranye | `#F58634` | Tombol dan aksen |
| Biru | `#196CB4` | Latar bagian dan footer |
| Ungu gelap | `#201A36` | Navbar di Beranda |

## Deployment

Demo berjalan di domain Vercel. Untuk men-*deploy* salinan sendiri:

1. *Push* kode ke GitHub.
2. Impor repositori di [Vercel](https://vercel.com/new).
3. Gunakan pengaturan bawaan Next.js, lalu pilih **Deploy**.

## Keterbatasan dan Rencana Pengembangan

- [ ] Hubungkan formulir kontak ke layanan email atau API, lengkap dengan validasi.
- [ ] Tambahkan tautan pada ikon media sosial.
- [ ] Ganti judul dan deskripsi bawaan "Create Next App" di `layout.tsx`, serta ubah `lang="en"` menjadi `lang="id"`.
- [ ] Perbaiki ejaan "INTELLEGENCE" menjadi "INTELLIGENT" di Beranda.
- [ ] Perbaiki salah ketik kelas CSS `fofnt-semibold` dan `trantition-all`.
- [ ] Ganti elemen navigasi berbasis `onClick` dengan `Link` demi aksesibilitas dan SEO.
- [ ] Satukan bagian kontak yang terduplikasi menjadi satu komponen.

## Kontribusi Saya

**Frontend Developer (Proyek Magang)**

- Mengembangkan antarmuka website perusahaan.
- Membuat komponen responsif dengan React dan Tailwind CSS.
- Menerjemahkan desain UI/UX menjadi halaman web yang berfungsi.
- Berkolaborasi dengan tim pengembang untuk menjaga konsistensi pengalaman pengguna.

---

**PT Jaring Solusi Aplikasi**<br>
Jl. Krekot Bunder Raya No. 26, Pasar Baru, Sawah Besar, Jakarta Pusat 10710<br>
Email: cs@net2software.com · Telepon: (021) 345 2130
