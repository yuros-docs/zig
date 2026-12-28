---
date: 2026-12-28T09:00:00+07:00
title: "Zig Getting Started"
group: "Zig"
sorts: 1
terms: "programing"
owner: Syalwa Rahmadhani
description: "Panduan awal penggunaan Zig yang mencakup instalasi, pengaturan PATH, rekomendasi tools, integrasi IDE, menjalankan program Hello World, dan langkah selanjutnya dalam mempelajari Zig."
---

## General

### Instalasi

Secara fungsional, instalasi `Zig` terdiri dari dua komponen utama:
1. File eksekusi Zig
2. Direktori lib/

Saat dijalankan, file eksekusi Zig akan mencari direktori `lib/` di dalam sistem file berdasarkan lokasi penyimpanan file, relatif terhadap posisinya sendiri:
- lib/
- lib/zig/
- ../lib/
- ../lib/zig
- (dan seterusnya)

Dengan kata lain, pengguna dapat mengekstrak file Zig ke direktori mana saja dan langsung menggunakannya tanpa perlu melakukan instalasi tambahan. Karena instalasi Zig bersifat mandiri, beberapa versi Zig juga bisa digunakan bersamaan tanpa menimbulkan masalah. Pengguna tidak perlu menggunakan aplikasi pengelola versi dari pihak ketiga yang berpotensi menambah risiko keamanan pada rantai pasokan perangkat lunak.

File-file di dalam direktori `lib/` juga bersifat dinamis. Artinya, jika ada perubahan pada file tersebut, perubahan akan langsung diterapkan secara otomatis. Fitur ini bisa dimanfaatkan untuk mencoba berbagai eksperimen atau melakukan penyesuaian. Namun, pengguna tetap perlu berhati-hati karena perubahan yang pernah dilakukan bisa menimbulkan kebingungan jika lupa bahwa instalasi Zig tersebut sudah dimodifikasi.

### Mengunduh File Executable yang Sudah Tersedia

Cara ini direkomendasikan bagi pengguna yang tidak berencana untuk berkontribusi dalam pengembangan compiler Zig. Namun, jika ingin ikut mengembangkan compiler, pengguna perlu membangunnya dari kode sumber.

Unduh file Zig yang sesuai dengan sistem operasi dan perangkat yang kamu gunakan. Setelah selesai diunduh, ekstrak file tersebut.

Jika diperlukan, pengguna bisa menambahkan Zig ke dalam variabel lingkungan `PATH`. Namun, jika ingin menghindari pengaturan yang berlaku secara global pada sistem, pengguna juga bisa menggunakan lokasi lengkap file executable Zig setiap kali menjalankan perintah Zig.


Cara ini sebenarnya tidak terlalu merepotkan, terutama jika kamu memanfaatkan fitur zig build dan fitur pencarian perintah pada terminal, seperti Ctrl + R.

### Visual Studio Code

Jika kamu menggunakan Visual Studio Code, unduh dan pasang Ekstensi Resmi Bahasa Zig untuk Visual Studio Code.

Ekstensi ini akan mengatur instalasi Zig secara otomatis dengan mengacu pada nilai minimun_zig_version yang terdapat di dalam file build.zig.zon

Setelah itu, proses instalasi selesai. Kamu bisa langsung melanjutkan ke tahap menjalankan Hello World

### Mengunduh File Executable yang Sudah Tersedia

Cara ini direkomendasikan bagi pengguna yang tidak berencana untuk berkontribusi dalam pengembangan compiler Zig. Namun, jika ingin ikut mengembangkan compiler, pengguna perlu membangunnya dari kode sumber.

Unduh file Zig yang sesuai dengan sistem operasi dan perangkat yang kamu gunakan. Setelah selesai diunduh, ekstrak file tersebut.

Jika diperlukan, pengguna bisa menambahkan Zig ke dalam variabel lingkungan PATH. Namun, jika ingin menghindari pengaturan yang berlaku secara global pada sistem, pengguna juga bisa menggunakan lokasi lengkap file executable Zig setiap kali menjalankan perintah Zig.

Cara ini sebenarnya tidak terlalu merepotkan, terutama jika kamu memanfaatkan fitur zig build dan fitur pencarian perintah pada terminal, seperti Ctrl + R.

### Versi Stabil Terbaru vs. Versi Pengembangan

Secara umum, pengguna disarankan untuk menggunakan versi stabil Zig terbaru. Versi stabil dapat lebih diandalkan sehingga pengguna bisa lebih fokus mengembangkan aplikasi tanpa terganggu oleh masalah yang mungkin muncul. Selain itu, penggunaan versi yang sama juga membantu proyek-proyek dalam ekosistem Zig supaya tetap berjalan selaras.

Namun, untuk pengguna yang ingin berkontribusi dalam pengembangan Zig, disarankan untuk menggunakan versi pengembangan. Sebagai contoh, ketika menemukan bug pada Zig, sebaiknya diperiksa terlebih dahulu apakah masalah tersebut juga masih terjadi pada versi pengembangan terbaru sebelum mengirimkan laporan bug.

Selain itu, pengguna yang mencoba fitur-fitur baru dan memberikan masukan sejak awal juga memiliki kesempatan lebih besar untuk ikut memengaruhi arah pengembangan proyek Zig.

### Instalasi Melalui Package Manager

Paket Zig yang tersedia di package manager sistem terkadang masih menggunakan versi lama, memiliki modifikasi tambahan yang tidak diperlukan atau dikompilasi dengan konfigurasi yang berbeda dari standar.

Penggunaan paket Zig dari sistem umumnya lebih ditujukan untuk membantu proses pembuatan paket perangkat lunak lainnya. Karena itu, pengguna lebih disarankan untuk mengunduh file executable yang sudah tersedia atau membangun Zig secara langsung dari kode sumber.

Sementara itu, bagi pengelola paket sistem yang ingin menyediakan Zig, tim pengembang Zig terbuka untuk membantu proses pengemasannya. Tim Zig memahami bahwa paket tersebut nantinya akan digunakan untuk membangun aplikasi lain yang membutuhkan Zig. Oleh karena itu, mereka siap membantu mengatasi kendala yang mungkin dihadapi selama proses pengemasan.


## Attribute
--

## Example

Conain of example of code

### Code Snipet 1 - Cara Mengatur PATH di Windows untuk Seluruh Sistem

Untuk mengatur `PATH` di Windows, jalankan kode berikut melalui PowerShell dengan hak akses administrator


```
[Environment] ::SetEnvironmentVariabel(
   "Path",
   [Environment] ::GetEnvironmentVariabel("Path", "Machine") + ";C:\your-path\zig-windows-x86_64-your-version",
   "Machine"
)
```

### Code Snipet 2 - Cara Mengatur PATH di Windows untuk Akun Sendiri

Pengaturan ini hanya berlaku untuk akun pengguna sendiri:


```
[Environment] ::SetEnvironmentVariabel(
   "Path",
   [Environment] ::GetEnvironmentVariabel("Path","User") + ";C:\your-path\zig-windows-x86_64-your-version",
   "User"
)
```

Setelah selesai, tutup dan buka kembali PowerShell supaya perubahan pada variabel `PATH` dapat diterapkan.

### Code Snipet 3 - Mengatur PATH di Bash

Jika folder `~/bin` belum tersedia di direktori home, tambahkan baris berikut ke dalam file `~/.bashrc`:

```
export PTH=~/bin:$PATH
```

Setelah itu, tutup terminal dan buka kembali supaya perubahan dapat diterapkan.

### Code Snipet 4 - Membuat dan Mengelola Symbolic Link

Selanjutnya, kamu bisa membuat alias di dalam direktori `~/bin`. Contohnya, gunakan perintah berikut:

```
cd ~/bin
In -s ~/Downloads/zig-0.16.0/zig zig-0.16.0
```

Cara ini juga bisa digunakan untuk mengelola beberapa versi Zig. Jika ingin mengganti versi yang sedang digunakan, jalankan perintah berikut:

```
cd ~/bin
rm -f zig
In -s ~/Downloads/zig-0.16.0/zig zig
```

Perintah tersebut akan menghapus symbolic link bernama zig yang lama. kemudian membuat link baru yang mengarah ke versi Zig yang ingin digunakan.

Jika melakukan perubahan symbolic link dengan cara ini, kamu tidak perlu menutup atau membuka ulang terminal karena perubahan bisa langsung digunakan.

### Code Snipet 5 - Menjalankan Hello World

Untuk memastikan instalasi Zig berhasil, kamu bisa mencoba membuat dan menjalankan program Zig pertama.

Buka direktori tempat kakmu menyimpan proyek, kemudian jalankan perintah berikut:

```
mkdir hello-world
cd hello-world
zig init
```


Setelah perintah dijalankan, Zig akan membuat beberapa file secara otomatis dan menampilkan informasi berikut:

```
info: created build.zig
info: created build.zig.zon
info: created src/main.zig
info: created src/root.zig
info: see `zig build --help` for a menu of options
```


Selanjutnya, jalankan perintah berikut:

```
zig build run
```


Perintah tersebut akan melakukan proses kompilasi program menjadi file executable, kemudian langsung menjalankannya. Jika berhasil, hasil yang muncul di terminal adalah:

```
All your codebase are belong to us.
Run `zig build test` to run the tests.
```

Dengan munculnya hasil tersebut, maka instalasi Zig sudah berhasil dilakukan dan siap digunakan.


## Security and Privacy

Pengguna tidak perlu menggunakan aplikasi pengelola versi pihak ketiga yang berpotensi menambah risiko keamanan pada rantai pasokan perangkat lunak.

## Technical Summary

### Rekomendasi Tools

#### Integrasi dengan IDE

Integrasi dengan IDE

Sebagian besar editor teks populer sudah mendukung fitur syntax highlighting untuk bahasa Zig. Beberapa editor bahkan sudah menyediakan fitur tersebut secara langsung, sedangkan editor lainnya masih memerlukan pemasangan plugin tambahan. 

Jika ingin mendapatkan integrasi yang lebih lengkap antara Zig dan editor yang digunakan, pengguna bisa mencoba [ZLS](https://zigtools.org/zls/)

Untuk mengetahui berbagai tools lainnya, pengguna bisa mengunjungi bagian [Tools](https://ziglang.org/intro/tools/) pada dokumentasi Zig.


#### Langkah Selanjutnya

Setelah berhasil menjalankan program pertama, ada beberapa hal yang bisa dilakukan untuk mempelajari Zig lebih lanjut:
1. Pelajari berbagai materi dan panduan lain yang tersedia di bagian intro.
2. Baca Language Reference yang sesuai dengan versi Zig yang sedang digunakan.
3. Jalankan perintah `zig std` untuk membuka dokumentasi API Standard Library. Dokumentasi ini bisa tetap dibuka sebagai referensi ketika sedang menulis kode.
4. Bergabunglah dengan salah satu komunitas Zig untuk berdiskusi dan mendapatkan bantuan jika mengalami kesulitan saat mempelajarinya.

## Spesifications

--

## Compability

| No. | Teknologi | Keterangan |
|-----|-----------|------------|
| 1 | Windows | Pengaturan PATH melalui PowerShell. |
| 2 | Bash | Pengaturan PATH melalui file `~/.bashrc` |
| 3 | Visual Studio Code | Mendukung Ekstensi Resmi Bahasa Zig. |
| 4 | ZLS | Integrasi antara Zig dan editor. |
| 5 | Package Manager | Mneyediakan paket Zig melalui sistem pengelola paket. |

## Reference

list of reference for documentation compilation, Use APA Style of citation
- Zig Tools. (n.d.). _ZLS_. https://zigtools.org/zls/
- Zig Software Foundation. (n.d.). _Tools_. https://ziglang.org/intro/tools/
- Zig Software Foundation. (n.d.). _Zig Programming Language_. https://ziglang.org/intro/
