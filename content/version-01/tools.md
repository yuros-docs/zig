---
date: 2026-12-28T09:00:00+07:00
title: "Perangkat Pendukung Bahasa Pemrograman Zig"
group: "Zig"
sorts: 6
terms: "programing"
owner: Syalwa Rahmadhani
description: "Dokumentasi mengenai server bahasa dan editor teks yang mendukung pengembangan bahasa pemrograman Zig."
---

## General

Perangkat pendukung Zig terdiri dari server bahasa dan editor teks yang membantu proses pengembangan program.

## Attribute

### Language Servers

Server bahasa merupakan alat yang dapat digunakan pada berbagai editor untuk menyediakan fitur penyorotan sintaks, pelengkapan otomatis, dan berbagai fitur lainnya.

- [zigtools/zls](https://github.com/zigtools/zls)

### Text Editors

Perangkat khusus editor teks yang sebagian besar berfungsi untuk mendukung penyorotan sintaks.

- **VS Code**
  - [ziglang/vscode-zig](https://codeberg.org/ziglang/vscode-zig)
- **Visual Studio**
  - [ZigVS](https://marketplace.visualstudio.com/items?itemName=LuckystarStudio.ZigVS)
- **Sublime Text**
  - [ziglang/sublime-zig-language](https://codeberg.org/ziglang/sublime-zig-language)
- **Vim**
  - [ziglang/zig.vim](https://codeberg.org/ziglang/zig.vim)
- **Emacs**
  - [ziglang/zig-mode](https://codeberg.org/ziglang/zig-mode)
- **Kate**
  - [ziglang/kde-syntax-highlighting](https://codeberg.org/ziglang/kde-syntax-highlighting)
- **JetBrains family (IntelliJ IDEA, Fleet)**
  - [ZigBrains](https://plugins.jetbrains.com/plugin/22456-zigbrains)
  - [Zig Fleet Plugin](https://plugins.jetbrains.com/plugin/26070-zig)

## Example
###  code snipet 1 - Mengunduh dan Menjalankan ZLS

Contoh proses mengunduh dan menjalankan ZLS melalui terminal.

Mengunduh ZLS dari repositori resminya

```
git clone https://github.com/zigtools/zls.git
```

Masuk ke direktori ZLS

```
cd zls
```

Mengompilasi ZLS

```
zig build -Doptimize=ReleaseFast
```

Menjalankan ZLS

```
./zig-out/bin/zls
```

###  code snipet 2 - Mengaktifkan Dukungan Zig pada VS Code

VS Code dapat digunakan untuk mengembangkan program Zig dengan memasang ekstensi vscode-zig. Ekstensi tersebut menyediakan dukungan bahasa dan integrasi dengan ZLS.

```
{
    "zig.path": "zig",
    "zig.zls.path": "zls",
    "editor.formatOnSave": true,
    "[zig]": {
        "editor.defaultFormatter": "ziglang.vscode-zig"
    }
}
```

###  code snipet 3 - Menggunakan Fitur Language Server

Setelah ZLS terhubung dengan editor yang mendukung LSP, pengembang dapat memperoleh fitur seperti code completion, hover information, dan go to definition.

```
const std = @import("std");

fn calculate(a: i32, b: i32) i32 {
    return a + b;
}

pub fn main() void {
    const result = calculate(10, 20);

    std.debug.print(
        "Result: {}\n",
        .{result},
    );
}
```

###  code snipet 4 -Mengaktifkan Penyorotan Sintaks pada Vim

Vim menyediakan dukungan bahasa Zig melalui konfigurasi sintaks yang tersedia pada repositori zig.vim. Dukungan tersebut membantu editor mengenali elemen bahasa Zig ketika menampilkan kode.

Contoh konfigurasi pada file .vimrc:

Mengaktifkan filetype detection

```
filetype plugin indent on
```

Mengaktifkan syntax highlighting

```
syntax on
```

Mengatur file Zig sebagai tipe file Zig

```
autocmd BufRead,BufNewFile *.zig set filetype=zig
```

Mengatur indentasi

```
autocmd FileType zig setlocal shiftwidth=4
autocmd FileType zig setlocal tabstop=4
autocmd FileType zig setlocal expandtab
```

###  code snipet 5 - Memformat Kode Zig Menggunakan Zig Formatter

Selain menggunakan fitur editor, Zig menyediakan formatter bawaan yang dapat digunakan untuk menjaga konsistensi penulisan kode.

Memeriksa format kode

```
zig fmt --check main.zig
```

Memformat file Zig

```
zig fmt main.zig
```

Memformat seluruh file Zig dalam direktori


```
zig fmt .
```

## Security and Privacy
--

## Technical Summary

Server bahasa menyediakan fitur pengembangan seperti penyorotan sintaks dan pelengkapan otomatis yang dapat digunakan pada berbagai editor. Sementara itu, perangkat editor teks menyediakan dukungan khusus untuk membantu penulisan kode Zig.

## Spesifications

- **Server Bahasa:** zigtools/zls.
- **Editor Teks:** VS Code, Visual Studio, Sublime Text, Vim, Emacs, Kate, dan JetBrains (IntelliJ IDEA, Fleet).

## Compability

| Perangkat | Dukungan |
|---|---|
| VS Code | vscode-zig |
| Visual Studio | ZigVS |
| Sublime Text | sublime-zig-language |
| Vim | zig.vim |
| Emacs | zig-mode |
| Kate | KDE Syntax Highlighting |
| IntelliJ IDEA | ZigBrains |
| Fleet | Zig Fleet Plugin |

## Reference

Zig Software Foundation. (n.d.). _Zig Programming Language_. https://ziglang.org/intro/
