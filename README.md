# semver

Semantic Versioning 2.0.0 for [LuminaLang](https://github.com/Lumina-hc/LuminaLang):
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
    println(satisfies("2.0.0", "^1.2.0"))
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
| `is_valid(v) bool` | follows SemVer 2.0.0 grammar, including pre-release and build metadata rules |
| `major(v) i32`, `minor(v) i32`, `patch(v) i32` | numeric core components |
| `prerelease(v) string` | pre-release without the leading `-`, or `""` |
| `build(v) string` | build metadata without the leading `+`, or `""` |
| `core(v) string` | `major.minor.patch` without pre-release or build |
| `is_stable(v) bool` | valid and without pre-release |
| `compare(a, b) i32` | `-1`, `0` or `1`; pre-release precedence per SemVer; build metadata is ignored; invalid versions sort before valid ones |
| `gt`, `lt`, `eq`, `gte`, `lte` | boolean wrappers around `compare` |
| `bump_major(v)`, `bump_minor(v)`, `bump_patch(v)` | arithmetic bump: `1.2.3` -> `2.0.0`, `1.3.0`, `1.2.4`; pre-release/build are dropped |
| `release(v) string` | same as `core(v)` |
| `satisfies(v, req) bool` | range matching, see below |

### Ranges (`satisfies`)

- Comparisons: `>=1.2.0`, `<=1.2.3`, `>1.2.3`, `<2.0.0`, `=1.2.3`, or a plain `1.2.3`.
- Caret: `^1.2.3` means `>=1.2.3 <2.0.0`; `^0.2.3` means `>=0.2.3 <0.3.0`;
  `^0.0.3` means `>=0.0.3 <0.0.4`; partials `^1`, `^0.2` are supported.
- Tilde: `~1.2.3` means `>=1.2.3 <1.3.0`; `~1.2` and `~1` are supported.
- Partial and wildcard versions: `1.2.x`, `1.2` mean `>=1.2.0 <1.3.0`; `1.x`, `1`
  mean `>=1.0.0 <2.0.0`; `*` matches any valid version.
- Combine ranges with spaces or commas (all must hold):
  `satisfies("1.5.0", ">=1.2.0 <2.0.0")`.
- Comparison operators accept partial versions by filling missing parts with `0`
  (`>=1.2` is `>=1.2.0`). Range checks use SemVer precedence directly, so a
  pre-release such as `1.3.0-rc.1` is inside `^1.2.3`.

## License

Apache-2.0
