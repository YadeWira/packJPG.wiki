# JPEG-LS

packJPG also recompresses **JPEG-LS** files (`.jls`, ISO/IEC 14495, `SOF F7`)
losslessly, typically about 16 % smaller, with the same `a`/`x` commands and
the same byte-for-byte reconstruction. Available since v5.0.

## How

JPEG-LS's own entropy coding (Golomb-Rice) is already close to optimal, so
re-encoding it directly gains little. packJPG instead decodes to pixels,
compresses those losslessly with JPEG XL, and on decompression regenerates the
**exact** original entropy bytes. That works because a JPEG-LS scan with
default parameters (`ILV=0`, `NEAR=0`) is fully deterministic: its bytes
depend only on the pixels and the scan layout, with no choices left to the
encoder. Scans that are not (interleaved, near-lossless) are detected and
refused with a clear error, never turned into a lossy or unreproducible file.

## Where it is available

Every release binary has it, through static CharLS 2.4.2 and libjxl 0.11.2
vendored in the repository, so there is nothing to install:

| Build | Libraries |
|---|---|
| Linux x64 | `source/linuxlibs/x86_64/` |
| Linux ARM64 | `source/linuxlibs/aarch64/` (since v5.0g) |
| macOS | `source/maclibs/universal/` (since v5.0g) |
| Windows x64 / x86, the DLL and the SDK archives | `source/winlibs/` |

They are static on purpose. Linking the system's `libjxl` ties the binary to
whatever version the build machine had, and that broke a `.deb` once (v5.0a,
see the CHANGELOG at v5.0b). The READMEs in those directories have the build
recipes.

A `.pjg` made from JPEG-LS cannot be decoded by a build without JPEG-LS, or by
anything older than v5.0: it fails with a clear error.

## Building without it

```bash
cd source
make JLS=0
```

`JLS=0` builds without CharLS and libjxl. That works on master after v5.0g;
v5.0g and earlier linked the vendored set anyway. Such a build cannot read
JPEG-LS: a `.jls` starts like a JPEG, so it is taken for one and rejected with
an error.
