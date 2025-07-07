# Prerequisite: Persiapan Lingkungan Development (Windows)

Sebelum kita memulai petualangan coding dengan bahasa C, kita perlu menyiapkan "arena"-nya terlebih dahulu. Di halaman ini, kita akan menginstal semua yang dibutuhkan di sistem operasi **Windows**.

---

### Langkah 1: Instalasi Teks Editor (Visual Studio Code)

Teks editor adalah tempat kita akan menulis kode. VS Code sangat populer karena ringan, gratis, dan punya banyak ekstensi yang membantu.

1.  **Unduh VS Code**: Buka situs resminya di [https://code.visualstudio.com/](https://code.visualstudio.com/) dan unduh installer untuk Windows.
2.  **Jalankan Installer**: Buka file yang sudah diunduh. Saat instalasi, **pastikan Anda mencentang semua opsi di bagian "Other"**, terutama:
    * `Add "Open with Code" action to Windows Explorer file context menu`
    * `Add "Open with Code" action to Windows Explorer directory context menu`
    * `Register Code as an editor for supported file types`
    * `Add to PATH (requires shell restart)` ← **INI SANGAT PENTING!**
3.  **Selesaikan Instalasi**: Klik "Next" hingga proses selesai.

### Langkah 2: Instalasi C/C++ Compiler (MinGW-w64)

Compiler adalah program yang akan menerjemahkan kode C yang kita tulis menjadi program yang bisa dijalankan oleh komputer. Kita akan menggunakan MinGW.

1.  **Unduh MSYS2**: Cara termudah menginstal MinGW adalah melalui MSYS2. Buka [https://www.msys2.org/](https://www.msys2.org/) dan unduh installer-nya.
2.  **Instal MSYS2**: Jalankan installer dan ikuti petunjuknya. Biarkan lokasi instalasi default di `C:\msys64`.
3.  **Buka Terminal MSYS2**: Setelah instalasi selesai, jalankan "MSYS2 MSYS" dari Start Menu.
4.  **Update Paket**: Ketik perintah berikut di terminal MSYS2, lalu tekan Enter. Tunggu hingga proses selesai.
    ```bash
    pacman -Syu
    ```
    Jika terminal meminta untuk ditutup, tutup saja, lalu buka lagi dan jalankan perintah yang sama sekali lagi untuk memastikan semua sudah ter-update.
5.  **Instal MinGW Compiler**: Sekarang, instal toolchain compiler GCC (yang berisi compiler untuk C) dengan perintah berikut:
    ```bash
    pacman -S --needed base-devel mingw-w64-ucrt-x86_64-toolchain
    ```
    Tekan Enter untuk memilih semua paket default.
6.  **Tambahkan MinGW ke PATH Windows**: Ini adalah langkah krusial agar compiler bisa diakses dari mana saja.
    * Buka File Explorer, pergi ke `C:\msys64\ucrt64\bin`. **Copy** path ini.
    * Tekan tombol Windows, ketik `env`, dan pilih **"Edit the system environment variables"**.
    * Di jendela yang muncul, klik **"Environment Variables..."**.
    * Di bagian "System variables", cari dan klik dua kali variabel `Path`.
    * Klik **"New"**, lalu **paste** path yang tadi Anda copy (`C:\msys64\ucrt64\bin`).
    * Klik "OK" di semua jendela untuk menyimpan.

### Langkah 3: Verifikasi Instalasi

Untuk memastikan semuanya siap, mari kita periksa.

1.  **Tutup semua terminal** yang sedang terbuka. Buka **Command Prompt** atau **PowerShell** yang baru.
2.  Ketik perintah berikut untuk mengecek versi compiler C (GCC):
    ```bash
    gcc --version
    ```
    Jika instalasi berhasil, akan muncul informasi versi GCC, seperti `gcc.exe (Rev2, Built by MSYS2 project) 14.1.0`.
3.  Buka VS Code, pergi ke menu **Extensions** (ikon balok di samping). Cari dan instal ekstensi **"C/C++"** dari Microsoft.

### Langkah 4: Membuat Program "Hello World"

Mari kita pastikan semuanya bekerja dengan membuat program pertama.

1.  Buat folder baru di mana saja, misal `C:\BelajarC`.
2.  Buka VS Code, lalu klik **File > Open Folder...** dan buka folder `C:\BelajarC` tadi.
3.  Buat file baru dengan nama `main.c`.
4.  Ketik atau salin kode berikut ke dalam `main.c`:
    ```c
    #include <stdio.h>

    int main() {
        printf("Hello, World! Setup berhasil!\n");
        return 0;
    }
    ```
5.  Buka terminal di dalam VS Code (**Terminal > New Terminal**).
6.  **Compile kode tersebut** dengan mengetik perintah berikut di terminal:
    ```bash
    gcc main.c -o main.exe
    ```
7.  Jika tidak ada error, sebuah file baru bernama `main.exe` akan muncul. **Jalankan program** itu dengan mengetik:
    ```bash
    .\main.exe
    ```
8.  Jika di layar muncul tulisan `Hello, World! Setup berhasil!`, maka **SELAMAT!** Lingkungan Anda sudah siap 100% untuk coding bahasa C.

---
[[Home]] <--- **Navigasi** ---> [[Modul 0: Pengenalan Bahasa C]]