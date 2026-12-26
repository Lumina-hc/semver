# semver

Semantic Versioning (SemVer) for [LuminaLang](https://github.com/Lumina-hc/LuminaLang):
validation, comparison, bumping and version-range matching.

## Install

```bash
pho add semver
```

## Usage

```lum
use io::println
use semver::compare, satisfies, bump_minor, is_valid

fn main() i32 {
    println(compare("1.2.3-rc.1", "1.2.3"))
    println(satisfies("1.4.2", "^1.2.0"))
    println(satisfies("0.9.0", "^1.2.0"))
    println(bump_minor("1.2.3"))
    println(is_valid("01.2.3"))
    back 0
}
```

```
-1
true
false
1.3.0
false
```

## API

| Function | Result |
| -------- | ------ |
| `is_valid(v) bool` | follows the SemVer grammar, including pre-release and build metadata rules |
| `major(v) i32`, `minor(v) i32`, `patch(v) i32` | numeric core components |
| `prerelease(v) string` | pre-release without the leading `-`, or `""` |
| `build(v) string` | build metadata without the leading `+`, or `""` |
| `core(v) string` | `major.minor.patch` without pre-release or build |
| `is_stable(v) bool` | valid and without pre-release |
| `compare(a, b) i32` | `-1`, `0` or `1`; pre-release precedence per SemVer; build metadata is ignored; invalid versions sort before valid ones |
| `gt`, `lt`, `eq`, `gte`, `lte` | boolean wrappers around `compare` |
| `bump_major(v)`, `bump_minor(v)`, `bump_patch(v)` | arithmetic bump: `bump_major("0.9.9")` -> `1.0.0`, `bump_minor("1.2.3")` -> `1.3.0`, `bump_patch("1.2.3")` -> `1.2.4`; pre-release/build are dropped |
| `release(v) string` | same as `core(v)` |
| `satisfies(v, req) bool` | range matching, see below |

### Ranges (`satisfies`)

- Comparisons: `>=1.2.0`, `<=1.2.3`, `>1.2.3`, `<1.8.0`, `=1.2.3`, or a plain `1.2.3`.
- Caret: `^1.2.3` allows `1.2.3` up to any `1.x.y`; `^0.2.3` allows `0.2.3` up to
  any `0.2.x`; `^0.0.3` allows only the exact `0.0.3`; partials `^1`, `^0.2` are supported.
- Tilde: `~1.2.3` allows patch-level changes (`1.2.x`); `~1.2` and `~1` are supported.
- Partial and wildcard versions: `1.2.x`, `1.2` mean any `1.2.y`; `1.x`, `1`
  mean any `1.y.z`; `*` matches any valid version.
- Combine ranges with spaces or commas (all must hold):
  `satisfies("1.5.0", ">=1.2.0 <1.8.0")`.
- Comparison operators accept partial versions by filling missing parts with `0`
  (`>=1.2` is `>=1.2.0`). Range checks use SemVer precedence directly, so a
  pre-release such as `1.3.0-rc.1` is inside `^1.2.3`.

## License

Apache-2.0
