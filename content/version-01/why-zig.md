---
date: 2026-12-28T09:00:00+07:00
title: "Mengapa Memilih Zig Jika Sudah Ada C++, D, dan Rust?"
group: "Zig"
sorts: 5
terms: "programing"
owner: Syalwa Rahmadhani
description: "Pembahasan mengenai keunggulan Zig dibandingkan C++, D, dan Rust, meliputi alur kontrol, alokasi memori, dukungan tanpa pustaka standar, portabilitas pustaka, sistem build, manajer paket, kesederhanaan, dan perangkat pengembangan."
---

## General

### Mengapa Memilih Zig Jika Sudah Ada C++, D, dan Rust?

#### Tidak Ada Alur Kontrol Tersembunyi

Jika kode Zig tidak menunjukkan bahwa program sedang berpindah untuk memanggil suatu fungsi, berarti pemanggil fungsi tersebut memang tidak terjadi. Dengan demikian, kita dapat memastikan bahwa kode berikut hanya memanggil `foo()` kemudian `bar()`. Jaminan ini tetap berlaku tanpa harus mengetahui tipe data apa pun yang digunakan"

```
var a = b + c.d;
foo();
bar();
```

Contoh alur kontrol tersembunyi:
- D memiliki fungsi `@property`, yaitu metode yang dipanggil menggunakan sintaks seperti mengakses suatu field. Oleh karena itu, pada contoh di atas, `c.d` sebenarnya dapat memanggil sebuah fungsi.
- C++, D, dan Rust mendukung _operator overloading_, sehingga operator `+` dapat menjalankan suatu fungsi.
- C++, D, dan Go memiliki mekanisme pengecualian `throw/cacth` (terkadang disebut juga `panic/recover`). Artinya, pemanggilan `foo()` dapat menghasilkan pengecualian yang menyebabkan `bar()` tidak dijalankan. (Tentu saja, dalam Zig sekalipun, `foo()` dapat mengalami _deadlock_ sehingga `bar()` tidak dapat dijalankan. Namun, kondisi seperti ini dapat terjadi pada bahasa pemrograman apa pun yang bersifat Turing-complete.)

Keputusan desain ini bertujuan untuk meningkatkan keterbacaan kode.

#### Tidak Ada Alokasi Memori Tersembunyi

Zig menerapkan pendekatan yang tidak mencampuri pengelolaan alokasi memori pada _heap_. Tidak ada kata kunci `new` maupun fitur bahasa lainnya yang secara otomatis menggunakan pengalokasi heap, misalnya operator penggabungan string[1]. Seluruh pengelolaan heap diserahkan kepada kode pustaka dan aplikasi, bukan ditangani langsung oleh bahasa pemrograman.

Contoh alokasi memori tersembunyi:
- Fitur `defer` pada Go mengalokasikan memori ke dalam stack lokal suatu fungsi. Selain membuat mekanisme alur kontrol menjadi kurang intuitif, penggunaan `defer` di dalam perulangan juga dapat menyebabkan kegagalan akibat kehabisan memori.
- Coroutine pada C++ mengalokasikan memori heap untuk menjalankan sebuah coroutine.
- Dalam Go, pemanggilan fungsi dapat memicu alokasi memori heap karena goroutine menggunakan stack berukuran kecil yang akan diperbesar ketika kedalaman tumpukan pemanggil fungsi mencapai batas tertentu.
- API pustaka standar utama Rust akan mengalami _panic_ ketika kehabisan memori. Sementara itu, API alternatif yang menerima parameter pengalokasi justru dianggap sebagai fitur tambahan yang kurang diperhatikan (lihat rust-lang/rust#29802)
- Hampir semua bahasa pemrograman yang menggunakan _garbage collection_ memiliki alokasi memori tersembunyi di berbagai bagian kode karena proses pembersihan memorinya ditangani secara otomatis oleh _garbage collector_..

Masalah utama dari alokasi memori tersembunyi adalah terbatasnya kemampuan suatu potongan code untuk digunakan kembali. Hal ini secara tidak perlu mengurangi jumlah lingkungan yang sesuai untuk menerapkan kode tersebut. Sederhananya, terdapat kondisi tertentu yang mengharuskan alur kontrol dan pemanggilan fungsi tidak menimbulkan efek samping berupa alokasi memori. Oleh karena itu, suatu bahasa pemrograman hanya dapat memenuhi kebutuhan tersebut apabila mampu memberikan jaminan nyata.

Dalam Zig, terdapat fitur pustaka standar yang menyediakan dan mendukung penggunaan pengalokasi heap. Namun, fitur tersebut bersifat opsional dan tidak menjadi bagian bawah dari bahasa itu sendiri. Jika kita tidak pernah menginisialisasi pengalokasi heap, kita dapat yakin bahwa pemrograman tidak akan melakukan alokasi memori pada heap.

Setiap fitur pustaka standar yang membutuhkan alokasi memori heap menerima parameter `Allocator` untuk menjalankan proses tersebut. Dengan demikian, pustaka standar Zig mendukung target _freestanding_. Sebagai contoh, `std.ArrayList` dan `std.AutoHashMap` tetap dapat digunakan dalam pemrograman _bare metal_.

Penggunaan pengalokasi khusus juga membuat pengelolaan memori secara manual menjadi lebih mudah. Zig menyediakan _debug allocator_ yang menjaga keamanan memori ketika terjadi penggunaan memori setelah dibebaskan maupun pembebasan memori lebih dari satu kali. Pengalokasi ini juga dapat mendeteksi kebocoran memori secara otomatis dan menampilkan _stack trace_ sebagai informasi pendukung. Selain itu, terdapat _arena allocator_ yang memungkinkan sejumlah alokasi memori digabungkan menjadi satu kelompok sehingga seluruhnya dapat dibebaskan secara bersamaan tanpa harus mengelola setiap alokasi secara terpisah. Pengalokasi khusus lainnya juga dapat dimanfaatkan untuk meningkatkan kinerja atau mengoptimalkan penggunaan memori sesuai kebutuhan aplikasi.

[1]: Sebenarnya, terdapat operator penggabungan string (yang secara umum merupakan operator penggabungan array). Namun, operator tersebut hanya dapat digunakan pada waktu kompilasi, sehingga tidak menyebabkan alokasi memori heap saat program dijalankan.

#### Dukungan Bawaan untuk Tanpa Pustaka Standar

Seperti yang telah dijelaskan sebelumnya, pustaka standar Zig sepenuhnya bersifat opsional. Setiap API dalam pustaka standar hanya akan dikompilasi ke dalam program apabila digunakan. Zig memberikan dukungan yang sama baiknya untuk program yang ditautkan dengan `libc` maupun yang tidak menggunakannya. Hal ini menjadikan Zig cocok untuk pengembangan _bare metal_ dan aplikasi berkinerja tinggi.

Zig menawarkan keunggulan dari kedua pendekatan tersebut. Sebagai contoh, program WebAssembly yang dibuat menggunakan Zig tetap dapat memanfaatkan fitur-fitur umum dari pustaka standar sekaligus menghasilkan ukuran besar biner yang paling kecil dibandingkan bahasa pemrograman lain yang juga mendukung kompilasi ke WebAssembly.


#### Bahasa yang Portabel untuk Pustaka

Salah satu tujuan utama dalam pemrograman adalah penggunaan kembali kode  (_code reuse_). Namun dalam praktiknya, sering kali harus membuat ulang sesuatu yang sebenarnya sudah pernah dibuat. Hal tersebut kadang memang memiliki alasan yang dapat dibenarkan.
- Jika suatu aplikasi memiliki kebutuhan waktu nyata (_real-time requirements_), maka pustaka apa pun yang menggunakan _garbage collection_ atau perilaku lain yang tidak deterministik tidak dapat dijadikan sebagai dependensi.
- Jika suatu bahasa pemrograman memungkinkan kesalahan untuk diabaikan dengan mudah, sehingga sulit memastikan bahwa sebuah pustaka mampu menangani dan meneruskan kesalahan dengan benar, programmer mungkin akan memilih untuk mengabaikan pustaka tersebut dan membuat ulang implementasinya sendiri. Dengan begitu, programmer dapat memastikan bahwa seluruh kesalahan yang relevan telah ditangani dengan tepat. Zig dirancang supaya cara paling mudah bagi programmer jsutru adalah menangani kesalahan dengan benar. Oleh karena itu, kita dapat memiliki keyakinan yang cukup bahwa sebuah pustaka mampu meneruskan kesalahan sebagaimana mestinya.
- Saat ini, secara praktis, C masih menjadi bahasa pemrograman yang paling serbaguna dan portabel. Bahasa apa pun yang tidak memiliki kemampuan untuk berinteraksi dengan kode C berisiko menjadi kurang dikenal. Zig berupaya menjadi bahasa portabel baru untuk menyesuaikan diri dengan C ABI pada fungsi eksternal, sekaligus menghadirkan keamanan dan desain bahasa yang dapat mencegah kesalahan umum dalam implementasinya


#### Manajer Paket dan Sistem Build untuk Proyek yang Sudah Ada

Zig merupakan sebuah perangkat pengembangan (_toolchain_) yang tidak hanya berfungsi sebagai bahasa pemrograman. Zig dilengkapi dengan sistem build dan manajer paket yang juga bermanfaat untuk proyek C/C++ konvensional.

Pengembang tidak hanya dapat menulis kode Zig sebagai pengganti kode C atau C++, namun juga dapat menggunakan Zig untuk menggantikan autotools, cmake, make, scons, ninja, dan perangkat sejenisnya. Selain itu, Zig menyediakan manajer paket untuk mengelola dependensi native. Sistem build ini tetap sesuai digunakan meskipun seluruh kode dalam suatu proyek ditulis menggunakan C atau C++. Sebagai contoh, dengan memindahkan ffmpeg ke sistem build Zig, ffmpeg dapat dikompilasi pada sistem apa pun yang didukung dan ditujukan untuk sistem lain yang didukung, hanya dengan menggunakan unduhan Zig berukuran 50 MiB. Bagi proyek sumber terbuka, kemudahan proses build dari kode sumber, termasuk kompilasi silang, dapat menjadi faktor penentu dalam memperoleh atau kehilangan kontributor yang berharga.

Manajer paket sistem seperti aot-get, pacman, homebrew, dan lainnya memiliki peran penting dalam memberikan kemudahan bagi pengguna akhir. Namun, perangkat tersebut belum tentu mampu memenuhi seluruh kebutuhan pengembang. Manajer paket khusus bahasa pemrograman dapat menjadi pembeda antara proyek yang tidak memiliki kontributor dan proyek yang memiliki banyak kontributor. Dalam proyek sumber terbuka, kesulitan untuk sekedar membangun atau menjalankan proyek menjadi hambatan besar bagi calon kontributor. Pada proyek C/C++, keeradaan dependensi bahkan dapat menjadi kendala serius, terutama di Windows yang tidak memiliki manajer paket bawaan. Bahkan ketika hanya membangun Zig itu sendiri, sebagian besar calon kontributor mengalami kesulitan dalam menangani dependensi LLVM. Zig menawarkan cara supaya proyek dapat menggunakan pustaka native secara langsung tanpa bergantung pada manajer paket sistem milik pengguna untuk menyediakan versi yang tepat. Pendekatan ini juga memberikan jaminan praktis bahwa proyek dapat berhasil dibangun sejak percobaan pertama, terlepas dari sistem yang digunakan maupun platform yang menjadi target.

**Bahasa pemrograman lain memang memiliki manajer paket, namun tidak mampu menghilangkan ketergantungan terhadap paket sistem yang merepotkan seperti yang dilakukan Zig**

Zig dapat menggantikan sistem build suatu proyek dengan bahasa yang lebih mudah digunakan melalui API deklaratif untuk membangun proyek. Sistem ini juga menyediakan pengelolaan paket sehingga memungkinkan proyek menggunakan pustaka C lainnya sebagai dependensi. Kemampuan untuk menggunakan dependensi tersebut membuka peluang bagi pengembangan abstraksi tingkat tinggi dan mendorong semakin banyaknya kode tingkat tinggi yang dapat digunakan kembali.


##### Kesederhanaan

C++, Rust, dan D memiliki banyak fitur, sehingga terkadang fitur-fitur tersebut justru mengalihkan perhatian dari tujuan utama aplikasi yang sedang dikembangkan. Akibatnya, programmer sering kali lebih sibuk memahami dan memperbaiki pemahamannya terhadap bahasa pemrograman daripada mencari serta memperbaiki kesalahan pada aplikasi itu sendiri.

Zig tidak memiliki makro (_macros_), namun tetap cukup kuat untuk menuliskan program yang kompleks secara jelas tanpa pengulangan kode yang tidak diperlukan. Bahkan Rust memiliki makro dengan perlakuan khusus, seperti `format!`, yang implementasinya terdapat langsung dalam kompiler. Sementara itu, di Zig, fungsi yang setara justru diimplementasikan melalui pustaka standar tanpa memerlukan kode khusus di dalam kompiler.


## Attribute

#### Perangkat Pengembangan

Zig dapat diunduh melalui bagian unduhan. Zig menyediakan arsip biner untuk Linux, Windows, dan macOS. Berikut beberapa fitur yang diperoleh dari salah satu arsip:
- Dapat dipasang hanya dengan mengunduh dan mengekstrak satu arsip tanpa memerlukan konfigurasi sistem tambahan.
- Dikompilasi secara statis sehingga tidak memiliki dependensi saat program dijalankan.
- Mendukung penggunaan LLVM untuk menghasilkan build rilis yang telah dioptimalkan, sekaligus menggunakan _backend_ khusus milik Zig untuk mempercepat proses kompilasi.
- Juga menyediakan _backend_ untuk menghasilkan kode C
- Mendukung kompilasi silang secara langsung (_out-of-the-box cross-compilation_) ke sebagian besar platform utama.
- Menyertakan kode sumber libc yang akan dikompilasi secara dinamis ketika dibutuhkan untuk setiap platform yang didukung.
- Dilengkapi dengan sistem build yang mendukung proses bersamaan (_concurrency_) dan penyimpanan hasil kompilasi sementara (_caching_).
- Dapat mengompilasi kode C dan C++ dengan dukungan libc.
- Menyediakan kompatibilitas langsung dengan antarmuka baris perintah GCC/Clang melalui `zig cc`.
- Menyediakan kompiler sumber daya Windows (_Windows resource compiler_).

## Example

###  code snipet 1 - Alur Kontrol yang Eksplisit

Zig tidak menggunakan operator yang dapat menjalankan fungsi tersembunyi melalui operator overloading. Setiap pemanggilan fungsi dituliskan secara eksplisit sehingga alur eksekusi program lebih mudah dipahami.

```
const std = @import("std");

fn foo() void {
    std.debug.print("Function foo called\n", .{});
}

fn bar() void {
    std.debug.print("Function bar called\n", .{});
}

pub fn main() void {
    const a: i32 = 10;
    const b: i32 = 20;

    const result = a + b;

    std.debug.print("Result: {}\n", .{result});

    foo();
    bar();
}
```

Pada contoh tersebut, pemanggilan foo() dan bar() terlihat secara langsung. Operator + juga digunakan untuk operasi penjumlahan tanpa menjalankan fungsi tersembunyi melalui operator overloading.

###  code snipet 2 - Alokasi Memori Secara Eksplisit

Zig tidak melakukan alokasi memori heap secara otomatis. Pengembang harus menentukan allocator yang digunakan ketika membutuhkan alokasi memori dinamis.

```
const std = @import("std");

pub fn main() !void {
    var arena = std.heap.ArenaAllocator.init(
        std.heap.page_allocator,
    );
    defer arena.deinit();

    const allocator = arena.allocator();

    const message = try allocator.alloc(u8, 12);
    defer allocator.free(message);

    @memcpy(message, "Hello Zig!");

    std.debug.print("{s}\n", .{message[0..10]});
}
```

Pada contoh tersebut, ArenaAllocator digunakan untuk menyediakan alokasi memori. Penggunaan allocator dinyatakan secara eksplisit melalui parameter allocator, sehingga pengelolaan memori tidak dilakukan secara tersembunyi oleh bahasa.

###  code snipet 3 - Menggunakan Debug Allocator

Zig menyediakan debug allocator untuk membantu mendeteksi kesalahan pengelolaan memori, seperti kebocoran memori (memory leak) dan pembebasan memori lebih dari satu kali.

```
const std = @import("std");

pub fn main() !void {
    var debug_allocator: std.heap.DebugAllocator(.{}) = .init;
    defer {
        const status = debug_allocator.deinit();

        if (status == .leak) {
            std.debug.print(
                "Memory leak detected!\n",
                .{},
            );
        }
    }

    const allocator = debug_allocator.allocator();

    const memory = try allocator.alloc(u8, 100);
    defer allocator.free(memory);

    @memset(memory, 0);

    std.debug.print(
        "Memory allocated and released successfully.\n",
        .{},
    );
}
```

Contoh ini memperlihatkan penggunaan allocator khusus untuk membantu pemeriksaan keamanan memori. Ketika allocator dihentikan, Zig dapat memberikan informasi apabila ditemukan kebocoran memori.

###  code snipet 4 - Program Tanpa Pustaka Standar

Zig mendukung pembuatan program yang tidak menggunakan pustaka standar (standard library). Pendekatan ini memungkinkan pengembangan program untuk lingkungan freestanding dan bare metal.

```
const builtin = @import("builtin");

export fn add(a: i32, b: i32) i32 {
    return a + b;
}

export fn main() void {
    _ = add(10, 20);
}

comptime {
    if (builtin.target.os.tag == .freestanding) {
        @export(&add, .{
            .name = "add",
        });
    }
}
```

Program tersebut menggunakan fitur bahasa Zig tanpa mengimpor std. Dengan demikian, kode dapat dikembangkan tanpa ketergantungan langsung terhadap pustaka standar Zig.

###  code snipet 5 - Interoperabilitas dengan Bahasa C

Zig mendukung interoperabilitas dengan bahasa C melalui C ABI. Fitur ini memungkinkan pengembang menggunakan fungsi dari pustaka C maupun mengintegrasikan kode Zig ke dalam proyek yang sudah ada.

File: main.zig

```
const std = @import("std");

extern "c" fn puts(
    str: [*:0]const u8,
) c_int;

pub fn main() void {
    _ = puts("Hello from Zig using C library!");
}
```

Perintah kompilasi:

```
zig build-exe main.zig -lc
```

Pada contoh tersebut, fungsi puts() dari pustaka C dipanggil secara langsung menggunakan deklarasi extern "c". Opsi -lc digunakan untuk menautkan program dengan libc.

## Security and Privacy

Informasi mengenai keamanan dan pengelolaan memori pada Zig dijelaskan melalui pendekatan alokasi memori yang eksplisit, penggunaan pengalokasi khusus, serta kemampuan mendeteksi kesalahan pengelolaan memori.

Zig menyediakan _debug allocator_ yang dapat mendeteksi penggunaan memori setelah dibebaskan, pembebasan memori lebih dari satu kali, dan kebocoran memori secara otomatis. Selain itu, _stack trace_ ditampilkan sebagai informasi pendukung untuk membantu proses pemeriksaan kesalahan.


## Technical Summary

Zig memiliki beberapa karakteristik teknis utama, yaitu:
- Tidak memiliki alur kontrol tersembunyi.
- Tidak melakukan alokasi memori heap secara otomatis.
- Mendukung penggunaan pengalokasi heap melalui parameter `Allocator`.
- Menyediakan pustaka standar yang bersifat opsional.
- Mendukung target _freestanding_ dan pemrograman _bare metal_.
- Mendukung penggunaan `libc` maupun program tanpa `libc`.
- Mendukung interoperabilitas dengan C ABI.
- Menyediakan sistem build dan manajer paket.
- Mendukung kompilasi silang.
- Menggunakan LLVM dan _backend_ khusus Zig.
- Mendukung kompilasi kode C dan C++.

## Spesifications

--

## Compability

| Teknologi | Kompatibilitas atau Dukungan Zig |
|---|---|
| C | Mendukung interoperabilitas melalui C ABI dan kompilasi kode C. |
| C++ | Dapat digunakan untuk mengompilasi kode C++ dan menggantikan sistem build proyek C/C++. |
| libc | Mendukung program yang ditautkan dengan `libc` maupun program tanpa `libc`. |
| LLVM | Mendukung penggunaan LLVM untuk menghasilkan build rilis yang dioptimalkan. |
| WebAssembly | Mendukung kompilasi program WebAssembly. |
| Linux | Menyediakan arsip biner dan mendukung kompilasi silang. |
| Windows | Menyediakan arsip biner, kompilasi kode C/C++, dan kompiler sumber daya Windows. |
| macOS | Menyediakan arsip biner dan mendukung kompilasi silang. |


## Reference

Zig Software Foundation. (n.d.). _Zig Programming Language_. https://ziglang.org/intro/
