---
date: 2026-12-28T09:00:00+07:00
title: "Dukungan Platform Zig"
group: "Zig"
sorts: 3
terms: "programming"
owner: Syalwa Rahmadhani
description: "Dokumentasi mengenai dukungan platform Zig yang mencakup sistem tingkatan dukungan, tabel kompatibilitas arsitektur dan sistem operasi, persyaratan versi minimum, serta daftar platform tambahan."
---

## General

Zig mendukung berbagai jenis arsitektur dan sistem operasi. Bagian Tabel Dukungan dan Platform Tambahan memuat daftar target yang dapat digunakan Zig untuk membangun program. Sementara itu, bagian README zig-bootstrap menjelaskan target yang dapat digunakan untuk melakukan kompilasi silang compiler Zig supaya dapat dijalankan pada platform tertentu.

## Attribute

### Sistem Tingkatan

Tingkat dukungan Zig terhadap berbagai target secara umum dibagi menjadi empat tingkatan, dengan Tier 1 sebagai tingkat dukungan tertinggi. Target Tier 1 ditujukan supaya seluruh pengujian dapat berjalan tanpa ada yang dinonaktifkan. Ketentuan ini nantinya akan menjadi persyaratan untuk rilis Zig setelah versi 1.0.0.

#### Tier 1
- Seluruh fitur bahasa yang tidak bersifat eksperimental dipastikan dapat berfungsi dengan baik pada target ini.
- Compiler mampu menghasilkan kode mesin untuk target ini tanpa bergantung pada LLVM.
- Fuzzer terintegrasi dapat digunakan pada target ini (jika tersedia).

#### Tier 2
- Abstraksi lintas platform pada pustaka standar telah memiliki implementasi untuk target ini.
- Kegagalan pernyataan (_failed assertions_) dan kerusakan program (_crashes_) dapat menghasilkan _stack trace_ pada target ini.
- libc tersedia untuk target ini, termasuk ketika melakukan kompilasi silang (jika berlaku).
- Mesin integraso berkelanjutan (_continuous intergration_) menjalankan pengujian modul untuk target ini pada setiap porses _push_.

#### Tier 3
- Compiler mampu menghasilkan kode mesin untuk target ini dengan bantuan backend eksternal, seperti LLVM.
- Linker dapat menghasilkan berkas objek, pustaka, dan berkas executable untuk target ini.

#### Tier 4
- Compiler mampu menghasilkan kode assembly atau kode sumber C untuk target ini.

## Example
###  code snipet 1 - Menampilkan Informasi Target Kompilasi

Contoh untuk menggunakan modul `builtin` untuk mengetahui arsitektur dan sistem operasi target tempat program dikompilasi

```
const std = @import("std");
const builtin = @import("builtin");

pub fn main() void {
    std.debug.print("Architecture: {s}\n", .{
        @tagName(builtin.target.cpu.arch),
    });

    std.debug.print("Operating System: {s}\n", .{
        @tagName(builtin.target.os.tag),
    });

    std.debug.print("Target ABI: {s}\n", .{
        @tagName(builtin.target.abi),
    });
}
```

###  code snipet 2 - Menentukan Target Kompilasi

Contoh menunjukkan proses kompilasi program untuk beberapa target berbeda

Kompilasi untuk Linux x86_64

```
zig build-exe main.zig -target x86_64-linux
```

Kompilasi untuk Windows x86_64

```
zig build-exe main.zig -target x86_64-windows
```

Kompilasi untuk macOS ARM64

```
zig build-exe main.zig -target aarch64-macos
```

Kompilasi untuk FreeBSD ARM64

```
zig build-exe main.zig -target aarch64-freebsd
```

###  code snipet 3 - Melakukan Kompilasi Silang

Zig mendukung kompilasi silang sehingga program dapat dikompilasi untuk platform yang berbeda dari sistem tempat compiler dijalankan

Contoh membuat program untuk Linux

```
zig build-exe main.zig \
    -target x86_64-linux \
    -O ReleaseFast \
    -femit-bin=main-linux
```

###  code snipet 4 - Menggunakan Fitur Berdasarkan Sistem Operasi

Contoh untuk menentukan implementasi kode berdasarkan sistem operasi yang menjadi target

```
const std = @import("std");
const builtin = @import("builtin");

pub fn main() void {
    if (builtin.target.os.tag == .windows) {
        std.debug.print("Target platform: Windows\n", .{});
    } else if (builtin.target.os.tag == .linux) {
        std.debug.print("Target platform: Linux\n", .{});
    } else if (builtin.target.os.tag == .macos) {
        std.debug.print("Target platform: macOS\n", .{});
    } else {
        std.debug.print("Target platform lainnya\n", .{});
    }
}
```

###  code snipet 5 - Memeriksa Daftar Target Platform Zig

Contoh untuk melihat bantuan perintah kompilasi

```
zig build-exe --help
```

## Security and Privacy
--

## Technical Summary
--

## Specifications

Pustaka standar Zig menetapkan persyaratan versi minimum untuk beberapa sistem operasi yang didukung. Persyaratan tersebut juga berlaku terhadap kompiler Zig itu sendiri:

| Sistem Operasi | Versi |
|----------------|-------|
| Darwin | 15.0+ |
| DragoFly BSD | 6.4+ |
| FreeBSD | 14.0+ |
| Linux | 5.10+ |
| NetBSD | 10.1+ |
| OpenBSD | 7.9+ |
|Windows | 1809+ |

## Compability

### Tabel Dukungan

Pada tabel berikut, simbol ✅ menunjukkan dukungan penuh, ❌ menunjukkan tidak adanya dukungan, sedangkan ⚠️ menandakan dukungan sebagian, misalnya hanya berlaku untuk beberapa subtarget atau masih terdapat masalah tertentu yang telah diketahui. Simbol ❔ menunjukkan bahwa status dukungannya belum diketahui secara pasti, biasanya karena target tersebut jarang diuji. Arahkan kursor ke ikon lainnya untuk melihat informasi lebih lanjut.

Target yang ditandai dengan simbol 🪦 termasuk kategori usang. Compiler dan pustaka standar Zig masih berupaya memberikan dukungan terhadap target tersebut, tetapi dukungannya diperkirakan akan dihentikan pada masa mendatang.

| Tier | Target | Code Gen. | Linker | Lang. Feat. | Std. Lib. | Stack Traces | Fuzzer | libc | Cl |
| -----|---------|-----------|-------|-------------|------------|-------------|-------|-----|--------|
| 1 | `x86_64-linux` | 🖥️⚡| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 2 | `aarch64-freebsd` | 🖥️🛠️| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 2 | `aarch64[be]-linux` | 🖥️🛠️| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 2 | `aarch64-maccatalyst` | 🖥️🛠️| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 2 | `aarch64-macos` | 🖥️🛠️| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 2 | `aarch64[be]-netbsd | 🖥️🛠️| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 2 | `aarch64-openbsd` | 🖥️🛠️| ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| 2 | `aarch64-windows` | 🖥️🛠️| ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| 2 | `arm-freebsd` | 🖥️🛠️| ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| 2 | `arm[eb]-linux` | 🖥️🛠️| ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| 2 | `arm[eb]-netbsd` | 🖥️🛠️| ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ⚠️ |
| 2 | `arm-openbsd` | 🖥️🛠️| ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ⚠️ |
| 2 | `hexagon-linux` | 🖥️🛠️| ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| 2 | `looganarch32-linux` | 🖥️🛠️| ✅ | ❔ | ✅ | ✅ | ❌ | ✅ | ⚠️ |
| 2 | `looganarch64-linux` | 🖥️🛠️| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 2 | `mips[el]-linux` | 🖥️	| ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| 2 | `mips[el]-netbsd` | 🖥️	| ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ⚠️ |
| 2 | `mips64[el]-linux` | 🖥️	| ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| 2 | `mips64[el]-netbsd | 🖥️	| ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ⚠️ |
| 2 | `mips64-openbsd` | 🖥️	| ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ⚠️ |
| 2 | `powerpc-linux` | 🖥️	| ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ⚠️ |
| 2 | `powerpc-netbsd` | 🖥️	| ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ⚠️ |
| 2 | `powerpc-openbsd` | 🖥️	| ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ⚠️ |
| 2 | `powerpc64[le]-freebsd` | 🖥️	| ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ⚠️ |
| 2 | `powerpc64[le]-linux` | 🖥️	| ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| 2 | `powerpc64-openbsd` | 🖥️	| ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ⚠️ |
| 2 | `riscv32-linux` | 🖥️	| ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | 
| 2 | `riscv32-netbsd` | 🖥️	| ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ⚠️ |
| 2 | `riscv64-freebsd` | 🖥️🛠️| ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ⚠️ |
| 2 | `riscv64-linux` | 🖥️🛠️| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 2 | `riscv64-netbsd` | 🖥️🛠️| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️|
| 2 | `riscv64-openbsd` | 🖥️🛠️| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ |
| 2 | `s390-linux` | 🖥️	| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 2 | `sparc64-linux | 🖥️🛠️| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | 
| 2 | `thumb[eb]-linux` | 🖥️ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| 2 | `wasm32-wasi` | 🖥️🛠️ | ✅ | ✅ | ✅ | ⚠️ | ❌ | ✅ | ✅ |
| 2 | `x86-linux` | 🖥️ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| 2 | `x86-netbsd` | 🖥️ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| 2 | `x86-openbsd` | 🖥️ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ⚠️ |
| 2 🪦 | `x86-windows` | 🖥️ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| 2 | `x86_64-freebsd` | 🖥️🛠️ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 2 🪦 | `x86_64-maccatalyst` | 🖥️⚡ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ |
| 2 🪦 | `x86_64-macos` | 🖥️⚡ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ |
| 2 | `x86_64-netbsd` | 🖥️🛠️ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 2 | `x86_64-openbsd` | 🖥️🛠️ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| 2 | `x86_64-windows` | 🖥️🛠️ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| 3 | `aarch64-haiku` | 🖥️🛠️ | ✅ | ✅ | ✅ | ✅ | ❔ | ❌️ | ❌️ |
| 3 | `aarch64-ios` | 🖥️🛠️ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌️ | ❌️ |
| 3 | `aarch64-serenity` | 🖥️🛠️ | ✅ | ✅ | ✅ | ✅ | ❔ | ❌️ | ❌️ |
| 3 | `aarch64-tvos` | 🖥️🛠️ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌️ | ❌️ |
| 3 | `aarch64-visionos` | 🖥️🛠️ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌️ | ❌️ |
| 3 | `aarch64-watchos` | 🖥️🛠️ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌️ | ❌️ |
| 3 | `arm-haiku` | 🖥️ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌️ | ❌️ |
| 3 | `mipsf64[el]-linux` | 🖥️ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ |
| 3 | `mipsf64n8[el]-linux` | 🖥️ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ |
| 3 | `mipsn8[el]-linux` | 🖥️ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ |
| 3 | `mipsr6[el]-linux` | 🖥️ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ |
| 3 | `mips64n8[el]-linux` | 🖥️ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| 3 | `mips64r6[el]-linux` | 🖥️ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| 3 | `riscv64-haiku` | 🖥️🛠️ | ✅ | ✅ | ✅ | ✅ | ❔ | ❌️ | ❌️ |
| 3 | `riscv64-serenity` | 🖥️🛠️ | ✅ | ✅ | ✅ | ✅ | ❔ | ❌️ | ❌️ |
| 3 | `sparc64-openbsd` | 🖥️🛠️ | ✅ | ✅ | ✅ | ❌️ | ❌ | ✅ | ⚠️ |
| 3 🪦 | `thumb-windows` | 🖥️ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌️ |
| 3 | `wasm64-wasi` | 🖥️🛠️ | ✅ | ❔ | ❌️ | ⚠️ | ❌ | ❌️ | ❌️ |
| 3 | `x86_64-dragonfly` | 🖥️🛠️ | ✅ | ✅ | ✅ | ✅ | ❔ | ❌️ | ❌️ |
| 3 | `x86_64-haiku` | 🖥️⚡ | ✅ | ✅ | ✅ | ✅ | ❔ | ❌️ | ❌️ |
| 3 | `x86_64-illumos` | 🖥️🛠️ | ✅ | ✅ | ✅ | ✅ | ❔ | ❌️ | ❌️ |
| 3 | `x86_64-serenity` | 🖥️⚡ | ✅ | ✅ | ✅ | ✅ | ❔ | ❌️ | ❌️ |
| 4 | `alpha-linux` | 📄 | ❌️ | ❔ | ✅ | ✅ | ❌ | ❌️ | ❌️ |
| 4 | `alpha-netbsd` | 📄 | ❌️ | ❔ | ✅ | ✅ | ❌ | ❌️ | ❌️ |
| 4 | `alpha-openbsd` | 📄 | ❌️ | ❔ | ✅ | ✅ | ❌ | ❌️ | ❌️ |
| 4 | `arc[eb]-linux` | 📄 | ❌️ | ❔ | ✅ | ✅ | ❌ | ✅ | ❌️ |
| 4 | `csky-linux` | 🖥️ | ❌️ | ❔ | ✅ | ✅ | ❌ | ✅ | ❌️ |
| 4 | `hppa-linux` | 📄 | ❌️ | ❔ | ❌️ | ❌️ | ❌ | ❌️ | ❌️ |
| 4 | `hppa-netbsd` | 📄 | ❌️ | ❔ | ✅ | ❌️ | ❌ | ❌️ | ❌️ |
| 4 | `hppa-openbsd` | 📄 | ❌️ | ❔ | ✅ | ❌️ | ❌ | ❌️ | ❌️ |
| 4 | `hppa64-linux` | 📄 | ❌️ | ❔ | ❌️ | ❌️ | ❌ | ❌️ | ❌️ |
| 4 | `m68k-linux` | 🖥️ | ❌️ | ❔ | ✅ | ✅ | ❌ | ✅ | ❌️ |
| 4 | `m68k-netbsd` | 🖥️ | ❌️ | ❔ | ✅ | ✅ | ❌ | ✅ | ❌️ |
| 4 | `m88k-openbsd` | 📄 | ❌️ | ❔ | ✅ | ✅ | ❌ | ❌️ | ❌️ |
| 4 | `microblaze[el]-linux` | 📄 | ❌️ | ❔ | ✅ | ❌️ | ❌ | ❌️ | ❌️ |
| 4 | `mipsf32[el]-linux` | 📄 | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ |
| 4 | `mipsf32[el]-netbsd` | 📄 | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ |
| 4 | `or1k-linux` | 📄 | ❌️ | ❔ | ✅ | ✅ | ❌ | ❌️ | ❌️ |
| 4 | `sh[eb]-linux` | 📄 | ❌️ | ❔ | ✅ | ❌️ | ❌ | ❌️ | ❌️ |
| 4 | `sh[eb]-netbsd` | 📄 | ❌️ | ❔ | ✅ | ❌️ | ❌ | ❌️ | ❌️ |
| 4 | `sh-openbsd` | 📄 | ❌️ | ❔ | ✅ | ❌️ | ❌ | ❌️ | ❌️ |
| 4 | `sparc-linux` | 🖥️ | ❌️ | ❔ | ✅ | ✅ | ❌ | ✅ | ❌️ |
| 4 | `sparc-netbsd` | 🖥️ | ❌️ | ❔ | ✅ | ❌️ | ❌ | ✅ | ❌️ |
| 4 | `sparc64-netbsd` | 🖥️🛠️ | ⚠️ | ✅ | ✅ | ❌️ | ✅ | ✅ | ❌️ |
| 4 | `xtensa[eb]-linux` | 🖥️ | ❌️ | ❔ | ✅ | ❌️ | ❌ | ❌️ | ❌️ |



### Platform Tambahan

Zig juga menyediakan tingkat dukungan yang beragam untuk sejumlah target berikut. Namun, sistem pengelompokan berdasarkan tier tidak sepenuhnya berlaku untuk platform-platform tersebut:
- `aarch64-driverkit`
- `aarch64-freestanding`
- `aarch64-fuchsia`
- `aarch64-hurd`
- `aarch64-managarm`
- `aarch64-rtems`
- `aarch64-switch`
- `aarch64-uefi`
- `aarch64be-freestanding`
- `alpha-freestanding`
- `amdgcn-amdhsa`
- `arc-freestanding`
- `arceb-freestanding`
- `arm-freestanding`
- `armeb-freestanding`
- `arm-3ds`
- `arm-fuchsia`
- `arm-gba`
- `arm-rtems`
- `arm-switch`
- `arm-uefi`
- `arm-vita`
- `avr-freestanding`
- `bpfeb-freestanding`
- `bpfel-freestanding`
- `csky-freestanding`
- `ez80-freestanding`
- `ez80-tios`
- `hexagon-freestanding`
- `hppa-freestanding`
- `hppa64-freestanding`
- `kvx-freestanding`
- `lanai-freestanding`
- `loongarch32-freestanding`
- `loongarch32-uefi`
- `loongarch64-freestanding`
- `loongarch64-uefi`
- `m68k-freestanding`
- `m68k-rtems`
- `m88k-freestanding`
- `microblaze-freestanding`
- `microblazeel-freestanding`
- `mips-freestanding`
- `mips-rtems`
- `mipsel-freestanding`
- `mipsel-psp`
- `mipsel-psx`
- `mipsel-rtems`
- `mipsf32-freestanding`
- `mipsf32-rtems`
- `mipsf32el-freestanding`
- `mipsf32el-rtems`
- `mipsf64-freestanding`
- `mipsf64el-freestanding`
- `mipsf64n8-freestanding`
- `mipsf64n8el-freestanding`
- `mipsn8-freestanding`
- `mipsn8el-freestanding`
- `mipsr6-freestanding`
- `mipsr6el-freestanding`
- `mips64-freestanding`
- `mips64el-freestanding`
- `mips64n8-freestanding`
- `mips64n8el-freestanding`
- `mips64r6-freestanding`
- `mips64r6el-freestanding`
- `msp430-freestanding`
- `nvptx-cuda`
- `nvptx-nvcl`
- `nvptx64-cuda`
- `nvptx64-nvcl`
- `or1k-freestanding`
- `powerpc-freestanding`
- `powerpc-rtems`
- `powerpc-wiiu`
- `powerpcle-freestanding`
- `powerpc64-freestanding`
- `powerpc64-ps3`
- `powerpc64-rtems`
- `powerpc64le-freestanding`
- `propeller-freestanding`
- `riscv32-freestanding`
- `riscv32-rtems`
- `riscv32-uefi`
- `riscv32be-freestanding`
- `riscv64-freestanding`
- `riscv64-fuchsia`
- `riscv64-hurd`
- `riscv64-managarm`
- `riscv64-rtems`
- `riscv64-uefi`
- `riscv64be-freestanding`
- `s390x-freestanding`
- `sh-freestanding`
- `sheb-freestanding`
- `sparc-freestanding`
- `sparc-rtems`
- `sparc64-freestanding`
- `spirv32-opencl`
- `spirv32-opengl`
- `spirv32-vulkan`
- `spirv64-amdhsa`
- `spirv64-opencl`
- `spirv64-vulkan`
- `spork8-freestanding`
- `thumb-freestanding`
- `thumb-fuchsia`
- `thumb-gba`
- `thumb-rtems`
- `thumb-vita`
- `thumbeb-freestanding`
- `thumbeb-rtems`
- `ve-freestanding`
- `wasm32-emscripten`
- `wasm32-freestanding`
- `wasm64-emscripten`
- `wasm64-freestanding`
- `x86-freestanding`
- `x86-rtems`
- `x86-uefi`
- `x86_16-freestanding`
- `x86_64-driverkit`
- `x86_64-freestanding`
- `x86_64-fuchsia`
- `x86_64-hurd`
- `x86_64-managarm`
- `x86_64-plan9`
- `x86_64-ps4`
- `x86_64-ps5`
- `x86_64-rtems`
- `x86_64-uefi`
- `x86c16-freestanding`
- `xcore-freestanding`
- `xtensa-freestanding`
- `xtensaeb-freestanding`
- `z80-freestanding`
- `z80-tios`

## Reference

Zig Software Foundation. (n.d.). _Zig Programming Language_. https://ziglang.org/intro/
