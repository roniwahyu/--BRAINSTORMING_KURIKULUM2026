# SPR-2026 — Survei & Pemetaan Repo Kurikulum SISTEKIN 2026

> **Status: LAPORAN SURVEI [I], informatif — belum ada tindakan yang diambil.** Dokumen ini memetakan kondisi terkini workspace dan direktori `KURIKULUM2026_REVISI/` per **2 Desember 2026**, hasil inspeksi langsung terhadap berkas (bukan dari ingatan).
>
> **Kode dokumen: SPR-2026** (*Survei & Pemetaan Repo*). Berkas ini sengaja **tidak** memakai nomor `000`–`054` (namespace dokumen induk) maupun `055`–`100` (namespace perangkat ajar), sesuai aturan penomoran di `PERANGKAT_AJAR/README.md` dan `AGENTS.md`.
>
> Basis data: git bersih di `main` (commit terakhir `186ac8c`, merge PR #39); inspeksi `ls`/`du`/`grep` seluruh folder; uji langsung `verify_k2025_ground_truth.py`.

---

## TL;DR

Repo sehat dan terus berkembang, tetapi ada **3 temuan yang perlu tindakan**:

1. Folder ground truth `KURIKULUM2025/` sudah **dipindah ke `ARSIP/`** sehingga skrip verifikasi wajib `verify_k2025_ground_truth.py` **GAGAL** karena path-nya hardcode ke lokasi lama.
2. Ada dokumen baru penting (`INDEX.md`, KDS-2026, PKR-2026) yang **belum tercatat di AGENTS.md**, dan PKR-2026 melaporkan **8 salah label kode BoK di Dok 005 + 1 kesalahan aritmetika di Dok 004** yang belum dibereskan.
3. `INDEX.md` menyebut 230 berkas perangkat ajar padahal aktualnya sudah **235 berkas** (paket 113 `FST-714` Skripsi sudah ditambahkan).

---

## 1. Peta Struktur Workspace (parent `!!BRAINSTORMING_KURIKULUM2026/`)

```
!!BRAINSTORMING_KURIKULUM2026/
├── AGENTS.md                          (memory/soul — Nov 8)
├── README.md
├── KURIKULUM2026_REVISI/              ⭐ working directory aktif (single source of truth)
├── INFORMATIKA_2026/                  🆕 proyek sibling: 10 dokumen CPL/CPMK/BoK Prodi Informatika
├── BUKU_OBE/                          (referensi PDF APTIKOM SI/TI/RPL/Sains Data)
├── KPT_FIX_3PRODI/                    ("KPT Program Studi")
├── ARSIP/                             ⚠️ KURIKULUM2025 kini di sini
│   ├── KURIKULUM2025/                 (PDF ground truth SIAKAD aman, lengkap + obe_pdf_extract/)
│   ├── KURIKULUM2026_REVISI_OPUS5/, KURIKULUM2026_ZCODE/, SURVEY_PEMAPAAN2026/ [sic]
│   └── 2 folder workspace temp
├── BUKU_KURIKULUM_OBE_SISTEKIN_2026_FINAL.{md,docx,pdf}  (versi lama Agustus–September)
└── 019_SURVEY_PEMETAAN...md, ANALISIS_NOTEBOOKLM_MASTER_PROMPT.md, MASTER_PROMPT_TI_005_043.md
```

## 2. Peta `KURIKULUM2026_REVISI/` (87 file .md di root)

**Dokumen induk 001–053** semua ada sesuai catatan AGENTS.md, plus tambahan baru:

| Item | Tanggal | Status & Catatan |
|---|---|---|
| `INDEX.md` (36 KB) | 19 Nov | 🆕 Indeks navigasi seluruh dokumen + tabel perangkat ajar per semester — **belum tercatat di AGENTS.md** |
| `KEBUTUHAN_DOSEN_DAN_PETA_RUMPUN_ILMU...10112026.md` (KDS-2026, 41 KB) | 19 Nov | 🆕 Draf [U]: analisis kebutuhan dosen 2026–2027, pemetaan SISTER. Sudah masuk git (commit 896f257) |
| `PEMETAAN_KLASTER_RANTING_ILMU...10112026.md` (PKR-2026, 54 KB) | 10 Nov | 🆕 Draf [U]: benchmarking 3 klaster peminatan vs APTIKOM + CS2023 |
| `052_ANALISIS_TEMPLATE_RPS_OBE_TERSEDIA_09112026_1520.md` | 9 Nov | 🆕 Varian inventarisasi baru Dok 052 |
| `054_MASTER_PROMPT_PRESENTASI...BINUS_BDSRC.md` + `PRESENTASI_...pptx` (12 MB) + `ASSETS_PRESENTASI_BINUS_BDSRC/` | Sep–Nov | 🆕 Materi kerja sama BINUS BDSRC — di luar namespace buku kurikulum |
| `066_1_dummies.md` | — | ⚠️ File 0 byte, sisa proses — kandidat hapus |
| `MASTER_PROMPT_TI_005_043 - Copy.md` | — | ⚠️ Duplikat persis `MASTER_PROMPT_TI_005_043.md` |
| `005_....md.bak`, `043_..._BACKUP.md` (×2), `MASTER_..._BACKUP.xlsx` | — | File backup berserakan di root |

**Subfolder:** `PERANGKAT_AJAR/` (4,2 MB) · `HTML/` (72 file, portal) · `DOCX/` (79) · `EXCEL/` (69) · `_tools/` (~100 skrip Python) · `assets/`, `PDF/`, `XLSX/`, `__pycache__/`. `index.html` root hanyalah stub redirect 335 byte ke `HTML/index.html` — portal sebenarnya di folder `HTML/`.

## 3. Peta `PERANGKAT_AJAR/` — sudah 235 berkas (naik dari 230)

- **055–100 lengkap**: 46 MK × 5 dokumen (230 berkas), Semester 1–7, sesuai manifest.
- 🆕 **Paket 113 `FST-714` Skripsi/Tugas Akhir** (5 berkas) + folder penanda `SEMESTER_8/README.md` — memakai namespace cadangan 101+ untuk MK FSTI.
- 🆕 Folder shortcut `REKAYASA PERANGKAT LUNAK/` dan `WEB FRONT END/` — berisi **duplikat** paket 063 & 065 (berkas sama ada di flat naming). Berpotensi melanggar aturan flat-naming manifest dan menimbulkan risiko sunting-ganda.
- 🆕 `_data/065_STI-311_RPS.json` — data mesin untuk STI-311.

## 4. Temuan Masalah (urut prioritas)

### P1 — Verifier ground truth K2025 rusak karena pemindahan folder

`verify_k2025_ground_truth.py` (baris ~27) hardcode `ROOT/KURIKULUM2025/Laporan Daftar Kurikulum Prodi Sistekin.pdf`; folder itu sekarang berada di `ARSIP/KURIKULUM2025/`. Uji langsung 2 Desember 2026: **`[GAGAL] Berkas ground truth tidak ditemukan`**. AGENTS.md butir 6 juga masih menyebut lokasi lama. Perbaikan: update path di skrip + AGENTS.md (atau kembalikan/salin folder ke lokasi lama).

### P2 — Temuan audit PKR-2026 belum ditindaklanjuti

PKR-2026 (masih draf [U]) menyatakan terverifikasi: **8 salah label kode BoK pada Dok 005 §4**, **1 kesalahan aritmetika pada Dok 004 §6.2**, dan **3 konflik identitas MK antar-dokumen induk** — semuanya "harus dibereskan sebelum pemetaan dipakai untuk akreditasi" (lihat PKR-2026 §8.2–§8.3).

### P3 — Sinkronisasi metadata

- (a) `INDEX.md` baris 20 masih menulis "46 MK × 5 = 230 berkas" padahal aktual **235** (paket 113 sudah ada; `113_` hanya disebut 1× di INDEX).
- (b) AGENTS.md belum mencatat `INDEX.md`, KDS-2026, PKR-2026, varian 052 (09112026), 054, paket 113, dan pemindahan `KURIKULUM2025/` ke `ARSIP/`.
- (c) KDS-2026 & PKR-2026 berstatus **draf belum disahkan**.

### P4 — Higienitas repo (minor)

File 0-byte `066_1_dummies.md`, duplikat `- Copy`, 4 file backup berserakan di root, dan 2 folder duplikat perangkat ajar (`REKAYASA PERANGKAT LUNAK/`, `WEB FRONT END/`) di `PERANGKAT_AJAR/`.

## 5. Yang Terverifikasi Baik

- Git bersih (clean), branch `main`, commit terbaru merge PR #39.
- Ground truth PDF SIAKAD K2025 utuh di `ARSIP/KURIKULUM2025/` beserta `obe_pdf_extract/` (56 MK / 146 SKS, sebaran 18-18-20-20-21-21-20-8).
- Seluruh dokumen konsensus (001–053), Buku Final (~453 KB), dan ekosistem generator (`_tools/`, 5 file `.bat`) lengkap.
- Namespace penomoran dipatuhi dokumen baru (KDS-2026 & PKR-2026 eksplisit menghindari rentang 000–054 dan 055–100).

## 6. Usulan Tindak Lanjut

| Prioritas | Tindakan | Sifat |
|---|---|---|
| P1 | Perbaiki path `KURIKULUM2025/` → `ARSIP/KURIKULUM2025/` di `verify_k2025_ground_truth.py` + AGENTS.md butir 6 | Aman, langsung |
| P3 | Perbarui `INDEX.md` (230 → 235 berkas, tautan paket 113) dan tambahkan entri dokumen baru ke AGENTS.md | Aman, langsung |
| P2 | Koreksi 8 label BoK Dok 005 §4, aritmetika Dok 004 §6.2, 3 konflik identitas MK (rujuk PKR-2026 §8) | **Perlu persetujuan Tim Kurikulum** (menyentuh dokumen konsensus) |
| P4 | Hapus `066_1_dummies.md`, duplikat `- Copy`, backup lama; putuskan nasib folder duplikat di `PERANGKAT_AJAR/` | **Perlu persetujuan** (menghapus berkas) |

---

*Dokumen ini dibangkitkan dari respons survei agen ZCode, 2 Desember 2026. Tidak ada perubahan pada dokumen konsensus yang dilakukan saat survei.*
