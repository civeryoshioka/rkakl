# Panduan Build — Aplikasi Rencana Anggaran (RKA-KL)

Playbook prompt bertahap. Kamu tinggal **copas per tahap** ke session AI baru,
lalu catat hasilnya di `Status.md`.

---

## Cara pakai

1. **Satu tahap = satu session AI baru.** Jangan campur tahap agar konteks bersih.
2. Setiap prompt tahap = **PREAMBLE + Prompt Tahap X** (tempel keduanya berurutan).
3. Sebelum tahap 1, pastikan file konteks ini ada & dibaca AI:
   - `AGENTS.md` — gotcha data XML
   - `docs/desain-db.md` — desain DB konseptual (10 section + tree)
   - `d01_13903_00_693472_2/` — folder dataset
4. **Isi `[STACK]` di preamble sekali**, pakai untuk semua tahap.
5. Setelah tiap tahap selesai: update `Status.md` (centang tahap, isi changelog &
   catatan verifikasi). Jangan lanjut tahap berikut sebelum verifikasi lulus.

---

## PREAMBLE (tempel di awal setiap prompt tahap)

```
Konteks: membangun Aplikasi Rencana Anggaran internal (RKA-KL) dari dataset di repo ini.
WAJIB baca dulu sebelum bertindak: AGENTS.md (gotcha data), docs/desain-db.md
(desain DB konseptual), folder dataset d01_13903_00_693472_2/.
Stack: [STACK]   ← contoh: "Node.js + Express + Prisma + React + Vite"
DB: PostgreSQL — wajib CREATE EXTENSION ltree.
Aturan inti: single-satker, snapshot per revisi, gaji per-pegawai.
Jangan menebak angka — verifikasi pakai "golden numbers" di docs/panduan-build.md.
Setelah selesai, ringkas apa yang dibuat + hasil verifikasi, lalu saya akan update Status.md.
```

> Ganti `[STACK]` dengan pilihanmu. Usulan siap pakai: `Node.js + Express + Prisma + React + Vite` atau `Python + FastAPI + SQLAlchemy + React + Vite`.

---

## Golden numbers (patokan verifikasi — dari analisis dataset 2026)

| Item | Nilai (Rp) | Sumber |
|---|---:|---|
| Total belanja | 122.035.064.000 | `d_item.jumlah` (284 item) |
| Total PNBP/pendapatan | 40.000.000.000 | `d_pdpt.rphpdpt` (4 baris) |
| Total anggaran (belanja+PNBP) | 162.035.064.000 | `d_trktrm.rphpagu` (9 baris) |
| Sum jadwal bulanan trktrm (belanja) | 122.035.064.000 | `jml01..jml12`, kdtrktrm≠8 |
| Belanja beban A (APBN) | 82.035.064.000 | `kdbeban=A` |
| Belanja beban F (PNBP) | 40.000.000.000 | `kdbeban=F` = total PNBP |
| Jumlah pegawai | 328 | `d_pgj` (289 PNS + 39 non-PNS) |
| Sum gapok bulanan ×12 | ≈ 15.298.299.600 | `d_pgj.gapok` × 12 |

Jika hasil import/roll-up **selisih** dari angka di atas → ada bug, hentikan & laporkan.

---

## Gotcha yang HARUS dibawa ke tiap tahap

- **Kanonik `d_*`, abaikan `m_*`** (6 file m_ = duplikat byte-identik).
- **11 file schema-only** (nol data): `d_giat, d_ngiat, d_nprogram, d_nsasaran, d_satker, d_ln, d_kpjm, d_cttakun, d_valas, d_tni, d_polri`.
- **Tag baris dibaca dari child `<VFPData>`, BUKAN dari skema.** Jebakan: `d_pgj` skema bilang `c_gaji`, tapi baris datanya `<c_pgj>`.
- **`kdprogram` = `DK` & `WA`** (bukan `00` seperti di nama folder).
- **`kdkmpnen`/`kdskmpnen` tidak unik global** — key harus komposit sepanjang rantai (kdprogram→kdgiat→kdoutput→kdsoutput→kdkmpnen→kdskmpnen).
- **`jumlah = volkeg × hargasat`** — generated, bukan input manual.
- **`kdskmpnen` bisa ber-spasi** (mis. `' D'`) — sanitize sebelum jadi label `ltree`.
- **`d_pgj` menyimpan nilai bulanan** — anggaran tahunan = `× 12`.

---

## Tahap 0 — Inisiasi & verifikasi konteks

```
[PREAMBLE]

Tahap 0 — Inisiasi.
Tugas:
1. Baca AGENTS.md, docs/desain-db.md, dan list folder d01_13903_00_693472_2/. Konfirmasi kamu memahami struktur dataset & desain DB.
2. Konfirmasi stack yang dipakai ([STACK]). Kalau kosong, tanya dulu.
3. Buat struktur folder proyek: /backend, /frontend, /db (schema.sql, seed), /scripts (importer). Inisialisasi git + .gitignore (node_modules, .env, *.log, venv).
4. Buat README.md singkat: cara setup, perintah run DB/backend/frontend.
5. Jangan buat DDL atau kode app dulu.
Output: struktur folder + ringkasan pemahaman. Saya akan catat di Status.md.
```

---

## Tahap 1 — DDL Database PostgreSQL

```
[PREAMBLE]

Tahap 1 — Skema fisik PostgreSQL.
Buat file db/schema.sql lengkap dari docs/desain-db.md (section 2-11). Mencakup:
- CREATE EXTENSION ltree;
- Tabel referensi: ref_akun, ref_program, ref_giat, ref_gol, ref_jabatan, ref_lokasi, ref_kabkota, ref_kppn, ref_beban, ref_satuan, ref_dekon, ref_jendok.
- satker_profile (single-row, dari d_kpa/d_satker).
- rkakl_revisi (thang, rev_ke, status enum, levelrev, catatan, audit) + partial unique index: hanya 1 status disetujui/final per thang.
- plan_program, plan_giat, plan_output, plan_soutput, plan_kmpnen, plan_skmpnen — masing-masing: id BIGSERIAL, parent_id self-FK, thang, rev_ke, kolom kode rantai, label/uraian, urutan, path ltree. UNIQUE(thang,rev_ke,<rantai kode>).
- belanja_item: id, parent_id→plan_skmpnen, rantai kode + kdakun + noitem, nmitem, volkeg, satkeg, hargasat, jumlah GENERATED ALWAYS AS (volkeg*hargasat) STORED, kdbeban, kdlokasi, kdkabkota, kdkppn, path ltree, ekstensi JSONB. UNIQUE penuh.
- pendapatan (thang,rev_ke,kdakun,rphpdpt,rphmin1,rphpls1..3,kdpnbpf).
- trktrm (thang,rev_ke,kdgiat,kdtrktrm,jnsbelanja,rphpagu,jml01..12,persen01..12).
- pegawai (nip PK, data pribadi) + gaji_pegawai (thang,rev_ke,nip, gapok/tstru/tfung/tlain1..5,pajak).
- Trigger auto-generate path ltree dari rantai kode (sanitize label: trim + ganti non-[A-Za-z0-9] jadi _). Path skmpnen = program.giat.output.soutput.kmpnen.skmpnen; path item tambah kdakun.noitem.
- Views: v_anggaran_per_akun, v_anggaran_per_output, v_anggaran_per_komponen, v_rekonsiliasi_revisi, v_gaji_annual, v_komposisi_belanja, v_tree_anggaran (UNION 8 level: program…item).
- Materialized view mv_tree_rollup per (thang,rev_ke,node_id): subtotal, item_count, child_count.
- Index GiST pada kolom path; index pada FK & filter umum (thang,rev_ke,kdbeban,kdakun).
Seed minimal: ref_beban (A=APBN, F=PNBP), ref_satuan dari d_item.satkeg (distinct), ref_akun dari d_akun (distinct kdakun).
Jalankan DDL ke DB kosong, laporkan error jika ada.
```

---

## Tahap 2 — Importer XML → Database

```
[PREAMBLE]

Tahap 2 — Importer dataset ke DB.
Buat script (scripts/import_xml.<ext>) yang parse SEMUA file d_*.xml di folder dataset dan insert ke DB. Syarat wajib (dari AGENTS.md):
- Pakai d_* kanonik; SKIP m_*. Lewati 11 file schema-only.
- Row tag dibaca dari child langsung <VFPData> yang startswith "c_", BUKAN dari skema. (d_pgj → c_pgj, bukan c_gaji.)
- kdprogram: simpan apa adanya (DK & WA). Jangan filter "00".
- Hierarki: bangun plan_program…plan_skmpnen dari nilai distinct di d_item (plus uraian dari d_output/d_soutput/d_kmpnen/d_skmpnen). Perhatikan kdkmpnen dipakai ulang lintas output — key komposit.
- belanja_item: ambil kdakun..noitem, nmitem, volkeg, satkeg, hargasat (jumlah biarkan generated).
- pendapatan ← d_pdpt; trktrm ← d_trktrm (jml01..12); pegawai+gaji_pegawai ← d_pgj (nilai bulanan, jangan ×12 di DB).
- Semua baris masuk ke revisi (thang=2026, rev_ke=0, status='draft').
Setelah import, jalankan query verifikasi & cetak tabel perbandingan dengan golden numbers (docs/panduan-build.md): total belanja, PNBP, trktrm, sum bulanan, beban A/F, jumlah pegawai, sum gapok×12. Berhenti & laporkan kalau ada selisih.
```

---

## Tahap 3 — Backend & API

```
[PREAMBLE]

Tahap 3 — Backend + REST API (stack [STACK]).
Bangun data access layer + endpoint:
- GET /revisi/:thang/:rev/tree → tree penuh dari v_tree_anggaran (flat list {id,parentId,type,kode,label,jumlah,depth}).
- GET /revisi/:thang/:rev/nodes?parentId=X → lazy-load anak 1 level (dari plan_*/belanja_item, join mv_tree_rollup untuk subtotal).
- CRUD belanja_item (POST/PATCH/DELETE) dengan validasi: jumlah=vol×hargasat (generated), FK rantai ke plan_skmpnen ada, noitem renumber otomatis, kdakun di ref_akun.
- CRUD pegawai + gaji_pegawai.
- CRUD pendapatan.
- GET /revisi/:thang/:rev/rekonsiliasi → {belanja, pnbp, trktrm_belanja, trktrm_pnbp, selisih} dari v_rekonsiliasi_revisi.
- GET /revisi/:thang/:rev/komposisi → grup 51/52/53 × beban A/F.
Aturan: path ltree & rollup di-regenerate (trigger/refresh mv_tree_rollup) setelah setiap mutasi. Tulis unit test minimal untuk validasi & rekonsiliasi.
```

---

## Tahap 4 — Workflow Revisi (snapshot copy-on-write)

```
[PREAMBLE]

Tahap 4 — Manajemen revisi.
Implementasi:
- POST /revisi/:thang/:rev/fork → copy-on-write SEMUA baris (plan_*, belanja_item, pendapatan, trktrm, gaji_pegawai) ke rev_ke+1, status='draft'. Test: total belanja revisi baru == revisi asal (harus identik).
- State machine status: draft → diajukan → disetujui → final. Enforce partial unique (max 1 disetujui/final per thang) di level app + andalkan constraint DB.
- Revisi berstatus disetujui/final = READ-ONLY (tolak mutasi, return 409).
- GET /revisi?thang=2026 → daftar revisi + status + ringkasan total.
- Audit log: siapa, kapan, alasan fork.
Tulis test: fork lalu bandingkan SUM(jumlah) revisi lama vs baru (harus sama).
```

---

## Tahap 5 — Frontend Tree UI

```
[PREAMBLE]

Tahap 5 — Web tree view (stack [STACK] frontend).
Bangun halaman utama: tree anggaran hierarkis dari GET /tree.
- Pakai komponen tree (React Arborist / Ant Design Tree / ekuivalen). Konsumsi flat list {id,parentId}.
- Tiap node tampilkan: kode, label/uraian, subtotal (dari mv_tree_rollup), badge jumlah item.
- Expand/collapse all; dukung lazy-load via /nodes?parentId= untuk revisi besar.
- Indentasi by depth; urutan by path (ltree) agar urutan natural stabil.
- Panel kanan: detail node terpilih (anak, item, breakdown).
- Header: pemilih thang + rev_ke + status badge.
Mock data dari DB hasil Tahap 2. Pastikan render 284 item + 8 level tidak lambat.
```

---

## Tahap 6 — Form Editing & Validasi

```
[PREAMBLE]

Tahap 6 — Form CRUD.
- Form belanja_item: pilih parent (skmpnen) via picker tree, pilih kdakun (ref_akun, grouping 51/52/53), input volkeg/satkeg/hargasat → jumlah auto-hitung (read-only), kdbeban (A/F), lokasi. noitem auto-assign & renumber.
- Form pegawai + gaji_pegawai (nilai bulanan; tampilkan annual = ×12 sebagai preview).
- Form pendapatan (rphpdpt + proyeksi pls1..3).
- Validasi real-time: beban F total ≤ total PNBP; rekonsiliasi belanja vs trktrm; integritas rantai.
- Hanya aktif jika revisi status='draft'. Tampilkan banner read-only jika tidak.
- Toast/warning jika mutasi memutus rekonsiliasi.
```

---

## Tahap 7 — Dashboard & Laporan

```
[PREAMBLE]

Tahap 7 — Dashboard.
Halaman ringkasan per revisi (pakai view agregat):
- Kartu: total belanja, PNBP, total anggaran, status rekonsiliasi (✓/✗).
- Komposisi belanja: donut 51/52/53 + stacked beban A/F.
- Top 10 item terbesar (tabel).
- Jadwal kas bulanan (bar chart dari trktrm jml01..12).
- Roll-up per output & per komponen (tabel sortable).
- Tren pendapatan 2025-2029 (rphmin1, rphpdpt, rphpls1..3).
Export CSV/PDF untuk laporan RKA.
```

---

## Tahap 8 — Testing, Seed & Verifikasi Akhir

```
[PREAMBLE]

Tahap 8 — Hardening.
- Test suite: importer (golden numbers harus pas), fork revisi (total identik), validasi form, endpoint tree, rekonsiliasi.
- Seed: 2 revisi contoh (rev_ke=0 draft, rev_ke=1 hasil fork) untuk demo.
- Verifikasi akhir: jalankan semua test, pastikan rekonsiliasi 122.035.064.000 / 40.000.000.000 / 162.035.064.000 lulus.
- Dokumentasi: perbarui README (cara run, test, seed). Update Status.md tahap selesai.
- Daftar TODO/known issues jika ada.
```

---

## Catatan

- Tiap tahap **bisa diulang** kalau hasil belum pas — cukup re-tempel prompt dengan tambahan koreksi.
- Kalau AI di tahap X butuh konteks dari tahap sebelumnya, arahkan membaca `Status.md` + file yang sudah dibuat (bukan re-derive).
- Urutan tahap dirancang berurutan; jangan lompat ke Tahap 5 sebelum 1-4 selesai (frontend butuh API jadi).
