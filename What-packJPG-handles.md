# What packJPG handles

## Modeled

| Input | Result | Since |
|---|---|---|
| Baseline and progressive JPEG (Huffman) | `.pjg`, about 20 % smaller | always |
| Arithmetic-coded JPEG (SOF C9/CA) | `.pjg` | v4.0f |
| Grayscale, YCbCr 4:4:4 / 4:2:0 / 4:2:2, CMYK | `.pjg` | always |
| JPEG-LS (`.jls`, 8 bits per sample or less, lossless, one component per scan) | `.pjg`, about 16 % smaller | v5.0 |

JPEG-LS is described in [JPEG-LS](JPEG-LS).

## Refused, with a message

- 12-bit JPEG and lossless JPEG (T.81 Annex H).
- JPEG-LS that is near-lossless or interleaved.
- Files that are not JPEG or JPEG-LS: they are skipped without an error.
- Anything it cannot parse as a valid JPEG: it says so and writes nothing.

JPEG 2000, JPEG XR and JPEG XL are different formats and are not supported.

## Checking the result

Decompressing a `.pjg` rebuilds the JPEG from the coefficients, headers and metadata stored in it. With `-ver`, packJPG decompresses each result and compares it with the original before the file is written; use it when you will delete the original. See [Safety and robustness](Safety-and-robustness) for what is, and is not, detected in a damaged `.pjg`.
