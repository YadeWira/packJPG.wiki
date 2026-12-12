# Source layout

| Path | What it does |
|---|---|
| `source/packjpg.cpp` | the codec (JPEG parsing, `.pjg` encoder and decoder, models) and the command line |
| `source/aricoder.cpp`, `.h` | the arithmetic coder |
| `source/bitops.cpp`, `.h` | bit-level reader and writer |
| `source/jpegls.cpp`, `.h` | JPEG-LS: scan parsing, recipe, JXL pixel stage (CharLS and libjxl) |
| `source/dct8x8.h`, `pjpgtbl.h`, `srgb_icc.inc` | DCT tables, constant tables, the sRGB profile used for the JXL stage |
| `source/packjpglib.h`, `packjpgdll.h`, `packJPG.def` | the C API of the library and the DLL |
| `source/Makefile`, `Makefile_osx` | all targets (Linux, macOS, Windows cross-builds, library, PGO) |
| `source/linuxlibs/`, `maclibs/`, `winlibs/` | static CharLS and libjxl, vendored per platform |
| `build_all.sh`, `build_pkg.sh`, `build_lib_pkg.sh` | release binaries and packages |
| `install.sh` | the one-line installer |
| `test/`, `test-files/` | regression and benchmark material; `test/security/` has crafted files |
| `docs/` | build notes, developer switches, release notes |
| `.github/workflows/` | CI, cross-platform checks, the apt repository |

Keep this table current when a file is added.
