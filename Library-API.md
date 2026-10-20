# Library API

packJPG builds as a library with a C API, for embedding in archivers, image
tools, servers. It writes and reads the same `.pjg` as the command line, and
**multithreading is on by default**.

## Building

```bash
cd source
make lib        # packJPGlib.a   static library (Linux, macOS, Windows)
make so         # libpackJPG.so  shared object (Linux)
make dll        # packJPG.dll + libpackJPG.a import library (Windows, MinGW posix model)
make lib-tests  # the test harnesses in test/: round-trip, concurrency, batch, file mode, max-output
```

Release pages also ship SDK archives: `packJPG-<ver>-linux-x64-lib.tar.gz`,
`packJPG-<ver>-win64-lib.zip`, `packJPG-<ver>-win32-lib.zip`.

The header is `source/packjpglib.h`; the C API is the same for the static
library, the `.so` and the DLL. MSVC consumers can include `packjpgdll.h` and
make an import library from the shipped `packJPG.def`.

## Windows: the thread model

**Use the MinGW `-posix` driver for the DLL and for the static library**
(`make dll CXX=x86_64-w64-mingw32-g++-posix`, same for `make lib`). Both
targets refuse to build with the win32 model.

- **DLL:** built with the win32 model, it faults at process exit after the
  first conversion; the same source built with the posix model does not.
- **Static library:** worse, because nothing fails loudly. A `.a` and a host
  built with different thread models **link cleanly, exit 0**, and then
  deadlock on the first decode with the process at ~0 % CPU. A posix `.a`
  inside a win32 host cannot be detected at link time, so **build your own
  objects with `-posix` too**. `packjpglib.h` opens with this warning.

The DLL is self-contained: no runtime DLLs beyond `KERNEL32.dll` and
`msvcrt.dll`.

**Load the DLL before creating threads.** If `packJPG.dll` is loaded with
`LoadLibrary` into a process whose threads already exist, and those threads
call the codec, the process hangs after the work is done, while thread-local
storage is torn down: 6 of 6 runs on Windows 10 21H2 x64, not reproduced on
Windows 7 SP1 x64. Threads created after the load were clean in every
measurement, and the static library is not affected. Loading early closes that
hole but is **not** a guarantee: one real consumer loads the DLL before any of
its threads exist and still hangs, cause unknown. Numbers in `packjpglib.h`;
reproducer in `source/test/dll-harness/`.

## Functions

| Function | Purpose |
|---|---|
| `pjglib_init_streams(in_src, in_type, in_size, out_dest, out_type)` | bind input and output for the next conversion (types: `0` file, `1` memory, `2` stream) |
| `pjglib_convert_stream2mem(**out, *out_size, msg)` | convert the bound input into a memory buffer |
| `pjglib_convert_stream2stream(msg)` | convert the bound input to the bound output |
| `pjglib_convert_file2file(in, out, msg)` | convert one file to another |
| `pjglib_convert_batch(ops, n_ops, msg)` | convert N input/output pairs in parallel |
| `pjglib_set_intra_file_threads(n)` / `get_` | SFTH inside a file: `0` auto, `1` off, `≥3` on |
| `pjglib_set_inter_file_threads(n)` / `get_` | workers for `pjglib_convert_batch`: `0` = default 1, `≥1` = N |
| `pjglib_suggest_batch_threads()` | `max(1, cores/3)` |
| `pjglib_set_max_output_size(n)` / `get_` | cap on a rebuilt JPEG, in bytes (default 256 MB, `0` = no cap) |
| `pjglib_version_info()`, `pjglib_short_name()` | version strings |

The direction (compress or decompress) is detected from the input, as in
`mix`.

## Threading defaults

- **Inside a file (SFTH):** `auto`, which is **on** when the host has 3 or
  more logical cores. `pjglib_set_intra_file_threads(1)` turns it off,
  `3` or more forces it on.
- **Across files:** 1 worker by default. `pjglib_set_inter_file_threads(N)`
  gives `pjglib_convert_batch` N workers; `pjglib_suggest_batch_threads()` is
  a good value, `cores/3` so each worker can use 3 SFTH threads.
- **The setters are not thread-safe:** call them during single-threaded
  start-up, before any worker exists.

## Example: an archiver

```c
#include "packjpglib.h"
#include <stdio.h>

int main(int argc, char** argv) {
    pjglib_set_inter_file_threads(pjglib_suggest_batch_threads());
    pjglib_set_intra_file_threads(0);  /* auto */

    pjglib_batch_io ops[argc - 1];
    for (int i = 1; i < argc; i++) {
        ops[i-1].in_src   = argv[i];
        ops[i-1].in_type  = 0;     /* file */
        ops[i-1].in_size  = 0;
        ops[i-1].out_dest = NULL;  /* default name next to the input */
        ops[i-1].out_type = 0;
    }
    char msg[PJG_MSG_SIZE] = {0};
    if (!pjglib_convert_batch(ops, argc - 1, msg)) {
        fprintf(stderr, "batch failed: %s\n", msg);
        return 1;
    }
    return 0;
}
```

`pjglib_convert_batch` returns true only if every conversion succeeded. On the
first failure `msg` gets that worker's error, the others are allowed to finish,
and their results are discarded. With memory input, keep the buffers alive
until the call returns.

## Thread safety

- Several host threads may call `pjglib_convert_stream2mem` and friends at the
  same time; the codec keeps its state per thread (`lib_concurrent_test`
  checks it). `pjglib_init_streams` and the conversion that uses it must run
  on the same thread.
- For many files, `pjglib_convert_batch` is the simpler path: it manages its
  own workers.
- Memory returned through `**out` is allocated with `malloc()`; release it
  with `free()`, not `delete[]`.

## Decoding untrusted `.pjg`

A `.pjg` describes a JPEG, and a crafted one can expand a tiny input into a
huge output (a decompression bomb). Decoding is memory-safe and always ends,
but it is an amplification vector, as in any lossless compressor. Two checks
are always on, and both must pass:

| Check | Set by | Default | Catches |
|---|---|---|---|
| absolute cap | `-maxout<MB>` / `pjglib_set_max_output_size()` | 256 MB | memory exhaustion, legitimate or not |
| blow-up ratio | built in, not adjustable | 500 × input + 1 MB | tiny `.pjg` → huge JPEG |

The worst legitimate blow-up seen is about 50×; bombs start around 1000×. The
1 MB floor keeps tiny legitimate files from tripping it. A file that fails
either check is rejected (`false`, with `msg` filled) instead of producing the
output.

```c
pjglib_set_max_output_size(64u * 1024 * 1024);  /* refuse more than 64 MB */
pjglib_set_max_output_size(0);                  /* no absolute cap; the ratio check stays */
```

Command line: `packJPG x -maxout64 file.pjg`, or `-maxout0` for no absolute cap.

Since v5.0f/v5.0g the decoder also rejects, instead of misreading, corrupt
`.pjg` that used to read out of range, write through a null pointer, or decode
a truncated file into a different JPEG (see the
[CHANGELOG](https://github.com/YadeWira/packJPG/blob/master/CHANGELOG.md)).
A truncated `.pjg` can still be a valid encoding of *another* JPEG; the format
has no checksum to tell the two apart.
