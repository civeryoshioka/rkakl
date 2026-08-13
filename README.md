# Aplikasi Rencana Anggaran (RKA-KL)

Aplikasi perencanaan anggaran internal untuk satker 693472 (RKA-KL TA 2026).
Dibangun bertahap mengikuti `docs/panduan-build.md`; progres di `Status.md`.

## Stack

- **DB**: PostgreSQL 14+ (ekstensi `ltree`)
- **Backend**: Python 3.11+ · FastAPI · SQLAlchemy
- **Frontend**: React + Vite

## Struktur proyek

```
.
├── d01_13903_00_693472_2/   # dataset RKA-KL 2026 (sumber data)
├── d01_13903_00_693472_2.rar
├── AGENTS.md                # gotcha data XML (WAJIB baca)
├── Status.md                # pelacak progres build
├── docs/
│   ├── desain-db.md         # desain DB konseptual
│   └── panduan-build.md     # playbook prompt per tahap
├── backend/                 # FastAPI app (Tahap 3+)
├── frontend/                # React + Vite (Tahap 5+)
├── db/                      # schema.sql + seed (Tahap 1)
└── scripts/                 # importer XML → DB (Tahap 2)
```

## Prasyarat

- PostgreSQL 14+ (atau Docker)
- Python 3.11+
- Node.js 18+

## Setup database

```bash
createdb rkakl
psql -d rkakl -c "CREATE EXTENSION ltree;"
psql -d rkakl -f db/schema.sql     # dibuat di Tahap 1
```

## Setup backend

```bash
python -m venv backend/.venv
source backend/.venv/bin/activate
pip install -r backend/requirements.txt
cp backend/.env.example backend/.env   # isi DATABASE_URL
uvicorn backend.app.main:app --reload  # diaktifkan di Tahap 3+
```

## Setup frontend

```bash
npm create vite@latest frontend -- --template react
cd frontend && npm install && npm run dev
```

## Import dataset

```bash
python scripts/import_xml.py   # dibuat di Tahap 2
```

## Menjalankan aplikasi

| Layanan | Perintah | URL |
|---|---|---|
| Database | (berjalan) | `localhost:5432/rkakl` |
| Backend | `uvicorn backend.app.main:app --reload` | `http://localhost:8000` |
| Frontend | `npm run dev` (di `frontend/`) | `http://localhost:5173` |

## Dokumentasi

- Desain database: `docs/desain-db.md`
- Panduan build bertahap (prompt): `docs/panduan-build.md`
- Gotcha data XML: `AGENTS.md`
- Progres build: `Status.md`
