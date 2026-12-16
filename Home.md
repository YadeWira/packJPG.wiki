# packJPG Wiki

**packJPG** is a lossless JPEG recompressor. It rewrites a `.jpg` as a `.pjg`
about 20 % smaller, which decodes back to the original JPEG bit for bit. It
does the same for JPEG-LS (`.jls`), about 16 % smaller.

    packJPG a file.jpg     # -> file.pjg
    packJPG x file.pjg     # -> file.jpg, the same file byte for byte

> **Maintenance only.** This repository receives bug and security fixes only.
> Its successor is **[PJA](https://github.com/YadeWira/PJA)**, more robust and
> more secure; new development happens there.

> **Current release:** [v5.0j](https://github.com/YadeWira/packJPG/releases/tag/v5.0j), security fixes for crafted input.
> **Format unchanged:** `.pjg` output is byte-identical to every release since
> v4.0b. See [Format and compatibility](Format-and-compatibility).

## Pages

- **[Installing](Installing):** binaries, packages, checking the install
- **[Using packJPG](Using-packJPG):** every command and switch, exit codes
- **[What packJPG handles](What-packJPG-handles):** formats taken and refused
- **[Benchmarks](Benchmarks):** against Brunsli, Lepton and JPEG XL
- **[Safety and robustness](Safety-and-robustness):** what the decoder checks, and what it cannot
- **[Reporting bugs](Reporting-bugs):** issues, and private reporting for vulnerabilities
- **[Library](Library):** embedding packJPG; read the Windows thread-model section
- **[Platforms](Platforms)**, **[Building](Building)**, **[Source layout](Source-layout)**
- **[How it works](How-it-works)**
- **[Releases](Releases):** every release, with links
- **[FAQ](FAQ)**

More: [Threading](Threading) · [JPEG-LS](JPEG-LS) · [Format and compatibility](Format-and-compatibility) ·
[Troubleshooting](Troubleshooting) · [Use cases](Use-cases) · [Migration from upstream](Migration-from-upstream)

Reference in the repository: [docs/howtocompile.md](https://github.com/YadeWira/packJPG/blob/master/docs/howtocompile.md),
[docs/developer.md](https://github.com/YadeWira/packJPG/blob/master/docs/developer.md).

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
