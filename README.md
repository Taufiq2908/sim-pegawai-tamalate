# SIMPEG Tamalate

Sistem Informasi Manajemen Kepegawaian & Layanan Administrasi Terintegrasi untuk Kecamatan Tamalate (1 kecamatan dan 11 kelurahan): presensi apel, cuti, KGB, pensiun, kenaikan pangkat, surat masuk/keluar, disposisi, arsip, dan notifikasi.

**Aplikasi (production, AWS):** https://simpeg-tamalate.duckdns.org

| Lingkungan | Database | Penyimpanan file | Cara jalan |
| --- | --- | --- | --- |
| Development (lokal) | Supabase PostgreSQL atau Postgres lokal (Docker) | Supabase Storage atau disk lokal | `npm run dev` |
| Production | Amazon RDS PostgreSQL 17 (Sydney) | Amazon S3 | Docker Compose di EC2, deploy otomatis lewat GitHub Actions |

## Dokumentasi

| Topik | Dokumen |
| --- | --- |
| Desain database | `docs/01-database-design.md` |
| Kontrak API backend–frontend | `docs/02-api-contract.md` |
| Penyimpanan file (Supabase, mode development) | `docs/15-storage-supabase.md` |
| CI/CD dan alur kerja tim | `docs/ci-cd.md` |
| Infrastruktur AWS (Terraform) | `infra/README.md` |
| Deploy, operasional server, migrasi data | `deploy/README.md` |

## Struktur repo

```text
sim-pegawai-tamalate/
├── backend/            # API Express + Prisma
│   ├── prisma/         # schema.prisma, seed.ts, migrations/
│   ├── prisma.config.ts  # datasource via DIRECT_URL
│   ├── src/            # routes, middleware, services, lib/storage.ts
│   ├── src/tools/      # alat migrasi file dan pengecekan S3 (dipakai di server)
│   ├── scripts/        # smoke test, e2e-cuti.ps1, skrip migrasi lama
│   ├── db/             # SQL lama (skema berbahasa Inggris, tidak dipakai lagi)
│   └── Dockerfile
├── frontend/           # Next.js 15 + React 19 (route /api = proxy ke backend)
│   └── Dockerfile
├── infra/              # Terraform: EC2, RDS, S3, ECR, IAM, SSM, monitoring
├── deploy/             # docker-compose, Caddyfile, skrip deploy/backup/migrasi
├── .github/workflows/  # deploy.yml (deploy otomatis ke AWS)
├── docs/               # dokumentasi desain, API, CI/CD
└── README.md
```

## Prasyarat

- Node.js 22
- npm
- Akses ke database development (Supabase), atau Docker Desktop untuk Postgres lokal
- PowerShell (untuk skrip e2e di Windows)

## Backend — quickstart

```powershell
cd backend
Copy-Item .env.example .env   # lalu isi DATABASE_URL dan DIRECT_URL
npm install
npx prisma migrate dev        # butuh akses port 5432
npm run prisma:seed
npm run dev                   # http://localhost:3000
```

Uji cepat:

```powershell
npm run typecheck
npm run storage:smoke
npm run security:smoke
powershell -ExecutionPolicy Bypass -File scripts/e2e-cuti.ps1
```

Catatan `.env` development:

- `DATABASE_URL`: Supabase pooler port 6543 (`?pgbouncer=true`), dipakai aplikasi.
- `DIRECT_URL`: Supabase Session pooler port 5432, dipakai Prisma Migrate. Koneksi direct Supabase hanya mendukung IPv6.
- `STORAGE_DRIVER`: `supabase` atau `local` untuk development. Production memakai `s3`.
- Bila port 5432/6543 diblokir (misalnya WiFi kantor), gunakan tethering, atau Postgres lokal di bawah.

### Postgres lokal dengan Docker (opsional)

```powershell
docker compose -f deploy/docker-compose.local.yml up -d postgres
```

Database lokal memakai PostgreSQL 17. Volume data dari versi 16 tidak bisa dibuka oleh versi 17; hapus dulu dengan `docker compose -f deploy/docker-compose.local.yml down -v`.

## Frontend — quickstart

```powershell
cd frontend
Copy-Item .env.local.example .env.local
npm install
npm run dev                   # http://localhost:3001 (atau port yang ditampilkan)
```

`NEXT_PUBLIC_API_URL` menunjuk ke backend. Di production nilainya ditanam saat image dibangun, jadi perubahan nilai butuh build ulang.

## Akun demo

Akun demo dibuat oleh `npm run prisma:seed` dengan peran berikut. Password tidak dicantumkan di sini karena repo ini publik; lihat `backend/prisma/seed.ts` untuk development, atau tanyakan ke tim.

| Username | Peran |
| --- | --- |
| `superadmin` | Super admin |
| `verifier1` | Staf kepegawaian / operator |
| `kasubag1` | Kasubag / pemeriksa |
| `kasi1` | Kasi / atasan langsung |
| `sekcam1` | Sekretaris camat |
| `camat1` | Camat |
| `pegawai1` | Pegawai kecamatan |
| `pegawai2` | Pegawai kelurahan |

## Alur kerja tim

**Merge ke `main` = langsung tayang di AWS** (sekitar 6 menit).

1. `git switch main && git pull`, lalu buat branch fitur.
2. Kembangkan dan uji di lokal. Aturan ketat production (JWT minimal 32 karakter, cookie `Secure`, CORS tertutup, storage wajib eksplisit) hanya aktif saat `NODE_ENV=production`, jadi development lokal tidak terpengaruh.
3. Buka pull request ke `main`, tinjau, lalu merge.
4. Pantau tab **Actions** di GitHub sampai job `test` dan `deploy` hijau.
5. QA menjalankan uji asap di web production.

Aturan untuk developer:

- Backend dan frontend bertemu di `docs/02-api-contract.md`. Frontend menampilkan tombol dari `availableActions`; backend tetap memvalidasi permission, status, dan ownership.
- Unggah dan baca file selalu lewat `backend/src/lib/storage.ts`. Jangan menulis file langsung ke disk server; file itu hilang saat kontainer diperbarui.
- Migration Prisma sebaiknya hanya menambah tabel atau kolom. Menghapus atau mengganti nama kolom harus dibicarakan dulu.
- Variabel `.env` baru yang dibutuhkan di production harus ditambahkan ke SSM Parameter Store (`infra/ssm.tf`). Tanpa itu, fitur bisa lancar di lokal tetapi rusak di production.
- Folder `infra/`, `deploy/`, dan `.github/` hanya diubah dengan koordinasi.
- Jangan pernah commit `.env`, `terraform.tfvars`, `*.tfstate`, atau kredensial apa pun. Repo ini publik.

## Deploy production (ringkas)

Deploy berjalan otomatis lewat `.github/workflows/deploy.yml`:

1. Uji: typecheck, build, smoke test backend; build frontend.
2. Build image ARM64 backend dan frontend, push ke Amazon ECR (tag = commit SHA).
3. Server EC2 menerima perintah lewat SSM: backup database ke S3, `prisma migrate deploy`, nyalakan kontainer baru, cek kesehatan, dan rollback otomatis bila gagal.

Rollback manual: Actions → **Deploy** → **Run workflow** → isi `ref` dengan commit SHA yang ingin ditayangkan. Detail operasional ada di `docs/ci-cd.md` dan `deploy/README.md`.

## Skrip lama

- `npm run storage:migrate` memindahkan isi `uploads/` lokal ke Supabase Storage. Skrip ini dari masa sebelum migrasi AWS dan hanya relevan untuk development.
- `backend/db/*.sql` berisi skema lama (nama tabel berbahasa Inggris) dan tidak lagi sesuai dengan `schema.prisma`.
