# Safety and robustness

A `.pjg` is untrusted input. This page says what the decoder checks, how that is tested, and what it cannot do.

## What the decoder rejects

Each of these ends with a message and exit code 1, never a crash:

| Input | Check |
|---|---|
| Unknown header byte or version | rejected, naming the version it accepts |
| Settings block with a segment count or noise threshold out of range | rejected |
| Bit-length index, coefficient or context that cannot occur in a valid file | rejected, not clamped |
| Stream that ends early | rejected once the decoder has had to invent bits past the end of the data for longer than any valid file needs |
| A decoder that stops making progress | rejected instead of looping |
| Declared sizes (`-sfth` blobs, JPEG-LS recipe and JXL blob) beyond the limit, or a short read | rejected |
| JPEG-LS recipe that disagrees with its template or its pixels | rejected (v5.0h) |
| Progressive scan with Ss=0 and Se>0 (the DC scan is Ss=Se=0) | rejected (v5.0j) |
| DC category above 16 from a damaged Huffman table | rejected as a decode error (v5.0j) |
| Output larger than `-maxout` (default 256 MB) | rejected, against decompression bombs |

## How it is tested

- Mutation fuzzing of the decoder (bit flips, byte changes, truncation, insertions, header changes) under AddressSanitizer and UBSanitizer, on baseline, progressive, `-sfth` and JPEG-LS files.
- The CI job "Codec under ASan/UBSan" runs corrupted-file regressions on every push.
- `test/security/run.sh` keeps crafted files from past reports.

## What it does not do

- **It cannot see a `.pjg` that was cut or changed into a valid encoding of another JPEG.** The format has no length and no checksum: one arithmetic stream until the end of the file. A truncated `.pjg` is often a valid `.pjg` of a different picture. `-ver` cannot catch it either, because decompressing and recompressing that file is consistent. Keep a hash of anything you cannot afford to lose.
- It does not repair a damaged file.
- It does not authenticate: a `.pjg` can be forged by anyone.

## Reporting a vulnerability

Use *Security → Report a vulnerability* on the repository, not a public issue. See [SECURITY.md](https://github.com/YadeWira/packJPG/blob/master/SECURITY.md) and [Reporting bugs](Reporting-bugs).
