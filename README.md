# 🎮 Katalog Game — Aplikasi Mobile (UTS Mobile Programming)

Aplikasi **Katalog Informasi Game** berbasis **Flutter** yang dibuat untuk memenuhi tugas Ujian Tengah Semester (UTS) mata kuliah Mobile Programming. Aplikasi ini menyajikan informasi seputar game populer dan terbaru, navigasi kategori, *Minimum System Requirements*, galeri *screenshots*, serta fitur pencarian dan filter interaktif.

---

## 👤 Identitas Mahasiswa

| Informasi | Keterangan |
| :--- | :--- |
| **Nama** | [Toni Abiyu Daffa] |
| **NIM** | [240605110163] |
| **Kelas** | [E] |
| **Mata Kuliah** | Mobile Programming (UTS) |

---

## ✨ Fitur Utama

### 1. Beranda (*Home Screen*)
- **Header & Pencarian:** Menampilkan sapaan selamat datang, tombol avatar, *search bar* interaktif, serta tombol pencarian suara.
- **Navigasi Kategori:** Pilihan kategori game lengkap dengan ikon dan warna khas (`Menembak`, `Balap`, `Strategi`, `Sport`, `RPG`).
- **Game Populer:** *Slider* horizontal berisi kartu game populer dengan latar gambar sampul dan efek gradien.
- **Game Terbaru:** Daftar rilis game terbaru yang diurutkan secara otomatis berdasarkan tanggal rilis.

### 2. Daftar Game & Filter (*List Screen*)
- **Filter Kategori:** Menggunakan `ChoiceChips` untuk menyaring game berdasarkan kategori secara cepat.
- **Pencarian *Real-time*:** Memungkinkan pencarian berdasarkan judul game atau genre langsung dari *search bar*.
- **Tampilan Daftar:** Menggunakan widget kustom `GameTile` yang dilengkapi tombol pintas *"Baca Info"*.

### 3. Detail Game (*Detail Screen*)
- **Header Fleksibel:** Menggunakan `SliverAppBar` dengan gambar sampul besar yang responsif saat digulir.
- **Informasi Singkat:** Menampilkan genre, tanggal rilis (format Indonesia), developer, dan rating game.
- **Spesifikasi Minimum:** Tabel *Minimum System Requirements* (OS, Processor, Memory, Graphics, dan Storage).
- **Galeri Cuplikan Layar:** Galeri *screenshots* game yang dapat digeser secara horizontal.
- **Tentang Game:** Deskripsi lengkap game dengan fitur teks yang dapat diperluas atau diringkas (*lanjut / tutup*).

---

## 📁 Struktur Proyek

```text
uts_project/
├── assets/
│   └── images/                # 39 aset gambar sampul & screenshots game
├── lib/
│   ├── data/
│   │   └── dummy_data.dart    # Data mock JSON & fungsi helper (filter/sort)
│   ├── models/
│   │   └── game_model.dart    # Model data Game & SystemRequirements (fromJson/toJson)
│   ├── screens/
│   │   ├── home_screen.dart   # Halaman Beranda
│   │   ├── list_screen.dart   # Halaman Daftar Game & Filter
│   │   └── detail_screen.dart # Halaman Detail Game & Spesifikasi
│   ├── theme/
│   │   └── app_colors.dart    # Palet warna & tema kategori
│   ├── widgets/
│   │   ├── game_cover.dart      # Widget gambar sampul game dengan fallback
│   │   ├── game_screenshot.dart # Widget cuplikan layar game
│   │   └── game_tile.dart       # Widget item daftar game
│   └── main.dart              # Entry point aplikasi & ThemeData
├── test/
│   └── widget_test.dart       # Pengujian widget (GameCatalogApp smoke test)
├── pubspec.yaml               # Konfigurasi dependensi & aset
└── README.md                  # Dokumentasi proyek
