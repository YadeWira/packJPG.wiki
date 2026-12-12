# Reporting bugs

## A bug

Open an [issue](https://github.com/YadeWira/packJPG/issues) with:

- the packJPG version (the first line it prints; from v5.0i also `packJPG --version`)
- OS and architecture
- the exact command line and the full error message
- a sample file that reproduces it, or a description if it is confidential

Before reporting, check [Troubleshooting](Troubleshooting) and run the same command with `-ver`.

## A security problem

Do **not** open a public issue. Use *Security → Report a vulnerability* on the [repository](https://github.com/YadeWira/packJPG/security): the report stays private until a fix is out. Send a reproduction (a small crafted file is ideal) and a patch if you have one. See [SECURITY.md](https://github.com/YadeWira/packJPG/blob/master/SECURITY.md).

## Exit codes

| Code | Meaning |
|---|---|
| 0 | everything ok |
| 1 | at least one file failed |
| 2 | usage error: unknown switch, no arguments |

## Speed problems

Say the file sizes, the switches (`-th`, `-sfth`) and the number of cores. See [Threading](Threading).
