# Releases

Historical release index for `YadeWira/packJPG`. Each entry links to the GitHub release page (with downloadable binaries) and summarizes what shipped.

For full changelog prose, see [`CHANGELOG.md`](https://github.com/YadeWira/packJPG/blob/master/CHANGELOG.md) in the repo.

---

## v5.0 line (current)

| Version | Date | Highlights |
|---|---|---|
| [**v5.0j**](https://github.com/YadeWira/packJPG/releases/tag/v5.0j) | 2026-12-13 | **Security:** two out-of-range accesses on crafted input: a progressive arithmetic-coded scan with Ss=0 and Se>0 (stack overflow when decoding a crafted `.pjg`), and a damaged Huffman table giving a DC category above 16. Also includes v5.0i: CLI aligned with packMP3 and packPNG (`--version`, `l`, `-h`/`--help`, exit 2 on usage errors). Format unchanged. **Latest release.** |
| v5.0i | 2026-12-12 | Tag only, never released (superseded by v5.0j). |
| [v5.0h](https://github.com/YadeWira/packJPG/releases/tag/v5.0h) | 2026-12-12 | **Security:** a crafted JPEG-LS `.pjg` could make the decoder read past heap buffers; the recipe is now checked against its template and pixels. 9..16-bit JPEG-LS is refused at compression. Format unchanged. |
| [v5.0g](https://github.com/YadeWira/packJPG/releases/tag/v5.0g) | 2026-10-19 | **Linux ARM64** and **macOS** (universal) release binaries, with JPEG-LS. Five decoder fixes: a one-bit-corrupt `.pjg` could write through a null pointer or read past the heap; truncated files decoded to another JPEG; unchecked settings block; two out-of-range reads when compressing; `-sfth` short reads. |
| [v5.0f](https://github.com/YadeWira/packJPG/releases/tag/v5.0f) | 2026-08-25 | Out-of-range reads in the decoder; coefficient validation, which existed, now also runs when decoding. |
| [v5.0e](https://github.com/YadeWira/packJPG/releases/tag/v5.0e) | 2026-08-18 | `-sfth` wrote files that could not be decompressed; a corrupt `.pjg` could spin the decoder forever; `list` accepted files the decoder rejects. |
| [v5.0d](https://github.com/YadeWira/packJPG/releases/tag/v5.0d) | 2026-08-11 | Build guard against the MinGW thread-model mismatch that hangs hosts of the static library; `-dry` says it wrote nothing. |
| [v5.0c](https://github.com/YadeWira/packJPG/releases/tag/v5.0c) | 2026-07-25 | Removes `sourcelegacy/`: one codebase for every platform, Windows 7 SP1+. |
| [v5.0b](https://github.com/YadeWira/packJPG/releases/tag/v5.0b) | 2026-07-25 | Linux `.deb` portability: JPEG-LS libraries linked statically. |
| [v5.0a](https://github.com/YadeWira/packJPG/releases/tag/v5.0a) | 2026-07-17 | JPEG-LS on every Windows build; Windows 7/8 x64 officially supported. |
| [v5.0](https://github.com/YadeWira/packJPG/releases/tag/v5.0) | 2026-07-16 | New baseline: **JPEG-LS** recompression, decompression-bomb guard, Windows XP dropped. Format unchanged. |

No v5.0 release changed the format. The only new kind of file is a `.pjg` made
from JPEG-LS, which v4.0 builds refuse with a clear error.

---

## v4.0 line

| Version | Date | Highlights |
|---|---|---|
| [v4.0f](https://github.com/YadeWira/packJPG/releases/tag/v4.0f) | 2026-07-11 | Native **arithmetic-coded JPEG** (SOF C9/CA, sequential and progressive). Format unchanged. |
| [v4.0e](https://github.com/YadeWira/packJPG/releases/tag/v4.0e) | 2026-06-10 | Embedding **library / DLL / `.so` API** (multithreading on by default; `pjglib_convert_batch`, thread controls). Optional **decompression-bomb guard** (`-maxout<MB>` CLI / `pjglib_set_max_output_size`). Self-contained Windows DLL. Format unchanged. |
| [v4.0d](https://github.com/YadeWira/packJPG/releases/tag/v4.0d) | 2026-05-06 | Speed update: LTO, branch hints, `make pgo` / `make native` targets. -6.3 % encode / -4.2 % decode default; -14.4 % / -11.9 % with PGO. Format unchanged. |
| [v4.0c](https://github.com/YadeWira/packJPG/releases/tag/v4.0c) | 2026-04-27 | New `-fs` flag for folder-structure preservation under `-od` (caesium-clt `-RS` semantics). Format unchanged from v4.0b. |
| [v4.0b](https://github.com/YadeWira/packJPG/releases/tag/v4.0b) | 2026-04-27 | Format simplification + diagonal DC neighbour context. Drops the v3.1d-via-legacy dispatch; new sub-marker `0x02` flags v4.0b features. **Format break vs v4.0/v4.0a.** |
| [v4.0a](https://github.com/YadeWira/packJPG/releases/tag/v4.0a) | 2026-04-21 | Bugfix update of v4.0. |
| [v4.0](https://github.com/YadeWira/packJPG/releases/tag/v4.0) | 2026-04-21 | Format break: cross-component lazy prediction (Cb/Cr DC uses Y's bit-length as extra context). New version byte `0x28`. |

The v4.0 line is format-stable since v4.0b, and so is v5.0: `.pjg` files from v4.0b through v5.0g are byte-identical.

---

## v3.1 line (legacy)

| Version | Date | Highlights |
|---|---|---|
| [3.1d](https://github.com/YadeWira/packJPG/releases/tag/3.1d) | 2026-04-17 | Thread safety + UB cleanup (TLS, signed-overflow fixes). Last v3.x release. Use this build to decode v2.5x / v3.x archives if migrating to v4.0+. |
| [3.1c](https://github.com/YadeWira/packJPG/releases/tag/3.1c) | 04/02/2026 | Public bugfix release. |
| [3.1b](https://github.com/YadeWira/packJPG/releases/tag/3.1b) | 04/02/2026 | Public bugfix release. |
| [3.1a](https://github.com/YadeWira/packJPG/releases/tag/3.1a) | 04/02/2026 | Public bugfix release. |
| [3.1](https://github.com/YadeWira/packJPG/releases/tag/3.1) | 04/02/2026 | First public release of the v3.1 line. |

---

## v3.0

| Version | Date | Highlights |
|---|---|---|
| [3.0](https://github.com/YadeWira/packJPG/releases/tag/3.0) | 03/30/2026 | Major version: native multi-threading (`-thN`, `-sfth`), C++17 modernization. |

---

## v2.x

| Version | Date | Highlights |
|---|---|---|
| [2.9](https://github.com/YadeWira/packJPG/releases/tag/2.9) | 03/25/2026 | Last v2.x release before C++17 modernization. |
| [2.8](https://github.com/YadeWira/packJPG/releases/tag/2.8) | — | (legacy) |
| [2.7](https://github.com/YadeWira/packJPG/releases/tag/2.7) | — | (legacy) |
| [2.6](https://github.com/YadeWira/packJPG/releases/tag/2.6) | — | (legacy) |

---

## Compatibility

The full matrix is on [Format and compatibility](Format-and-compatibility). In
short: any build from v4.0b on reads files from any other (JPEG-LS files need
v5.0+); v4.0/v4.0a files are read transparently; v3.x and v2.x files need the
[v3.1d build](https://github.com/YadeWira/packJPG/releases/tag/3.1d). See
[Migration from upstream](Migration-from-upstream) for old archives.

---

## Upstream lineage

This fork (`YadeWira/packJPG`) is downstream of [`packjpg/packJPG`](https://github.com/packjpg/packJPG) by Matthias Stirner (last upstream release: v2.5k, around 2017). The fork added thread safety, modern C++, format generation v3.x then v4.x, and the LTS structure. License moved from GPL-3.0 to LGPL-3.0.
