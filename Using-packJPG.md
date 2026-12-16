# Using packJPG

```
packJPG <command> [switches] [files]
```

## Commands

| Command | Does |
|---|---|
| `a` | compress JPEG and JPEG-LS files to `.pjg`; skips `.pjg` |
| `x` | decompress `.pjg` files; skips JPEG |
| `mix` | auto-detect each file and go whichever way applies |
| `list` (`l`) | show version and packed size of `.pjg` files, without decompressing |
| `stats` | show JPEG info (size, dimensions, color mode) without compressing |

packJPG recognizes files by content, not extension: `.jpg`, `.jls` (in builds
with JPEG-LS, which all release binaries are) and `.pjg` are detected by their
magic bytes whatever they are called, and anything else is skipped. Wildcards
(`*.jpg`, `*.*`) and drag-and-drop work; on Windows packJPG expands wildcards
itself, since `cmd.exe` does not.

`-r` is the one place extension matters: it only descends into files named
`.jpg`/`.jpeg`/`.pjg`/`.jls`, because sniffing every file in a tree would be
needlessly slow. Directories are ignored unless `-r` is given.

Files are never overwritten by default: packJPG appends underscores to find a
free name. Pass `-o` to overwrite.

`-` as the file name reads stdin and writes stdout, handy in pipes:

```
packJPG x - < photo.pjg > photo.jpg
packJPG a - < photo.jpg > photo.pjg
```

### Examples

```
packJPG a *.jpg                       # compress everything in the current directory
packJPG a -th0 -o -np -odout/ *.jpg   # all cores, overwrite, no pause, output into out/
packJPG a -r photos/                  # recurse into photos/
packJPG a -r -fs -od/backup photos/   # same, keeping the folder structure under /backup
packJPG x *.pjg                       # decompress
packJPG list *.pjg                    # version and size, no decompression
```

## Switches

| Switch | Description |
|---|---|
| `-ver` | verify: decompress and compare every file before writing it |
| `-v<n>` | verbosity, 0 to 2 (default 0) |
| `-vp` | progress bar instead of the per-file table |
| `-np` | no pause after processing |
| `--no-color` | no ANSI colors (also `NO_COLOR` in the environment) |
| `-o` | overwrite existing files |
| `-od<path>` | write output into `<path>` (created if needed) |
| `-th<n>` | worker threads, one file each; `0` = auto (default 1). See [Threading](Threading) |
| `-sfth` | compress one file on 3 threads. See [Threading](Threading) |
| `-r` | recurse into subdirectories |
| `-fs` | keep the source folder structure under `-od` (with `-r`); without it every output lands flat in the target |
| `-dry` | dry run: everything but writing the output |
| `-module` | machine-friendly output: `OK`/`ERROR` and elapsed seconds |
| `-maxout<MB>` | when decoding, refuse to rebuild a JPEG larger than `<MB>` (default 256, `0` = no limit) |
| `-p` | proceed on warnings |
| `-d` | discard meta-info |

The commands `a`/`x`/`list` and `-od`/`-r`/`-fs`/`-dry`/`-ver`/`-np`/`-o`/`-module`/`-th<n>`/`-v<n>`
follow a convention shared with the sibling projects
[packMP3](https://github.com/YadeWira/packMP3) and [packPNG](https://github.com/YadeWira/packPNG),
as does the release naming `<name>_<platform>_<arch>[.exe]`.

### `-p`, `-d`, `-ver`: what they trade off

By default packJPG refuses files it cannot rebuild byte for byte, and stops on
warnings.

- `-p` accepts JPEG quirks that are not spec-compliant: inefficient Huffman
  coding, wrong RST markers, odd padding bits, garbage after EOI. The rebuilt
  JPEG **looks identical but may not be byte-equal** to the original.
- `-d` drops meta-info (EXIF, comments, ICC…) for a smaller file. The rebuilt
  JPEG is not byte-equal either, by design.
- `-ver` encodes, decodes and compares each file; a file that fails is not
  written.

So `-ver` never goes with `-p` or `-d`: those give up byte-equality on
purpose, and verification would always fail.

## `list`: what it checks

`list` reads the `.pjg` header and reports the format version and packed size.
It does **not** decode the payload, so a file that lists cleanly can still fail
to decompress: a normal `.pjg` has no declared length to check the arithmetic
stream against, and checking it would cost the decompression `list` exists to
avoid. (JPEG-LS payloads do declare their part sizes, and those are checked.)
The output says so:

```
photos/lena.pjg
  version : v4.0
  packed  : 288.1 KB
  checked : header only - run `x` or `-ver` to verify the payload
```

Files made with `-sfth` show `(parallel)` after the version. A truncated
header, an unknown code or an incompatible version byte is rejected with the
same message `x` would give: both share one header reader.

## `mix`

Compresses JPEG and decompresses `.pjg`, file by file.

> Running `mix` on a folder that was already compressed decompresses the
> `.pjg` back, undoing the earlier run. A warning is printed at the end when
> both directions were used.

## `-dry`

Does all the work — the per-file lines, sizes and ratios are real — and
throws the output away. The summary says so (since v5.0d; before that a dry
run looked exactly like a real one):

```
2 file(s)  2 ok  0 error(s)  0 warning(s)
 compressed: 2 JPG
 dry run: no output files were written
```

`-module` output does not repeat it: a script that passed `-dry` knows.

## `-module`

One line per run, for scripts and external tools: `OK <seconds>` or
`ERROR <code> <seconds>`.

```
packJPG a -module -np file.jpg  ->  OK 0.72
packJPG a -module -np bad.jpg   ->  ERROR 1 0.00
```

## FreeArc

packJPG works as an external compressor in FreeArc. FreeArc hands it one file
at a time, so `-sfth` is the flag that helps; `-th` does nothing there.

`arc.ini`:

```ini
[External compressor:jpg]
packcmd   = packjpg a -sfth -module -np -o $$arcdatafile$$.jpg
unpackcmd = packjpg x -sfth -module -np -o $$arcdatafile$$.pjg
datafile   = $$arcdatafile$$.jpg
packedfile = $$arcdatafile$$.pjg
solid = 0
```

```
arc a -m"jpg" archive.arc *.jpg
```

## What packJPG refuses, and why

packJPG has to understand the JPEG bitstream well enough to rebuild it
exactly, so it is less tolerant than an image viewer. The usual quirks, all of
which `-p` lets through at the cost of byte-equality:

- **Inefficient Huffman coding:** the last AC coefficient of a block is zero.
  Valid, but not rebuildable bit for bit.
- **Incorrect RST markers:** wrong positions or counters. Other decoders
  ignore them; packJPG checks.
- **Inconsistent padding bits:** the spec says 1-bits, some encoders write 0.
- **Garbage after EOI.**

On Windows, dragging very many files onto the executable at once can fail with
a missing-privileges error; use the command line for large batches.

## Version and exit codes

`packJPG --version` prints the version and exits 0; `-h` and `--help` print the help and exit 0.

| Code | Meaning |
|---|---|
| 0 | everything ok |
| 1 | at least one file failed |
| 2 | usage error: unknown switch, no arguments (releases before v5.0i exit 255) |
