# **WORKBOOK: LEMBAR KERJA MAHASISWA (WS08)**

## **Peer Critique I & Design Revision / Decision Log**

---

### **INFORMASI UTAMA**

* **Mata Kuliah**: Konsep Sistem Informasi (KSI)
* **Kerangka Kerja**: Project-Based Learning (PBL) Level 1
* **Learning Moment**: Fase 4: Design (Minggu 6–7)
* **Sub-CPMK / SFIA**: S-03.1 (Intermediate) | SFIA CSMG L2 (Communication & Peer Assessment)
* **Keterkaitan Deliverable**: Sumber utama penyusunan Decision Log (TPL-08) dan Deliverable D2 Final (TPL-02)
* **Phase Lead**: Satria Ariya Prathama (Phase Lead 4 — Design)

---

### **RUANG KERJA TIM (WORKSPACE)**

#### **1. IDENTIFIKASI KELOMPOK & REVIEWER**

* **Nama Tim Penyaji**: Syncore Team (Temu Tempo Kopi)
* **Nama Tim Penguji (Reviewer)**: Tulip
* **Tanggal Sesi Critique I**: 04 November 2026

#### **2. MATRIKS EVALUASI SAKSI CRITIQUE I (PENGUJI SEJAWAT)**

Petunjuk untuk Tim Penguji: Berikan skor (1-5) dan catatan konstruktif berdasarkan protokol Be Kind, Be Specific, Be Helpful.

| Aspek Evaluasi | Skor (1-5) | Catatan Kritis Penilai (Be Specific & Be Helpful) |
| --- | :---: | --- |
| 1. Kejelasan Problem Framing & Boundaries | 5 | Batasan masalah jelas, fokus pada rekapitulasi CSV dan pemisahan kas prive. |
| 2. Konsistensi Arsitektur 4 Lapisan SI | 5 | Pemetaan 4 lapisan SI sudah sesuai dengan kebutuhan operasional kedai. |
| 3. Kelengkapan IPO & Error Handling | 4 | IPO sudah lengkap, perlu tambahan pengecekan batas saldo kas pada Function 2. |
| 4. Kebenaran Logika Flowchart & Pseudocode | 4 | Alur logika 3 fungsi sudah tepat dan mudah diikuti. |
| 5. Kelayakan Operasional untuk Mitra | 5 | Solusi praktis, cepat (< 5 menit), dan mudah dijalankan oleh pemilik kedai. |

#### **3. REKAPITULASI CATATAN UMPAN BALIK CRITIQUE I**

Petunjuk untuk Tim Penyaji: Catat seluruh masukan sticky notes dari tim penilai dan dosen pembimbing.

```text
[ KELOMPOK ISU CRITIQUE I ]
1. Masukan Arsitektur & Infrastruktur:
   - Sudah sesuai, tidak ada catatan tambahan.
2. Masukan Logika Flowchart & Error Handling:
   - Pada Function 2 (Pencatatan Kas & Prive), berikan notifikasi peringatan jika nominal penarikan Prive melebihi saldo kas fisik riil yang ada di laci kasir.
3. Masukan Kelayakan Operasional Mitra:
   - Sudah layak diterapkan di kedai, tidak ada catatan tambahan.
```

#### **4. MATRIKS DECISION LOG REVISI DESAIN (SINKRON DENGAN TPL-08)**

Saring umpan balik di atas menggunakan 3 Dimensi Kelayakan O'Brien (Operasional, Teknis, Ekonomi):

| ID Masukan | Catatan Umpan Balik Diterima | Status (Diterima / Ditolak) | Alasan Pertimbangan Kelayakan (O'Brien) | Rencana Tindak Lanjut Revisi |
| :---: | :--- | :---: | :--- | :--- |
| **CR-01** | Pada Function 2 (Pencatatan Kas & Prive), berikan notifikasi peringatan jika nominal penarikan Prive melebihi saldo kas fisik riil yang ada di laci kasir. | **DITOLAK** | Teknis & Operasional: Waktu penyelesaian PBL sudah mepet sehingga penambahan validasi baru berisiko menghambat jadwal pengerjaan tetapi kami terima sebagai insight dalam proyek selanjutnya. | Mempertahankan desain Function 2 saat ini tanpa fitur notifikasi peringatan saldo kas. |

---

### **CHECKLIST REFLEKSI & PENGESAHAN WS08**

* [x] Seluruh masukan Critique I telah tercatat dengan rapi.
* [x] Keputusan DITERIMA/DITOLAK didasarkan pada analisis kelayakan terukur.
* [x] Berkas TPL-08 (Decision Log) telah diperbarui berdasarkan hasil WS08.
* [x] Diagram flowchart dan pseudocode pada D2 (TPL-02) telah direvisi.
* [x] Tim penilai memberikan rating profesional pada TPL-09 (Meeting & Assessment Log).

Tanggal Pengesahan: 05 November 2026
Tanda Tangan Phase Lead 4 (Design): [Lihat Tanda Tangan Digital](../../assets/tanda_tangan/tanda_tangan_satria.jpg)
Tanda Tangan Dosen Pembimbing / Coach: Imam Azhari, S.Si., M.Cs.
