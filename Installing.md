# Installing

Platforms: Linux x64 and ARM64, macOS 10.15+ (Apple Silicon and Intel), Windows 7 SP1+ (x86 and x64).

## Linux and macOS

```bash
curl -sL https://raw.githubusercontent.com/YadeWira/packJPG/master/install.sh | bash
```

On Debian/Ubuntu x86_64 it sets up the apt repository, so updates come with `apt upgrade`. Elsewhere it installs the latest release into `/usr/local/bin`.

## By hand

Download from the [latest release](https://github.com/YadeWira/packJPG/releases/latest):

| File | Platform | Notes |
|---|---|---|
| `packJPG_win_x64.exe`, `packJPG_win_x86.exe` | Windows 7 SP1+, 64 / 32 bit | not signed |
| `packJPG_linux_x64` | Linux x64 | glibc 2.35+; also `.deb`, `.rpm`, `.tar.gz` |
| `packJPG_linux_arm64` | Linux ARM64 | glibc 2.35+; also `.tar.gz` |
| `packJPG_macos` | macOS 10.15+, Apple Silicon and Intel | not signed; also `.tar.gz` |

Every release binary includes JPEG-LS: the libraries are linked statically, so nothing else is needed.

## macOS: "cannot be opened because the developer cannot be verified"

The binary is not signed. If a browser downloaded it, run once:

```bash
xattr -d com.apple.quarantine packJPG_macos
```

## Checking the install

```bash
packJPG                                              # no arguments: the first line shows the version
packJPG a -np some.jpg && packJPG x -np -o some.pjg   # compress, then decompress it back
```

The library and the DLL are separate downloads; see [Library](Library).
Problems: [Troubleshooting](Troubleshooting).
