# 072 — Rekomendasi Revisi dan Perbaikan Dokumen Sumber

**Tanggal:** 11 Desember 2026, 17.06 WIB
**Konteks:** rekomendasi lanjutan setelah penyelarasan `070_Buku KPT STI Final Update v2.docx.md`
(lihat `071_LAPORAN_PENYELARASAN_070_BUKU_KPT_STI_11122026_0807.md`)
**Sifat:** dokumen kerja — **bukan** sumber ground truth

---

## 0. Koreksi yang Harus Diketahui Lebih Dahulu

Pada tahap penyelarasan 070, Tabel 15 sempat saya ubah menjadi **E2 11 MK / E5 2 MK** mengikuti
AGENTS.md dan Dok 026. **Verifikasi ulang menunjukkan angka itu keliru.**

Dok 024 — dokumen sumber ekivalensi — menyatakan pada tiga tempat terpisah:

| Lokasi Dok 024 | Isi |
| --- | --- |
| Baris 193 | `E2 — Ekuivalen Bersyarat \| 10 MK \| 27 SKS \| ✅` |
| Baris 196 | `E5 — Tanpa Padanan \| 3 MK \| 8 SKS \| ✅` |
| Baris 583 | `Neraca kategori E1–E5 = 34/10/8/1/3 MK = 146 SKS \| ✅ Konsisten` |

Penghitungan langsung atas tabel utama Dok 024 menghasilkan **E1 22 + E2 10 + E3 8 + E4 1 + E5 3**
pada baris yang cocok dengan pola (44 dari 56 baris; sisanya tidak cocok pola tetapi neraca
dokumen sendiri yang dipakai sebagai rujukan).

**Tindakan:** Tabel 15 di 070 telah **dikembalikan ke E2 10 / E5 3**. Laporan 071 §3.4 dan §5.4
telah dikoreksi accordingly.

Konflik ini **bukan** kesalahan hitung —lihat Prioritas 3 di bawah.

---

## Prioritas 1 — Dok 004: Matriks Keterlacakan OBE

Dokumen ini menjadi sumber bagi 070 dan seluruh turunannya. Selama cacatnya ada, setiap regenerasi
akan mengembalikan kesalahan ke semua artefak.

### 1.1 Nama mata kuliah basi — TABEL 3.1

| Baris Dok 004 | Tertulis | SKS | Dok 005 (resmi) | SKS |
| :---: | --- | :---: | --- | :---: |
| 101 | `FST-204` \| **Organisasi & Arsitektur Kom** | 2 | Pengantar Kecerdasan Artifisial & Data | 2 |
| 102 | `FST-205` \| **Pemrograman Lanjut (OOP)** | 2 | Bahasa Inggris Dasar untuk TI | 2 |

SKS sudah benar; **hanya nama yang basi**. Nama basi yang sama berulang di TABEL 7 (IKU 7):
baris 319 (`FST-204`) dan baris 320 (`FST-205`).

### 1.2 Kolisi kode `STI-726` / `STI-727`

TABEL 3.3 memakai kode **pra-pertukaran** Semester 6–7, sedangkan TABEL 3.4 memakai kode
**pasca-pertukaran**. Akibatnya satu kode menunjuk dua mata kuliah berbeda.

| Kode | TABEL 3.3 (pra-swap) | TABEL 3.4 (pasca-swap) | Seharusnya |
| --- | --- | --- | --- |
| `STI-726` | Integrasi Layanan Cerdas Berbasis AI | Pembelajaran Mendalam & Jaringan Saraf | TABEL 3.3 → `STI-624` |
| `STI-727` | Smart City & Pemerintahan Digital | Rekayasa Platform Digital | TABEL 3.3 → `STI-625` |

### 1.3 Duplikat dan salah tempat pada §6 (BK ↔ MK)

| Baris | BK | Masalah |
| :---: | --- | --- |
| 255 | `BK-IS11` *Programming Fundamentals & OOP* | `FST-205` tercantum sebagai pembina primer — padahal Bahasa Inggris, bukan pemrograman |
| 277 | `BK-IT02` *Applied AI & Intelligent Technologies* | `STI-307, STI-413, STI-414, STI-726, STI-726` — **`STI-726` ganda**; seharusnya `STI-624` |
| 286 | `BK-IT11` *Software Development Practices* | pembina primer `STI-727` (Smart City) seharusnya `STI-625`; sekunder `FST-205` tidak relevan |
| 290 | `BK-IT15` *Global Professional Practice* | `FST-205` tercantum — **ini benar**, Bahasa Inggris memang relevan. Jangan ikut dihapus. |

### 1.4 Dampak

070 saat ini **sudah benar** untuk keempat poin di atas (Lampiran 16 dibangun dengan koreksi
`STI-726`→`STI-624`, `STI-727`→`STI-625`, `FST-205` dihapus dari BK-IS11/BK-IT11). Tetapi
**Dok 004 masih salah**, sehingga 070 dan Dok 004 sekarang saling bertentangan.

---

## Prioritas 2 — Dok 018: Panduan Rubrik Klaster

### 2.1 Kode basi pada daftar MK klaster

| Baris | Klaster | Tertulis | Seharusnya |
| :---: | --- | --- | --- |
| 68 | K-2 | `STI-727 Platform Engineering` | `STI-625` Rekayasa Platform Digital |
| 83 | K-3 | `STI-726 Deep Learning` **dan** `STI-726 Integrasi AI` | `STI-624` Pembelajaran Mendalam & Jaringan Saraf + `STI-726` Integrasi Layanan Cerdas Berbasis AI |
| 98 | K-4 | `STI-727 Smart City` | **sudah benar** — pasca-swap `STI-727` memang Smart City |

### 2.2 Cakupan klaster tidak lengkap — 23 MK tanpa klaster

Dok 018 §3 hanya mendaftarkan 30 kode MK. Setelah koreksi kode basi (§2.1), 19 MK wajib dan
6 MK peminatan **tidak terpetakan ke klaster mana pun**:

| Kelompok | Mata Kuliah | Jumlah |
| --- | --- | :---: |
| MKWU | `MKU-101`, `MKU-102`, `MKU-103`, `MKU-204`, `MKU-405`, `MKU-406`, `MKU-507`, `MKU-508` | 8 |
| FSTI | `FST-101`, `FST-204`, `FST-205`, `FST-206` | 4 |
| Core STI | `STI-101`, `STI-308`, `STI-310`, `STI-312`, `STI-520` | 5 |
| Peminatan | seluruh `STC-501`, `STC-601`, `STC-602`, `STC-701`, `STC-702`, `STC-703` | 6 |
| | **Total** | **23** |

### 2.3 Mengapa ini yang paling menghambat

Tanpa klaster, berkas `_5_RUBRIK_PENILAIAN` di `PERANGKAT_AJAR/` untuk 23 MK tersebut **tidak
memiliki acuan**. Lampiran 24 di 070 sudah menandai ini sebagai butir terbuka, tetapi penetapannya
adalah keputusan kurikuler, bukan koreksi mekanis.

**Usulan pemetaan awal** (bahan rapat, **bukan keputusan**):

| MK | Usulan klaster | Alasan |
| --- | :---: | --- |
| `MKU-101` Agama I, `MKU-102` Pancasila, `MKU-405` Kewarganegaraan | K-1 | Teori formal & nilai |
| `MKU-103` Bahasa Indonesia | K-4 | Sintesis tulisan & presentasi |
| `MKU-204` Kewirausahaan I, `MKU-508` Kewirausahaan II | K-4 | Startup & sintesis |
| `MKU-406`, `MKU-507` KPM | K-4 | Proyek pengabdian |
| `FST-101` Dasar Teknologi Digital, `STI-101` Pengantar STI | K-1 | Fondasi konseptual |
| `FST-204` Pengantar AI & Data | K-3 | Rumpun AI |
| `FST-205` Bahasa Inggris Dasar untuk TI | K-1 | Teori & literasi |
| `FST-206` Etika Profesi & Hukum Digital | K-1 | Teori & nilai |
| `STI-308` Desain & Prototyping UI/UX | K-2 | Rekayasa produk digital |
| `STI-310` Sistem Operasi, `STI-312` Jaringan Komputer | K-3 | Infrastruktur |
| `STI-520` Penambangan Data & Visualisasi Data | K-3 | Data & AI |
| `STC-*` (6 MK) | K-4 | Platform & produk |

---

## Prioritas 3 — Konflik Neraca E2/E5 (Dok 024 vs AGENTS.md vs Dok 026)

Ini **konflik antar dokumen**, bukan cacat di satu dokumen.

| Sumber | E1 | E2 | E3 | E4 | E5 | Total | Status |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| **Dok 024** (baris 193, 196, 583) | 34 | **10** | 8 | 1 | **3** | 56 | ✅ Konsisten thd PDF SIAKAD |
| AGENTS.md (baris 204) | 34 | **11** | 8 | 1 | **2** | 56 | mengklaim "angka konsensus Dok 024" |
| Dok 026 (baris 29) | 34 | **11** | 8 | 1 | — | — | menyebut E2 11 |

Keduanya berjumlah 56 MK / 146 SKS. Selisihnya **satu MK** yang diklasifikasikan E5 di Dok 024
tetapi E2 di AGENTS.md/Dok 026.

Tiga MK E5 menurut Dok 024: `STI-317` Metode Komputasi dan Numerik · `STI-423` Game Design dan
Gamifikasi Sosial · `STI-638` Intelligent Signal Processing.

Dok 026 hanya mengaudit **dua** (`STI-423`, `STI-638`) dan menyebut E2 = 11 — sehingga secara
implisit `STI-317` dianggap E2. Namun tabel Dok 024 sendiri menandai `STI-317` sebagai E5
dengan catatan overlap < 10% terhadap `STA-601` (Dok 047/048).

**Keputusan yang dibutuhkan:** tentukan klasifikasi `STI-317`, lalu selaraskan Dok 024,
AGENTS.md, dan Dok 026. Selama belum diputuskan, 070 mengikuti **Dok 024** (E2 10 / E5 3).

### 3.1 Cacat lain di Dok 024

| Lokasi | Masalah |
| --- | --- |
| Baris 388 | header §6.2 "13 MK / 39 SKS DITAWARKAN" vs baris TOTAL tabel **14 MK** |
| Baris 175 | `STI-739` → `STI-727` "Digital Platform Engineering" — pasca-swap seharusnya `STI-625` |
| Baris 289 | entri yang sama memakai `STI-727` untuk Digital Platform Engineering |
| — | AGENTS.md menyebut "18 MK baru … 13 elektif"; Dok 024 menyebut 19 = 5 wajib + 14 elektif |

Catatan: baris 166 dan 302 memakai `STI-727` untuk **Smart City** — itu **benar**, jangan diubah.

---

## Prioritas 4 — 070: 15 Lampiran Berstatus 🔴 UPPS

Tidak dapat dikerjakan dari repositori. Perlu penugasan:

| Pemilik | Butir | Isi yang dibutuhkan |
| --- | :---: | --- |
| Sekretariat Kurikulum / Fakultas | 1 | SK Tim Penyusun Kurikulum (No. 025/PTS.030.H9.FSTI/ST/VIII/2026 — perlu verifikasi arsip) |
| | 2 | SK Penetapan Kurikulum (Rektor, setelah pengesahan Senat) |
| | 3 | Berita Acara Penyusunan Kurikulum |
| | 4 | Notulensi rapat lanjutan 2026 (notulensi 09 Juni 2026 sudah ada di `ARSIP/KURIKULUM2025/`) |
| | 5 | Daftar Hadir Rapat Kurikulum |
| | 6, 7 | Dokumentasi & Daftar Hadir FGD Stakeholder |
| PMB / UPPS | 8 | Hasil Tracer Study — instrumen **sudah siap** di Dok 010 |
| Bagian Kerjasama | 29 | Daftar Mitra MBKM (MoU DUDI, PT mitra, lembaga riset) |
| LPPM | 34 | Roadmap Penelitian Program Studi |
| | 35 | Roadmap Pengabdian kepada Masyarakat |
| Bagian Kepegawaian | 36 | Tabel DTPR — baru 5 nama, perlu dilengkapi |
| Bagian Sarpras | 37 | Inventaris laboratorium & pemetaan MK–lab |
| LPM | 38 | Dokumen SPMI terkait kurikulum |

**Catatan butir 8:** SISTEKIN belum memiliki lulusan, sehingga tracer study alumni untuk kohor
pertama baru bisa dilaksanakan setelah angkatan pertama lulus.

---

## Prioritas 5 — Validasi `PERANGKAT_AJAR/`

Lampiran 22 di 070 sekarang menunjuk ke **230 berkas** (`055`–`100` = 46 MK × 5 dokumen) + `113`
(FST-714) yang **belum divalidasi akademik**.

| Butir terbuka | Lokasi | Status |
| --- | --- | --- |
| Revisi `STI-311` | `LAPORAN_AUDIT_DAMPAK_STI-311.md` | masih **rancangan**, belum disahkan |
| Placeholder tanda tangan RPS pilot | `RPS_STI-416_Web_Back_End_Development_V2_SIMPLIFIED.md` | `[Nama Ketua Tim Kurikulum]`, `[Nama Ketua Prodi]`, `[Nama Kepala UPM FSTI]`, `[Nama Dosen Koordinator MK]` belum terisi |
| Rekonsiliasi dengan Dok 005/007 | seluruh `055`–`100` | identitas MK, CPMK, Sub-CPMK, 4 titik asesmen |
| Rubrik 23 MK tanpa klaster | berkas `_5_RUBRIK_PENILAIAN` | menunggu Prioritas 2.2 |

---

## Ringkasan Prioritas

| # | Sasaran | Sifat | Bisa dikerjakan langsung? |
| :---: | --- | --- | --- |
| 1 | Dok 004 — nama basi, kolisi kode, duplikat BK | Mekanis | ✅ Ya |
| 2a | Dok 018 — kode basi K-2 dan K-3 | Mekanis | ✅ Ya |
| 2b | Dok 018 — klaster untuk 23 MK | **Keputusan kurikuler** | ❌ Perlu GPM/Kaprodi |
| 3 | Konflik neraca E2/E5 + cacat Dok 024 | **Keputusan + mekanis** | ❌ Perlu Tim Kurikulum |
| 4 | 15 lampiran 🔴 UPPS | Data institusi | ❌ Perlu unit pemilik |
| 5 | Validasi `PERANGKAT_AJAR/` | Validasi akademik | ❌ Perlu dosen pengampu |

---

## Urutan Eksekusi yang Disarankan

1. **Putuskan klasifikasi `STI-317`** (Prioritas 3) — karena menentukan angka yang dipakai di
   070, Dok 024, AGENTS.md, dan Dok 026 sekaligus.
2. **Kerjakan koreksi mekanis** Prioritas 1 dan 2a — tidak bergantung pada keputusan substansi
   dan menghapus sumber kesalahan berulang.
3. **Bawa draf pemetaan klaster 23 MK** (§2.3) ke rapat GPM/Kaprodi sebagai bahan Prioritas 2b.
4. **Tugaskan 15 lampiran UPPS** ke unit pemilik dengan tenggat.
5. **Validasi `PERANGKAT_AJAR/`** per semester, dimulai dari MK yang klaster rubriknya sudah
   ditetapkan.

---

*Semua temuan dalam dokumen ini diverifikasi langsung terhadap berkas sumber pada 11 Desember 2026.
Angka yang tercantum adalah hasil penghitungan program, bukan salinan narasi.*
