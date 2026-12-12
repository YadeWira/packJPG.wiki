# How it works

A JPEG stores each 8x8 block of DCT coefficients with Huffman codes. packJPG undoes that step and codes the same coefficients again with context modeling and an arithmetic coder.

1. **Parse** the JPEG: headers, tables and the entropy-coded scans. The headers and anything that is not scan data are kept as they are.
2. **Decode** the Huffman data to the quantized coefficients of every block.
3. **Model and code**, per component, in stages: the order in which each block's coefficients are scanned, how many nonzero ones each block has, then the high (7x7) and low (first row and column) AC coefficients, then DC. Contexts come from neighbouring blocks and already-coded coefficients; chroma components also use the luma ones. Most of the `.pjg` is the AC coefficients: roughly 41 % the 7x7 block, 31 % the first row and column.
4. **Verify** (with `-ver`): decode the result and rebuild the JPEG; it must equal the input byte for byte, or nothing is written.
5. **Wrap**: a short header (version byte and optional settings) followed by a single arithmetic stream. `-sfth` stores one stream per component so they can be decoded in parallel.

JPEG-LS is different: the pixels are compressed with JPEG XL and the exact JPEG-LS bytes are regenerated on decompression ([JPEG-LS](JPEG-LS)).

The format is described in [Format and compatibility](Format-and-compatibility). The source is in [Source layout](Source-layout).
