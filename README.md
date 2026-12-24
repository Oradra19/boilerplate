# Next.js Feature-First Boilerplate

![CI](https://github.com/Oradra19/boilerplate/actions/workflows/ci.yml/badge.svg)

Boilerplate Next.js + TypeScript yang sudah siap pakai dengan arsitektur **feature-first**, komponen **shadcn/ui**, manajemen state server **TanStack Query**, standar kode otomatis (**ESLint**, **Husky**, **lint-staged**), dan **CI GitHub Actions**.

Dibuat untuk mempercepat inisialisasi project baru tanpa perlu setup ulang konfigurasi dasar dari nol.

## Tech Stack

- **Framework:** Next.js (App Router)
- **Language:** TypeScript
- **UI Components:** shadcn/ui
- **Styling:** Tailwind CSS
- **Data Fetching / Server State:** TanStack Query
- **Package Manager:** pnpm
- **Code Quality:** ESLint, Husky, lint-staged
- **CI:** GitHub Actions (`.github/workflows/ci.yml`)

## Arsitektur: Feature-First

Project ini menggunakan struktur **feature-first** supaya kode tetap rapi, modular, dan mudah dikembangkan saat skala aplikasi membesar. Setiap fitur memiliki foldernya sendiri (komponen, hooks, API/service, types) alih-alih menumpuk semua file berdasarkan jenisnya.

```text
src/
├── app/                # Routing Next.js App Router (page, layout, api)
├── components/         # Komponen UI bersama / global (termasuk shadcn/ui)
│   └── ui/             # Komponen bawaan shadcn/ui
├── features/           # Modul berdasarkan fitur bisnis
│   └── example/
│       ├── api/        # Request / query function (untuk TanStack Query)
│       ├── components/ # Komponen khusus fitur ini
│       ├── hooks/      # Custom hooks khusus fitur ini
│       └── types/      # Tipe TypeScript khusus fitur ini
├── lib/                # Utilitas dan konfigurasi global (misal utils.ts)
└── providers/          # Context & QueryClientProvider (jika ada)
```
