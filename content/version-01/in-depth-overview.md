---
date: 2026-12-28T09:00:00+07:00
title: "Tinjauan Mendalam"
group: "Zig"
sorts: 2
terms: "programing"
owner: Syalwa Rahmadhani
description: "Pembahasan mendalam mengenai fitur dan keunggulan bahasa pemrograman Zig, meliputi sintaks sederhana, perdforma dan keamanan, tipe data opsional, manajemen memori manual, penanganan kesalahan, stack trace, fungsi generik, evaluasi kode saat kompilasi, integrasi dengan bahasa C, kompilasi silang, dukungan libc, serta build dan manajemen paket."
---

## General
Zig dirancang dengan sintaks yang sederhana sehingga pengembang dapat lebih berfokus pada proses menemukan dan memperbaiki kesalahan dalam aplikasi, tanpa harus mengalami kesulitan bahasa pemrograman itu sendiri.

Seluruh sintaks dalam bahasa pemrograman Zig didefinisikan dengan jelas melalui berkas PEG Grammar yang terdiri dari 580 baris. Hal ini menunjukkan bahwa aturan penulisan kode Zig disusun dengan terstruktur dan mudah ditelusuri.

Zig tidak mempunyai alur kendali tersembunyi (hidden control flow), alokasi memori otomatis yang tidak terlihat, preprocessor, maupun macro. Setiap proses yang dijalankan dalam kode dapat diketahui secara langsung melalui penulisan fungsi dan kata kunci bahasa pemrograman.

Melalui pendekatan tersebut, Zig mengutamakan kemudahan pemeliharaan dan keterbacaan kode. Seluruh alur kendali program hanya diatur melalui kata kunci khusus dalam bahasa pemrograman dan pemanggilan fungsi yang dituliskan secara eksplisit.

## Attribute

### Gambaran Umum

#### Keunggulan Fitur

##### Bahasa Pemrograman yang Sederhana dan Ringkas

Sebagai contoh, pada kode berikut:

```
var a = b + c.d;
foo();
bar();
```

Kode tersebut hanya menjalankan pemanggil fungsi `foo()` dan `bar()` secara berurutan. Hal ini dapat dipastikan tanpa harus mengetahui tipe data dari setiap variabel yang digunakan.

Beberapa contoh mekanisme tersembunyi yang terdapat pada bahasa pemrograman lain, antara lain:
- **D:** Memiliki fitur `@property`, yaitu fungsi yang dapat dipanggil melalui sintaks seperti akses atribut atau properti. Akibatnya, penulisan `c.d` bisa saja menajalankan sebuah fungsi tanpa terlihat langsung.
- **C++, D, dan Rust:** Mendukung operator overloading, yaitu penggunaan operator untuk menjalankan fungsi tertentu. Dengan demikian. operator `+` tidak selalu sekedar melakukan operasi penjumlahan.
- **C++, D, dan Go:** Memiliki mekanisme penanganan pengecualian melalui `throw/cacth`. Mekanisme ini memungkinkan fungsi `foo()` menghasilkan pengecualian sehingga fungsi `bar()` tidak dapat dijalankan.

Melalui pendekatan tersebut, Zig mengutamakan kemudahan pemeliharaan dan keterbacaan kode. Seluruh alur kendali program hanya diatur melalui kata kunci khusus dalam bahasa pemrograman dan pemanggilan fungsi yang dituliskan secara eksplisit. Dengan begitu, pengembang dapat memahami jalannya program dengan lebih mudah serta mengurangi kemungkinan adanya proses tersembunyi yang sulit dilacak.


##### Performa dan Keamanan: Keduanya Dapat Diperoleh Sekaligus

Zig menyediakan empat kode kompolasi (build modes), yaitu `debug`, `safe`, `fast`, dan `small`. Keempat kode tersebut dapat dikombinasikan sesuai kebutuhan, bahkan pengaturannya dapat diterapkan dengan lebih spesifik hingga pada bagian tertentu dalam kode.

|Parameter | Debug | Safe | Fast | Small |
|---------|-------|------|------|-------|
|Optimasi untuk meningkatkan kecepatan, namun dapat mempersulit proses debugging dan memperlama kompilasi | Tidak aktif | Aktif | Aktif | Aktif |
|Pemeriksaan keamanan saat program berjalan (runtime safety checks), yang dapat mengurangi kecepatan dan ukuran program, namun mencegah perilaku tidak terdefinisi | Aktif | Aktif | Tidak aktif | Tidak aktif |

Salah satu bentuk pemeriksaan keamanan dalam Zig adalah pendeteksian integer overflow, yaitu kondisi ketika hasil operasi bilangan melebihi batas kapasitas tipe data yang digunakan.

**1. Pemeriksaan Integer Overflow Saat Kompilasi**

Berikut contoh kode yang mengalami integer overflow pada saat proses kompilasi:

```
test "integer overflow at compile time" {
   const x: u8 = 255;
   _ = x + 1;
}
```

Pada contoh tersebut, variabel `x` menggunakan data `u8` yang memiliki nilai maksimum 255. Ketika nilai tersebut ditambah 1, hasilnya menjadi 256 sehingga melampaui batas kapasitas tipe data. Zig akan mendeteksi kesalahan tersebut dan menghentikan proses kompilasi.

**2. Pemeriksaan Integer Overflow Saat Program Berjalan**

Selain pada tahap kompilasi, Zig juga dapat mendeteksi integer overflow ketika program sedang dijalankan, khususnya dalam mode yang mengaktifkan pemeriksaan keamanan.

```
test "integer overflow at runtime" {
   var x: u8 = 255;
   x += 1;
}
```

Dalam kode tersebut, variabel `x` memiliki nilai awal 255. Ketika ditambahkan 1, terjadi integer overflow. Zig akan mendeteksi kondisi tersebut dan menghasilkan panic sehingga program dihentikan. Pesan kesalahan juga menampilkan informasi lokasi terjadinya masalah melalui stack trace.

Fitur stack trace pada Zig dapat digunakan di berbagi jenis target sistem, termasuk lingkungan freestanding, yaitu lingkungan yang berjalan tanpa bergantung pada sistem operasi.

**3. Pengaturan Keamanan untuk Meningkatkan Performa**

Zig memungkinkan pengembang menggunakan mode kompilasi yang mengutamakan keamanan, kemudian menonaktifkan pemeriksaan keamanan secara efektif pada bagian program yang membutuhkan performa lebih tinggi.

Sebagai contoh, kode sebelumnya dapat dimodifikasi dengan menonaktifkan pemeriksaan keamanan saat program berjalan:

```
test "actually undefined behavior" {
   @setRuntimeSafety(false);
   var x: u8 = 255;
   x += 1; // _XXX undefined behavior!_
}
```

Pada contoh tersebut, `@setRuntimeSafety(false)` berfungsi untuk menonaktifkan pemeriksaan keamanan saat program berjalan pada bagian kode yang bersangkutan. Akibatnya, operasi yang sebelumnya terdeteksi sebagai kesalahan dapat berlangsung tanpa pemeriksaan tersebut dan berpotensi menghasilkan perilaku yang tidak terdefinisi (_undefined behavior_)

Melalui pendekatan ini, Zig memanfaatkan konsep _illegal behavior_ sebagai salah satu cara untuk mencegah kesalahan program sekaligus meningkatkan performa. Pengembang dapat menentukan bagian mana yang membutuhkan perlindungan keamanan dan bagian mana yang lebih mengutamakan kecepatan eksekusi.

Dalam hal performa, Zig juga menawarkan sejumlah keunggulan yang membuatkan mampu menghasilkan program dengan kecepatan eksekusi yang tinggi, bahkan diklaim dapat melampaui bahasa pemrograman C dalam kondisi tertentu. Beberapa faktor pendukung keunggulan tersebut:
- **Kompilasi dalam satu unit:** Seluruh kode Zig berada dalam satu unit kompilasi sehingga proses optimasi dapat dilakukan dengan menyeluruh terhadap kode tersebut.
- **Pengelola perilaku yang tidak diperbolehkan:** Zig menerapkan aturan _illegal behavior_ secara tegas. Sebagai contoh, operasi overflow pada bilangan bertanda maupun tidak, dianggap sebagai perilaku yang tidak diperbolehkan. Sementara itu, dalam bahasa C, aturan tersebut berlaku berbeda, terutama pada bilangan bertanda. Perbedaan ini memungkinkan Zih melakukan optimasi tertentu yang tidak dapat diterapkan dengan cara yang sama pada C.
- **Dukungan SIMD:** Zig menyediakan tipe data vektor SIMD (_Single Instruction Multiple Data_) secara langsung. Fitur ini memudahkan pengembang dalam membuat kode yang dapat memproses beberapa data sekaligus menggunakan satu instruksi, tanpa bergantung pada arsitektur perangkat tertentu.
- **Penyediaan struktur data:** Modul standar Zig menyediakan berbagai struktur data penting, seperti _hash map_ dan _array list_. Hal ini memudahkan pengembang dalam mengelola kumpulan data tanpa harus menggunakan struktur data lain yang kurang sesuai.
- **Dukungan fitur CPU tingkat lanjut:** Zig mengaktifkan fitur-fitur CPU yang lebih canggih secara bawaan untuk mendukung performa program, Namun, penerapannya dapat berbeda ketika melakukan kompilasi silang.

##### Zig Bersaing dengan C, Bukan Bergantung Padanya

Modul standar Zig dapat terintegrasi dengan libc, namun tidak menjadikannya sebagai ketergantungan. Berikut contoh program sederhana untuk menampilkan teks Hello World:

```
const std = @import("std");

pub fn main() void [
    std.debug.print("Hello, World!\n", .{});
}
```

Terminal

```
$ zig build-exe 4-hello.zig
$ ./4-hello
Hello, World!
```

Apabila dikompilasi menggunakan opsi `-Osmall`, simbol debugging dihapus dan mode satu utas diaktifkan, program tersebut menghasilkan berkas executable statis berukuran 9,8 KiB untuk target x86_64-linux.

```
$ zig build-exe hello.zig -Osmall -fstrip -fsingle-threaded
$ wc -c hello
9944 hello
$ ldd hello
  not a dynamic executable
```

Untuk sistem operasi Windows, ukuran berkas yang dihasilkan bahkan lebih kecil, yairu 4.096 byte.

```
$ zig build-exe hello.zig -Osmall -fstrip -fsingle-threaded -target x86_64-windows
$ wc -c hello.exe
4096 hello.exe
$ file hello.exe
hello.exe: PE32+ executable (console) x86-64, for MS Windows
```

##### Deklarasi Tingkat Atas Tidak Bergantung Pada Urutan

Deklarasi tingkat atas, seperti variabel global, dapat dituliskan tanpa harus mengikuti urutan tertentu dan akan dianalisis ketika dibutuhkan. Nilai analisis variabel global juga dievaluasi pada saat proses kompilasi.

```
var y: i32 = add(10, x);
const x: i32 = add(12, 34);

test "global variables" {
      assert(x == 46);
      assert(y == 56);
}

fin add(a: i32, b: i32) i32 {
    return a +b;
}

const std = @import("std")
const assert = std.debug, assert;
```
Terminal

```
$ zig test 5-global-variables.zig
1/1 5-global-variables.test.global variables...OK
All 1 tests passed.
```

##### Tipe Opsional sebagai Pengganti Pointer Null

Dalam berbagai bahasa pemrograman, referensi bernilai null sering menjadi penyebab munculnya kesalahan saat program dijalankan. Bahkan, konsep ini pernah disebut sebagai salah satu kesalahan terbesar dalam dunia ilmu komputer.

Pada Zig, pointer biasa tidak dapat memiliki nilai null.

6-null-to-ptr.zig

```
test "null @intToPtr" {
    const foo: *i32 = @ptrFromInt(0x0);
    _ = foo;
}
```

Terminal

```
$ zig test 6-null-to-ptr.zig
/home/ci/.cache/act/5820634467daef45/hostexecutor/zig-code/features/6-null-to-ptr.zig:2:35: error: pointer type '*i32' does not allow address zero
    const foo: *i32 = @ptrFromInt(0x0) ;
				 ^~~
```

Namun, semua tipe data dapat diubah menjadi tipe _optional_ dengan menambahkkan `?` di depan tipe data tersebut.

7-optional-syntax.zig

```
const std = @import("std");
const assert = std.debug.assert;

test "null @intToPtr" {
     const ptr: ?*i32 = @ptrFromInt(0x0);
     assert(ptr == null);
}
```

Terminal

```
$ zig test 7-optional-syntax.zig
1/1 7-optional-syntax.test.null@intToPtr...OK
All 1 tests passed.
```

Untuk mengambil nilai dari tipe _optional_, pengembang dapat menggunakan `orelse` untuk memberikan nilai pengganti apabila nilai yang tersedia adalah null.

8-optional-orelse.zig

```
_// deklarasi malloc disertakan sebagai referensi_
extern fn malloc(size_t) ?*u8;

fn doAThing() ?*Foo {
  const ptr = malloc(1234) orelse return null;
  // ...
}
```

Cara lainnya adalah menggunakan pernyataan `if` untuk memeriksa apakah suatu nilai _optional_ tersedia.

9-optional-if.zig

```
fn doAThing(optional_foo: ?*Foo) void {
   _// melakukan beberapa proses_

   if (optional_foo) |foo| {
       doSomethingWithFoo(foo);
    }

 _//melakukan beberapa proses_
}
```

Sintaks yang sama juga dapat diterapkan pada perulangan `while`

10-optional-while.zig

```
const std = @import("std");

pub fn main() void {
    const msg = "hello this is dog" ;
    var it = std.mem.tokenizeAny(u8, msg, " ");
    while (it.next()) |item| {
       std.debug.print("{s}\n", .{item});
   }
}
```

Terminal 

```
$ zig build-exe 10-optional-while.zig
$ ./10-optional-while
hello
this
is
dog
```

##### Manajemen Memori Secara Manual

Pustaka yang dibuat menggunakan Zig dapat digunakan di berbagai lingkungan, antara lain:
- Aplikasi desktop
- Server dengan latensi rendah
- Sistem basis data
- Kernel sistem operasi
- Perangkat tertanam
- Perangkat lunak waktu nyata, seperti sistem pertunjukan langsung, pesawat terbang, dan alat pacu jantung
- Peramban web atau plugin lain yang menggunakan WebAssembly
- Bahasa pemrograman lain melalui C ABI

Untuk mendukung penggunaan tersebut, pemrograman Zig harus mengelola memori secara mandiri, termasuk menangani kemungkinan kegagalan dalam proses alokasi memori.

Ketentuan ini juga berlaku pada modul standar Zig. Setiap fungsi yang membutuhkan alokasi memori harus menerima parameter _allocator_. Dengan demikian, modul standar Zig tetap dapat digunakan pada target _freestanding_, yaitu lingkungan yang tidak bergantung pada sistem operasi.

Selain menyediakan pendekatan baru dalam penanganan kesalahan, Zig juga memiliki fitur `defer` dan `errdefer` yang memudahkan pengelolaan berbagai sumber daya, tidak hanya memori. Kedua fitur tersebut membantu proses pengelolaan sumber daya menjadi lebih sederhana dan mudah diperiksa.

Contoh penggunaan `defer` dapat dilihat pada bagian integrasi dengan pustaka C tanpa FFI atau _bindings_. Sementara itu, berikut merupakan contoh penggunaan `errdefer`:

11-errdefer.zig

```
const Device = struct {
    name: []u8,

    fn create(allocator: *Allocator, id: u32) !Device {
        const device = try allocator.create(Device);
        errdefer allocator.destroy(device);

        device.name = try std.fmt.allocPrint(allocator, "Device(id={d})", id);
        errdefer allocator.free(device.name);

        if (id == 0) return error.ReservedDeviceId;

        return device;
    }
};
```

##### Pendekatan Baru dalam Penanganan Kesalahan

Dalam Zig, kesalahan diperlakukan sebagai sebuah nilai (_value_) sehingga tidak boleh diabaikan begitu saja.

12-errors-as-values.zig

```
const std = @import("std");
const Io = std.Io;

pub fn main(init: std.process.Init) void {
    const io = init.io;

    _ = Io.Dir.cwd().openFile(io, "does_not_exist/foo.txt", .{});
}
```

Terminal

```
$ zig build-exe 12-errors-as-values.zig
error: error union is discarded
```

Pesan tersebut menunjukkan bahwa Zig mendeteksi adanya nilai kesalahan yang diabaikan. Untuk menanganinya, programmer disarankan menggunakan `try`, `catch`, atau `if`.

Kesalahan dapat ditangani menggunakan kata kunci `catch`

13-errors-catch.zig


```
const std = @import("std");
const Io = std.Io;

pub fn main(init: std.process.Init) void {
    const io = init.io;

    const file: Io.File = Io.Dir.cwd().openFile(io, "does_not_exist/foo.txt", .{}) catch |err| label: {
        std.debug.print("unable to open file: {}\n", .{err});
        break :label .stderr();
    };

    var file_writer = file.writer(io, &.{});
    file_writer.interface.writeAll("all your codebase are belong to us\n") catch return;
}
```

Terminal

```
$ zig build-exe 13-errors-catch.zig
$ ./13-errors-catch
unable to open file: error.FileNotFound
all your codebase are belong to us
```

Kata kunci `try` merupakan bentuk singkat dari `catch |err| return err`. Dengan kata lain, apabila terjadi kesalahan, fungsi akan langsung mengembalikan nilai kesalahan tersebut.

14-errors-try.zig

```
const std = @import("std");
const Io = std.Io;

pub fn main(init: std.process.Init) !void {
    const io = init.io;

    const file = try Io.Dir.cwd().openFile(io, "does_not_exist/foo.txt", .{});
    defer file.close(io);

    var file_writer = file.writer(io, &.{});
    try file_writer.interface.writeAll("all your codebase are belong to us\n");
}
```

Terminal

``` 
$ zig build-exe 14-errors-try.zig
$ ./14-errors-try
error: FileNotFound
```

Perlu diperhatikan bahwa keluaran tersebut merupakan _Error Return Trace_, bukan _stack trace_. Proses untuk menghasilkan informasi kesalahan tersebut tidak memerlukan biaya tambahan akibat proses penelusuran kembali tumpukan pemanggilan fungsi.

Kata kunci `switch` yang digunakan untuk menangani kesalahan memastikan bahwa seluruh kemungkinan kesalahan telah ditangani.

15-errors-switch.zig

```
const std = @import("std");

test "switch on error" {
    _ = parseInt("hi", 10) catch |err| switch (err) {};
}

fn parseInt(buf: []const u8, radix: u8) !u64 {
    var x: u64 = 0;

    for (buf) |c| {
        const digit = try charToDigit(c);

        if (digit >= radix) {
            return error.DigitExceedsRadix;
        }

        x = try std.math.mul(u64, x, radix);
        x = try std.math.add(u64, x, digit);
    }

    return x;
}

fn charToDigit(c: u8) !u8 {
    const value = switch (c) {
        '0'...'9' => c - '0',
        'A'...'Z' => c - 'A' + 10,
        'a'...'z' => c - 'a' + 10,
        else => return error.InvalidCharacter,
    };

    return value;
}
```

Terminal


```
$ zig test 15-errors-switch.zig
error: switch must handle all possibilities
note: unhandled error value: 'error.Overflow'
note: unhandled error value: 'error.InvalidCharacter'
note: unhandled error value: 'error.DigitExceedsRadix'
```

Kata kunci `unreachable` digunakan untuk menyatakan bahwa suatu kesalahan tidak mungkin terjadi dalam kondisi tertentu.

16-unreachable.zig

```
const std = @import("std");
const Io = std.Io;

pub fn main(init: std.process.Init) void {
    const io = init.io;

    const file = Io.Dir.cwd().openFile(io, "does_not_exist/foo.txt", .{}) catch unreachable;
    defer file.close(io);

    var file_writer = file.writer(io, &.{});
    file_writer.interface.writeAll("all your codebase are belong to us\n") catch unreachable;
}
```

Terminal

```
$ zig build-exe 16-unreachable.zig
$ ./16-unreachable
thread 336918 panic: attempt to unwrap error: FileNotFound
```

Penggunaan `unreachable` dapat menyebabkan perilaku tidak terdefinisi pada mode kompilasi yang tidak mengaktifkan pemeriksaan keamanan. Oleh karena itu, kata kunci ini hanya boleh digunakan apabila keberhasilan suatu operasi benar-benar dapat dipastikan.


##### Stack Trace pada Semua Target

Fitur _stack trace_ dan _error return trace_ yang ditampilkan pada halaman ini dapat digunakan pada seluruh target yang termasuk dalam Tier 1 Support serta beberapa target Tier 2 Support. Fitur ini bahkan dapat diterapkan pada lingkungan _freestanding_.

Selain itu, modul standar Zig memiliki kemampuan untuk merekam _stack trace_ pada waktu tertentu dan menampilkan hasilnya ke keluaran kesalahan standar di kemudian hari.

17-stack-traces.zig

```
const std = @import("std");

var address_buffer: [8]usize = undefined;

var trace1: std.debug.StackTrace = .{
    .return_addresses = address_buffer[0..4],
    .skipped = .none,
};

var trace2: std.debug.StackTrace = .{
    .return_addresses = address_buffer[4..],
    .skipped = .none,
};

pub fn main() void {
    foo();
    bar();

    std.debug.print("first one:\n", .{});
    std.debug.dumpStackTrace(&trace1);
    std.debug.print("\n\nsecond one:\n", .{});
    std.debug.dumpStackTrace(&trace2);
}

fn foo() void {
    trace1 = std.debug.captureCurrentStackTrace(.{}, address_buffer[0..4]);
}

fn bar() void {
    trace2 = std.debug.captureCurrentStackTrace(.{}, address_buffer[4..]);
}
```

Terminal

```
$ zig build-exe 17-stack-traces.zig
$ ./17-stack-traces
```
Modul standar Zig juga memanfaatkan teknik tersebut melalui `DebugAllocator` untuk mendeteksi kebocoran memori dan pembebasan memori secara berulang.

##### Struktur Data dan Fungsi Generik

Dalam Zig, tipe data merupakan sebuah nilai yang harus diketahui pada saat kompilasi.

18-types.zig

```
const std = @import("std");
const assert = std.debug.assert;

test "types are values" {
    const T1 = u8;
    const T2 = bool;
    assert(T1 != T2);

    const x: T2 = true;
    assert(x);
}
```

Terminal

```
$ zig test 18-types.zig
1/1 18-types.test.types are values...OK
All 1 tests passed
```

Struktur data generik merupakan sebuah fungsi yang menghasilkan tipe data sebagai nilai keluarannya.

19-generics.zig


```
const std = @import("std");

fn List(comptime T: type) type {
    return struct {
        items: []T,
        len: usize,
    };
}

pub fn main() void {
    var buffer: [10]i32 = undefined;
    var list: List(i32) = .{
        .items = &buffer,
        .len = 0,
    };
    list.items[0] = 1234;
    list.len += 1;

    std.debug.print("{d}\n", .{list.items.len});
}
```

Terminal

```
$ zig build-exe 19-generics.zig
$ ./19-generics
10
```


##### Refleksi dan Eksekusi Kode pada Waktu Kompilasi

Fungsi bawaan `@typeInfo` dapat digunakan untuk memperoleh informasi mengenai suatu tipe data melalui mekanisme refleksi.

20-reflection.zig

```
const std = @import("std");

const Header = struct {
    magic: u32,
    name: []const u8,
};

pub fn main() void {
    printInfoAboutStruct(Header);
}

fn printInfoAboutStruct(comptime T: type) void {
    const info = @typeInfo(T).@"struct";
    inline for (info.field_types, info.field_names) |FieldType, field_name| {
        std.debug.print(
            "{s} has a field called {s} with type {s}\n",
            .{
                @typeName(T),
                field_name,
                @typeName(FieldType),
            },
        );
    }
}
```

Terminal

```
$ zig build-exe 20-reflection.zig
$ ./20-reflection
20-reflection.Header has a field called magic with type u32
20-reflection.Header has a field called name with type []const u8
```

Modul standar Zig menggunakan teknik ini untuk menerapkan fitur pencetakan teks berformat. Meskipun Zig merupakan bahasa pemrograman yang sederhana dan memiliki sintaks ringkas, fitur pencetakan berformat sepenuhnya dibuat menggunakan bahasa Zig itu sendiri.

Sementara itu, pada bahasa C, pemeriksaan kesalahan dalam penggunaan fungsi `printf` telah ditentukan secara langsung di dalam kompiler. Hal ini serupa juga berlaku pada Rust, yairu fitur pencetakan berformat melalui _macro_ yang mekanismenya telah ditanamkan langsung ke dalam kompiler.

Zig juga dapat menjalankan fungsi dan blok kode pada saat proses kompilasi. Dalam kondisi tertentu, seperti ketika menginisialisasi variabel global, ekspresi akan dievaluasi secara otomatis pada tahap kompilasi. Selain itu, evaluasi kode juga dapat dilakukan secara langsung dengan menggunakan kata kunci `comptime`. Fitur ini menjadi lebih bermanfaat ketika dikombinasikan dengan pernyataan _assertion_ untuk memeriksa kebenaran suatu kondisi.

21-comptime.zig

```
const std = @import("std");
const assert = std.debug.assert;

fn fibonacci(x: u32) u32 {
    if (x <= 1) return x;
    return fibonacci(x - 1) + fibonacci(x - 2);
}

test "compile-time evaluation" {
    var array: [fibonacci(6)]i32 = undefined;

    @memset(&array, 42);

    comptime {
        assert(array.len == 12345);
    }
}
```

Terminal

```
$ zig test 21-comptime.zig
error: reached unreachable code
```

##### Integrasi dengan Pustaka C Tanpa FFI atau Bindings

Fitur bawaan `@cImport` memungkinkan Zig mengimpor tipe data, variabel, fungsi, serta makro sederhana dari bahasa C supaya dapat digunakan langsung. Fitur ini bahkan mampu menerjemahkan fungsi _inline_ dari C ke Zig.

Contoh penggunaan pustaka `libsoundio` untuk menghasilkan gelombang suara sinus.

22-sine-wave.zig

```
const c = @cImport(@cInclude("soundio/soundio.h"));
const std = @import("std");

fn sio_err(err: c_int) !void {
    switch (err) {
        c.SoundIoErrorNone => {},
        c.SoundIoErrorNoMem => return error.NoMem,
        c.SoundIoErrorInitAudioBackend => return error.InitAudioBackend,
        c.SoundIoErrorSystemResources => return error.SystemResources,
        c.SoundIoErrorOpeningDevice => return error.OpeningDevice,
        c.SoundIoErrorNoSuchDevice => return error.NoSuchDevice,
        c.SoundIoErrorInvalid => return error.Invalid,
        c.SoundIoErrorBackendUnavailable => return error.BackendUnavailable,
        c.SoundIoErrorStreaming => return error.Streaming,
        c.SoundIoErrorIncompatibleDevice => return error.IncompatibleDevice,
        c.SoundIoErrorNoSuchClient => return error.NoSuchClient,
        c.SoundIoErrorIncompatibleBackend => return error.IncompatibleBackend,
        c.SoundIoErrorBackendDisconnected => return error.BackendDisconnected,
        c.SoundIoErrorInterrupted => return error.Interrupted,
        c.SoundIoErrorUnderflow => return error.Underflow,
        c.SoundIoErrorEncodingString => return error.EncodingString,
        else => return error.Unknown,
    }
}

var seconds_offset: f32 = 0;

fn write_callback(
    maybe_outstream: ?[*]c.SoundIoOutStream,
    frame_count_min: c_int,
    frame_count_max: c_int,
) callconv(.C) void {
    _ = frame_count_min;
    const outstream: *c.SoundIoOutStream = &maybe_outstream.?[0];
    const layout = &outstream.layout;
    const float_sample_rate: f32 = @floatFromInt(outstream.sample_rate);
    const seconds_per_frame = 1.0 / float_sample_rate;
    var frames_left = frame_count_max;

    while (frames_left > 0) {
        var frame_count = frames_left;

        var areas: [*]c.SoundIoChannelArea = undefined;
        sio_err(c.soundio_outstream_begin_write(
            maybe_outstream,
            @ptrCast(&areas),
            &frame_count,
        )) catch |err| std.debug.panic("write failed: {s}", .{@errorName(err)});

        if (frame_count == 0) break;

        const pitch = 440.0;
        const radians_per_second = pitch * 2.0 * std.math.pi;
        var frame: c_int = 0;
        while (frame < frame_count) : (frame += 1) {
            const float_frame: f32 = @floatFromInt(frame);
            const sample = std.math.sin((seconds_offset + float_frame *
                seconds_per_frame) * radians_per_second);
            {
                var channel: usize = 0;
                while (channel < @as(usize, @intCast(layout.channel_count))) : (channel += 1) {
                    const channel_ptr = areas[channel].ptr;
                    const sample_ptr: *f32 = @ptrCast(@alignCast(&channel_ptr[@intCast(areas[channel].step * frame)]));
                    sample_ptr.* = sample;
                }
            }
        }
        const float_frame_count: f32 = @floatFromInt(frame_count);
        seconds_offset += seconds_per_frame * float_frame_count;

        sio_err(c.soundio_outstream_end_write(maybe_outstream)) catch |err| std.debug.panic("end write failed: {s}", .{@errorName(err)});

        frames_left -= frame_count;
    }
}

pub fn main() !void {
    const soundio = c.soundio_create();
    defer c.soundio_destroy(soundio);

    try sio_err(c.soundio_connect(soundio));

    c.soundio_flush_events(soundio);

    const default_output_index = c.soundio_default_output_device_index(soundio);
    if (default_output_index < 0) return error.NoOutputDeviceFound;

    const device = c.soundio_get_output_device(soundio, default_output_index) orelse return error.OutOfMemory;
    defer c.soundio_device_unref(device);

    std.debug.print("Output device: {s}\n", .{device.*.name});

    const outstream = c.soundio_outstream_create(device) orelse return error.OutOfMemory;
    defer c.soundio_outstream_destroy(outstream);

    outstream.*.format = c.SoundIoFormatFloat32NE;
    outstream.*.write_callback = write_callback;

    try sio_err(c.soundio_outstream_open(outstream));

    try sio_err(c.soundio_outstream_start(outstream));

    while (true) c.soundio_wait_events(soundio);
}
```

Terminal

```
$ zig build-exe sine.zig -lsoundio -lc
$ ./sine
Output device: Built-in Audio Analog Stereo
^C
```

Kode Zig tersebut jauh lebih sederhana dibandingkan kode C yang memiliki fungsi serupa. Selain itu, Zig juga menyediakan perlindungan keamanan yang lebih baik. Semua hal tersebut dapat dilakukan dengan mengimpor berkas _header_ C secara langsung tanpa memindahkan API bindings.

_Zig lebih unggul dalam memanfaatkan pustaka C dibanding C itu sendiiri_


##### Zig Juga Berfungsi sebagai Kompiler C

Zig tidak hanya dapat mengintegrasikan pustaka C, namun juga mampu megompilasi kode yang ditulis menggunakan bahasa C.

Berikut adalah contoh program C yang dapat dikompilasi menggunakan Zig.

hello.c

```
#include <stdio.h>

int main(int argc, char **argv) {
    printf("Hello world\n");
    return 0;
}
```

Terminal

```
$ zig build-exe hello.c -lc
$ ./hello
Hello world
```

Untuk melihat perintah kompiler C yang dijalankan Zig, dapat digunakan opsi `--verbose-cc`.

```
$ zig build-exe hello.c -lc --verbose-cc
zig cc -MD -MV -MF .zig-cache/tmp/42zL6fBH8fSo-hello.o.d -nostdinc -fno-spell-checking -isystem /home/andy/dev/zig/build/lib/zig/include -isystem /home/andy/dev/zig/build/lib/zig/libc/include/x86_64-linux-gnu -isystem /home/andy/dev/zig/build/lib/zig/libc/include/generic-glibc -isystem /home/andy/dev/zig/build/lib/zig/libc/include/x86_64-linux-any -isystem /home/andy/dev/zig/build/lib/zig/libc/include/any-linux-any -march=native -g -fstack-protector-strong --param ssp-buffer-size=4 -fno-omit-frame-pointer -o .zig-cache/tmp/42zL6fBH8fSo-hello.o -c hello.c -fPIC
```

Jika perintah tersebut dijalankan kembali, proses kompilasi tidak menghasilkan keluaran tambahan dan dapat diselesaikan dengan sangat cepat.

```
$ time zig build-exe hello.c -lc --verbose-cc

real    0m0.027s
user    0m0.018s
sys     0m0.009s
```

Hal ini didukung oleh fitur _Build Artifact Caching_. Zig secara otomatis membaca berkas `.d` menggunakan sistem penyimpanan cache yang efisien untuk menghindari pengulangan proses kompilasi yang sebenarnya tidak diperlukan.

Kemampuan Zig tidak hanya terbatas pada kompilasi kode C. Salah satu alasan Zig dapat digunakan sebagai kompiler C adalah karena Zig telah menyediakan libc di dalam distribusinya.


##### Mengekspor Fungsi, Variabel, dan Tipe Data untuk Digunakan oleh Kode C

Salah satu kegunaan utama Zig adalah menghasilkan pustaka dengan C ABI yang memungkinkan bahasa pemrograman lain memanggil fungsi di dalamnya. Kata kunci `export` yang ditempatkan sebelum fungsi, variabel, atau tipe data akan membuatnya tersedia sebagai bagian dari API pustaka tersebut.

23-math-test.zig

```
export fn add(a: i32, b: i32) i32 {
    return a + b;
}
```

Untuk membuat pustaka statis:

```
$ zig build-lib mathtest.zig
```

Untuk membuat pustaka bersama:
```
$ zig build-lib mathtest.zig -dynamic
```

Contoh penerapannya menggunakan Zig Build System:

test.c

```
#include "mathtest.h"
#include <stdio.h>

int main(int argc, char **argv) {
    int32_t result = add(42, 1337);
    printf("%d\n", result);
    return 0;
}
```

24-build.zig

```
const Builder = @import("std").build.Builder;

pub fn build(b: *Builder) void {
    const lib = b.addSharedLibrary("mathtest", "mathtest.zig", b.version(1, 0, 0));

    const exe = b.addExecutable("test", null);
    exe.addCSourceFile("test.c", &[_][]const u8{"-std=c99"});
    exe.linkLibrary(lib);
    exe.linkSystemLibrary("c");

    b.default_step.dependOn(&exe.step);

    const run_cmd = exe.run();

    const test_step = b.step("test", "Test the program");
    test_step.dependOn(&run_cmd.step);
}
```

Terminal

```
$ zig build test
1379
```

##### Kompilasi Silang sebagai Fitur Utama

Zig dapat menghasilkan program untuk seluruh target yang didukung tanpa bergantung pada sistem operasi atau perangkat yang digunakan untuk melakukan kompilasi. Pengguna juga tidak perlu memasang perangkat khusus berupa _cross toolchain_ secara terpisah.

Contoh kompilasi program Hello World untuk sistem yang digunakan secara langsung.

4-hello.zig

```
const std = @import("std");

pub fn main() void {
    std.debug.print("Hello, world!\n", .{});
}
```

Terminal

```
$ zig build-exe 4-hello.zig
$ ./4-hello
Hello, world!
```

Selanjutnya, program yang sama dapat dikompilasi untuk tiga target yang berbeda, yaitu x86_64-windows, x86_64-macos, dan aarch64-linux.

```
$ zig build-exe hello.zig -target x86_64-windows
$ file hello.exe
hello.exe: PE32+ executable (console) x86-64, for MS Windows
$ zig build-exe hello.zig -target x86_64-macos
$ file hello
hello: Mach-O 64-bit x86_64 executable, flags:<NOUNDEFS|DYLDLINK|TWOLEVEL|PIE>
$ zig build-exe hello.zig -target aarch64-linux
$ file hello
hello: ELF 64-bit LSB executable, ARM aarch64, version 1 (SYSV), statically linked, with debug_info, not stripped
```

Fitur ini dapat digunakan pada berbagai target yang termasuk dalam Tier 3 atau tingkatan dukungan yang lebih tinggi.


##### Zig Menyediakan libc

Daftar target libc yang tersedia dapat dilihat menggunakan perintah `zig targets`.

```
...
.libc = .{
  "arc-linux-gnu",
  "arm-freebsd-eabihf",
  "arm-linux-gnueabi",
  "arm-linux-gnueabihf",
  "arm-linux-musleabi",
  "arm-linux-musleabihf",
  "arm-netbsd-eabi",
  "arm-netbsd-eabihf",
  "armeb-linux-gnueabi",
  "armeb-linux-gnueabihf",
  "armeb-linux-musleabi",
  "armeb-linux-musleabihf",
  "armeb-netbsd-eabi",
  "armeb-netbsd-eabihf",
  "thumb-linux-musleabi",
  "thumb-linux-musleabihf",
  "thumb-windows-gnu",
  "thumbeb-linux-musleabi",
  "thumbeb-linux-musleabihf",
  "aarch64-freebsd-none",
  "aarch64-linux-gnu",
  "aarch64-linux-musl",
  "aarch64-maccatalyst-none",
  "aarch64-macos-none",
  "aarch64-netbsd-none",
  "aarch64-windows-gnu",
  ...
}
```

Dengan dukungan tersebut, penggunaan opsi `-1c` pada target yang tersedia tidak memerlukan ketergantungan terhadap berkas sistem dari perangkat yang digunakan.

Mari lihat kembali contoh program Hello World yang menggunakan bahasa C yang sebelumnya telah dikompilasi dengan Zig

```
$ zig build-exe hello.c -lc
$ ./hello
Hello world
$ ldd ./hello
    linux-vdso.so.1 (0x00007ffd03dc9000)
    libc.so.6 => /lib/libc.so.6 (0x00007fc4b62be000)
    libm.so.6 => /lib/libm.so.6 (0x00007fc4b5f29000)
    libpthread.so.0 => /lib/libpthread.so.0 (0x00007fc4b5d0a000)
    libdl.so.2 => /lib/libdl.so.2 (0x00007fc4b5b06000)
    librt.so.1 => /lib/librt.so.1 (0x00007fc4b58fe000)
    /lib/ld-linux-x86-64.so.2 => /lib64/ld-linux-x86-64.so.2 (0x00007fc4b6672000)
```

`glibc` tidak mendukung proses kompilasi secara statis, sedangkan `musl` menyediakan dukungan tersebut.

```
$ zig build-exe hello.c -lc -target x86_64-linux-musl
$ ./hello
Hello world
$ ldd hello
  not a dynamic executable
```

Dalam contoh ini, Zig mengompilasi libc musl langsung dari kode sumbernya, kemudian menghubungkannya dengan program melalui proses _linking_. Hasil kompilasi musl libc untuk target x86_64-linux akan disimpan dalam sistem cache. Dengan demikian, apabila pustaka tersebut dibutuhkan kembali, proses penyediaannya dapat dilakukan dengan cepat.

Kemampuan ini dapat digunakan pada berbagai platform. Pengguna Windows maupun macOS dapat mengompilasi kode Zig dan C serta menghubungkannya dengan libc untuk seluruh target yang tersedia dalam daftar tersebut. Selain itu, kompilasi silang juga dapat dilakukan untuk arsitektur perangkat keras lainnya.


```
$ zig build-exe hello.c -lc -target aarch64-linux-gnu
$ file hello
hello: ELF 64-bit LSB executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 2.0.0, with debug_info, not stripped
```

Zig menawarkan kemampuan yang lebih baik sebagai kompiler C dibandingkan kompiler C pada umumnya.

Fitur ini tidak hanya sekedar menyediakan perangkat kompilasi silang bersama Zig. Sebagai contoh, keseluruhan berkas _header_ libc yang disertakan dalam Zig memiliki ukuran sekitar 130 MiB ketika belum dikompresi. Sementara itu, berkas _header_ musl libc beserta Linux untuk arsitektur x86_64 hanya berukuran 8 MiB, sedangkan glibc berukuran 3,1 MiB, meskipun glibc belum menyertakan _header_ Linux.

Saat ini, Zig menyediakan 97 jenis libc. Jika seluruhnya disertakan menggunakan metode penggabungan biasa, ukuran totalnya dapat mencapai 776 MiB. Namun, berkat penggunaan alat `process_header` dan proses pengelolaan secara manual, ukuran keseluruhan arsip distribusi biner Zig tetap berada di kisaran 50 MiB.

Ukuran tersebut sudah mencakup dukungan linc untuk berbagai target, serta compiler-rt, libunwind. libcxx, dan libtsan. Hal ini juga didukung oleh kemampuan Zig sebagai kompiler C yang kompatibel dengan Clang. Sebagai perbandingan, distribusi biner Clang versi 8.0.0 untuk Windows yang tersedia dari llvm.org memiliki ukuran sekitar 132 MiB.


##### Sistem Build dan Manajer Paket Zig

Zig sudah dilengkapi dengan sistem build sendiri, sehingga kamu tidak memerlukan alat tambahan untuk mengatur proses build.

```
$ zig init
info: created build.zig
info: created build.zig.zon
info: created src/main.zig
info: created src/root.zig
info: see `zig build --help` for a menu of options
```

25-all-bases.zig

```
const std = @import("std");

pub fn main() !void {
    std.debug.print("All your base are belong to us.\n", .{});
}
```

26-build.zig

```
const Builder = @import("std").build.Builder;

pub fn build(b: *Builder) void {
    const mode = b.standardReleaseOptions();
    const exe = b.addExecutable("example", "src/main.zig");
    exe.setBuildMode(mode);

    const run_cmd = exe.run();

    const run_step = b.step("run", "Run the app");
    run_step.dependOn(&run_cmd.step);

    b.default_step.dependOn(&exe.step);
    b.installArtifact(exe);
}
```

Mari lihat berbagai pilihan yang tersedia melalui menu `--help``:

```
Usage: zig build [steps] [options]

Steps:
  install (default)            Menyalin hasil build ke direktori tujuan
  uninstall                    Menghapus hasil build dari direktori tujuan
  run                          Menjalankan aplikasi
  test                         Menjalankan pengujian

Project-Specific Options:
  -Dtarget=[string]            Menentukan arsitektur CPU, sistem operasi, dan ABI untuk proses build
  -Dcpu=[string]               Menambahkan atau mengurangi fitur CPU target
  -Dofmt=[string]              Menentukan format objek target
  -Ddynamic-linker=[string]    Menentukan lokasi interpreter pada sistem target
  -Doptimize=[enum]            Menentukan prioritas optimasi, baik kinerja, keamanan, maupun ukuran biner
                                 Nilai yang didukung:
                                 debug
                                 safe
                                 fast
                                 small

System Integration Options:
  --search-prefix [path]       Menambahkan direktori pencarian biner, pustaka, dan header
  --sysroot [path]             Menentukan direktori root sistem (biasanya /)
  --libc [file]                Menyediakan berkas yang berisi lokasi libc

  --system [pkgdir]            Menonaktifkan pengambilan paket dan mengaktifkan seluruh integrasi
  -fsys=[name]                 Mengaktifkan integrasi sistem tertentu
  -fno-sys=[name]              Menonaktifkan integrasi sistem tertentu

  -fdarling,  -fno-darling     Mengintegrasikan Darling yang terpasang pada sistem untuk
                               menjalankan program macOS pada Linux
                               (default: no)
  -fqemu,     -fno-qemu        Mengintegrasikan QEMU yang terpasang pada sistem untuk
                               menjalankan program dengan arsitektur berbeda pada Linux
                               (default: no)
  --libc-runtimes [path]       Meningkatkan integrasi QEMU dengan menyediakan libc dinamis
                               (misalnya glibc atau musl) yang dibangun untuk beberapa arsitektur,
                               sehingga program non-native yang menggunakan libc dapat dijalankan.
  -frosetta,  -fno-rosetta     Menggunakan Rosetta untuk menjalankan program x86_64 pada
                               perangkat macOS berbasis ARM64. (default: no)
  -fwasmtime, -fno-wasmtime    Mengintegrasikan wasmtime yang terpasang pada sistem untuk
                               menjalankan biner WASI.
  -fwine,     -fno-wine        Mengintegrasikan Wine yang terpasang pada sistem untuk
                               menjalankan program Windows di Linux. (default: no)

  Available System Integrations:                Enabled:
  (none)                                        -

General Options:
  -h, --help                   Menampilkan panduan penggunaan ke stdout, lalu keluar
  -l, --list-steps             Menampilkan daftar langkah yang tersedia ke stdout, lalu keluar

  -p, --prefix [path]          Menentukan lokasi instalasi berkas (default: zig-out)
  --prefix-lib-dir [path]      Menentukan direktori instalasi pustaka
  --prefix-exe-dir [path]      Menentukan direktori instalasi file executable
  --prefix-include-dir [path]  Menentukan direktori instalasi header C
  --release[=mode]             Meminta mode release dengan pilihan optimasi:
                               fast, safe, small

  --verbose                    Menampilkan perintah sebelum dijalankan
  --color [auto|off|on]        Mengaktifkan atau menonaktifkan warna pada pesan kesalahan
  --error-style [style]        Mengatur format tampilan pesan kesalahan
    verbose                    (Default) Menampilkan laporan kesalahan secara lengkap
    minimal                    Menampilkan ringkasan kesalahan tanpa konteks tambahan
    verbose_clear              Seperti verbose, tetapi terminal dibersihkan pada awal pembaruan
    minimal_clear              Seperti minimal, tetapi terminal dibersihkan pada awal pembaruan
  --multiline-errors [style]   Mengatur tampilan pesan kesalahan yang terdiri dari beberapa baris
    indent                     (Default) Mengatur indentasi agar baris lanjutan sejajar dengan baris pertama
    newline                    Menambahkan baris baru di awal agar pesan kesalahan tampil terpisah
    none                       Menampilkan pesan seperti biasa tanpa pengaturan tambahan
  --summary [mode]             Mengatur ringkasan hasil build
    all                        Menampilkan seluruh ringkasan proses build
    new                        Tidak menampilkan langkah yang tersimpan dalam cache
    failures                   (Default untuk proses singkat) Hanya menampilkan langkah yang gagal
    line                       (Default untuk proses panjang) Hanya menampilkan ringkasan satu baris
    none                       Tidak menampilkan ringkasan proses build
  -j<N>                        Membatasi jumlah pekerjaan yang berjalan secara bersamaan (default: menggunakan seluruh inti CPU)
  --maxrss <bytes>             Membatasi penggunaan memori (default: menggunakan seluruh memori yang tersedia)
  --skip-oom-steps             Melewati langkah yang melebihi batas --maxrss alih-alih menghentikan proses
  --test-timeout <timeout>     Menentukan batas waktu pelaksanaan pengujian unit. Pengujian akan dihentikan jika batas waktu terlampaui.
                               Satuan waktu harus disertakan: ns, us, ms, s, m, h
  --watch                      Menjalankan ulang proses build secara terus-menerus ketika berkas mengalami perubahan
  --debounce <ms>              Menentukan jeda sebelum build ulang dilakukan setelah perubahan terdeteksi
  --webui[=ip]                 Mengaktifkan antarmuka web pada alamat IP yang ditentukan
  --fuzz[=limit]               Mencari kegagalan pengujian secara terus-menerus dengan batas jumlah iterasi opsional.
                               Suffix 'K', 'M', atau 'G' dapat digunakan (contoh: '10K').
                               Opsi ini juga mengaktifkan '--webui' jika batas tidak ditentukan.
  --listen=-                   Mengaktifkan protokol build server melalui stdio
  --time-report                Memaksa build ulang secara menyeluruh dan menampilkan informasi waktu kompilasi
                               (sekaligus mengaktifkan '--webui')
  -fincremental                Mengaktifkan kompilasi inkremental
  -fno-incremental             Menonaktifkan kompilasi inkremental

Package Management Options:
  --fetch[=mode]               Mengambil seluruh pohon dependensi, dengan pilihan pengaturan pemuatan, lalu keluar
    needed                     (Default) Mengambil dependensi secara bertahap sesuai kebutuhan
    all                        Selalu mengambil seluruh dependensi
  --fork=[path], --fork [path] Mengganti satu atau beberapa proyek dalam pohon dependensi

Advanced Options:
  -freference-trace[=num]      Menentukan jumlah baris reference trace yang ditampilkan untuk setiap kesalahan kompilasi
  -fno-reference-trace         Menonaktifkan reference trace
  -fallow-so-scripts           Mengizinkan berkas .so berupa skrip GNU ld
  -fno-allow-so-scripts        (default) Berkas .so harus berupa berkas ELF
  --error-limit [num]          Menentukan jumlah maksimum jenis kesalahan yang berbeda
  --build-file [file]          Mengganti lokasi build.zig
  --cache-dir [path]           Mengganti lokasi direktori cache Zig
  --zig-lib=[arg]              Mengganti lokasi direktori pustaka Zig
  --seed [integer]             Menentukan nilai awal untuk pengacakan urutan penelusuran dependensi (default: acak)
  --cache-poison[=mode]        Mengatur perilaku penyimpanan konfigurasi dalam cache
      pure                     (default) Menghindari kesalahan deteksi cache
      poisoned                 Tidak menyimpan konfigurasi dalam cache
      disallowed               Menghentikan proses jika cache mengalami masalah
      ignored                  Mengabaikan masalah cache
  --print-configuration        Menampilkan konfigurasi dalam format .zon ke stdout
  --print-configuration-path   Menampilkan lokasi berkas konfigurasi biner ke stdout
  --build-id[=style]           Menyertakan build ID ke dalam biner dengan sedikit tambahan waktu pada proses linking
      fast                     Hash nonkriptografis 8 byte (COFF, ELF, WASM)
      sha1, tree               Hash kriptografis 20 byte (ELF, WASM)
      md5                      Hash 16 byte (ELF)
      uuid                     UUID acak 16 byte (ELF)
      0x[hexstring]            ID konstan dengan panjang maksimum 32 byte
      none                     (default) Tanpa build ID
  --debug-log [scope]          Mengaktifkan pencatatan debug pada compiler
  --debug-pkg-config           Menghentikan proses jika ditemukan flag pkg-config yang tidak dikenal
  --verbose-link               Menampilkan keluaran debug compiler untuk proses linking
  --verbose-air                Menampilkan keluaran debug Zig AIR
  --verbose-llvm-ir             Menampilkan keluaran debug LLVM IR
  --verbose-cimport             Menampilkan keluaran debug untuk impor C
  --verbose-cc                 Menampilkan keluaran debug kompilasi C
  --verbose-llvm-cpu-features  Menampilkan keluaran debug fitur CPU LLVM
```

Salah satu langkah yang tersedia adalah `run`, yang berfungsi untuk menjalankan aplikasi.

```
$ zig build run
All your codebase are belong to us.
Run `zig build test` to run the tests.
```

Berikut beberapa contoh skrip build yang dapat dijadikan referensi:
- [Skrip build untuk permainan OpenGL Tetris](https://github.com/andrewrk/tetris/blob/master/build.zig)
- [Skrip build untuk permainan arcade Raspberry Pi 3 bare metal](https://github.com/andrewrk/clashos/blob/master/build.zig)
- [Skrip build untuk compiler Zig](https://codeberg.org/ziglang/zig/src/branch/master/build.zig)


##### Dukungan terhadap Beragam Target

Zig menerapkan sistem tingkatan dukungan untuk menunjukkan tingkat dukungan terhadap berbagi target.

[Tabel Dukungan Zig versi 0.17](https://ziglang.org/download/0.17.0/release-notes.html#Target-Support)

[Tabel Dukungan untuk Zig pada cabang master](https://ziglang.org/intro/platform-support/)


##### Memudahkan Pengelola Paket

Meskipun Zig dikembangkan menggunakan bahasanya sendiri, proses build dari kode sumber hanya membutuhkan toolchain C/C++ sistem dan LVVM. Proses tersebut memanfaatkan tahapan build standar CMake berkat mekanisme bootstrap berbabis WebAssembly.

Bagi distribusi yang ingin menghindari penggunaan biner tertutup, tersedia panduan langkah demi langkah yang terdokumentasi dengan baik untuk membangun ulang Zig tanpa menggunakan biner.

Ke depannya, kami berharap dapat mendorong pihak ketiga untuk mengembangkan interpreter Zig menggunakan bahasa C sehingga proses tersebut dapat disederhanakan menjadi satu langkah dengan kompleksitas O(1).

Sistem build ini juga secara khusus menyediakan dukungan untuk integrasi sistem. Sebagai contoh, flag `--system <path>` dapat digunakan untuk menonaktifkan pengembalian paket sekaligus mengaktufkan seluruh opsi `-fsys=[name]`. Opsi integrasi sistem tersebut juga dapat digunakan dalam skrip build, sehingga pengelola paket dan pengembang proyek utama dapat bekerja sama dengan lebih baik. Dengan demikian, jumlah patch yang perlu dibuat oleh pengelola paket dapat dikurangi, sementara pengembang proyek utama dapat menentukan penyesuaian yang sesuai berdasarkan konfigurasi integrasi sistem.


## Example

Conain of example of code

###  code snipet 1 - Pengaturan Keamanan Saat Program Berjalan

Contoh penggunaan `@setRuntimeSafety(false)` untuk mengatur pemeriksaan keamanan saat program berjalan.

```
const std = @import("std");

pub fn main() void {
    var angka: u8 = 100;

    @setRuntimeSafety(false);
    angka += 1;

    std.debug.print("Nilai: {d}\n", .{angka});
}
```

###  code snipet 2 - Penggunaan Tipe Data Opsional

Contoh penggunaan tipe optional untuk menyimpan nilai yang memungkinkan bernilai null.

```
const std = @import("std");

pub fn main() void {
    const nama: ?[]const u8 = "Zig";

    if (nama) |nilai| {
        std.debug.print("Bahasa: {s}\n", .{nilai});
    }
}
```

###  code snipet 3 - Penanganan Kesalahan

Contoh penanganan kesalahan menggunakan `catch` ketika suatu operasi menghasilkan nilai kesalahan:

```
const std = @import("std");

pub fn main() void {
    const hasil = std.fmt.parseInt(u32, "abc", 10) catch {
        std.debug.print("Terjadi kesalahan saat membaca angka.\n", .{});
        return;
    };

    std.debug.print("Hasil: {d}\n", .{hasil});
}
```

###  code snipet 4 - Pengelolaan Memori Secara Manual

Contoh penggunaan `allocator` untuk mengalokasikan dan membebaskan memori secara manual:

```
const std = @import("std");

pub fn main() void {
    var arena = std.heap.ArenaAllocator.init(std.heap.page_allocator);
    defer arena.deinit();

    const allocator = arena.allocator();

    const data = allocator.alloc(u8, 5) catch return;
    defer allocator.free(data);

    @memcpy(data, "Zig!!");

    std.debug.print("{s}\n", .{data});
}
```

###  code snipet 5 - Evaluasi Saat Kompilasi

Contoh penggunaan `comptime` untuk melakukan evaluasi nilai pada saat proses kompilasi:

```
const std = @import("std");

fn hitung(comptime angka: u32) u32 {
    return angka * 2;
}

pub fn main() void {
    const hasil = comptime hitung(10);

    std.debug.print("Hasil: {d}\n", .{hasil});
}
```

## Security and Privacy

Zig menyediakan pemeriksaan keamanan saat program berjalan untuk mencegah perilaku tidak terdefinisi. Salah satu contohnya adalah pendeteksian integer overflow, baik saat kompilasi maupun ketika program sedang berjalan.

Pengembang dapat mengatur pemeriksaan keamanan menggunakan `@setRuntimeSafety(false)` pada bagian kode tertentu. Namun, penonaktifan pemeriksaan tersebut dapat menyebabkan operasi menghasilkan undefined behavior.

Zig juga memperlakukan kesalahan sebagai nilai yang tidak boleh diabaikan. Penanganan kesalahan dapat dilakukan menggunakan try, catch, if, dan switch.

Selain itu, Zig menyediakan fitur unreachable untuk menyatakan bahwa suatu kesalahan tidak mungkin terjadi dalam kondisi tertentu. Penggunaannya perlu diperhatikan karena dapat menyebabkan perilaku tidak terdefinisi pada mode kompilasi yang tidak mengaktifkan pemeriksaan keamanan.

Fitur stack trace dan error return trace membantu pengembang menemukan lokasi kesalahan. Modul standar Zig juga menyediakan DebugAllocator untuk mendeteksi kebocoran memori dan pembebasan memori secara berulang.

## Technical Summary

Zig menggunakan sistem manajemen memori manual. Setiap fungsi yang membutuhkan alokasi memori harus menerima parameter allocator. Zig juga menyediakan defer dan errdefer untuk membantu pengelolaan sumber daya.

Tipe data dalam Zig merupakan nilai yang harus diketahui pada saat kompilasi. Struktur data generik dapat dibuat menggunakan fungsi yang menghasilkan tipe data sebagai nilai keluarannya.

Fitur refleksi tersedia melalui fungsi bawaan @typeInfo. Zig juga mendukung eksekusi kode pada waktu kompilasi melalui comptime.

Untuk integrasi dengan C, Zig menyediakan @cImport yang memungkinkan impor tipe data, variabel, fungsi, dan makro sederhana dari bahasa C. Zig juga dapat berfungsi sebagai kompiler C dan menghasilkan pustaka yang menyediakan C ABI melalui kata kunci export.

Zig dilengkapi sistem build sendiri, mendukung Build Artifact Caching, serta menyediakan manajemen paket dan integrasi sistem.

## Spesifications

- Mode kompilasi: debug, safe, fast, dan small.

- Dukungan tipe data: Tipe data sebagai nilai pada waktu kompilasi.

- Generics: Menggunakan fungsi untuk menghasilkan tipe data.

- Refleksi: Menggunakan @typeInfo.

- Evaluasi waktu kompilasi: Menggunakan comptime.

- Manajemen memori: Manual melalui parameter allocator.

- Pengelolaan sumber daya: Menggunakan defer dan errdefer.

- Penanganan kesalahan: Menggunakan try, catch, if, switch, dan unreachable.

- Pemeriksaan keamanan: Mendukung pemeriksaan integer overflow dan runtime safety checks.

- Integrasi C: Menggunakan @cImport, C ABI, dan export.

- Kompilasi C: Dapat mengompilasi kode C menggunakan Zig.

- Kompilasi silang: Mendukung berbagai arsitektur CPU, sistem operasi, dan ABI.

- Sistem build: Menggunakan Zig Build System.

- Manajemen paket: Mendukung pengambilan dependensi dan integrasi sistem.

## Compability

Zig mendukung integrasi dan kompilasi untuk berbagai teknologi, sistem operasi, arsitektur perangkat keras, dan pustaka.

| Teknologi | Bentuk Kompatibilitas |
|-----------|-----------------------|
| C | Mengimpor fungsi, tipe data, variabel, dan makro melalui `@cimport` |
| C ABI | Mengekspor fungsi, variabel, dan tipe data supaya dapat digunakan oleh bahasa lain. |
| libc | Terintegrasi degan libc tanpa menjadikannya ketergantungan wajib. |
| musl libc | Mendukung kompilasi statis. |
| glibc | Mendukung kompilasi dinamis. |
| Clang | Zig kompatibel sebagai kompiler C. |
| WebAssembly | Mendukung penggunaan pustaka Zig melalui WebAssembly. |
| x86_64-windows | Mendukung kompilasi silang untuk Windows.|
| x86_64-macos | Mendukung kompilasi silang untuk macOS. |
| aarch64-linux | Mendukung kompilasi silang untuk Linux berbasis ARM64. |
| QEMU | Dapat diintegrasikan untuk menjalankan program dengan arsitektur berbeda dari linux, |
| Darling | Dapat diintegrasikan untuk menjalankan program macOS pada Linux. |
| Rosetta | Mendukung eksekusi program x86_64 pada macOS berbais ARM64. |
| Wine | Dapat diintegrasikan untuk menjalankan program Windows pada Linux. |
| Wasmtime | Dapat diintegrasikan untuk menjalankan biner WASI. |


## Reference

Zig Software Foundation. (n.d.). _Zig Programming Language_. https://ziglang.org/intro/
