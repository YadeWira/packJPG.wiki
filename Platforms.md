# Platforms

| OS | Architectures | State |
|---|---|---|
| Linux (glibc 2.35+) | x64, ARM64 | built and tested in CI; release binaries |
| macOS 10.15+ | Apple Silicon, Intel (one universal binary) | built and tested in CI; release binary, not signed |
| Windows 7 SP1+ | x64, x86 | cross-built with mingw-w64 (posix thread model); checked on Windows VMs; release binaries |

Windows XP was dropped in v5.0 (v5.0c removed its code tree).

## What CI checks

On every push: the build and tests on Linux x64, the decoder under ASan/UBSan against corrupted files, and the Linux ARM64 and macOS builds with a round trip of the test files. The `.pjg` is the same on every platform: the ARM64 binary must write the same bytes as the x64 one.

## What a release carries

The five binaries in [Installing](Installing), the `.deb`/`.rpm`/`.tar.gz` packages, and the library and DLL archives ([Library](Library)). All include JPEG-LS.

Details by version: [Format and compatibility](Format-and-compatibility).
