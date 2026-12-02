# 🍜 Warung Biru — Sistem Informasi Pencatatan & Pengelolaan Finansial

Rancang bangun sistem informasi untuk membantu pemilik **Warung Biru** mencatat transaksi penjualan (Cash & QRIS), mencatat pengeluaran, dan melihat laporan keuangan serta keuntungan sederhana tanpa menghitung ulang secara manual.

> Repository ini berisi dokumentasi desain perangkat lunak (**Software Design Document / SDD Tugas 4**) beserta diagram dan wireframe pendukungnya. Dokumen ini merupakan kelanjutan dari **SRS v1.1** dan menjadi acuan bagi tim UI/UX serta tim backend/data bila proyek dilanjutkan ke tahap implementasi.

![Status](https://img.shields.io/badge/status-design%20phase-blue)
![Dokumen](https://img.shields.io/badge/dokumen-SDD%20Tugas%204-informational)
![Normalisasi](https://img.shields.io/badge/database-3NF-green)

---

## 📌 Latar Belakang Masalah

Hasil wawancara pada SRS menunjukkan masalah operasional berikut:

- Transaksi terlambat dicatat saat warung ramai.
- Rekap pembayaran **Cash** dan **QRIS** belum selalu digabung.
- Sebagian pengeluaran kecil terlewat dicatat.
- Pemilik kesulitan mengetahui keuntungan tanpa menghitung ulang.

Setiap keputusan desain dalam SDD ini berpangkal pada masalah-masalah tersebut.

---

## ✨ Fitur Utama

| Fitur | Keterangan |
|-------|------------|
| Pencatatan transaksi | Kasir memilih menu dan kuantitas; sistem menghitung subtotal dan total otomatis |
| Pembayaran Cash / QRIS | Cash: hitung kembalian. QRIS: hanya mencatat metode, verifikasi dana dilakukan pemilik di luar sistem |
| Kelola menu | Tambah, ubah, hapus, dan atur status ketersediaan menu |
| Catat pengeluaran | Pemilik mencatat pengeluaran berdasarkan kategori |
| Laporan keuangan | Laporan harian/mingguan/bulanan, rekap Cash & QRIS, serta keuntungan sederhana |
| Dashboard ringkasan | Tampilan ringkas kondisi keuangan warung |
| Riwayat | Riwayat transaksi dan pengeluaran |
| Struk (opsional) | Menampilkan atau mencetak struk transaksi |

**Keuntungan sederhana** = pendapatan penjualan tercatat − pengeluaran tercatat pada rentang tanggal yang sama.

### Di luar lingkup rilis ini (*Won't this release*)

- Integrasi/verifikasi QRIS langsung
- Stok otomatis
- Manajemen supplier
- Multi-cabang
- Hak akses karyawan yang kompleks

---

## 👥 Aktor & Hak Akses

| Aktor | Peran |
|-------|-------|
| **Pemilik / Admin Warung** | Akses penuh: kelola menu, pengeluaran, laporan, riwayat; dapat merangkap Kasir |
| **Kasir** | Membuat dan mengonfirmasi transaksi, membatalkan draf, mencetak struk |
| **Pelanggan** | Aktor eksternal; tidak berinteraksi langsung dengan sistem (dilayani Kasir) |

> Versi awal tidak menyertakan fitur login karena tidak ada dalam SRS. Pembedaan peran ditetapkan pada tingkat aplikasi (lihat ADR-08).

---

## 🏗️ Arsitektur

Sistem memakai pola **Boundary–Control–Entity (BCE)** berlapis, dibagi menjadi **12 modul** dan tidak terikat framework atau vendor tertentu.

| Lapisan | Komponen |
|---------|----------|
| **Boundary** (Presentation) | `FormKasirUI`, `FormMenuUI`, `FormPengeluaranUI`, `LaporanUI` |
| **Control** (Business Logic) | `TransaksiController`, `MenuController`, `PengeluaranController`, `LaporanController` |
| **Entity** (Domain) | `Transaksi`, `DetailTransaksi`, `Menu`, `KategoriMenu`, `Pengeluaran`, `KategoriPengeluaran`, `LaporanKeuangan` |
| **Repository** (Persistence) | `TransaksiRepository`, `MenuRepository`, `KategoriMenuRepository`, `PengeluaranRepository`, `KategoriPengeluaranRepository` |

### Deployment konseptual

```
[ Browser (HP 360×800 / Desktop 1366×768) ]
                  │ HTTPS
                  ▼
        [ Server Aplikasi ]  ── validasi & perhitungan dilakukan di server
                  │ akun aplikasi (hak minimum)
                  ▼
     [ Server Basis Data Relasional ] ──► [ Media Cadangan (backup manual) ]
```

---

## 🗄️ Model Data (ERD — 3NF, 6 Tabel)

| Tabel | Keterangan |
|-------|------------|
| `kategori_menu` | Master kategori menu |
| `menu` | Daftar menu, harga, dan status ketersediaan |
| `transaksi` | Header transaksi (kode unik, waktu, metode pembayaran) |
| `detail_transaksi` | Item transaksi dengan **snapshot** nama dan harga menu |
| `kategori_pengeluaran` | Master kategori pengeluaran |
| `pengeluaran` | Data pengeluaran (tanggal, nominal, keterangan opsional) |

**Relasi utama**

- `kategori_menu` 1 : 0..N `menu`
- `transaksi` 1 : 1..N `detail_transaksi`
- `menu` 0..1 : 0..N `detail_transaksi` (`id_menu` boleh `NULL` jika menu dihapus)
- `kategori_pengeluaran` 1 : 0..N `pengeluaran`

**Keputusan desain data**

- Nilai turunan (subtotal, total, kembalian, keuntungan) **tidak disimpan**, tetapi dihitung oleh kelas domain.
- Nama dan harga menu disalin sebagai *snapshot* ke `detail_transaksi`, sehingga perubahan menu tidak mengubah transaksi lama (BR-07).
- Uang diterima pada pembayaran Cash hanya menjadi input sementara untuk menghitung kembalian.
- Data pemasukan tidak dibuat sebagai tabel tersendiri karena merupakan hasil agregasi transaksi.
- Transaksi disimpan secara **atomik** (dengan *rollback* bila gagal).

---

## 📏 Aturan Bisnis Utama

| Kode | Aturan |
|------|--------|
| BR-01 | Subtotal = harga × kuantitas |
| BR-02 | Total transaksi = jumlah seluruh subtotal |
| BR-03 | Keuntungan = pendapatan − pengeluaran pada rentang tanggal yang sama |
| BR-04 | Tepat satu metode pembayaran per transaksi (Cash atau QRIS) |
| BR-05 | Kuantitas ≥ 1 dan nominal pengeluaran > 0 |
| BR-06 | Hanya menu berstatus tersedia yang dapat dipilih |
| BR-07 | Nama dan harga menu disimpan sebagai snapshot pada detail transaksi |
| BR-08 | QRIS hanya dicatat; verifikasi dana dilakukan pemilik di luar sistem |

---

## 🖥️ Antarmuka (Wireframe)

| ID | Layar | Pengguna |
|----|-------|----------|
| UI-01 | Dashboard Ringkasan | Pemilik |
| UI-02 | Kasir: Transaksi Baru | Kasir, Pemilik |
| UI-03 | Kelola Menu | Pemilik |
| UI-04 | Catat Pengeluaran | Pemilik |
| UI-05 | Laporan Keuangan dan Riwayat | Pemilik |

Antarmuka dirancang **responsif** untuk viewport **360×800** (ponsel) dan **1366×768** (desktop).

---

## 🔄 Sequence Diagram

| ID | Skenario | Use Case |
|----|----------|----------|
| SD-01 | Mencatat Transaksi Penjualan | UC-01 |
| SD-02 | Memesan Makanan dan Minuman | UC-02 |
| SD-03 | Mencatat Pengeluaran | UC-03 |
| SD-04 | Melihat Laporan Keuangan | UC-04 |
| SD-05 | Proses Kelola Menu | PR-01 (FR-02) |

---

## 📚 Isi Dokumen SDD

| Bab | Topik |
|-----|-------|
| I | Dasar dan ruang lingkup desain |
| II | Ikhtisar arsitektur konseptual dan katalog use case |
| III | Sequence diagram dan skenario interaksi |
| IV | ERD dan model data (3NF) |
| V | Kamus data dan *integrity constraints* |
| VI | Diagram kelas domain dan kontrak operasi (*Design by Contract*) |
| VII | Modularisasi, component view, dan deployment konseptual |
| VIII | RBAC, skenario ancaman/penyalahgunaan, dan atribut kualitas |
| IX | Navigasi dan wireframe antarmuka |
| X | Architecture Decision Records (ADR) |
| XI | RTM terintegrasi, temuan design review, log revisi, kontribusi anggota |

---

## 📁 Struktur Repository

> Sesuaikan dengan isi repository Anda.

```
warung-biru/
├── docs/
│   ├── SDD_TUGAS_4_C_9.pdf      # Dokumen SDD lengkap
│   └── SRS_v1.1.pdf             # Dokumen SRS (baseline)
├── diagrams/                    # Sequence, ERD, class, component, deployment
├── wireframes/                  # Mockup layar UI-01 s.d. UI-05
└── README.md
```

---

## 🧑‍💻 Tim Pengembang

**Kelompok C-9 — Program Studi Informatika, Fakultas Teknik, Universitas Jenderal Soedirman (2026)**

| Nama | NIM | Peran |
|------|-----|-------|
| M. Syifa Hakiki | H1D025107 | Project Manager |
| Dilan Felix Hapsoro | H1D025109 | Front-End Developer |
| Wildan Zahir | H1D025115 | UI/UX Designer |
| Syarif Hidayat | H1D025120 | Data Analis & Back-End Developer |

---

## 📝 Riwayat Versi

| Versi | Tanggal | Perubahan |
|-------|---------|-----------|
| SDD Tugas 3 / v1.0 | — | Bab I–VI: interaksi, data, dan kelas domain |
| SDD Tugas 4 | 28-11-2026 | Menambahkan Bab VII–XI: modularisasi, RBAC, antarmuka, ADR, dan RTM terintegrasi |

---

## ⚠️ Catatan

- Proyek ini masih pada **tahap desain**; belum ada kode implementasi.
- Pemilihan framework, produk DBMS, dan lokasi hosting sengaja tidak ditetapkan dalam SDD.
- SRS tidak menetapkan target performa numerik, sehingga SDD tidak menetapkan angka performa.
- Backup dilakukan manual oleh pemilik dengan frekuensi yang ditentukan pemilik (ADR-10).

---

## 📄 Lisensi

Dibuat untuk keperluan akademik. Tambahkan lisensi sesuai kebutuhan (mis. MIT) jika repository akan dipublikasikan.
