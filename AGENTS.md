# AGENTS.md

Repositori data murni: ekspor XML **RKA-KL** (Rencana Kerja dan Anggaran
Kementerian/Lembaga), tahun anggaran `thang=2026`, lingkup satu satker
(kddept=139, kdunit=03, kdsatker=693472, kddekon=2).

- Tidak ada kode sumber, manifes paket, build, test, lint, atau tooling
  codegen. Jangan cari — ini data referensi, bukan aplikasi.
- `d01_13903_00_693472_2.rar` adalah arsip sumber; folder sejajar
  `d01_13903_00_693472_2/` adalah hasil ekstraksinya dan menjadi dataset
  kerja. Anggap folder sebagai sumber otoritatif (jangan diekstrak ulang atau
  dihapus).

## Format XML

Setiap file adalah ekspor XML Visual FoxPro (`VFPData`): root `<VFPData>`
berisi **`<xsd:schema>` inline** (mendeklarasikan satu elemen baris + kolom)
lalu diikuti baris data. Skema tertanam, bukan eksternal — parse sebagai satu
dokumen XML dan baca nama elemen baris dari skema
(`<xsd:element name="...">` di dalam `<xsd:choice>`).

## Enkode nama file / identitas

Nama folder `d01_13903_00_693472_2` dan sufiks per-file `13903006934722`
mengenkode identitas unit yang sama:

| segmen        | field     | nilai   |
|---------------|-----------|---------|
| `d01`         | kdjendok  | 01      |
| `13903`       | kddept+kdunit | 139 + 03 |
| `00`          | slot kdprogram | 00 |
| `693472`      | kdsatker  | 693472  |
| `2`           | kddekon   | 2       |

**Jebakan:** folder mengenkode kdprogram sebagai `00`, tetapi baris data
sebenarnya memuat `kdprogram=DK`. Memfilter baris dengan `kdprogram="00"`
tidak menghasilkan apa pun.

## File `d_` vs `m_` (dedup)

File berawalan `m_` adalah **duplikat byte-identik** dari file `d_` yang
sesuai (diverifikasi via md5): `akun`, `item`, `kmpnen`, `output`, `skmpnen`,
`soutput`. Gunakan `d_*` sebagai kanonik; abaikan `m_*` agar tidak
dobel-hitung.

## Nama elemen baris ≠ nama file

Baris biasanya `<c_<entitas>>` (mis. `c_item`, `c_akun`), tapi tidak selalu:
parse tag baris dari skema, jangan diturunkan dari nama file.

- `d_satker` → `<c_dsatker>`
- `d_pgj`, `d_tni`, `d_polri` → semuanya `<c_gaji>` (gaji; TNI/Polri kosong di sini)

## File tanpa data (template schema-only)

Sebelas file berikut hanya berisi skema XSD dan **nol baris data** untuk unit
ini — skema tetap mendokumentasikan kolom yang tersedia, tapi jangan harap
ada nilai:

`d_giat`, `d_ngiat`, `d_nprogram`, `d_nsasaran`, `d_satker`, `d_ln`, `d_kpjm`,
`d_cttakun`, `d_valas`, `d_tni`, `d_polri`

## File berisi data (kanonik, jumlah baris)

| file        | entitas                | elemen baris | baris |
|-------------|------------------------|--------------|-------|
| d_pgj       | gaji PNS               | c_gaji       | 328   |
| d_item      | item (daun/leaf)       | c_item       | 284   |
| d_akun      | akun                   | c_akun       | 130   |
| d_skmpnen   | sub-komponen           | c_skmpnen    | 54    |
| d_kmpnen    | komponen               | c_kmpnen     | 14    |
| d_soutput   | sub-output             | c_soutput    | 9     |
| d_trktrm    | transaksi penerimaan   | c_trktrm     | 9     |
| d_output    | output                 | c_output     | 5     |
| d_pdpt      | pendapatan             | c_pdpt       | 4     |
| d_kpa       | KPA (Kuasa Pengguna Anggaran) | c_kpa | 1     |

## Hierarki pengkodean anggaran

Setiap baris item membawa rantai kode lengkap; join top-down pada key berikut:

`thang` → `kdjendok` → `kddept` → `kdunit` → `kdprogram` → `kdgiat` →
`kdoutput` → `kdsoutput` → `kdkmpnen` → `kdskmpnen` → `kdakun` → `noitem`

`kdsatker`, `kdlokasi`, `kdkabkota`, `kddekon`, `kdkppn`, `kdbeban` adalah
atribut pada tiap baris (bukan level terpisah). `d_item` adalah daun
(`noitem` menomori baris dalam satu akun); `d_akun` di-roll-up ke key yang
sama dikurangi `noitem`.
