# Portofolio Pribadi

Halaman portofolio personal dibangun dengan **Next.js (App Router)**, **TypeScript**, **Tailwind CSS**, dan **Supabase** untuk menyimpan pesan dari form kontak.

Tema visual terinspirasi tampilan terminal/code editor — abu-hangat gelap, aksen kuning-jingga ala syntax highlighting, kombinasi font serif (judul) dan monospace (detail teknis).

## Tech Stack

- **Framework:** Next.js 14 (App Router)
- **Bahasa:** TypeScript
- **Styling:** Tailwind CSS
- **Database:** Supabase (PostgreSQL) — untuk menyimpan pesan form kontak
- **Font:** Source Serif 4, Inter, JetBrains Mono (via `next/font/google`)

## Struktur Project

```
src/
├── app/
│   ├── layout.tsx       → Root layout, setup font
│   ├── page.tsx         → Halaman utama, merangkai semua section
│   └── globals.css      → Style global & token warna dasar
├── components/
│   ├── Header.tsx        → Navigasi atas
│   ├── Hero.tsx           → Section perkenalan (signature: blok terminal)
│   ├── Projects.tsx       → Daftar project
│   ├── Skills.tsx         → Daftar keahlian
│   ├── Contact.tsx        → Form kontak (Client Component, terhubung Supabase)
│   └── Footer.tsx
├── data/
│   ├── profile.ts        → EDIT FILE INI untuk ganti nama, bio, kontak
│   ├── projects.ts       → EDIT FILE INI untuk ganti daftar project
│   └── skills.ts          → EDIT FILE INI untuk ganti daftar skill
├── lib/
│   └── supabase.ts       → Inisialisasi Supabase client
└── types/
    └── index.ts           → Definisi tipe TypeScript

supabase/
└── migrations/
    └── 001_create_messages_table.sql   → SQL untuk membuat tabel pesan
```

## Cara Personalisasi Konten

Anda **tidak perlu** mengubah komponen apapun untuk mengganti isi portofolio. Cukup edit 3 file di folder `src/data/`:

- `profile.ts` — nama, peran, bio, lokasi, email, link sosial media
- `projects.ts` — daftar project yang ingin ditampilkan
- `skills.ts` — daftar kelompok keahlian

## Instalasi

Lihat langkah lengkap di [`PANDUAN_INSTALASI.md`](PANDUAN_INSTALASI.md).

Ringkasan cepat:
```bash
npm install
cp .env.local.example .env.local
# isi .env.local dengan kredensial Supabase Anda
npm run dev
```

Buka `http://localhost:3000`.

## Catatan Keamanan Dependency

Project ini memakai Next.js versi `14.2.35`, yaitu rilis terbaru di jalur 14.x yang sudah menambal celah keamanan kritis yang diumumkan Desember 2025 (termasuk isu RCE pada React Server Components). Beberapa peringatan `npm audit` yang tersisa berasal dari paket development (ESLint, type-checking) yang tidak ikut ke dalam build produksi. Disarankan menjalankan `npm audit` secara berkala dan mengikuti pengumuman keamanan resmi di [nextjs.org/blog](https://nextjs.org/blog) sebelum men-deploy ke production.
