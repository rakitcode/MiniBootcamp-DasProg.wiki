# Modul 1 - Percabangan

## Apa itu Percabangan?

Bagi yang belum pernah belajar algoritma atau flowchart, istilah "percabangan" mungkin terdengar baru. Percabangan menggambarkan alur program yang bercabang berdasarkan logika tertentu. Dalam flowchart, logika "jika... maka" digambarkan sebagai cabang, sehingga dinamakan percabangan. 

<div align="center">
    <img src="https://github.com/rakitcode/MiniBootcamp-DasProg/blob/main/images/1/percabangan.png?raw=true" alt="Analogi Percabangan" width="500">
</div>

Percabangan memungkinkan program untuk "berpikir" dan menentukan tindakan berdasarkan kondisi atau logika yang kita berikan. Dengan kata lain, percabangan adalah alur program yang bercabang untuk menjalankan instruksi tertentu sesuai kondisi yang ditetapkan.

## Control Flow

*Control Flow* adalah cara kita mengatur alur pernyataan, instruksi, dan pemanggilan fungsi dalam sebuah program. Tanpa *control flow*, program hanya akan berjalan secara berurutan dari atas ke bawah (*sequential*). Dalam bahasa C, *control flow* terbagi menjadi dua jenis: **percabangan** (*selection*) dan **perulangan** (*repetition*). Modul ini akan fokus membahas percabangan terlebih dahulu.

# Percabangan

## Macam Percabangan Bahasa C

v

1. Percabangan `if`
2. Percabangan `if/else`
3. Percabangan `if/else if`
4. Percabangan `switch/case`
5. Percabangan dengan Operator *Ternary*
6. Percabangan Bersarang (*Nested*)

---

## 1. Percabangan `if`

Percabangan `if` adalah bentuk percabangan paling sederhana karena hanya memiliki satu blok kode yang dijalankan jika kondisi bernilai benar (*TRUE*).

<div align="center">
    <img src="https://github.com/rakitcode/MiniBootcamp-DasProg/blob/main/images/1/if.png?raw=true" alt="Percabangan if" width="500">
</div>

### Sintaks:
```c
if (<Ekspresi/Kondisi>) {
    // Kode yang dieksekusi jika kondisi bernilai TRUE
}
```

### Cara Kerja:
- Program memeriksa kondisi di dalam `if`.
- Jika kondisi bernilai *TRUE* (1), kode di dalam kurung kurawal `{}` akan dieksekusi.
- Jika kondisi bernilai *FALSE* (0), kode di dalam kurung kurawal akan dilewati.

### Contoh Program:
Misalkan ada indikator bahan bakar di mobil yang menyala jika bahan bakar kurang dari 10 liter.

```c
#include <stdio.h>

int main() {
    int gasoline = 3;
    if (gasoline < 10) {
        printf("Lampu Indikator menyala!\n");
    }
    return 0;
}
```

### Output:
```
Lampu Indikator menyala!
```

---

## 2. Percabangan `if/else`

Percabangan `if/else` memiliki dua blok pilihan: satu untuk kondisi *TRUE* dan satu untuk kondisi *FALSE*.

<div align="center">
    <img src="https://github.com/rakitcode/MiniBootcamp-DasProg/blob/main/images/1/if-else.png?raw=true" alt="Percabangan if" width="500">
</div>

### Sintaks:
```c
if (<Ekspresi/Kondisi>) {
    // Kode yang dieksekusi jika kondisi bernilai TRUE
} else {
    // Kode yang dieksekusi jika kondisi bernilai FALSE
}
```

### Cara Kerja:
- Jika kondisi dalam `if` bernilai *TRUE* (1), blok `if` dieksekusi.
- Jika kondisi bernilai *FALSE* (0), blok `else` dieksekusi.

### Contoh Program:
Seorang teman akan meminta hotspot jika kuotanya kurang dari 100 MB, atau mengatakan "Kuota Masih Ada" jika kuota lebih dari 100 MB.

```c
#include <stdio.h>

int main() {
    int kuota = 200;
    if (kuota > 100) {
        printf("Kuota Masih Ada\n");
    } 
    else {
        printf("Hotspot Donk!\n");
    }
    return 0;
}
```

### Output:
```
Kuota Masih Ada
```

---

## 3. Percabangan `if/else if`

Percabangan `if/else if` memungkinkan lebih dari dua pilihan dengan beberapa kondisi.

<div align="center">
    <img src="https://github.com/rakitcode/MiniBootcamp-DasProg/blob/main/images/1/if-else-if.png?raw=true" alt="Percabangan if" width="500">
</div>

### Sintaks:
```c
if (<Ekspresi/Kondisi>) {
    // Kode yang dieksekusi jika kondisi pertama TRUE
} 
else if (<Ekspresi/Kondisi>) {
    // Kode yang dieksekusi jika kondisi kedua TRUE
} 
else {
    // Kode yang dieksekusi jika semua kondisi FALSE
}
```

### Cara Kerja:
- Program memeriksa kondisi pertama di `if`. Jika *TRUE*, blok `if` dieksekusi.
- Jika *FALSE*, program memeriksa kondisi di `else if`. Jika *TRUE*, blok `else if` dieksekusi.
- Jika semua kondisi *FALSE*, blok `else` (jika ada) akan dieksekusi.

### Contoh Program:
Klasifikasi usia seseorang berdasarkan umur (misalnya, umur = 25 tahun).

```c
#include <stdio.h>

int main() {
    int age = 25;

    if (age < 13) {
        printf("Kamu Anak-Anak\n");
    } 
    else if (age >= 13 && age < 20) {
        printf("Kamu Remaja\n");
    } 
    else if (age >= 20 && age < 65) {
        printf("Kamu sudah Dewasa\n");
    } 
    else {
        printf("Kamu Sepuh\n");
    }
    return 0;
}
```

### Output:
```
Kamu sudah Dewasa
```

---

## 4. Percabangan `switch/case`

Percabangan `switch/case` digunakan untuk memilih satu dari banyak alternatif berdasarkan nilai variabel bertipe `int` atau `char`.

### Sintaks:
```c
switch (variabel) {
    case <nilai>:
        // Kode yang dieksekusi jika variabel == nilai
        break;
    case <nilai>:
        // Kode untuk nilai lain
        break;
    default:
        // Kode jika tidak ada nilai yang cocok
}
```

### Cara Kerja:
- Program membandingkan nilai variabel dengan setiap `case`.
- Jika cocok, kode di dalam `case` dieksekusi hingga bertemu `break`.
- Jika tidak ada `case` yang cocok, blok `default` (jika ada) dieksekusi.

### Contoh Program:
Menentukan kota berdasarkan huruf awal plat nomor.

```c
#include <stdio.h>

int main() {
    char platNomor;
    printf("Masukkan huruf awal plat nomor anda: ");
    scanf("%c", &platNomor);
    switch (platNomor) {
        case 'L':
            printf("Surabaya\n");
            break;
        case 'B':
            printf("Jakarta\n");
            break;
        case 'D':
            printf("Bandung\n");
            break;
        case 'N':
            printf("Malang\n");
            break;
        default:
            printf("Karakter plat nomor tidak diketahui\n");
    }
    return 0;
}
```

### Output (misal input 'L'):
```
Surabaya
```

---

## 5. Percabangan dengan Operator *Ternary*

Operator *ternary* adalah bentuk singkat dari `if/else` dalam satu baris.

<div align="center">
    <img src="https://github.com/rakitcode/MiniBootcamp-DasProg/blob/main/images/1/ternary.png?raw=true" alt="Percabangan if" width="500">
</div>

### Sintaks:
```
(kondisi) ? (kode jika TRUE) : (kode jika FALSE)
```

### Cara Kerja:
- Jika kondisi sebelum `?` bernilai *TRUE*, bagian sebelum `:` dieksekusi.
- Jika *FALSE*, bagian setelah `:` dieksekusi.

### Contoh Program:
Menentukan apakah seseorang lulus berdasarkan nilai (misalnya, nilai >= 75).

```c
#include <stdio.h>

int main() {
    int mark;
    scanf("%d", &mark);
    printf(mark >= 75 ? "Lulus\n" : "Tidak Lulus\n");
    return 0;
}
```

### Output (misal input 80):
```
Lulus
```

---

## 6. Percabangan Bersarang (*Nested*)

Percabangan bersarang adalah percabangan di dalam percabangan lain.

### Contoh Program:
Menentukan apakah angka positif/negatif dan ganjil/genap.

```c
#include <stdio.h>

int main() {
    int angka;
    scanf("%d", &angka);
    if (angka > 0) {
        printf("Angka Positif\n");
        if (angka % 2 == 0) {
            printf("Genap.\n");
        } else {
            printf("Ganjil.\n");
        }
    } else if (angka < 0) {
        printf("Angka Negatif\n");
        if (angka % 2 == 0) {
            printf("Genap.\n");
        } else {
            printf("Ganjil.\n");
        }
    } else {
        printf("Angka NOL.\n");
    }
    return 0;
}
```

### Output (misal input 7):
```
Angka Positif
Ganjil
```

---

> ## Referensi

- “Modul 1: Percabangan”. github.com/AlproITS. 12 Oktober 2020. 19 Juli 2024. [https://github.com/AlproITS/DasarPemrograman/wiki/Modul-1:-Percabangan](https://github.com/AlproITS/DasarPemrograman/wiki/Modul-1:-Percabangan)
- “Belajar Pemrograman C #07: Mengenal 6 Macam Bentuk Blok Percabangan”. petanikode.com. 18 Mei 2019. [https://www.petanikode.com/c-percabangan/](https://www.petanikode.com/c-percabangan/)
- “Belajar Bahasa C #6 : Macam Bentuk Percabangan Bahasa C.” praktekotodidak.com. 5 Januari 2023. 20 Juli 2024. [https://praktekotodidak.com/percabangan-bahasa-c/](https://praktekotodidak.com/percabangan-bahasa-c/)
- “Decision Making in C (if , if..else, Nested if, if-else-if )”. geeksforgeeks.org. 10 Juli 2024. 20 Juli 2024. [https://www.geeksforgeeks.org/decision-making-c-cpp/](https://www.geeksforgeeks.org/decision-making-c-cpp/)