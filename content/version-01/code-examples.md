---
date: 2026-12-28T09:00:00+07:00
title: "Contoh Code"
group: "Zig"
sorts: 4
terms: "programing"
owner: Syalwa Rahmadhani
description: "Dokumentasi bahasa pemrograman Zig yang membahas karakteristik, contoh penerapan kode, interoperabilitas dengan C, pengelolaan memori, tipe generik, penggunaan pustaka eksternal, keamanan, spesifikasi teknis, dan kompatibilitas"
---

## General

Zig merupakan bahasa pemrograman yang dirancang untuk pengembangan perangkat lunak dengan mengutamakan kesederhanaan, efisiensi, dan kontrol terhadap memori. Zig dapat digunakan untuk membuat berbagai jenis aplikasi, mulai dari program sederhana hingga perangkat lunak tingkat rendah.

Zig juga dirancang sebagai bahasa yang dapat digunakan untuk menggantikan bahasa C dalam berbagai kebutuhan pengembangan. Bahasa ini menyediakan kemampuan interoperabilitas dengan C sehingga pengembang dapat menggunakan pustaka dan kode yang sudah tersedia.

## Attribute

Beberapa karakteristik utama bahasa pemrograman Zig meliputi:

- **Sintaks sederhana:** Memiliki struktur bahasa yang ringkas dan mudah dipahami.
- **Kontrol memori:** Memberikan kendali langsung kepada pengembang dalam pengelolaan memori.
- **Tanpa Garbage Collector:** Tidak menggunakan sistem pengumpulan sampah otomatis.
- **Comptime:** Mendukung komputasi pada waktu kompilasi untuk menghasilkan kode yang lebih efisien.
- **Error Handling:** Menggunakan sistem penanganan kesalahan yang eksplisit.
- **Interoperabilitas C:** Dapat berinteraksi dengan kode dan pustaka bahasa C.
- **Cross-platform:** Mendukung kompilasi program untuk berbagai sistem operasi dan arsitektur perangkat keras.

### Hello World

Contoh sederhana untuk menampilkan teks hello world

hello-world.zig

```
const std = @import("std");
const Io = std.Io;

pub fn main(init: std.process.Init) !void {
    try Io.File.stdout().writeStreamingAll(init.io, "hello world!\n");
}
```

Shell

```
$ zig build-exe hello-world.zig
$ ./hello-world
hello world!
```

### Memanggil Fungsi dari Pustaka Eksternal

Seluruh fungsi API sistem dapat dipanggil dengan cara ini. Dengan demikian, Anda tidak perlu membuat binding pustaka untuk menghubungkannya.

windows-msgbox.zig

```
const win = @import("std").os.windows;

extern "user32" fn MessageBoxA(?win.HWND, [*:0]const u8, [*:0]const u8, u32) callconv(.winapi) i32;

pub fn main() !void {
    _ = MessageBoxA(null, "world!", "Hello", 0);
}
```

Shell

```
$ zig test windows-msgbox.zig
All 0 tests passed.
```


### Mendeteksi Kebocoran Memori

Dengan menggunakan `std.heap.DebugAllocator`, Anda dapat melacak operasi pembebasan memori ganda serta kebocoran memori.

memory-leak.zig

```
const std = @import("std");

pub fn main() !void {
    var debug_allocator = std.heap.DebugAllocator(.{}){};
    defer std.debug.assert(debug_allocator.deinit() == .ok);

    const gpa = debug_allocator.allocator();

    const u32_ptr = try gpa.create(u32);
    _ = u32_ptr; // mencegah munculnya kesalahan variabel yang tidak digunakan

    // Ups, saya lupa membebaskan memori!
}
```

Shell

```
$ zig build-exe memory-leak.zig
$ ./memory-leak
error(DebugAllocator): memory address 0x7f16359a0000 leaked:
/home/ci/.cache/act/a7ce28c0c23a3699/hostexecutor/zig-code/samples/memory-leak.zig:9:35: 0x11e87b4 in main (memory-leak.zig)
    const u32_ptr = try gpa.create(u32);
                                  ^
/home/ci/deps/zig-x86_64-linux-0.17.0/lib/std/start.zig:788:64: 0x11e8eb6 in callMain (std.zig)
    if (fn_info.param_types.len == 0) return wrap(root.main());
                                                               ^
/home/ci/deps/zig-x86_64-linux-0.17.0/lib/std/start.zig:248:5: 0x11e86e1 in _start (std.zig)
    asm volatile (switch (native_arch) {
    ^

thread 34041 panic: reached unreachable code
/home/ci/deps/zig-x86_64-linux-0.17.0/lib/std/debug.zig:442:14: 0x1029e99 in assert (std.zig)
    if (!ok) unreachable; // assertion failure
             ^
/home/ci/.cache/act/a7ce28c0c23a3699/hostexecutor/zig-code/samples/memory-leak.zig:5:27: 0x11e8866 in main (memory-leak.zig)
    defer std.debug.assert(debug_allocator.deinit() == .ok);
                          ^
/home/ci/deps/zig-x86_64-linux-0.17.0/lib/std/start.zig:788:64: 0x11e8eb6 in callMain (std.zig)
    if (fn_info.param_types.len == 0) return wrap(root.main());
                                                               ^
/home/ci/deps/zig-x86_64-linux-0.17.0/lib/std/start.zig:248:5: 0x11e86e1 in _start (std.zig)
    asm volatile (switch (native_arch) {
    ^
(process terminated by signal)
```



### Interoperabilitas dengan C

Contoh penggunaan berkas header C serta penghubung program dengan pustaka libc dan raylib.

c-interop.zig

```
// kompilasi dengan `zig build-exe c-interop.zig -lc -lraylib`
const ray = @cImport({
    @cInclude("raylib.h");
});

pub fn main() void {
    const screenWidth = 800;
    const screenHeight = 450;

    ray.InitWindow(screenWidth, screenHeight, "raylib [core] example - basic window");
    defer ray.CloseWindow();

    ray.SetTargetFPS(60);

    while (!ray.WindowShouldClose()) {
        ray.BeginDrawing();
        defer ray.EndDrawing();

        ray.ClearBackground(ray.RAYWHITE);
        ray.DrawText("Hello, World!", 190, 200, 20, ray.LIGHTGRAY);
    }
}
```


### Zigg Zagg

Zig dirancang supaya optimal untuk menyelesaikan wawancara pemrograman (meskipun sebenarnya tidak).

ziggzagg.zig

```
const std = @import("std");

pub fn main() !void {
    var i: usize = 1;
    while (i <= 16) : (i += 1) {
        if (i % 15 == 0) {
            std.log.info("ZiggZagg", .{});
        } else if (i % 3 == 0) {
            std.log.info("Zigg", .{});
        } else if (i % 5 == 0) {
            std.log.info("Zagg", .{});
        } else {
            std.log.info("{d}", .{i});
        }
    }
}
```

Shell

```
$ zig build-exe ziggzagg.zig
$ ./ziggzagg
info: 1
info: 2
info: Zigg
info: 4
info: Zagg
info: Zigg
info: 7
info: 8
info: Zigg
info: Zagg
info: 11
info: Zigg
info: 13
info: 14
info: ZiggZagg
info: 16
```


### Tipe Generik

Dalam Zig, tipe data merupakan nilai `comptime`. Kita dapat memanfaatkan fungsi yang menghasilkan sebuah tipe untuk membangun algoritma dan struktur data generik. Pada contoh berikut, dibuat sebuah antrean (_queue_) generik sederhana sekaligus pengujian untuk memastikan perilakunya berjalan sesuai harapan.

generic-type.zig

```
const std = @import("std");

pub fn Queue(comptime Child: type) type {
    return struct {
        const Self = @This();
        const Node = struct {
            data: Child,
            next: ?*Node,
        };
        gpa: std.mem.Allocator,
        start: ?*Node,
        end: ?*Node,

        pub fn init(gpa: std.mem.Allocator) Self {
            return Self{
                .gpa = gpa,
                .start = null,
                .end = null,
            };
        }
        pub fn enqueue(self: *Self, value: Child) !void {
            const node = try self.gpa.create(Node);
            node.* = .{ .data = value, .next = null };
            if (self.end) |end| end.next = node //
            else self.start = node;
            self.end = node;
        }
        pub fn dequeue(self: *Self) ?Child {
            const start = self.start orelse return null;
            defer self.gpa.destroy(start);
            if (start.next) |next|
                self.start = next
            else {
                self.start = null;
                self.end = null;
            }
            return start.data;
        }
    };
}

test "queue" {
    var int_queue = Queue(i32).init(std.testing.allocator);

    try int_queue.enqueue(25);
    try int_queue.enqueue(50);
    try int_queue.enqueue(75);
    try int_queue.enqueue(100);

    try std.testing.expectEqual(int_queue.dequeue(), 25);
    try std.testing.expectEqual(int_queue.dequeue(), 50);
    try std.testing.expectEqual(int_queue.dequeue(), 75);
    try std.testing.expectEqual(int_queue.dequeue(), 100);
    try std.testing.expectEqual(int_queue.dequeue(), null);

    try int_queue.enqueue(5);
    try std.testing.expectEqual(int_queue.dequeue(), 5);
    try std.testing.expectEqual(int_queue.dequeue(), null);
}
```

Shell

```
$ zig test generic-type.zig
1/1 generic-type.test.queue...OK
All 1 tests passed.
```

### Menggunakan cURL dari Zig

curl.zig

```
// kompilasi dengan `zig build-exe zig-curl-test.zig --library curl --library c $(pkg-config --cflags libcurl)`
const std = @import("std");
const cURL = @cImport({
    @cInclude("curl/curl.h");
});

pub fn main(init: std.process.Init) !void {
    const arena = init.arena.allocator();

    // inisialisasi curl secara global atau hentikan proses jika gagal
    if (cURL.curl_global_init(cURL.CURL_GLOBAL_ALL) != cURL.CURLE_OK)
        return error.CURLGlobalInitFailed;
    defer cURL.curl_global_cleanup();

    // inisialisasi easy handle curl atau hentikan proses jika gagal
    const handle = cURL.curl_easy_init() orelse return error.CURLHandleInitFailed;
    defer cURL.curl_easy_cleanup(handle);

    var response_buffer = std.ArrayList(u8).init(arena);

    // tidak terlalu diperlukan saat menggunakan arena allocator, tetapi
    // tetap penting jika implementasi allocator mengalami perubahan
    defer response_buffer.deinit();

    // mengatur opsi curl
    if (cURL.curl_easy_setopt(handle, cURL.CURLOPT_URL, "https://ziglang.org") != cURL.CURLE_OK)
        return error.CouldNotSetURL;

    // mengatur fungsi callback untuk penulisan data
    if (cURL.curl_easy_setopt(handle, cURL.CURLOPT_WRITEFUNCTION, writeToArrayListCallback) != cURL.CURLE_OK)
        return error.CouldNotSetWriteCallback;
    if (cURL.curl_easy_setopt(handle, cURL.CURLOPT_WRITEDATA, &response_buffer) != cURL.CURLE_OK)
        return error.CouldNotSetWriteCallback;

    // menjalankan permintaan
    if (cURL.curl_easy_perform(handle) != cURL.CURLE_OK)
        return error.FailedToPerformRequest;

    std.log.info("Menerima respons sebanyak {d} byte", .{response_buffer.items.len});
    std.debug.print("{s}\n", .{response_buffer.items});
}

fn writeToArrayListCallback(data: *anyopaque, size: c_uint, nmemb: c_uint, user_data: *anyopaque) callconv(.C) c_uint {
    var buffer: *std.ArrayList(u8) = @ptrCast(@alignCast(user_data));
    var typed_data: [*]u8 = @ptrCast(data);
    buffer.appendSlice(typed_data[0 .. nmemb * size]) catch return 0;
    return nmemb * size;
}
```

## Example 

###  code snipet 1 - Menggunakan Fungsi `print`

Contoh program sederhana untuk menampilkan teks menggunakan fungsi `print`:

```
const std = @import("std");

pub fn main() void {
    std.debug.print("Halo, Zig!\n", .{});
}
```

###  code snipet 2 - Menggunakan Perulangan

Contoh penggunaan perualangan `while` untuk menampilkan angka secara berurutan:

```
const std = @import("std");

pub fn main() void {
    var angka: usize = 1;

    while (angka <= 5) : (angka += 1) {
        std.log.info("Angka: {d}", .{angka});
    }
}
```

###  code snipet 3 - Menggunakan Fungsi

Contoh pembuatan dan pemanggilan fungsi sederhana untuk menghitung penjumlahan dua bilangan:

```
const std = @import("std");

fn jumlah(a: i32, b: i32) i32 {
    return a + b;
}

pub fn main() void {
    const hasil = jumlah(10, 15);
    std.log.info("Hasil penjumlahan: {d}", .{hasil});
}
```


###  code snipet 4 - Menggunakan Array

Contoh penggunaan array untuk menyimpan beberapa nilai bilangan dan menampilkannya melalui perulangan:

```
const std = @import("std");

pub fn main() void {
    const angka = [_]i32{ 10, 20, 30, 40, 50 };

    for (angka) |nilai| {
        std.log.info("Nilai: {d}", .{nilai});
    }
}
```

###  code snipet 5 - Menggunakan Tipe Generik

Contoh penggunaan `comptime` untuk membuat fungsi yang dapat menerima berbagai tipe data:

```
const std = @import("std");

fn tampilkan(comptime T: type, nilai: T) void {
    std.log.info("Nilai: {any}", .{nilai});
}

pub fn main() void {
    tampilkan(i32, 100);
    tampilkan(f64, 25.5);
    tampilkan(bool, true);
}
```

## Security and Privacy

Zig menyediakan beberapa mekanisme yang mendukung keamanan dan keandalan program, antara lain:
- **Memory Safety:** Membantu mendeteksi kesalahan pengelolaan memori melalui pemeriksaan tertentu saat pengembangan dan pengujian.
_ **Error Handling:** Mengharuskan pengembang menangani kemungkinan kesalahan secara eksplisit.
_ **Safety Checks:** Menyediakan pemeriksaan keamanan seperti deteksi akses indeks di luar batas array dalam mode keamanan.
_ **Undefined Behavior:** Berupaya mengurangi perilaku program yang tidak terdefinisi melalui pemeriksaan saat runtime dan kompilasi.
- **Kontrol Memori:** Memberikan tanggung jawab pengelolaan memori kepada pengembang tanpa bergantung pada garbage collector.

## Technical Summary

Zig merupakan bahasa pemrograman terkompilasi yang menggunakan compiler untuk menghasilkan kode mesin. Bahasa ini memiliki beberapa kemampuan teknis, yaitu:
- Mendukung kompilasi native untuk berbagai platform.
- Menyediakan komputasi pada waktu kompilasi melalui fitur comptime.
- Mendukung penggunaan pointer dan pengelolaan memori secara manual.
- Memiliki sistem tipe data yang eksplisit.
- Mendukung integrasi dengan bahasa C.
- Menyediakan fasilitas untuk mendeteksi kebocoran memori.
- Mendukung pembuatan pustaka dan aplikasi dengan performa tinggi.

## Spesifications

| Komponen | Spesifikasi |
|----------|-------------|
| Nama teknologi | Zig |
| Jenis teknologi | Bahasa pemrograman |
| Paradigma | Imperatif dan prosedural |
| Tipe bahasa | Statically typed |
| Sistem kompilasi | Compiled |
| Pengelolaan memori | Manual |
| Garbage collector | Tidak tersedia |
| Compiler | Zig compiler |
| Interoperabilitas | Mendukung bahasa C |
| Ekstensi file | `.zig` |
| Lisensi | MIT |

## Compability

Zig mendukung berbagai target kompilasi yang memungkinkan program dijalankan pada beragam sistem operasi dan arsitektur perangkat keras. Selain itu, Zig dapat digunakan bersama bahasa C melalui fitur interoperabilitas.

| Teknologi | Kompabilitas | Keterangan |
|-----------|--------------|-----------|
| C | Didukung | Dapat menggunakan pustaka dan kode C. |
| Linux | Didukung | Mendukung kompilasi untuk sistem operasi Linux. |
| Windows | Didukung | Mendukung kompilasi untuk sistem operasi Windows. |
| macOS | Didukung | Mendukung kompilasi untuk sistem operasi macOS. |
| WebAssembly | Didukung | Mendukung kompilasi ke target WebAssembly. |
| x86_64 | Didukung | Mendukung arsitektur prosesor 64-bit. |
| ARM64 | Didukung | Mendukung arsitektur ARM64-bit. |

## Reference

Zig Software Foundation. (n.d.). _Zig Programming Language_. https://ziglang.org/intro/
