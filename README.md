# Latihan Dependensi & Build

Project ini dibuat untuk tugas mata kuliah Standarisasi Coding (Pertemuan 13) tentang pengelolaan dependensi yang ter-pin, lockfile, reproducible build dengan Docker multi-stage, dan CI pipeline di GitHub Actions.

## Prasyarat
- Node.js 20+ (versi di-pin di `.nvmrc`: `20.11.1`)
- Docker (opsional, untuk build container)

## Setup & Menjalankan
```bash
npm ci
npm start
```
Lalu buka `http://localhost:3000`.

## Alasan Pemilihan Dependensi
- `express` (`4.22.3`, di-pin exact): Dipakai untuk membuat HTTP server dan endpoint JSON sederhana tanpa perlu menulis modul `http` manual dari nol. Versi di-pin exact sesuai standar aplikasi produksi agar tidak ada perubahan perilaku mendadak.

## CI/CD Pipeline
Workflow `.github/workflows/ci.yml` menjalankan 4 job:
1. **build** — lint, test, build, dan upload artifact
2. **security-audit** — `npm audit --audit-level=high`
3. **docker-build** — build image multi-stage dari `Dockerfile`
4. **reproducible-check** — menjalankan `npm ci` dua kali dan membandingkan checksum SHA-256 `node_modules`

## Author
- **Nama:**
- **NIM:** E41252596
