# Format and compatibility

## Which build reads which file

| `.pjg` made by | read by v5.0–v5.0g | by v4.0e/f | by v4.0b/c/d | by v4.0/v4.0a | by v3.1d |
|---|:-:|:-:|:-:|:-:|:-:|
| v5.0–v5.0g, from JPEG | ✅ | ✅ byte-exact | ✅ byte-exact | ❌ clean error | ❌ |
| v5.0–v5.0g, from JPEG-LS | ✅ | ❌ clean error | ❌ clean error | ❌ clean error | ❌ |
| v4.0b–v4.0f | ✅ | ✅ | ✅ | ❌ clean error | ❌ |
| v4.0/v4.0a | ✅ transparent | ✅ transparent | ✅ transparent | ✅ | ❌ |
| v3.x | ❌ | ❌ | ❌ | ❌ | ✅ |

**Since v4.0b the format has not changed:** every release from v4.0b to
v5.0g writes the same bytes for the same JPEG, in normal and in `-sfth` mode,
and reads the files of all the others. The one addition is JPEG-LS (v5.0): a
`.pjg` made from a `.jls` needs a build with JPEG-LS, and an older or
JPEG-LS-less build refuses it with a clear error, not a crash.

v3.x files are no longer read. Keep the
[v3.1d build](https://github.com/YadeWira/packJPG/releases/tag/3.1d) for those;
see [Migration from upstream](Migration-from-upstream).

On disk the current format is version byte `0x28` with sub-marker `0x02`.
Sub-markers sit before the version byte:

| Code | Means |
|---|---|
| `0x00` | custom compression settings (8 bytes follow) |
| `0x01` | `-sfth` parallel layout |
| `0x02` | v4.0b features (diagonal DC context, cross-component DC) |

The `.pjg` has no checksum. A damaged file is usually rejected, but a
truncated one can be a valid encoding of a different JPEG, and nothing in the
format tells the two apart: keep `.pjg` archives on storage or in containers
that check integrity.

## Platforms

One source tree, `source/`, builds every target:

| Target | Since |
|---|---|
| Linux x64 | always |
| Windows 7 SP1+, x86 and x64 | v5.0 (Windows XP dropped) |
| Linux ARM64 | built and tested in CI since v4.0; release binary since v5.0g |
| macOS 10.15+, universal | v5.0g (it was built in CI up to v5.0c, then failed and was dropped) |

The `.pjg` is the same on every platform: CI checks on each run that the
ARM64 binary writes the same bytes as the x64 one.

Windows XP needed a second C++14 tree, `sourcelegacy/`; it went with XP and
was removed in v5.0c.

## Version numbers

- **N.0x** (`5.0`, `5.0a`, … `5.0g`): long-term line, fixes and additions
  only, no format break.
- **N.Mx** (`4.1`, `4.2`, …): feature releases within a major line. A format
  break would land here.
- **A major bump** (`4.0f` → `5.0`) marks several things arriving together.
  v5.0 dropped Windows XP, shipped a security pass and added JPEG-LS at once.
  It is a support and scope signal, not a statement about the format: check
  the table above, not the version number.

v4.0b was an exception: it carried the diagonal-DC change first tagged as the
unreleased v4.1, renamed so the 4.1 slot stayed free. That feature release was
later folded into v5.0.

More in [docs/versionnumbering.md](https://github.com/YadeWira/packJPG/blob/master/docs/versionnumbering.md).
