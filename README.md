# validator

English | [简体中文](README.zh-CN.md)

Composable pure-Lin validation library built on [`lin-community/regex`](https://github.com/lin-community/regex), [`lin-community/url`](https://github.com/lin-community/url), and [`lin-community/decimal`](https://github.com/lin-community/decimal).

## Features

- **Composable Multi-Error Collection**: `Validator` accumulates structured `FieldError{ field, code, message }` entries in `ValidationErrors` with `Merge`, `ForField`, `Clear` / `Validator.Reset` (zero-alloc reuse), `FormatInto`, and `Finish() -> Unit ! ValidationErrors`.
- **Built-in Rules & Predicates** (100% safe pure Lin, zero `unsafe`, zero-allocation hot paths):
  - `Required`, `MinLen` / `MaxLen` (UTF-8 character count), `NoControlChars`, `NoCrlfOrNul`
  - `RangeI64`, `RangeDecimal` / `RangeDecimalVal` (zero-alloc exact 18-digit scaled fast path with arbitrary-precision `decimal` fallback)
  - `Email` (pragmatic RFC 5321/5322, zero-alloc)
  - `HttpUrl` (absolute `http`/`https` via `url.Parse` with zero-alloc scheme pre-check)
  - `Ipv4`, `Ipv6` (RFC 4291 with `::` compression and IPv4 tail), `Cidr`
  - `Uuid` (`8-4-4-4-12` hex)
  - `IsoDate` (`YYYY-MM-DD` with full Gregorian leap-year calendar validation)
  - `LuhnCard` (ISO/IEC 7812 mod-10, zero-alloc reverse scan)
  - `CnMobile` (`1[3-9]\d{9}`), `E164Phone` (`+[1-9][0-9]{6,14}`)
  - `CnResidentId18` (GB 11643-1999: O(1) bitmask GB/T 2260 province code, birth date, `.rodata` ISO 7064 Mod 11-2 checksum)
  - `CnUscc18` (GB 32100-2015: O(1) alphabet mapping + `.rodata` Mod-31 checksum)
  - `MatchesRegex` / `MatchesCompiled` (linear-time NFA/PikeVM via `regex`)

## Usage

```lin
import validator

var v = validator.Validator.New()
v.Required("name", "Alice")
v.Email("email", "alice@example.com")
v.CnMobile("mobile", "13800138000")
v.CnResidentId18("id", "11010519491231002X")
v.RangeDecimal("amount", "42.50", "0.01", "1000.00")

match v.Finish() {
	.Ok(_) => println("valid")
	.Err(errs) => println(errs.ToString())
}
```

## Installation

Requires **Lin `>=0.22.0`**.

```toml
[dependencies]
"lin-community/validator" = ">=0.1.4"
```

## Benchmarks

Measured with the official `Lin 0.22.0` toolchain (`lin bench --opt speed --time 100ms --samples 3 .`) on `aarch64-macos` (`0 unsafe`, `<= 360L` per module across `rules.lin`, `rules_net.lin`, `rules_id.lin`):

| Benchmark | Median | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: |
| `BenchValidateCnResidentId18` | `45.8 ns` | `374.9 MB/s` | `0 B` | `0` |
| `BenchValidateFormPipeline` (6 rules) | `738.9 ns` | — | `48 B` | `1` |
| `BenchValidateCnUscc18` | `82.6 ns` | `207.8 MB/s` | `0 B` | `0` |
| `BenchValidateLuhnCard` | `42.6 ns` | `425.4 MB/s` | `0 B` | `0` |
| `BenchValidateRangeDecimal` | `133.6 ns` | — | `0 B` | `0` |

## License

Apache-2.0 — see [LICENSE](LICENSE).
