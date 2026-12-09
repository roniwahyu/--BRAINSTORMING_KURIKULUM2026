# 067 — VERIFIKASI KESELARASAN KURIKULUM: BUKU KPT SISTEKIN vs REPO KURIKULUM2026_REVISI

**Program Studi Sistem dan Teknologi Informasi (S1) — Fakultas Sains dan Teknologi Informasi (FSTI) Universitas Widya Gama Malang**

**Tanggal Analisis:** 09 Desember 2026, 22:09 WIB
**Status Dokumen:** Laporan Audit Keselarasan (Verification Report)
**Rujukan Repo:** `KURIKULUM2026_REVISI/` — branch `arena/cbddd73a-brainstorming-kurikulum2026` (merge commit `82cbed1`)

---

## 1. RINGKASAN EKSEKUTIF

Analisis ini membandingkan **kurikulum di repo** (`BUKU_KURIKULUM_OBE_SISTEKIN_2026_FINAL.md` + dokumen pendukung `005`, `007`, `029`, `050`, `027`) dengan **dua versi buku KPT SISTEKIN**:

1. **Buku KPT STI Final** (Google Doc, file `Buku KPT STI Final.docx`, ID `18Prfs-y40CClmPEiBY8Wc7v54q8g73Sa`)
2. **Buku KPT STI Final Update v2** (file PDF `Buku KPT STI Final Update v2.docx.pdf`, 121 halaman)

### Kesimpulan Utama

- **Sebagian besar fakta makro SELARAS** pada kedua versi buku: identitas prodi, 3 PEO, 4 Profil Lulusan, 14 CPL, BoK, rekapitulasi MK, total SKS per semester, dan 3 peminatan.
- **TIDAK SELARAS pada struktur & kode MK Semester 6 & 7.** Kedua versi buku masih memakai **skema lama (pra-pertukaran Sem 6/7)**, sedangkan repo sudah memakai **skema final** (hasil pertukaran `050_DEV_REPORT...` dan restrukturisasi kode `027`/`029`).
- **Buku KPT STI Final v2 mengandung inkonsistensi internal**: BAB VII (daftar MK) dan BAB X (MBKM) menggunakan pasangan kode yang berbeda untuk MK yang sama.

**Catatan:** Buku KPT STI Final (docx) dan Buku KPT STI Final Update v2 (pdf) memiliki **struktur Sem 6/7 yang identik** — keduanya merepresentasikan versi lama yang belum mengikuti evolusi final di repo.

---

## 2. BASIS VERIFIKASI: SKEMA FINAL DI REPO (ACUAN)

Skema kode MK yang **benar/final** menurut dokumen repo `005_STRUKTUR_KURIKULUM_8_SEMESTER_DAN_PEMINATAN.md`, `007_FORMULASI_CPMK...`, `029_TABEL_VERIFIKASI_KODE_MK_BARU.md`, dan `027_RENCANA_RESTRUKTURISASI_KODE_MK_CORE_STI_KONTINU.md`:

| Semester | Kode MK | Nama MK |
|---|---|---|
| **Sem 6** | `STI-624` | Deep Learning & Neural Networks |
| **Sem 6** | `STI-625` | Digital Platform Engineering |
| **Sem 6** | `FST-610` | Capstone Project FSTI |
| **Sem 6** | `FST-611` | Metodologi Penelitian |
| **Sem 6** | `FST-612` | Praktik Kerja Lapangan (PKL) |
| **Sem 6** | `FST-613` | Pra-Skripsi / Seminar Proposal |
| **Sem 7** | `STI-726` | Integrasi Layanan Cerdas Berbasis AI |
| **Sem 7** | `STI-727` | Smart City & Pemerintahan Digital |
| **Sem 7** | `STI-728` | Inovasi Teknologi dan Startup Digital |

Prinsip skema final:
- **Capstone / PKL / Pra-Skripsi** berada di **Semester 6** (setelah pertukaran `050`).
- **Integrasi AI / Smart City** berada di **Semester 7** (setelah pertukaran `050`).
- **Deep Learning / Platform Eng** berada di **Semester 6** dengan kode `STI-624`/`STI-625` (setelah restrukturisasi kode `027`/`029`).
- **STI-726 / STI-727 / STI-728** adalah kode MK Semester 7.

---

## 3. HASIL PERBANDINGAN — BUKU KPT STI FINAL (DOCX) vs REPO

### 3.1 ✅ Yang Selaras

| Aspek | Buku KPT STI Final (docx) | Repo | Status |
|---|---|---|---|
| Identitas prodi | SISTEKIN, S1, FSTI, Universitas Widya Gama Malang, SK No. 747/B/O/2025 | sama | ✅ |
| Beban belajar | 146 SKS / 55 MK, masa tempuh 8 semester | sama | ✅ |
| PEO | 3 PEO (Professional Practice & Systems Integration; Digital Innovation & Technopreneurship; Advanced Study, Research & Lifelong Learning) | sama | ✅ |
| Profil Lulusan | 4 PL (PL-1..PL-4) | sama | ✅ |
| CPL | 14 CPL (S1, KU1–KU3, P1–P4, KK1–KK6) + matriks CPL↔KKNI/SN-Dikti | sama | ✅ |
| BoK | BK-IS01… + BK-IT… (36 BK: 21 IS2020 + 15 IT2017) | sama | ✅ |
| Rekapitulasi MK | MKWU 8 MK/13 SKS · FSTI 13/36 · Core STI 28/79 · Elektif 6/18 → 55 MK/146 SKS | sama persis | ✅ |
| Total SKS per semester | Sem 1–8: 19/20/20/21/21/19/20/6 = 146 | sama | ✅ |
| 3 peminatan | P1 STA / P2 STB / P3 STC, @18 SKS, Sem 5–7 | sama | ✅ |
| MBKM | 9 bentuk BKP, rekognisi 20 SKS | sama | ✅ |

### 3.2 ❌ Yang Tidak Selaras

**Struktur & kode MK Semester 6 & 7** (buku masih skema lama):

| MK | Kode & Semester di **Buku docx** | Kode & Semester di **repo (final)** |
|---|---|---|
| Integrasi Layanan Cerdas AI | `STI-624`, **Sem 6** | `STI-726`, **Sem 7** |
| Smart City & Pem. Digital | `STI-625`, **Sem 6** (2 SKS) | `STI-727`, **Sem 7** (2 SKS) |
| Deep Learning & Neural Networks | `STI-626`, **Sem 6** | `STI-624`, **Sem 6** |
| Digital Platform Engineering | `STI-627`, **Sem 6** | `STI-625`, **Sem 6** |
| Capstone Project FSTI | `FST-610`, **Sem 7** | **Sem 6** |
| PKL | `FST-612`, **Sem 7** | **Sem 6** |
| Pra-Skripsi | `FST-613`, **Sem 7** | **Sem 6** |

**Komposisi Sem 6/7:**
- **Buku docx Sem 6** (19 SKS, 7 MK): STI-624 Integrasi + STI-625 Smart City + STI-626 Deep Learning + STI-627 Platform Eng + FST-611 + MK Pilihan Peminatan 2 + MK Pilihan Peminatan 3
- **Repo Sem 6** (19 SKS, 7 MK): STI-624 Deep Learning + STI-625 Platform Eng + FST-611 + FST-610 + FST-612 + FST-613 + MK Pilihan Peminatan 2
- **Buku docx Sem 7** (20 SKS, 7 MK): STI-728 + FST-610/612/613 + MK Pilihan Peminatan 4/5/6
- **Repo Sem 7** (20 SKS, 7 MK): STI-726 Integrasi + STI-727 Smart City + STI-728 + MK Pilihan Peminatan 3/4/5/6

**Dampak lain:**
- Lampiran 26 (Pedoman MBKM) buku docx merujuk kode lama (`STI-624/627 + FST-612` untuk Magang; `FST-610 + STI-728` untuk Studi Independen).
- Perbedaan minor prasyarat beberapa MK Sem 5/6 (misal `STI-519`, `STI-520`).

---

## 4. HASIL PERBANDINGAN — BUKU KPT STI FINAL UPDATE V2 (PDF) vs REPO

### 4.1 ✅ Yang Selaras

| Aspek | Buku KPT STI Final v2 (PDF) | Repo | Status |
|---|---|---|---|
| Identitas prodi | SISTEKIN, S1, FSTI, UWG, SK 747/B/O/2025, 146 SKS / 55 MK, 8 semester | sama | ✅ |
| Total SKS per semester | 19/20/20/21/21/19/20/6 = 146 | sama | ✅ |
| Rekapitulasi MK | MKWU 8/13 · FSTI 13/36 · Core STI 28/79 · Elektif 6/18 | sama persis | ✅ |
| PEO | 3 PEO (rumusan identik) | sama | ✅ |
| Profil Lulusan | 4 PL (rumusan identik) | sama | ✅ |
| CPL | 14 CPL (CPL-01..CPL-14; S1, KU1–3, P1–4, KK1–6) — rumusan identik | sama | ✅ |
| BoK | 36 BK (21 BK-IS + 15 BK-IT) | sama | ✅ |
| Semester 1–5 daftar MK | kode & nama MK sama (STI-101…STI-523, FST, MKU) | sama | ✅ |
| 3 peminatan | P1 STA / P2 STB / P3 STC, @18 SKS, Sem 5–7 | sama | ✅ |
| MBKM | 9 bentuk BKP, rekognisi 20 SKS | sama | ✅ |

### 4.2 ❌ Yang Tidak Selaras

**Struktur & kode MK Semester 6 & 7** (v2 masih skema lama):

| MK | Kode & Semester di **v2 PDF** | Kode & Semester di **repo (final)** |
|---|---|---|
| Integrasi Layanan Cerdas AI | `STI-624`, **Sem 6** | `STI-726`, **Sem 7** |
| Smart City & Pem. Digital | `STI-625`, **Sem 6** | `STI-727`, **Sem 7** |
| Deep Learning & Neural Networks | `STI-626`, **Sem 6** | `STI-624`, **Sem 6** |
| Digital Platform Engineering | `STI-627`, **Sem 6** | `STI-625`, **Sem 6** |
| Capstone Project FSTI | `FST-610`, **Sem 7** | **Sem 6** |
| PKL | `FST-612`, **Sem 7** | **Sem 6** |
| Pra-Skripsi | `FST-613`, **Sem 7** | **Sem 6** |

**Komposisi Sem 6/7:**
- **v2 Sem 6** (19 SKS, 7 MK): STI-624 Integrasi + STI-625 Smart City + STI-626 Deep Learning + STI-627 Platform Eng + FST-611 + PEM-2 + PEM-3
- **Repo Sem 6** (19 SKS, 7 MK): STI-624 Deep Learning + STI-625 Platform Eng + FST-611 + FST-610 + FST-612 + FST-613 + MK Pilihan Peminatan 2
- **v2 Sem 7** (20 SKS, 7 MK): STI-728 + FST-610/612/613 + PEM-4/5/6
- **Repo Sem 7** (20 SKS, 7 MK): STI-726 Integrasi + STI-727 Smart City + STI-728 + MK Pilihan Peminatan 3/4/5/6

### 4.3 ⚠️ Inkonsistensi Internal di Buku KPT STI Final v2

Dokumen v2 sendiri **tidak konsisten** dalam pengkodean MK yang sama:

| Sumber di v2 | Kode yang Digunakan |
|---|---|
| **BAB VII** (Daftar Mata Kuliah) & **Lampiran 19** (Struktur per Semester) | `STI-624` = Integrasi AI, `STI-625` = Smart City (Sem 6); `STI-626` = Deep Learning, `STI-627` = Platform Eng (Sem 6) |
| **BAB X** (Penempatan MBKM, §10.3) | `STI-726` = Integrasi AI, `STI-727` = Smart City (Sem 7) |
| **BAB X** (Rekognisi MBKM, §10.4) | `STI-624/627` = MK yang direkognisi Magang; `STI-728` = Studi Independen |

→ MK **Integrasi Layanan Cerdas AI** dan **Smart City** diberi **dua pasangan kode berbeda** (`STI-624/625` di BAB VII vs `STI-726/727` di BAB X) di dalam dokumen v2 yang sama. Kode `STI-726`/`STI-727` **tidak muncul** di daftar MK BAB VII v2, hanya di MBKM.

**Catatan tambahan:** v2 menggunakan penamaan `PEM-1/PEM-2/...` untuk MK Pilihan Peminatan (di MBKM), sementara repo menggunakan `STA/B/C` (MK Pilihan Peminatan).

---

## 5. MATRIK KESELARASAN KUMULATIF

| Parameter | Buku KPT STI Final (docx) | Buku KPT STI Final v2 (PDF) | Repo (final) |
|---|---|---|---|
| Identitas & beban belajar (146 SKS/55 MK) | ✅ | ✅ | ✅ |
| 3 PEO / 4 PL / 14 CPL | ✅ | ✅ | ✅ |
| BoK (36 BK) | ✅ | ✅ | ✅ |
| Rekapitulasi MK | ✅ | ✅ | ✅ |
| Total SKS per semester | ✅ | ✅ | ✅ |
| Semester 1–5 daftar MK | ✅ | ✅ | ✅ |
| 3 peminatan STA/STB/STC | ✅ | ✅ | ✅ |
| MBKM (9 bentuk, 20 SKS) | ✅ (konten) | ✅ (konten) | ✅ |
| **Struktur & kode MK Sem 6/7** | ❌ | ❌ | ✅ (final) |
| **Konsistensi internal kode** | — | ❌ (BAB VII vs BAB X) | ✅ |

---

## 6. KESIMPULAN

1. **Kurikulum di repo TIDAK sepenuhnya selaras dengan Buku KPT SISTEKIN (baik docx maupun v2 PDF).**
2. Kedua versi buku masih merepresentasikan **versi lama kurikulum** (pra-pertukaran Semester 6/7): Capstone/PKL/Pra-Skripsi di Semester 7, Integrasi/Smart City di Semester 6, dan kode `STI-624–627` untuk MK Semester 6.
3. **Repo sudah beralih ke skema final**: Capstone/PKL/Pra-Skripsi di Semester 6, Integrasi/Smart City di Semester 7, kode `STI-624/625` untuk MK Semester 6 dan `STI-726/727/728` untuk MK Semester 7.
4. **Buku KPT STI Final v2 memiliki inkonsistensi internal** (BAB VII vs BAB X menggunakan kode berbeda untuk MK yang sama) yang perlu diperbaiki terlepas dari arah penyelarasan.
5. Semua fakta makro (identitas, PEO, PL, CPL, BoK, rekapitulasi, total SKS, peminatan, MBKM) sudah selaras — **perbedaan hanya pada struktur dan kode MK Semester 6 & 7**.

---

## 7. REKOMENDASI

Pilih salah satu arah penyelarasan:

**Opsi A — Repo sebagai acuan final (rekomendasi, karena repo sudah melalui proses pertukaran & restrukturisasi):**
- Perbarui Buku KPT STI Final (docx) dan Buku KPT STI Final v2 (PDF) agar Sem 6/7 mengikuti skema repo:
  - Sem 6: STI-624 Deep Learning, STI-625 Platform Eng, FST-611, FST-610, FST-612, FST-613, MK Pilihan Peminatan 2
  - Sem 7: STI-726 Integrasi AI, STI-727 Smart City, STI-728 Startup, MK Pilihan Peminatan 3/4/5/6
  - Sinkronkan Lampiran 19 (Struktur per Semester) dan Lampiran 26 (Pedoman MBKM).

**Opsi B — Buku KPT sebagai acuan baru:**
- Mutakhirkan seluruh dokumen repo (BUKU md, 005, 007, 029, 004, 011, dll.) ke skema buku (STI-624=Integrasi, STI-625=Smart City, STI-626=Deep Learning, STI-627=Platform Eng; Capstone/PKL/Pra-Skripsi di Sem 7).
- Catatan: Opsi ini akan **membalik** perubahan pertukaran Sem 6/7 (`050`) dan restrukturisasi kode (`027`/`029`), serta memerlukan pembaruan ulang seluruh matriks keterlacakan, silabus, dan MBKM.

**Opsi C — Perbaikan internal v2:**
- Minimal, perbaiki inkonsistensi internal di v2 (sejajarkan kode BAB X MBKM dengan BAB VII) sebelum keputusan arah penyelarasan diambil.

---

## 8. LAMPIRAN: FILE SUMBER ANALISIS

- **Buku KPT STI Final (docx):** Google Drive ID `18Prfs-y40CClmPEiBY8Wc7v54q8g73Sa` (`Buku KPT STI Final.docx`)
- **Buku KPT STI Final Update v2 (PDF):** `/tmp/arena-coding-uploads/Buku KPT STI Final Update v2.docx.pdf` (121 halaman)
- **Repo acuan:** `KURIKULUM2026_REVISI/BUKU_KURIKULUM_OBE_SISTEKIN_2026_FINAL.md`
- **Dokumen pendukung repo:** `005_STRUKTUR_KURIKULUM_8_SEMESTER_DAN_PEMINATAN.md`, `007_FORMULASI_CPMK_DAN_SUB_CPMK_PORTFOLIO_LENGKAP.md`, `029_TABEL_VERIFIKASI_KODE_MK_BARU.md`, `027_RENCANA_RESTRUKTURISASI_KODE_MK_CORE_STI_KONTINU.md`, `050_DEV_REPORT_DAN_LOG_PERTUKARAN_STRUKTUR_SEM6_SEM7_DAN_HARMONISASI_KURIKULUM.md`

---

*Laporan disusun oleh Agent Arena.ai — 09 Desember 2026, 22:09 WIB.*
