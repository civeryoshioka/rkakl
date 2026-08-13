# Status — Aplikasi Rencana Anggaran (RKA-KL)

Pelacak progres build. Update setelah setiap tahap di `docs/panduan-build.md`.

---

## Info proyek

- **Dataset**: `d01_13903_00_693472_2/` (RKA-KL 2026, satker 693472)
- **DB**: PostgreSQL (+ `ltree`)
- **Stack**: `[ isi di sini — mis. Node.js + Express + Prisma + React + Vite ]`
- **Aturan**: single-satker, snapshot per revisi, gaji per-pegawai
- **Desain**: `docs/desain-db.md`
- **Playbook**: `docs/panduan-build.md`

---

## Progres tahap

| Tahap | Nama | Status | Tanggal selesai | Catatan |
|---|---|---|---|---|
| 0 | Inisiasi & verifikasi konteks | ⬜ belum mulai | | |
| 1 | DDL Database PostgreSQL | ⬜ belum mulai | | |
| 2 | Importer XML → DB | ⬜ belum mulai | | |
| 3 | Backend & API | ⬜ belum mulai | | |
| 4 | Workflow revisi (snapshot) | ⬜ belum mulai | | |
| 5 | Frontend tree UI | ⬜ belum mulai | | |
| 6 | Form editing & validasi | ⬜ belum mulai | | |
| 7 | Dashboard & laporan | ⬜ belum mulai | | |
| 8 | Testing & verifikasi akhir | ⬜ belum mulai | | |

**Status legenda**: ⬜ belum mulai · 🟡 berjalan · 🟢 selesai · 🔴 blocker

Tahap aktif: — (belum dimulai)

---

## Verifikasi golden numbers

Catat hasil verifikasi terakhir (harus sama dengan patokan di `docs/panduan-build.md`).

| Item | Patokan (Rp) | Hasil terakhir | Status | Tgl cek |
|---|---:|---:|---|---|
| Total belanja | 122.035.064.000 | | | |
| Total PNBP | 40.000.000.000 | | | |
| Total anggaran (trktrm) | 162.035.064.000 | | | |
| Sum bulanan trktrm (belanja) | 122.035.064.000 | | | |
| Beban A (APBN) | 82.035.064.000 | | | |
| Beban F (PNBP) | 40.000.000.000 | | | |
| Jumlah pegawai | 328 | | | |
| Sum gapok ×12 | 15.298.299.600 | | | |

---

## Log keputusan

| Tgl | Keputusan | Alasan |
|---|---|---|
| 2026-08-13 | Pakai PostgreSQL + ltree | Dukungan tree/path cepat (lihat desain-db.md §11) |
| 2026-08-13 | Snapshot revisi via copy-on-write | Audit & banding antar revisi |
| 2026-08-13 | Gaji per-pegawai (bukan agregat) | Akurasi edit gapok/tunjangan individual |
| | | |

---

## Blocker / isu

| Tgl | Isu | Status | Tindakan |
|---|---|---|---|
| | | | |

---

## Changelog

- **2026-08-13** — Inisial: desain DB (`docs/desain-db.md`), playbook (`docs/panduan-build.md`), `Status.md` dibuat.
