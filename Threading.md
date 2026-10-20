# Threading

packJPG has two independent kinds of parallelism, and they combine:

| Switch | Splits | Effect |
|---|---|---|
| `-th<n>` | across files | `n` files at once, one thread each |
| `-sfth` | inside a file | the Y, Cb and Cr components of one file on 3 threads |
| `-th<n> -sfth` | both | `n` files at once, 3 threads each |

## `-th<n>`: many files

`-th0` uses one worker per core. In a multi-threaded batch, **verification is
switched on automatically**: every file is encoded, decoded and compared
before its output is committed.

To fill a machine with N hardware threads:

```
packJPG a -th$((N/3)) -sfth -o -np *.jpg
```

`N/3` files in parallel, 3 threads each. On an 18-thread box, `-th6 -sfth` =
6 × 3 = 18.

`-th` works in every release binary, on every platform.

**Ctrl+C** in a batch stops the workers cleanly and removes partial output.

## `-sfth`: one file

Normally the components of a JPEG are processed one after the other; `-sfth`
runs them at the same time. Unlike `-th`, it helps with a single file.

```
without -sfth :  0.23 s   1.81 MB/s   ratio 67.29 %
with    -sfth :  0.16 s   2.54 MB/s   ratio 67.30 %
```

The 0.01 % in ratio is what giving each component its own arithmetic-coder
context costs. The file is just as lossless, but it is a different `.pjg`
(it carries its own marker, and `list` shows it as `parallel`). Either kind
decompresses with any build that reads the format.

On fewer than 3 cores, `-sfth` warns, and it is usually slower than without:
on a dual-core machine use `-th2` for batches and nothing for single files.

## In the library

The library has the same two knobs, with different defaults (SFTH is on when
the host has 3 or more cores). See [Library API](Library-API#threading-defaults).
