---
date: 2026-12-28T09:00:00+07:00
title: "Dokumentasi Ziglings"
group: "Ziglings"
sorts: 8
terms: "programing"
owner: Syalwa Rahmadhani
description: "Dokumentasi mengenai Ziglings sebagai sarana pembelajaran bahasa pemrograman Zig melalui latihan memperbaiki program yang mengalami kerusakan."
---

## General

Ziglings merupakan proyek yang berisi serangkaian program kecil yang mengalami kerusakan. Dengan memperbaiki program-program tersebut, pengguna dapat belajar cara membaca dan menulis kode Zig.

Proyek ini pertama kali dimulai oleh Dave Gauer dan terinspirasi langsung dari proyek rustlings. Inspirasi tidak langsung berasal dari Ruby Koans serta seri buku Little LISPer/Little Schemer.

### Sasaran Pengguna

Materi ini mungkin akan sulit dipahami jika pengguna belum pernah belajar pemrograman sebelumnya. Namun, tidak diperlukan pengalaman pemrograman khusus. Pengguna juga tidak diharapkan memiliki pengalaman sebelumnya dalam pemrograman sistem (systems programming) atau bahasa tingkat sistem seperti C.

Setiap latihan berdiri sendiri dan dilengkapi dengan penjelasannya. Pengguna juga dianjurkan untuk melihat sumber pembelajaran bahasa Zig berikut untuk mendapatkan informasi lebih lanjut:

- Pembelajaran Zig
- Dokumentasi Zig
- Zig secara Mendalam (Seri Video)

Selain itu, komunitas Zig sangat ramah dan suka membantu.

### Memulai

Terdapat dua versi Ziglings yang dapat dipilih:

- **Opsi 1: Stabil.** Versi ini bekerja dengan rilis Zig terbaru (`0.17.1`). Opsi ini direkomendasikan bagi pemula.
- **Opsi 2: Pengembangan.** Versi ini bekerja dengan versi pengembangan Zig terbaru. Latihan dan perbaikan baru pertama kali tersedia pada versi ini.

#### Opsi 1: Stabil

Langkah 1: Unduh rilis Zig terbaru dari halaman unduhan dan instal.

Langkah 2: Periksa versi Zig:

```
text
zig version
0.17.1
```

Langkah 3: Undung Ziglings untuk rilis Zig tersebut:

```
git clone --branch v0.17.0 https://codeberg.org/ziglings/exercises.git ziglings
cd ziglings
```

Git mungkin menampilkan pesan mengenai detached HEAD. Hal ini normal dan dapat diabaikan.

#### Opsi 2: Pengembangan

Langkah 1: Unduh versi pengembangan Zig dari halaman unduhan dan instal. Versi pengembangan tersedia pada bagian "master". Terkadang, versi terbaru belum tersedia di halaman unduhan. Jika demikian, versi tersebut dapat ditemukan di direktori build.

Langkah 2: Periksa versi Zig:

```
zig version
0.18.0-dev.xxxx+xxxxxxxxx
```

Langkah 3: Unduh Ziglings dari cabang `main`:

```
git clone https://codeberg.org/ziglings/exercises.git ziglings
cd ziglings
```

#### Menjalankan Ziglings

Untuk kedua opsi, jalankan Ziglings menggunakan `zig build`. Kemudian, ikuti petunjuk yang diberikan.

Catatan: Keluaran dari Ziglings merupakan keluaran asli dari kompiler Zig tanpa perubahan. Salah satu tujuan Ziglings adalah membiasakan pengguna membaca keluaran tersebut.

#### Tips

Jalankan `zig build --watch` di terminal kedua. Dengan demikian, Zig akan secara otomatis memeriksa apakah latihan berhasil diselesaikan setiap kali pengguna menyimpan perubahan.

#### Catatan Mengenai Versi

Zig mengalami perubahan dengan sangat cepat. Oleh karena itu, cabang `main` Ziglings selalu mengikuti versi pengembangan Zig terbaru. Cabang `main` Ziglings membutuhan Zig versi `0.18.0-dev`. Nomor build harus sama atau lebih tinggi daripada nomor yang tercantum pada Opsi 2 Langkah 2.

Untuk setiap rilis stabil Zig, Ziglings memiliki sebuah tag. Tag merupakan versi Ziglings yang tetap. Tag tidak mendapatkan latihan atau perbaikan kesalahan baru. Latihan dan perbaikan kesalahan baru hanya ditambahkan ke cabang `main` Ziglings.

Kemungkinan besar, pengguna akan mengunduh versi build yang lebih tinggi daripada versi minumum yang diperlukan.

Setelah pengguna memiliki versi kompiler Zig yang kompatibel dengan Ziglings, keduanya akan terus bekerja sama. Namun, jika salah satunya diperbarui, pengguna mungkin juga perlu memperbarui yang lainnya.

#### Penggunaan Lanjutan

Pengguna dapat menjalankan satu latihan tertentu saja:

```
zig build -Dn=19
```

Atau menjalankan semua latihan mulai dari latihan tertentu:

```
zig build -Ds=27
```

Pengguna juga dapat membiarkan Ziglings memilihkan latihan:

```
zig build -Drandom
```

Atau melewati sistem build sepenuhnya dan berinteraksi langsung dengan kompiler:

```
zig run exercises/001_hello.zig
```

Untuk melihat daftar seluruh opsi yang tersedia, jalankan:

```
zig build -h
```

Untuk mengatur ulang progres supaya semua latihan yang telah diselesaikan dijalankan kembali:

```
zig build -Dreset
```

## Attribute

### Materi yang Dibahas

Tujuan utama Ziglings adalah membahas konsep inti bahasa Zig.

Akan lebih baik jika pustaka standar juga dibahas. Namun, hal ini saat ini cukup sulit karena pustaka standar berkembang bahkan lebih cepat daripada bahasa intinya. Tidak hanya cakupan pustaka standar yang berubah dengan sangat cepat, beberapa latihan bahkan mungkin tidak relevan sepenuhnya.

Meskipun demikian, terdapat beberapa fitur pustaka standar yang kemungkinan besar akan tetap digunakan atau sangat penting untuk dipahami sehingga layak mendapatkan upaya tambahan supaya tetap diperbarui.

Hal yang cukup menonjol dari Ziglings adalah tidak banyaknya latihan manipulasi string. Hal ini karena Zig sendiri sebagian besar menghindari penggunaan string.

### Bahasa Inti Zig

- [x] Hello World
- [x] Mengimpor pustaka standar
- [x] Penugasan
- [x] Array
- [x] String
- [x] If
- [x] While
- [x] For
- [x] Fungsi
- [x] Kesalahan (error/try/ctach/if-else/err)
- [x] Defer (dan errdefer
- [x] Switch
- [x] Unreachable
- [x] Enum
- [x] Struct
- [x] Pointer
- [x] Optional
- [x] Metode Struct
- [x] Slice
- [x] Pointer dengan banyak elemen
- [x] Union
- [x] Tipe Numerik (integer, float)
- [x] Blok dan Perulangan Berlabel
- [x] Perulangan Inline
- [x] Comptime
- [x] Terminasi Sentinel
- [x] Identifer yang diberi tanda kutip `@" "`
- [x] Struct/Tuple/Daftar Anonim
- [x] I/O Asinkron
- [x] Antarmuka
- [x] Manipulasi Bit
- [x] Bekerja dengan C
- [ ] Tipe Opaque (anyopaque)
- [x] Threading
- [x] Switch Berlabel
- [x] Operasi Vektor (SIMD)

### Pustaka Standar Zig
- [x] Pemformatan String
- [x] Pengujian
- [x] Tokenisasi
- [x] Penanganan File

## Example

###  code snipet 1 - Memeriksa Versi Zig yang Digunakan

```
zig version
0.17.1
```

###  code snipet 2 - Mengunduh Ziglings Untuk Rilis Zig Stabil

```
git clone --branch v0.17.0 https://codeberg.org/ziglings/exercises.git ziglings
cd ziglings
```

Setelah proses selesai, direktori `ziglings` akan terbentuk dan terminal berpindah ke direktori tersebut.

###  code snipet 3 - Mengunduh Ziglings Dari Cabang Pengembang

```
git clone https://codeberg.org/ziglings/exercises.git ziglings
cd ziglings
```

Setelah proses selesai, direktori `ziglings` akan terbentuk dan terminal berpindah ke direktori tersebut.

###  code snipet 4 - Menjalankan Ziglings Menggunakan Sistem Build

```
zig build
```

###  code snipet 5 - Menjalankan Ziglings Dengan Fitur Watch

```
zig build --watch
```

## Security and Privacy
-

## Technical Summary

Ziglings merupakan sarana pembelajaran bahasa pemrograman Zig melalui latihan memperbaiki program yang mengalami kerusakan.

Penggunaan Ziglings melibatkan kompiler Zig dan sistem build. Pengguna dapat menjalankan latihan menggunakan perintah `zig build`, menjalankan latihan tertentu, memilih latihan secara acak, serta berinteraksi langsung dengan kompiler menggunakan `zig run`.

Ziglings memiliki dua versi, yaitu versi stabil dan versi pengembangan. Cabang `main` mengikuti versi pengembangan Zig terbaru, sedangkan setiap rilis stabil memiliki tag tersendiri.

Materi mencakup konsep inti bahasa Zig dan beberapa fitur pustaka standar, seperti pemformatan string, pengujian, tokenisasi, dan penanganan file.

## Spesifications

### Versi Zig

| Jenis Versi | Versi Zig | Keterangan |
|-------------|-----------|------------|
| Stabil | 0.17.1 | Direkomendasikan bagi pemula |
| Pengembangan | 0.18.0-dev.xxxx+xxxxxxxxx | Menggunakan versi pengembangan terbaru |
| Cabang main | 0.18.0-dev | Mengikuti versi pengembangan Zig terbaru |

### Perintah Ziglings

| Perintah | Fungsi |
|---|---|
| `zig version` | Memeriksa versi Zig |
| `zig build` | Menjalankan Ziglings |
| `zig build --watch` | Memeriksa latihan secara otomatis setiap kali perubahan disimpan |
| `zig build -Dn=19` | Menjalankan satu latihan tertentu |
| `zig build -Ds=27` | Menjalankan semua latihan mulai dari latihan tertentu |
| `zig build -Drandom` | Memilih latihan secara acak |
| `zig run exercises/001_hello.zig` | Menjalankan file latihan secara langsung menggunakan kompiler |
| `zig build -h` | Melihat daftar seluruh opsi yang tersedia |
| `zig build -Dreset` | Mengatur ulang progres latihan |

## Compability

### Kompabilitas Versi Zig dan Ziglings

| Versi Ziglings | Versi Zig yang Dibutuhkan | Keterangan |
|---|---|---|
| Stabil | Zig `0.17.1` | Bekerja dengan rilis Zig terbaru |
| Pengembangan | Zig `0.18.0-dev` | Bekerja dengan versi pengembangan Zig terbaru |
| Cabang `main` | Zig `0.18.0-dev` | Nomor build harus sama atau lebih tinggi daripada nomor minimum yang diperlukan |

### Kompabilitas dengan Teknologi Lain

| Teknologi | Keterangan |
|---|---|
| Zig Compiler | Digunakan untuk menjalankan dan memeriksa latihan Ziglings |
| Git | Digunakan untuk mengunduh repositori Ziglings |
| Terminal | Digunakan untuk menjalankan perintah Ziglings |
| Sistem Build Zig | Digunakan untuk menjalankan latihan dan mengatur progres |
| Standard Library Zig | Beberapa fiturnya dibahas dalam latihan Ziglings |

## Reference

Gauer, D. (n.d.). _Ziglings_. Codeberg. https://codeberg.org/ziglings/exercises
