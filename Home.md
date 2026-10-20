# packJPG Wiki

**packJPG** is a lossless JPEG recompressor. It rewrites a `.jpg` as a `.pjg`
about 20 % smaller, which decodes back to the original JPEG bit for bit. It
does the same for JPEG-LS (`.jls`), about 16 % smaller.

> **Current release:** [v5.0g](https://github.com/YadeWira/packJPG/releases/tag/v5.0g)
> — Linux ARM64 and macOS (universal) binaries, and five decoder fixes.
> **Format unchanged:** `.pjg` output is byte-identical to every release since
> v4.0b. See [Format and compatibility](Format-and-compatibility).

---

## For users

- **Install and quick start:** the [README](https://github.com/YadeWira/packJPG#readme)
- **[Usage](Usage):** every command and switch, and what `-p`, `-d` and `-ver` trade off
- **[Threading](Threading):** `-th` and `-sfth`, and how to fill a machine
- **[JPEG-LS](JPEG-LS):** how `.jls` files are recompressed
- **[FAQ](FAQ)** and **[Troubleshooting](Troubleshooting)**
- **[Use cases](Use-cases):** what packJPG is good for, and what it is not

## For developers

- **[Library API](Library-API):** embedding packJPG; read the Windows thread-model section
- **[Building](Building):** compilers, targets and release scripts
- **[Format and compatibility](Format-and-compatibility):** which build reads which file, and the version policy
- Full build reference: [docs/howtocompile.md](https://github.com/YadeWira/packJPG/blob/master/docs/howtocompile.md)
- Developer switches: [docs/developer.md](https://github.com/YadeWira/packJPG/blob/master/docs/developer.md)

## Background

- **[Comparison with other tools](Comparison-with-other-tools):** packJPG vs Brunsli, Lepton, JPEG XL
- **[Migration from upstream](Migration-from-upstream):** coming from `packjpg/packJPG`
- **[Release archive](Release-archive):** every release, with links

---

## What does packJPG do?

A JPEG is a series of DCT coefficient blocks, Huffman-coded. packJPG undoes
the Huffman step, reorganizes the coefficients into streams by component and
position, and codes them again with a stronger arithmetic coder and context
model. The result decompresses back to the original file: same coefficients,
same headers, same metadata, same bytes.

Use it when you need the original JPEG back later: archives, backups, image
repositories, "download original" buttons. Do not use it to serve images on
the web: browsers cannot show `.pjg`, and WebP, JPEG XL or AVIF fit that job.

## Status

The v5.0 line is the current long-term line. Its releases fix and add, and do
not change the format: every release since v4.0b writes the same `.pjg`. The
ratio has plateaued (see [Comparison with other tools](Comparison-with-other-tools)),
so releases go to correctness, platforms and embedding.

The release binaries cover Linux x64 and ARM64, macOS 10.15+ (Apple Silicon
and Intel, one binary) and Windows 7 SP1+ (x86 and x64), all with JPEG-LS.

## Reporting bugs

Use the [Issues tab](https://github.com/YadeWira/packJPG/issues), with:

- the packJPG version (the first line it prints)
- OS and architecture
- the exact command line and the full error message
- a sample file that reproduces it, or a description if it is confidential

---

## Acknowledgements

Huge thanks to **Matthias Stirner** ([@packjpg](https://github.com/packjpg)),
the original creator of packJPG. This fork stands on the algorithm and code he
wrote and released as open source; see [Migration from upstream](Migration-from-upstream).

And thank you to the **[encode.su](https://encode.su/threads/4482-packJPG-Multi-threaded)
community**, where most of the feedback, ideas and stress-testing for this
fork comes from. Their questions, benchmarks and pushback on design choices
have shaped every release since v3.0, and so has everyone who tested builds on
unusual hardware or reported an edge case.
