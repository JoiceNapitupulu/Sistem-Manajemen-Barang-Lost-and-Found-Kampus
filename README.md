# Sistem Manajemen Barang Hilang & Ditemukan Kampus (Lost & Found)

Sistem Manajemen Barang Hilang & Ditemukan (Lost & Found) Kampus adalah sebuah aplikasi berbasis antarmuka baris perintah (CLI/Console) yang dibangun menggunakan bahasa pemrograman Java. Aplikasi ini mengelola pendataan barang yang ditemukan di area kampus (berupa Barang Elektronik maupun Dokumen Penting) dan memungkinkan pengguna melakukan klaim atas barang tersebut secara tercatat.

Proyek ini dibangun secara ketat dengan mempraktikkan konsep Object-Oriented Programming (OOP) tingkat lanjut pada Java seperti perwujudan prinsip _Generics_, _Java Records_, serta pembentukan struktur _Nested Class_ tanpa dukungan pustaka _Lambda_ atau _Stream API_.

## Fitur Utama

- **Lapor Barang Ditemukan**: Menginput barang hilang yang ditemukan dengan membedakan kategori (Elektronik / Dokumen).
- **Lihat Gudang Penyimpanan**: Menampilkan semua daftar barang elektronik dan dokumen yang belum diklaim.
- **Klaim Barang Hilang**: Melakukan klaim (pengambilan) terhadap suatu ID Barang. Bila berhasil, barang akan terhapus otomatis dari Gudang.
- **Log Riwayat Klaim**: Mencetak semua rekaman log aktivitas klaim (ID Laporan, diserahkan dari siapa, kepada siapa).

## Teknologi yang Digunakan

- **Bahasa**: Java (Minimal JDK 14+ karena penggunaan fitur `record`)
- **Paradigma**: Object-Oriented Programming (OOP)
- **Struktur Data Dasar**: `java.util.ArrayList`
- **Utilitas Input**: `java.util.Scanner`

## Susunan Proyek

Proyek ini dipisahkan menjadi dua arsitektur Package demi mematuhi standarisasi pembagian peran (MVC pattern sederhana):

```text
src/
└── kampus/
    ├── driver/
    │   ├── Main.java               # Entry point, implementasi Scanner UI dan interaksi
    │   └── PusatLostAndFound.java  # Manager Class dan berisi Inner Class MesinPencari
    └── model/
        ├── Barang.java             # Abstract Class
        ├── BarangElektronik.java   # Subclass Barang Elektronik
        ├── DokumenPenting.java     # Subclass Dokumen Penting
        ├── GudangPenyimpanan.java  # Generic Collection System 
        └── LogKlaim.java           # Java Record untuk data rekaman history
```

## Prasyarat Instalasi

Sebelum mengeksekusi proyek ini, pastikan terpasang:
- Java Development Kit (JDK) iterasi versi 14 atau lebih baru (karena menggunakan syntax Java `record`).

## Panduan Menjalankan Program

1. Clone repositori ini atau unggah source program ke mesin lokal Anda:
   ```bash
   git clone https://github.com/username/repo-name.git
   ```
2. Arahkan *terminal* atau _Command Prompt_ Anda ke root instalasi.
3. Lakukan kompilasi seluruh file Java menjadi format byte-code (`.class`) :
   ```bash
   javac -d bin src/kampus/model/*.java src/kampus/driver/*.java
   ```
4. Jalankan titik program Main:
   ```bash
   java -cp bin kampus.driver.Main
   ```

## Contoh Penggunaan (Input & Output)

Berikut merupakan sampel simulasi saat program sukses dijalankan di panel konsol Windows/Linux.

**1. Menambahkan Laporan Barang Elektronik Ditemukan**
```text
==================================================
Sistem Manajemen Barang Hilang & Ditemukan Kampus
==================================================

Menu Utama:
1. Lapor Barang Ditemukan
2. Lihat Gudang Barang Ditemukan
3. Klaim Barang Hilang
4. Lihat Log Riwayat Klaim
5. Keluar
Pilih opsi (1-5): 1

Jenis Barang Ditemukan:
A. Elektronik
B. Dokumen
Pilih jenis (A/B): A
Masukkan ID Barang      : E01
Masukkan Nama Barang    : Laptop ROG Bekas
Masukkan Jenis Port Charger : Type-C
Berhasil menambahkan Barang Elektronik ke gudang.
```

**2. Melakukan Klaim Barang**
```text
Menu Utama:
1. Lapor Barang Ditemukan
...
Pilih opsi (1-5): 3

--- Klaim Barang Hilang ---
Masukkan ID Laporan Klaim   : LAP-001
Masukkan ID Barang          : E01
Masukkan NIM Penemu (opsional, tekan enter jika tidak tahu/isi '-'): 2011002
Masukkan NIM Pemilik Baru/Klaimer : 2011005
Klaim berhasil disetujui untuk barang: Laptop ROG Bekas
```

**3. Melihat Log Riwayat**
```text
Menu Utama:
1. Lapor Barang Ditemukan
...
Pilih opsi (1-5): 4

=== RIWAYAT LOG KLAIM ===
Klaim [LAP-001]: Barang [E01] diserahkan dari [2011002] ke [2011005]
```
