# Desain Konseptual Database — Aplikasi Rencana Anggaran (RKA-KL)

Rancangan untuk Aplikasi Rencana Anggaran internal berbasis dataset RKA-KL.
Asumsi: **PostgreSQL**, **single-satker**, **snapshot per revisi**, **gaji
per-pegawai**. Lapisan konseptual memakai natural key (rantai kode anggaran);
lapisan fisik nanti menambah surrogate `id` + `UNIQUE` constraint.

---

## 1. Arsitektur berlapis

```
┌─ REFERENSI (master, lintas-revisi & lintas-tahun) ──┐
│  ref_akun, ref_program, ref_giat, ref_gol, ref_lokasi, ref_beban, …
├─ PROFIL SATKER (single-row, konstanta) ─────────────┤
│  satker_profile  (kddept/kdunit/kdsatker/KPA/BLU/…)
├─ DIMENSI REVISI (snapshot) ─────────────────────────┤
│  rkakl_revisi  (thang, rev_ke, status, levelrev)
├─ STRUKTUR RENCANA (per-revisi, pohon anggaran) ─────┤
│  plan_output → plan_soutput → plan_kmpnen → plan_skmpnen
├─ FAKTA ANGGARAN (per-revisi, baris transaksi) ──────┤
│  belanja_item (daun), pendapatan, trktrm (jadwal kas)
├─ GAJI PEGAWAI (per-revisi) ─────────────────────────┤
│  pegawai (master) + gaji_pegawai (nominal per-revisi)
├─ PROYEKSI TREE (untuk render hierarki web) ─────────┤
│  id+parent_id (adjacency), path ltree, v_tree_anggaran, mv_tree_rollup
└─ VIEW agregat & rekonsiliasi ───────────────────────┘
```

Pemisahan ini penting: **referensi & profil tidak ter-copy tiap revisi**; hanya
struktur rencana + fakta + gaji yang di-snapshot.

---

## 2. Entitas referensi (master, statis)

| Tabel | Key | Isi utama | Sumber |
|---|---|---|---|
| `ref_akun` | `kdakun` (6 digit) | nmakun, kelompok (51=Pegawai/52=BJ/53=Modal) | `d_akun` + kamus BA-BBM |
| `ref_program` | `kdprogram` | nmprogram (DK, WA, …) | `d_nprogram` (kosong → diisi manual) |
| `ref_giat` | `kdgiat` | nmgiat (7731/7732/7734) | `d_ngiat` (kosong) |
| `ref_gol` | `gol` | nm golongan (32=Penata Muda, dst.) | eksternal |
| `ref_jabatan` | `kdjab` | nm jabatan | eksternal |
| `ref_lokasi` / `ref_kabkota` / `ref_kppn` | kode | nama wilayah/KPPN | eksternal |
| `ref_beban` | `kdbeban` | A=APBN, F=dibiayai PNBP | `d_item` |
| `ref_satuan` | `satkeg` | nama satuan (Judul, OH, OK, Orang…) | `d_item.satkeg` |

---

## 3. Profil satker (single-satker → 1 baris konfigurasi)

**`satker_profile`** — menampung konstanta yang di dataset ditulis di tiap baris:
`thang_default, kdjendok, kddept, kdunit, kdsatker, kddekon, kdlokasi_default,
kdkppn_default, status_blu, npwp, kpa, bendahara, ppspm, email, nodipa, …`

Aturan: **kolom kddept/kdunit/kdsatker/kdjendok/kddekon TIDAK ditulis di tabel
transaksi** — diambil dari profil. Ini menyederhanakan semua tabel fakta.

---

## 4. Dimensi revisi (inti strategi snapshot)

**`rkakl_revisi`** — PK komposit `(thang, rev_ke)`

| Atribut | Keterangan |
|---|---|
| `thang` | tahun anggaran (2026) |
| `rev_ke` | nomor revisi (0=Draft awal, 1, 2, …) |
| `levelrev` | level revisi (dari field `levelrev`) |
| `status` | `draft` / `diajukan` / `disetujui` / `final` |
| `catatan` | alasan revisi |
| `dibuat_pada`, `oleh` | audit |

Constraint kritis: **hanya satu revisi berstatus `disetujui`/`final` per
`thang`** (pakai partial unique index di PostgreSQL). Revisi baru = *copy-on-
write* seluruh baris struktur+fakta+gaji dari revisi terakhir, lalu edit.

---

## 5. Struktur rencana (per-revisi, pohon anggaran)

> ⚠️ **Trap utama:** `kdkmpnen` & `kdskmpnen` **bukan unik global** — sama-sama
> kode `051`/`A` dipakai ulang di output berbeda. Maka key harus **komposit
> sepanjang rantai**.

| Tabel | Natural key (dalam 1 revisi) | FK parent | Atribut khas |
|---|---|---|---|
| `plan_output` | `(kdprogram, kdgiat, kdoutput)` | – | `vol`, `volsbk`, `rphmin1`, `rphpls1..3`, `kdtema` |
| `plan_soutput` | `+ kdsoutput` | output | `ursoutput`, `volsout`, `sbmkvol/sat` |
| `plan_kmpnen` | `+ kdkmpnen` (scoped ke output) | soutput | `urkmpnen`, `kdbiaya`, `kdtema`, `rphpls1..3`, `indekskali` |
| `plan_skmpnen` | `+ kdskmpnen` | kmpnen | `urskmpnen` |

Semua tabel di atas punya FK → `rkakl_revisi(thang, rev_ke)` + `UNIQUE(thang,
rev_ke, <rantai kode>)`. Program & giat tidak perlu tabel plan terpisah (cukup
di ref + diturunkan dari output) — kecuali ingin menyimpan uraian khusus per
revisi.

---

## 6. Fakta anggaran (per-revisi)

### `belanja_item` — baris daun (sumber kebenaran belanja)
Natural key: `(thang, rev_ke, kdprogram, kdgiat, kdoutput, kdsoutput, kdkmpnen,
kdskmpnen, kdakun, noitem)`

| Kelompok atribut | Kolom |
|---|---|
| Identitas | rantai kode + `kdakun` + `noitem` |
| Uraian | `nmitem` |
| Volume & harga | `volkeg`, `satkeg`, `hargasat` |
| **Nilai** | `jumlah` (= `volkeg × hargasat`, **generated column**) |
| Pembiayaan | `kdbeban` (A/F) |
| Lokasi/KPPN | `kdlokasi`, `kdkabkota`, `kdkppn` |
| Blokir | `kdblokir`, `rphblokir` |
| Kontrak | `nokontrak`, `tgkontrak`, `nilkontrak`, `blnkontrak` |
| Bulanan (opsional) | `jml01..jml12` — jika ingin simpan di level item |

FK: rantai → `plan_skmpnen`; `kdakun` → `ref_akun`; `kdbeban` → `ref_beban`.

### `pendapatan` — PNBP
Key: `(thang, rev_ke, kdakun)` · kolom: `rphpdpt` (2026), `rphmin1` (2025),
`rphpls1/2/3` (proyeksi 2027-2029), `kdpnbpf`.

### `trktrm` — jadwal penarikan kas
Key: `(thang, rev_ke, kdgiat, kdtrktrm, jnsbelanja)` · kolom: `rphpagu`,
`jml01..jml12`, `persen01..12`.
`kdtrktrm`: `1`/`2` = penarikan belanja, `8` = penarikan PNBP.

### `akun` (roll-up) → **tidak perlu tabel fisik**
`d_akun` adalah agregat `d_item` per akun + split PHLN/RKP/RMP. Model sebagai
**view** (`v_anggaran_per_akun`) yang menghitung ulang dari `belanja_item`.
Simpan tabel fisik hanya bila app mengedit di level akun (jarang).

---

## 7. Gaji pegawai (per-revisi)

Pisahkan **data pribadi (stabil)** dari **nominal (berubah per revisi)**:

**`pegawai`** (master, key `nip`) — `nama, sex, tglahir, stapeg` (1=PNS/2=PPPK),
`gol, tmtgol, mkgth, mkgbl, istri, anak, ese, kdkel, kdjab, kddidik, grade,
kdmedis, jablain`. Relatif tidak berubah antar revisi.

**`gaji_pegawai`** (per-revisi, key `(thang, rev_ke, nip)`) — `gapok, tstru,
tfung, tdt, tpapua, tlain1..5` (+ ket/keterangan), `pajak`, `dihitung`. Ini yang
di-snapshot tiap revisi.

Catatan: dataset `d_pgj` menyimpan nilai **bulanan**; anggaran tahunan = `×12`.
Validasi silang: `SUM(gapok)×12` ≈ baris item "Belanja Gaji Pokok PNS".

---

## 8. Aturan bisnis & constraint (yang harus ditegakkan)

1. **Single-satker:** `kddept/kdunit/kdsatker/kdjendok/kddekon` hanya di
   `satker_profile`; tabel lain tidak punya kolom ini.
2. **Integritas pohon:** setiap `belanja_item` harus punya parent
   `plan_skmpnen` di revisi yang sama, di sepanjang rantai penuh (tidak boleh
   join cuma pakai `kdkmpnen`).
3. **`noitem` berurutan** dalam `(revisi, …, kdakun)` — renumber otomatis saat
   insert/delete.
4. **`jumlah = volkeg × hargasat`** — pakai generated column; tidak boleh
   di-input manual.
5. **Rekonsiliasi (CHECK level aplikasi/view):**
   - `SUM(belanja_item.jumlah)` per revisi = `SUM(trktrm.rphpagu WHERE kdtrktrm≠8)`
   - `SUM(pendapatan.rphpdpt)` per revisi = `SUM(trktrm.rphpagu WHERE kdtrktrm=8)`
6. **Beban ↔ PNBP:** total `kdbeban='F'` harus ≤ total `pendapatan.rphpdpt`
   (BLU: belanja PNBP dibiayai PNBP).
7. **Snapshot revisi:** sebelum edit revisi berstatus `disetujui`, wajib create
   revisi baru (rev_ke+1) via copy-on-write; revisi `final` read-only.
8. **`kdprogram` valid:** `DK` & `WA` (bukan `00`); validasi pakai
   `ref_program`, bukan prefix folder.
9. **Bulan kas:** `SUM(jml01..jml12)` di `trktrm` per baris harus = `rphpagu`.

---

## 9. View agregat yang disarankan

- `v_anggaran_per_akun`, `v_anggaran_per_output`, `v_anggaran_per_komponen` —
  roll-up dari `belanja_item`.
- `v_rekonsiliasi_revisi` — baris vs kas vs PNBP per revisi (aturan #5).
- `v_gaji_annual` — `gapok×12 + tfung×12 + …` per pegawai & total.
- `v_komposisi_belanja` — grup per kelompok akun 51/52/53 + beban A/F.

---

## 10. Rekomendasi spesifik PostgreSQL (saat fisik nanti)

- `NUMERIC(18,2)` untuk semua nilai rupiah (bukan `money`).
- `GENERATED ALWAYS AS (volkeg * hargasat) STORED` untuk `jumlah`.
- Partial unique index:
  `CREATE UNIQUE INDEX ON rkakl_revisi(thang) WHERE status IN ('disetujui','final');`
- `ENUM` untuk `status` revisi & `kdbeban` (atau FK ke ref).
- Partisi `belanja_item` by `thang` jika multi-tahun membesar.
- `JSONB` kolom `ekstensi` di `belanja_item` untuk menampung field eksotis
  (`vol1..4`, `kdabt`, `kdsbu`) tanpa polusi skema utama.
- `CREATE EXTENSION ltree;` — wajib untuk dukungan tree (section 11).

---

## 11. Dukungan tampilan hierarki web (tree view)

Desain normalize (section 5-6) menyimpan relasi parent-child dengan benar,
tetapi untuk **render tree di web** perlu lapisan tambahan agar cepat & ergonomis.
Sumber kebenaran EDIT tetap tabel normalize; lapisan di bawah adalah **proyeksi**
yang diregenerate saat simpan.

### 11.1 Surrogate `id` + `parent_id` (adjacency list)
Tiap tabel `plan_*` tambah:
- `id BIGSERIAL` PK
- `parent_id BIGINT` FK ke diri sendiri (nullable untuk root)
- `UNIQUE(thang, rev_ke, <rantai kode>)` tetap dipertahankan sebagai business key

Library tree (React Arborist, Ant Design Tree, jsTree) umumnya minta flat list
`{id, parentId, title}` — adjacency list langsung cocok. Ambil subtree via
recursive CTE:
```sql
WITH RECURSIVE sub AS (
  SELECT * FROM plan_skmpnen WHERE id = $1
  UNION ALL
  SELECT c.* FROM plan_skmpnen c JOIN sub s ON c.parent_id = s.id
) SELECT * FROM sub;
```

### 11.2 Materialized path dengan `ltree` (subtree & roll-up cepat)
Tambah kolom `path ltree` berisi rantai kode, mis.
`dk.7732.dba.001.051.a.525112`. Lalu:
- Subtree: `WHERE path <@ 'dk.7732.dba'`
- Urutan tree natural: `ORDER BY path`
- Roll-up per node: `SELECT SUM(jumlah) FROM belanja_item WHERE path <@ 'dk.7732.dba'`
- Indeks GiST: `CREATE INDEX ON belanja_item USING GIST (path);`

`ltree` membuat expand/collapse + lazy-load + hitung subtotal per node jadi
1 query cepat. `path` di-generate dari rantai kode saat simpan (trigger atau
app layer).

### 11.3 View node terpadu (frontend hit 1 endpoint)
`v_tree_anggaran` — UNION semua level jadi 1 rowset homogen:
```
level, node_type, id, parent_id, path, kode, label, jumlah, child_count
```
`node_type`: program / giat / output / soutput / kmpnen / skmpnen / akun / item.
Frontend cukup GET 1 endpoint lalu bangun tree client-side. Alternatif: endpoint
`/nodes?parentId=X` untuk lazy-load per level.

### 11.4 Urutan & indentasi
- `urutan INT` eksplisit per parent (bukan hanya urutan kode) agar user bisa
  reorder item.
- `depth INT` di-generate dari `path` (`nlevel(path)`) untuk indentasi.

### 11.5 Roll-up via materialized view
`mv_tree_rollup` per `(thang, rev_ke, node_id)` berisi `subtotal`, `item_count`,
`child_count` — `REFRESH MATERIALIZED VIEW` setelah edit. Mencegah agregat ulang
tiap render; cocok untuk dashboard ringkasan per level.

---

## 12. Langkah berikutnya

- [ ] DDL fisik PostgreSQL lengkap (CREATE TABLE + index + ltree + view + seed)
- [ ] Parser XML → SQL insert dari folder `d01_13903_00_693472_2/`
- [ ] Layer akses data (ORM / repository) untuk app
- [ ] Endpoint tree: `GET /revisi/:thang/:rev/tree` (full) & `/nodes?parentId=` (lazy)
