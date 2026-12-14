# **LEMBAR KERJA MAHASISWA: WS09**
## **PROTOTYPE DEVELOPMENT PLAN & MODULE DECOMPOSITION**

* **Mata Kuliah**: Konsep Sistem Informasi (KSI)  
* **Kerangka Kerja**: Project-Based Learning (PBL) Level 1 — Fase 5 (Build)  
* **Fase Learning Spine**: **Fase 5 — Build: Simple CLI Prototype**  
* **Peran Phase Lead**: **Muhammad Dhiyauddin Nur (Phase Lead 5 — Build)**  
* **Keterkaitan Artefak**: Rencana Pengembangan untuk **Deliverable D3 (Tested Prototype - TPL-03)**  

---

### **1. IDENTITAS KELOMPOK & DOKUMEN RUJUKAN**
* **Nama Kelompok / Kelas**: Syncore Team / Kelas A
* **Objek UMKM Mitra**: Temu Tempo Kopi
* **Phase Lead 5 (Build)**: Muhammad Dhiyauddin Nur (NIM: 2600016008)
* **Dokumen Rujukan D2**: Deliverable D2 (System & Solution Design) tanggal: 05 November 2026

---

### **2. TABEL DEKOMPOSISI MODUL & PEMBAGIAN OWNERSHIP FITUR**

Petunjuk: Pecah spesifikasi D2 (*IPO & Flowchart*) menjadi 3–5 modul program CLI terisolasi dan alokasikan penanggung jawab (*PIC*) individu secara adil.

| Kode Modul | Nama Modul Program CLI | Deskripsi Fungsi & Fitur Utama | Penanggung Jawab (PIC Individu) | Target Estimasi Waktu (Jam) |
| :---: | :--- | :--- | :--- | :---: |
| **MOD-01** | **Main Menu & Navigation (`main.py`)** | Menampilkan menu utama CLI, mengatur navigasi antar fungsi, dan menutup program. | Muhammad Dhiyyaudin Nur-2600016008 | 12 Jam |
| **MOD-02** | **Rekap Penjualan CSV (`rekap_penjualan.py`)** | Membaca data `.csv` kasir, menghitung total omzet, laba kotor, rekap kategori, dan metode bayar. | Satria Ariya Prathama-2600016023/ NIM] | 10 Jam |
| **MOD-03** | **Kas & Pos Prive (`cashflow_prive.py`)** | Input pengeluaran operasional dan prive secara terpisah, lalu menghitung laba bersih dan sisa kas. | Ananta Rizqi Fadhlurrohman-2600016011 | 10 Jam |
| **MOD-04** | **Dasbor Evaluasi (`dashboard_evaluasi.py`)** | Menampilkan ringkasan metrik, urutan menu terlaris dan kurang laku, serta grafik sederhana di terminal. | M Rasikh Zakki Aufa-2600016028 | 8 Jam |
| **MOD-05** | **Pengelola Data & Utilitas (`data_manager.py`)** | Simpan dan muat data rekap ke file lokal serta format angka rupiah untuk tampilan konsol. | Alfin Farrel Gennaro-2600016046 | 12 Jam |

---

### **3. JADWAL SPRINT & MILESTONE PENGERJAAN**

| Tahapan Sprint | Target Deliverable / Fitur | Tanggal Target Selesai | Kriteria Selesai (*Definition of Done*) |
| :--- | :--- | :---: | :--- |
| **Sprint 1 (M9)** | Kerangka Menu & Pembacaan File CSV | 21/12/2026 | Menu CLI berjalan dan file `.csv` kasir terbaca tanpa eror. |
| **Sprint 2 (M10)** | Fungsi Rekap Penjualan & Kas Prive | 21/12/2026 | Perhitungan omzet, laba bersih, dan sisa kas berjalan akurat. |
| **Sprint 3 (M11)** | Fungsi Dasbor Evaluasi & Penanganan Eror | 28/12/2026 | Dasbor tampil rapi di terminal dan program tidak crash saat input salah. |
| **Sprint 4 (M12)** | Integrasi Penuh, Pengujian & Validasi Mitra | 28/12/2026 | Semua modul terhubung di `main.py`, lulus uji coba, dan disetujui mitra. |

---

### **4. LEMBAR PENGESAHAN WS09**

| Peran | Nama Mahasiswa | NIM | Tanda Tangan | Tanggal |
| :--- | :--- | :---: | :---: | :---: |
| **Phase Lead 5 (Build)** | Muhammad Dhiyauddin Nur | 2600016008 | [Lihat Tanda Tangan](../assets/tanda_tangan/tanda_tangan_yaud.jpg) | 08/11/2026 |
| **Anggota Tim 1** | Ananta Rizqi Fadhlurrohman | 2600016011 | [Lihat Tanda Tangan](../assets/tanda_tangan/tanda_tangan_ananta.jpg) | 08/11/2026 |
| **Anggota Tim 2** | Muhammad Rasikh Zakki Aufa | 2600016028 | [Lihat Tanda Tangan](../assets/tanda_tangan/tanda_tangan_zakki.jpg) | 08/11/2026 |
| **Anggota Tim 3** | Satria Ariya Prathama | 2600016023 | [Lihat Tanda Tangan](../assets/tanda_tangan/tanda_tangan_satria.jpg) | 08/11/2026 |
| **Anggota Tim 4** | Alfin Farrel Gennaro | 2600016046 | [Lihat Tanda Tangan](../assets/tanda_tangan/tanda_tangan_alfin.jpg) | 08/11/2026 |

* **Dosen Pengampu / Coach**: Imam Azhari, S.Si., M.Cs. | **Status Checkpoint WS09**: [x] Disetujui  [  ] Revisi Minor
