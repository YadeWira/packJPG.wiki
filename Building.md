# Building

The full reference, with every make target, PGO and the Windows thread-model
story, is [docs/howtocompile.md](https://github.com/YadeWira/packJPG/blob/master/docs/howtocompile.md).
This page is the short version.

## Compilers

| Target | Compiler |
|---|---|
| Linux x64 | `g++` ≥ 13 or `clang++` ≥ 18 (C++17) |
| Linux ARM64 | `aarch64-linux-gnu-g++` to cross-compile, or the native compiler on ARM64 |
| macOS 10.15+ | Apple clang (Xcode command line tools), on a Mac |
| Windows x64 / x86 (7 SP1+) | `x86_64-w64-mingw32-g++-posix` / `i686-w64-mingw32-g++-posix` |

For Windows, use the **`-posix`** mingw driver, not the plain alias: the
plain one lacks `std::async`/`std::future` on some distributions, and a
win32-model library hangs or crashes its host. See [Library API](Library-API#windows-the-thread-model).

On Debian/Ubuntu, everything for the release set:

```
sudo apt install build-essential clang mingw-w64 g++-aarch64-linux-gnu
```

JPEG-LS needs nothing extra: CharLS and libjxl are vendored as static
libraries for every target (see [JPEG-LS](JPEG-LS)).

## On one machine

```bash
cd source
make                 # this machine: Linux x64, Linux ARM64 or macOS
make linux-arm64     # bin/packJPG_linux_arm64, cross from x64
make macos           # bin/packJPG_macos, universal, on a Mac
make win-x64         # bin/packJPG_win_x64.exe
make win-x86         # bin/packJPG_win_x86.exe
make native          # -march=native, for this CPU only
make pgo             # profile-guided build, ~12-14 % faster
```

## Release builds

| Script | Builds |
|---|---|
| `build_all.sh` | Linux x64, Linux ARM64, Windows x64, Windows x86 → `dist/` (a missing cross compiler skips that target) |
| `build_pkg.sh` | Linux packages: `.tar.gz` (x64 and ARM64), `.deb`, `.rpm`, `.snap` |
| `build_lib_pkg.sh` | SDK archives for embedding: Linux x64, win64, win32 |

```bash
bash build_all.sh
bash build_pkg.sh --tar --deb --rpm
bash build_lib_pkg.sh
```

The version comes from `source/packjpg.cpp`; nothing to bump by hand. The
macOS binary is built by CI on a Mac (`make macos`) and packed there.

## Why the release is built on Ubuntu 22.04

A Linux binary needs at least the glibc it was built against. The release
builds on Ubuntu 22.04, so it runs with glibc 2.35 or later (Ubuntu 22.04,
Debian 12 and newer). libstdc++ and libgcc are linked statically, and so are
the JPEG-LS libraries, so nothing else has to be installed.
