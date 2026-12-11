# 071 — Laporan Penyelarasan `070_Buku KPT STI Final Update v2.docx.md`

**Tanggal:** 11 Desember 2026, 08.07 WIB
**Sasaran:** `KURIKULUM2026_REVISI/070_Buku KPT STI Final Update v2.docx.md`
**Tugas:** penyesuaian dan penyelarasan terhadap `Template_KPT_2024.docx` (BAB I–XIV, 35 tabel, 38 lampiran) dan ground truth `KURIKULUM2026_REVISI/`
**Hasil:** 2.738 baris · 4.513.128 byte · `git diff --stat` = **+1.097 / −563**

---

## 1. Ringkasan Eksekutif

Draft Buku KPT v2 semula memuat **37 lampiran** dan badan (BAB V–VIII) yang masih memakai
kode **pra-pertukaran Semester 6–7**. Audit menyimpulkan lampiran tidak sesuai ground truth;
rekognisi lanjut menemukan bahwa **badan sama basinya** dan memuat duplikat tabel data yang sama.

Seluruh badan dan lampiran kini dibangun ulang dari sumber otoritatif:

| Aspek | Sumber Otoritatif |
| --- | --- |
| Identitas MK (kode, nama ID/EN, SKS, semester, tipe, prasyarat) | **Dok 005** §3 dan §4 |
| 14 CPL, 36 Bahan Kajian, matriks PL×CPL | **Dok 003** §4, §5, §6 |
| Kode baku CPL, matriks CPL×MK (I/R/M), BK↔MK | **Dok 004** §0, §3, §4, §6 |
| Skema 4 titik asesmen, formula CPL | **Dok 008** |
| Rubrik klaster K-1 s.d. K-4 | **Dok 018** §3 |
| Bobot rubrik Tugas Akhir | **Dok 009** §3 |
| Ekivalensi K2025↔K2026 | **Dok 024**, **Dok 026** |
| Struktur 38 lampiran | **Dok 038** |

**Verifikasi akhir:** 0 masalah integritas tabel markdown · 12 definisi gambar utuh (12 referensi) ·
0 kode basi · urutan lampiran 1–38 lengkap · sebaran SKS 19-20-20-21-21-19-20-6 = **146 SKS / 55 MK**
terverifikasi identik di badan §8.2 dan Lampiran 19.

---

## 2. Angka Konsensus yang Ditegakkan

| Ukuran | Nilai | Sumber |
| --- | :---: | --- |
| CPL | **14** (`CPL-01` s.d. `CPL-14`; alias S1, KU1–KU3, P1–P4, KK1–KK6) | Dok 003, Dok 004 §0 |
| PEO | **3** (PEO-1 s.d. PEO-3) | Dok 002 |
| Profil Lulusan | **4** (PL-1 s.d. PL-4) | Dok 002, Dok 004 §1 |
| Bahan Kajian | **36** (21 BK-IS2020 + 15 BK-IT2017) | Dok 003 §4–§5 |
| Paket ditempuh | **146 SKS / 55 MK** | Dok 005 |
| Portofolio ditawarkan | **182 SKS / 67 MK** (18 MK elektif, ambil 6 MK / 18 SKS) | Dok 005 §4 |
| Komposisi | 8 MKWU [13] + 13 MK FSTI [36] + 28 MK Core STI [79] + 6 MK Elektif [18] | Dok 005 |
| Peminatan | 3 jalur @ **6 MK / 18 SKS** (1 Sem 5 + 1 Sem 6 + 4 Sem 7) | Dok 005 §4, Dok 006 |
| Ekivalensi K2025 | E1 34 / E2 10 / E3 8 / E4 1 / **E5 3** MK (neraca terverifikasi Dok 024) | Dok 024 |
| Asesmen | **4 titik baku** — Tugas 1 [20%] Pekan 4 · UTS [25% +P / 30% Teori] Pekan 8 · Tugas 2 [25% +P / 20% Teori] Pekan 12 · UAS [30%] Pekan 16 | Dok 008, Dok 018 §2 |

---

## 3. Perbaikan Badan (BAB I–XIV)

### 3.1 Cacat mekanis heading

| Lokasi | Sebelum | Sesudah |
| --- | --- | --- |
| §1.1 | `1. ## **Identitas Program Studi**` | `## **1.1 Identitas Program Studi**` |
| §5.1 | `1. ## **Program Educational Objectives**` | `## **5.1 Program Educational Objectives**` |
| §5.2 | `   2. ## **Profil Lulusan**` | `## **5.2 Profil Lulusan**` |

DAFTAR ISI sudah memuat 5.1/5.2 dengan benar; hanya heading sumber yang salah.

### 3.2 Tabel 8 — Rumusan Profil Lulusan

Baris kosong liar `|  |  |  |` setelah PL-4 dihapus (juga di Lampiran 11).

### 3.3 Tabel 14 — Kedalaman dan Keluasan Bahan Kajian

Klaim "Pipeline AI **5 tahap**" hanya memuat 4 tahap. Diperbaiki menjadi 5 tahap pasca-pertukaran:

```
FST-204 (Sem 2) → STI-307 (Sem 3) → STI-413 / STI-414 (Sem 4) → STI-624 (Sem 6) → STI-726 (Sem 7)
```

### 3.4 Tabel 15 — Evaluasi Mata Kuliah Kurikulum Berjalan

> ⚠️ **Koreksi atas revisi sebelumnya.** Pada tahap awal, Tabel 15 sempat diubah menjadi E2 11 / E5 2
> mengikuti AGENTS.md dan Dok 026. Verifikasi ulang terhadap neraca Dok 024 menunjukkan angka itu
> **tidak sesuai**: Dok 024 baris 193, 196, dan 583 menyatakan **E1 34 / E2 10 / E3 8 / E4 1 / E5 3**
> dan menandainya "✅ Konsisten" terhadap PDF SIAKAD. Tabel 15 telah **dikembalikan ke E2 10 / E5 3**.

Selisih ini bukan kesalahan hitung, melainkan konflik antar dokumen — lihat §5.4.

### 3.5 Tabel 16 — Pembentukan Mata Kuliah Baru

Baris 3: `STI-308 UI/UX Design & Prototyping` → `` `STI-308` Desain & Prototyping UI/UX `` (nama resmi Dok 005).

### 3.6 Tabel 17 — Daftar Mata Kuliah (§7.4)

Dibangun ulang dari Dok 005 §3. Header 9 kolom:

`| No | Kode MK | Nama Mata Kuliah (Indonesia) | Course Name (English) | SKS | Semester | Tipe | Jenis MK | Prasyarat |`

- Cacat **column-shift** diperbaiki
- Prasyarat berbasis SKS minimum dipulihkan (`≥ 80 SKS`, `≥ 76 SKS`, `≥ 100 SKS`, `≥ 120 SKS`)
- Kode pasca-pertukaran Sem 6–7; kode peminatan 3-digit berbasis semester (`STA/B/C-501`, `-601`, `-602`, `-701`–`-703`)
- 55 baris: 49 MK wajib + 6 slot peminatan

### 3.7 §8.2 — Struktur Kurikulum per Semester

Dibangun ulang dari Dok 005 §3 menjadi 8 tabel semester (judul dwibahasa, 8 kolom, baris
`TOTAL SEMESTER n`). Hasil identik di badan dan Lampiran 19:

| Semester | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | **Total** |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| MK | 8 | 8 | 7 | 9 | 8 | 7 | 7 | 1 | **55** |
| SKS | 19 | 20 | 20 | 21 | 21 | 19 | 20 | 6 | **146** |

### 3.8 §8.4 dan §8.6

- §8.4: matriks 8×9 parsial diganti ringkasan 5 tahap yang merujuk **Lampiran 17**
- §8.6: diganti blok lengkap 3 peminatan

### 3.9 §10.3 dan §10.4 — MBKM

- §10.3: baris header tabel ganda + baris `Semester 6–7 KKNT` ganda dihapus
- §10.4: tabel rekognisi yang korup (header lama + header baru + 5 baris baru + 3 baris sisa)
  diganti tabel bersih 5 baris

---

## 4. Perbaikan Lampiran (37 → 38 butir)

### 4.1 Restrukturisasi penomoran

Butir **29 "Daftar Mitra MBKM"** ditambahkan (butir 29 template KPT 2024); butir 29–37 lama
digeser menjadi **30–38**. DAFTAR LAMPIRAN dibangun ulang: 38 baris, kolom status mengikuti
klasifikasi Dok 038.

**Rekapitulasi status:** 🟢 SIAP 14 · 🟡 RAKIT 5 · 🟠 PENULISAN BARU 4 · 🔴 UPPS 15 = **38 lampiran**

Nomor halaman dihapus karena pagination dibangkitkan ulang saat ekspor ke DOCX/PDF.

### 4.2 Butir yang dibangun ulang dari ground truth

| No | Butir | Sumber | Isi |
| :---: | --- | --- | --- |
| 12 | Rumusan CPL | Dok 003, 009A–009E | 14 baris, alias → kode baku `CPL-01`..`CPL-14` |
| 13 | Matriks PL dengan CPL | Dok 003 §6 | 4 PL × 14 CPL, tanda ⭐/⭐⭐/⭐⭐⭐ |
| 14 | Matriks CPL dengan KKNI/SN-Dikti | Dok 003 | 14 baris, alias → kode baku |
| 15 | Matriks CPL dengan Bahan Kajian | Dok 003 §4–§5 | 36 baris BK |
| 16 | Matriks Bahan Kajian dengan Mata Kuliah | Dok 004 §6 | 36 baris BK, pembina primer (●) / sekunder (○) |
| 17 | Matriks CPL dengan Mata Kuliah | Dok 004 §3–§4 | 55 MK × 21 kolom, 4 tabel tahap, tanda I/R/M |
| 18 | Daftar Mata Kuliah | Dok 005 §3 | 55 MK, 9 kolom |
| 19 | Struktur Kurikulum per Semester | Dok 005 §3 | 8 tabel semester |
| 21 | Daftar Mata Kuliah Pilihan/Konsentrasi | Dok 005 §4 | 3 tabel peminatan × 6 MK |

### 4.3 Koreksi lampiran 15 ↔ 16

Urutan semula terbalik terhadap template. Ditukar: **15 = CPL dengan Bahan Kajian**,
**16 = Bahan Kajian dengan Mata Kuliah**. Dua heading basi yang tersisa dari pertukaran
sebelumnya dihapus.

### 4.4 Perbaikan separator tabel Lampiran 17

Empat baris separator hanya memiliki 9 pipa untuk 21 kolom (14 token `:---:` tanpa pemisah).
Dibangun ulang menjadi 22 pipa. Validasi ulang: **0 masalah integritas tabel** di seluruh berkas.

### 4.5 Lampiran 23 — Rencana Tugas Mahasiswa (RTM)

Bobot dan pekan semula berupa rentang yang tidak menjumlahkan 100%:

| Titik | Sebelum | Sesudah |
| --- | --- | --- |
| Tugas 1 | Pekan 4–5 · 15%–20% | **Pekan 4 · 20%** |
| UTS | Pekan 8 · 25%–30% | **Pekan 8 · 30% (Teori) / 25% (+P)** |
| Tugas 2 | Pekan 12–13 · 20%–25% | **Pekan 12 · 20% (Teori) / 25% (+P)** |
| UAS | Pekan 16 · 30%–35% | **Pekan 16 · 30%** |
| Total | tidak pernah 100% | **100% (Teori dan +P)** |

### 4.6 Lampiran 24 — Rubrik Penilaian

Semula memakai klaster bentuk asesmen (Sikap & Etika / Unjuk Kerja / Proyek / Laporan).
Diganti taksonomi klaster mata kuliah **Dok 018 §3**: K-1 s.d. K-4 lengkap dengan bobot
asesmen, cakupan MK, bentuk asesmen, kriteria berbobot, dan level kinerja
(Sangat Baik 80–100 · Baik 68–79 · Cukup 56–67 · Kurang <56).

### 4.7 Lampiran 25 — Instrumen Penilaian CPL

Dua tabel yang saling bertentangan (`≥ 80% mhs capai ≥ 65,0` vs `100% lulus` / `Capaian CPL ≥ 70%` /
`≥ 50% mahasiswa lulus CPL`) disatukan menjadi **satu tabel 14 CPL** + sub-bagian ambang baku.

### 4.8 Lampiran 26 vs 28 — dibedakan

Keduanya semula memuat tabel identik. Kini:
- **26 = Pedoman MBKM** — prinsip, 9 BKP, 3 skema rekognisi, penempatan dalam struktur
- **28 = Format Rekognisi/Konversi** — tabel konversi BKP + dokumen wajib + batas rekognisi per semester

### 4.9 Lampiran 33 — SOP Tugas Akhir/Skripsi

- Bobot `Holistik 40% / Analitik 40% / Portofolio 20%` (tidak ada di Dok 009) diganti
  rubrik **Dok 009 §3**: 15% / 25% / 30% / 15% / 15% = 100%, kelulusan ≥ 65,0
- Ditambahkan tabel 4 jalur Tugas Akhir setara 6 SKS
- Kalimat artefak asisten AI dihapus:
  > *"Jika Anda memerlukan gambar bitmap (.jpg/.png) dari diagram SOP Tugas Akhir/Skripsi ini
  > seperti pada Lampiran 30 sebelumnya … silakan beri tahu agar saya buatkan visualnya."*

### 4.10 Lampiran 36 — Pemetaan Dosen (kontradiksi Kaprodi)

Tabel DTPR semula berada di butir 36 dan menugaskan **Ahmad Fairuzabadi, S.Kom., M.Kom.**
sebagai Kaprodi SISTEKIN, sementara Lembar Pengesahan dan Kata Pengantar keduanya
ditandatangani **Syahroni Wahyu Iriananda, S.Kom., M.T.** sebagai Ketua Program Studi SISTEKIN.

Tabel dipindahkan ke butir **36 (Pemetaan Dosen Berdasarkan Bidang Keahlian)** dan peran
disesuaikan dengan Lembar Pengesahan. Catatan verifikasi ditambahkan; **tidak ada peran baru
yang dikarang**. Butir 37 (Pemetaan Laboratorium) menjadi placeholder UPPS.

### 4.11 Cacat teknis lain

| Butir | Cacat | Tindakan |
| :---: | --- | --- |
| 1 | `ST Tim Penyusun Kurikulum` | → `SK Tim Penyusun Kurikulum` |
| 27 | heading ganda `27\. SOP Pelaksanaan MBKM` + `#### **LAMPIRAN 27 — …**` | duplikat dihapus |
| 30 | heading ganda | duplikat dihapus |
| 31 | penomoran `31.3` mulai dari `2.` dengan orphan `1.` | dinomori ulang 1–5 |
| 34 | heading self-referential `Matriks … (Lampiran 33)` | dirujuk ke Lampiran 34 |
| 20 | hanya gambar tanpa keterangan sumber | catatan sumber Dok 005 + Dok 012 ditambahkan |

### 4.12 Butir kosong yang diisi

| Butir | Isi |
| :---: | --- |
| 1–5 | placeholder 🔴 UPPS (SK, berita acara, notulensi, daftar hadir) + rujukan arsip notulensi 09 Juni 2026 |
| 8 | 🟡 instrumen tersedia di Dok 010, data tracer study dari PMB/UPPS; catatan SISTEKIN belum memiliki lulusan |
| 22 | tabel 5 dokumen OBE + cakupan `055`–`100` (46 MK × 5 = 230 berkas) + `113` (FST-714) + status mutu |
| 29 | 🔴 placeholder Daftar Mitra MBKM |
| 35 | 🔴 placeholder Roadmap PkM |
| 37 | 🔴 placeholder Pemetaan Laboratorium |
| 38 | 🔴 placeholder Dokumen SPMI |

---

## 5. Temuan Terbuka — Menunggu Keputusan Tim Kurikulum

Temuan berikut **tidak diperbaiki pada dokumen sumber**, hanya dicatat sebagai footnote di 070.

### 5.1 Dok 004 tidak konsisten dengan Dok 005

| Lokasi | Masalah |
| --- | --- |
| TABEL 3.1 baris 12–13 | `FST-204` = "Organisasi & Arsitektur Kom", `FST-205` = "Pemrograman Lanjut (OOP)" — nama basi. Dok 005: `FST-204` Pengantar Kecerdasan Artifisial & Data, `FST-205` Bahasa Inggris Dasar untuk TI |
| TABEL 3.3 vs 3.4 | TABEL 3.3 memakai `STI-726`/`STI-727` pra-pertukaran; TABEL 3.4 memakai pasca-pertukaran — **kolisi kode internal** |
| §6 BK-IT02 | duplikat `STI-726, STI-726` |
| §6 BK-IS11 / BK-IT11 | `FST-205` salah tempat |

### 5.2 Dok 018 memakai kode basi

- K-2: `STI-727 Platform Engineering` → seharusnya `STI-625` Rekayasa Platform Digital
- K-3: `STI-726 Deep Learning` + `STI-726 Integrasi AI` → kolisi; Deep Learning seharusnya `STI-624`

### 5.3 Cakupan klaster Dok 018 tidak lengkap

MK berikut **belum terpetakan ke klaster rubrik mana pun**:
seluruh 8 MKWU · `FST-101` · `FST-204` · `FST-205` · `FST-206` · `STI-101` · `STI-308` ·
`STI-310` · `STI-312` · `STI-520` · seluruh 6 MK Pilihan `STC`.

### 5.4 Dok 024 — selisih angka konsensus

| Masalah | Detail |
| --- | --- |
| **Neraca E2/E5** | Dok 024 (baris 193, 196, 583) menyatakan **34/10/8/1/3** dan menandainya "✅ Konsisten". AGENTS.md baris 204 dan Dok 026 baris 29 menyatakan **34/11/8/1/2**. Keduanya berjumlah 56 MK, tetapi berbeda pada satu MK. **070 mengikuti Dok 024.** |
| §6.2 | header "13 MK / 39 SKS DITAWARKAN" vs baris TOTAL tabel **14 MK** |
| AGENTS.md | "18 MK baru … 13 elektif" vs Dok 024 19 = 5 wajib + 14 elektif |
| baris 175 & 289 | masih memakai `STI-727` untuk Digital Platform Engineering (pasca-pertukaran seharusnya `STI-625`) |

### 5.5 Data institusi yang belum tersedia

**15 lampiran berstatus 🔴 UPPS** — tidak dapat disusun dari `KURIKULUM2026_REVISI/`:
SK Tim Penyusun, SK Penetapan, Berita Acara, Notulensi, Daftar Hadir (×2), Dokumentasi FGD,
Daftar Mitra MBKM, Roadmap Penelitian, Roadmap PkM, Pemetaan Dosen, Pemetaan Laboratorium,
Dokumen SPMI. Butir 8 (Tracer Study) berstatus 🟡 — instrumen tersedia, data belum.

---

## 6. Catatan Metodologi

1. **Hierarki ground truth.** `KURIKULUM2026_REVISI/` adalah sumber definitif. Untuk setiap
   konflik kode/semester, **Dok 005 diikuti secara mutlak** sesuai AGENTS.md.
2. **Konflik Dok 004 vs Dok 005.** Identitas MK diambil dari Dok 005; tanda I/R/M tetap dari
   Dok 004. Selisih dicatat pada footnote, bukan dirapikan diam-diam.
3. **Tidak ada angka yang dikarang.** Butir yang tidak memiliki sumber (data UPPS, klaster rubrik
   MK yang belum dipetakan) ditandai terbuka, bukan diisi.
4. **Verifikasi terprogram.** Setiap skrip perbaikan menggunakan pencocokan string eksak dengan
   `assert` jumlah kemunculan, sehingga tidak ada penggantian parsial yang merusak tabel.
   Kegagalan satu pencocokan membatalkan seluruh penulisan berkas.
5. **Berkas gambar.** 12 definisi `[image1]`–`[image12]` (base64, ±4,4 MB) tidak disentuh;
   jumlah definisi dan referensi diverifikasi tetap 12/12.
6. **Pembersihan.** Skrip sementara (`_tmp_fix070_a.py` s.d. `_tmp_fix070_e.py`) dan berkas
   cadangan (`_bak_070_pre_d.md`, `_bak_070_pre_e.md`) dihapus. Berkas `_tmp_audit.py` dan
   `_tmp_batch_md_to_pdf.py` yang sudah ada sebelumnya **tidak disentuh**.

---

## 7. Verifikasi Akhir

| Uji | Hasil |
| --- | :---: |
| Integritas tabel markdown (header/separator/baris) | **0 masalah** |
| Definisi gambar `[image1]`–`[image12]` | **12 / 12** |
| Referensi gambar `![][imageN]` | **12 / 12** |
| Urutan heading lampiran | **1–38 lengkap** |
| Baris DAFTAR LAMPIRAN | **38** |
| Kode basi `STI-626`, `STI-627`, `STA-01`, `STB-01`, `STC-01` | **0** |
| `Computational Methods` (nama lama STA-601) | **0** |
| `BK-1 \|` (format lama) | **0** |
| Artefak asisten AI | **0** |
| `Profil Lusun` (typo) | **0** |
| `ST Tim Penyusun` (typo) | **0** |
| Heading artifak `1. ## **` | **0** |
| Lampiran 12 — baris CPL kode baku | **14** |
| Lampiran 14 — baris CPL kode baku | **14** |
| Lampiran 15 — baris BK | **36** |
| Lampiran 16 — baris BK | **36** |
| Lampiran 17 — baris MK | **55** |
| Lampiran 18 — baris MK | **55** |
| Lampiran 18 — jumlah SKS | **146** |
| Lampiran 21 — baris MK peminatan | **18** |
| Sebaran SKS badan §8.2 | **19-20-20-21-21-19-20-6 = 146** |
| Sebaran SKS Lampiran 19 | **19-20-20-21-21-19-20-6 = 146** |

---

*Dokumen ini adalah laporan kerja, bukan sumber ground truth. Untuk atribut mata kuliah tetap
rujuk **Dok 005**; untuk CPL dan Bahan Kajian rujuk **Dok 003**; untuk matriks keterlacakan
rujuk **Dok 004**.*
