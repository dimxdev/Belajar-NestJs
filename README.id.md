[English](README.md) | **Bahasa Indonesia**

# Belajar NestJS

Catatan belajar dan kode latihan NestJS, ditulis sambil mengikuti roadmap 15 pertemuan yang bergerak dari dasar kerangka kerja hingga REST API kecil bergaya produksi. Repositori ini terdiri dari dua bagian: roadmap itu sendiri (dokumen) dan proyek NestJS yang berjalan, tempat materi tiap pertemuan dipraktikkan.

Roadmap ditulis dalam bahasa Indonesia. Kode latihan saat ini mencakup pertemuan 1 sampai 5 (commit terakhir bernama "pertemuan 5"). Pertemuan 6 sampai 15 sudah direncanakan di roadmap tetapi belum diimplementasikan dalam kode.

## Roadmap

Roadmap lengkap, berisi teori, praktik, dan hasil yang diharapkan untuk setiap pertemuan, ada di [NestJS-Roadmap.md](NestJS-Roadmap.md).

| Fase | Pertemuan | Topik |
|------|-----------|-------|
| 1. Fondasi | 1 sampai 5 | Arsitektur, controller dan routing, dependency injection, module, DTO dan validasi |
| 2. Database dan autentikasi | 6 sampai 10 | Prisma dengan PostgreSQL, CRUD database, autentikasi JWT, guard, kontrol akses berbasis peran |
| 3. Fitur lanjutan | 11 sampai 14 | Exception filter, middleware, pipe dan interceptor, unggah berkas dengan Multer, struktur proyek enterprise |
| 4. Proyek akhir | 15 | Course Marketplace API (autentikasi, pengguna, kursus, kategori, pendaftaran kursus) |

Roadmap juga memuat topik lanjutan: refresh token, verifikasi email, Google OAuth, Swagger, paginasi, cache Redis, Docker, pengujian, antrean, WebSocket, dan microservices.

## Cakupan kode sejauh ini

| Pertemuan | Topik | Lokasi |
|-----------|-------|--------|
| 1 | Struktur aplikasi: `main.ts`, `AppModule`, `AppController`, `AppService` | `src/main.ts`, `src/app.*` |
| 2 | Controller dan routing: rute statis, parameter rute (`:id`), parameter query (`@Query`), `ParseIntPipe`, `@Body`, `GET`, `POST`, `PATCH`, `DELETE` pada `/users` | `src/users/users.controller.ts` |
| 3 | Dependency injection: `UsersService` memakai `GreetingService` dan `LoggerService`; `AuthService` memakai `UsersService` | `src/users`, `src/greeting`, `src/logger`, `src/auth` |
| 4 | Module: `UsersModule` (mengekspor `UsersService`) dan `AuthModule` | `src/users/users.module.ts`, `src/auth/auth.module.ts` |
| 5 | DTO dan validasi: `CreateUserDto` dengan aturan `class-validator` dan `ValidationPipe` global (`whitelist: true`) | `src/users/dto/create-user.dto.ts`, `src/main.ts` |

Data yang dikembalikan endpoint adalah data contoh yang ditulis langsung di kode. Belum ada basis data, dan `AuthController` masih kosong. Berkas uji unit (`*.spec.ts`) dan pengaturan uji e2e hasil generate Nest CLI disertakan.

## Teknologi

- NestJS 11, TypeScript, Node.js
- class-validator dan class-transformer
- Jest dan Supertest untuk pengujian
- ESLint dan Prettier
- pnpm (`pnpm-lock.yaml` disertakan)

## Struktur proyek

```
src/
  app.*          module, controller, dan service utama
  auth/          AuthModule, controller, service
  users/         UsersModule, controller, service, dto/create-user.dto.ts
  greeting/      GreetingService
  logger/        LoggerService
  main.ts        titik masuk, ValidationPipe global
test/            pengaturan uji e2e
NestJS-Roadmap.md   roadmap 15 pertemuan lengkap (bahasa Indonesia)
```

## Memulai

Prasyarat: Node.js dan pnpm (npm juga dapat dipakai).

```bash
pnpm install
pnpm run start:dev    # server pengembangan dengan mode watch, port bawaan 3000
```

Skrip lain:

```bash
pnpm run build        # kompilasi
pnpm run start:prod   # jalankan hasil kompilasi
pnpm run test         # uji unit
pnpm run test:e2e     # uji end-to-end
pnpm run lint         # ESLint
```

Coba endpoint, misalnya `GET /users`, `GET /users/search?nama=Dimas&umur=20`, dan `POST /users` dengan isi JSON berisi `name`, `email`, dan `password` (minimal 8 karakter) untuk melihat pesan validasi.

## Konteks

Repositori belajar pribadi untuk mempelajari NestJS, dicatat per pertemuan.
