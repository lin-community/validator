# validator

English | [简体中文](README.zh-CN.md)

Composable pure-Lin validation library built on [`lin-community/regex`](https://github.com/lin-community/regex), [`lin-community/url`](https://github.com/lin-community/url), and [`lin-community/decimal`](https://github.com/lin-community/decimal).

## Features

- **Composable Multi-Error Collection**: `Validator` accumulates structured `FieldError{ field, code, message }` entries in `ValidationErrors` with `Merge`, `ForField`, and `Finish() -> Unit ! ValidationErrors`.
- **Built-in Rules & Predicates**:
  - `Required`, `MinLen` / `MaxLen` (UTF-8 character count)
  - `RangeI64`, `RangeDecimal` / `RangeDecimalVal` (exact arbitrary-precision via `decimal`)
  - `Email` (pragmatic RFC 5321/5322)
  - `HttpUrl` (absolute `http`/`https` via `url.Parse`)
  - `Ipv4`, `Ipv6` (RFC 4291 with `::` compression and IPv4 tail), `Cidr`
  - `Uuid` (`8-4-4-4-12` hex)
  - `IsoDate` (`YYYY-MM-DD` with full Gregorian leap-year calendar validation)
  - `LuhnCard` (ISO/IEC 7812 mod-10)
  - `CnMobile` (`1[3-9]\d{9}`)
  - `CnResidentId18` (GB 11643-1999: GB/T 2260 province code, birth date, ISO 7064 Mod 11-2 checksum)
  - `CnUscc18` (GB 32100-2015: Unified Social Credit Code Mod-31 checksum)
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

## License

Apache-2.0 — see [LICENSE](LICENSE).
