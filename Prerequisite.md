# Prerequisite: Prepare Environtment

Sebelum kita memulai petualangan coding dengan bahasa C, kita perlu menyiapkan environtment yang bisa menunjang kita dalam melakukan eksplorasi Bahasa C. Di halaman ini, kita akan membahas cara menginstal semua yang dibutuhkan. Baik pengguna **Windows, macOS, maupun Linux**.

---

## Langkah 1: Instalasi Visual Studio Code

Teks editor adalah tempat kita akan menulis kode. VS Code sangat populer karena ringan, gratis, dan punya banyak ekstensi yang membantu. Langkah ini berlaku untuk semua sistem operasi.

1.  **Unduh VS Code**: Buka situs resminya di [https://code.visualstudio.com/](https://code.visualstudio.com/) dan unduh installer yang sesuai untuk sistem operasi Kita (Windows, macOS, atau Linux).
2.  **Jalankan Installer**: Buka file yang sudah diunduh dan ikuti petunjuk instalasi.
    *   **Untuk Pengguna Windows**: Saat instalasi, **pastikan Kita mencentang semua opsi di bagian "Other"**, terutama `Add to PATH`. Ini sangat penting!
3.  **Instal Ekstensi C/C++**: Buka VS Code, pergi ke menu **Extensions** (ikon balok di samping). Cari dan instal ekstensi **"C/C++"** dari Microsoft. Ini akan memberikan fitur seperti *syntax highlighting* dan *IntelliSense*.

---

## Langkah 2: Instalasi C/C++ Compiler

Compiler adalah program yang akan menerjemahkan kode C yang kita tulis menjadi program yang bisa dijalankan oleh komputer. Kita akan menggunakan MinGW.

### Opsi 1:
1. **Unduh MinGW**: Lakukan instalasi compiler MinGW, download melalui [sourceforge.net/projects/mingw/](https://sourceforge.net/projects/mingw/).
2. Sama seperti VSCode, jalankan program installer tersebut. Setelah itu, installer akan mulai menginstall. 
3. Klik Install dan Continue.
4. Setelah MinGW terinstalasi, pilih Mark for Installation di checkbox mingw32-base dan mingw32-gcc-g++.
5. Setelah itu, pilih Installation lalu Apply Changes.
6. Setelah MinGW terinstalasi, masukkan path folder biner MinGW (`C:/Windows/MinGW/bin` kalau default) ke dalam Environment `variables -> System variables -> Path`.
7. Klik OK pada semua panel terkait environment variables. Setelah itu, jalankan `gcc --version` untuk memastikan bahwa gcc telah terinstalasi dengan baik dan benar.
8. Sekarang, kalian bisa jalankan `gcc nama_file.c -o nama_program` untuk mengompilasi program C kalian.

### Opsi 2 (menggunakan MSYS2):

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
    * Klik **"New"**, lalu **paste** path yang tadi Kita copy (`C:\msys64\ucrt64\bin`).
    * Klik "OK" di semua windows untuk menyimpan.

---

### Untuk Pengguna macOS

macOS sudah dilengkapi dengan toolchain bernama **Xcode Command Line Tools**, yang di dalamnya terdapat compiler **Clang** (sepenuhnya kompatibel dengan GCC untuk keperluan kita).

1.  **Buka Terminal**: Kita bisa menemukannya di `Applications/Utilities/Terminal.app` atau cari lewat Spotlight.
2.  **Jalankan Perintah Instalasi**: Ketik perintah berikut di terminal dan tekan Enter.
    ```bash
    xcode-select --install
    ```
3.  Sebuah window akan muncul meminta Kita untuk menginstal tools. Klik **"Install"** dan setujui lisensinya. Proses ini akan mengunduh dan menginstal semua yang dibutuhkan.

---

### Untuk Pengguna Linux

Di Linux, kita akan menginstal paket `build-essential` (Debian/Ubuntu) atau "Development Tools" (Fedora/CentOS) yang berisi GCC dan perangkat development lainnya.

1.  **Buka Terminal**.
2.  **Jalankan perintah sesuai distribusi Linux Kita**:
    *   **Untuk Debian/Ubuntu/Mint**:
        ```bash
        sudo apt update && sudo apt install build-essential
        ```
    *   **Untuk Fedora/CentOS/RHEL**:
        ```bash
        sudo dnf groupinstall "Development Tools"
        ```
    *   **Untuk Arch Linux**:
        ```bash
        sudo pacman -S base-devel
        ```

---

## Langkah 3: Verifikasi Instalasi

Untuk memastikan semuanya siap, mari kita periksa versi compiler.

1.  **Tutup semua terminal** yang sedang terbuka (jika ada). Buka terminal baru (Command Prompt/PowerShell di Windows, atau Terminal di macOS/Linux).
2.  Ketik perintah berikut untuk mengecek versi compiler:
    ```bash
    gcc --version
    ```
    Jika Kita pengguna macOS, Kita juga bisa menggunakan `clang --version`. Jika instalasi berhasil, akan muncul informasi versi compiler.

---
[[Home]] <--- **Navigasi** ---> [[Modul 0: Pengenalan Bahasa C]]