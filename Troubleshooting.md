# Troubleshooting

Common errors and what to do about them. Open an [issue](https://github.com/YadeWira/packJPG/issues) if your case isn't here.

---

## "incompatible file (version byte 0x??); this build accepts 0x28"

The `.pjg` was made by a different format generation. Every release since v4.0 (v4.0 through v5.0g) uses version byte `0x28` (= decimal 40); other version bytes mean another generation.

**Fix:**

| Version byte | Made by | What to do |
|---|---|---|
| `0x1F` (31) | packJPG v3.1 family | Decode with v3.1d, re-encode with the current release, keep both until you have checked the new ones. |
| `0x28` (40) | v4.0 and v5.0 | Should work — the file is probably damaged; re-download or check it. |
| `0x29+` | Hypothetical future major | Update packJPG to a newer version. |

v4.0/v4.0a archives decode transparently under any later build. Files from v4.0b through v5.0g are interchangeable. See [Format and compatibility](Format-and-compatibility).

---

## "unknown header code, use newer version of packjpg"

The `.pjg` contains a sub-marker byte that this build doesn't recognize. Sub-markers are byte values in `0x00 .. 0x13` placed before the version byte. Currently used:

- `0x00` — custom compression settings (8 bytes follow)
- `0x01` — `-sfth` parallel format
- `0x02` — v4.0b features (diagonal DC ctx + cross-comp DC)

If you see this with a current binary, the file is either damaged or from a newer format generation. Open an issue with the first 16 bytes of the file (`xxd file.pjg | head -1`).

A `.pjg` made from **JPEG-LS** needs a v5.0+ build with JPEG-LS (all release binaries have it); older builds refuse it with a clear error.

---

## Roundtrip mismatch (decoded `.jpg` differs from original)

This should never happen. If it does:

1. Verify with `-ver`:
   ```
   packJPG a -ver suspect.jpg
   ```
   If `-ver` fails, the encoder hit a bug — please open an issue with the source `.jpg` (or a confidentially-described case).

2. Check the decoding build is v4.0b or later: v4.0b+ streams cannot be decoded by v4.0/v4.0a. Releases up to v5.0f could also hand back a different JPEG from a **truncated** `.pjg` without an error; v5.0g rejects most of those (see the CHANGELOG), but a truncated file can still be a valid encoding of another JPEG.

3. Confirm no metadata-stripping flag was used. `-d` (discard meta) makes the roundtrip irreversible by design — that's not a bug, but it does mean the output `.jpg` will differ from the input.

---

## Linux: "GLIBC_2.xx not found"

The Linux release binaries (x64 and ARM64) are built on Ubuntu 22.04 and need **glibc 2.35 or later**: Ubuntu 22.04, Debian 12, RHEL 10 and newer. libstdc++, libgcc and the JPEG-LS libraries are linked statically, so nothing else has to be installed. On an older system, build from source:

```
git clone https://github.com/YadeWira/packJPG && cd packJPG/source && make
```

---

## Windows 7: the program does not start

The release `.exe` files support Windows 7 SP1 and later, x86 and x64, from one codebase: the separate `packJPG_win_legacy_*` builds were removed in v5.0c, and Windows XP is no longer supported (v5.0). Windows 7 **without SP1** is not supported either. ANSI colors only show on Windows 10 and later.

---

## macOS: "cannot be opened because the developer cannot be verified"

The macOS binary is not signed. A copy downloaded with a browser is quarantined; clear that once:

```
xattr -d com.apple.quarantine packJPG_macos
```

The `install.sh` one-liner downloads with `curl`, which does not set the quarantine flag.

---

## "no jpgs in <dir>" when running `make pgo`

The `make pgo` target needs a workload directory of representative JPEGs. By default it looks at `../test-files/`. If that's empty or in a different location:

```
make pgo PGO_WORKLOAD=/path/to/your/jpgs
```

Aim for ~10–50 JPEGs of varied sizes and sub-formats (4:4:4, 4:2:0, baseline, progressive). The richer the workload, the better the profile-guided decisions.

---

## `-sfth` is slower than expected on a 2-core CPU

`-sfth` uses 3 threads, so it needs at least 3 logical cores, and does best with 4 or more. On dual-core machines, oversubscription costs more than the parallelism wins. For 2-core systems, drop the flag and use the default sequential path. For batch compression, `-th2` is the right setting.

---

## ANSI colors look broken in my terminal

Use `--no-color` to disable color output:

```
packJPG a --no-color photo.jpg
```

Or set `NO_COLOR=1` in the environment (any non-empty value works) — packJPG respects the `NO_COLOR` convention.

---

## Output filename collision

By default packJPG won't overwrite existing files. To force overwrite, use `-o`:

```
packJPG a -o photo.jpg    # overwrites photo.pjg if it exists
```

Or write to a different directory with `-od`:

```
packJPG a -od/out photo.jpg    # writes /out/photo.pjg
```

---

## Other issues

If your problem isn't covered here, open a [GitHub issue](https://github.com/YadeWira/packJPG/issues/new) with:

- packJPG version (banner output)
- OS and architecture (`uname -a` on Linux, `winver` on Windows)
- The exact command line you ran
- The full error message
- A sample `.jpg` if confidentiality permits, or a description otherwise
