# validator

[English](README.md) | 简体中文

基于 [`lin-community/regex`](https://github.com/lin-community/regex)、[`lin-community/url`](https://github.com/lin-community/url) 与 [`lin-community/decimal`](https://github.com/lin-community/decimal) 构建的可组合纯 Lin 字段校验库。

## 功能特性

- **可组合多错误收集**：`Validator` 在 `ValidationErrors` 中收集结构化 `FieldError{ field, code, message }`，支持 `Merge`、`ForField`、`Clear` / `Validator.Reset`（零分配复用）、`FormatInto` 以及 `Finish() -> Unit ! ValidationErrors`。
- **内置校验规则与谓词**（100% 安全纯 Lin，零 `unsafe`，热路径零分配）：
  - `Required`、`MinLen` / `MaxLen`（按 UTF-8 字符计数）、`NoControlChars`、`NoCrlfOrNul`
  - `RangeI64`、`RangeDecimal` / `RangeDecimalVal`（18 位有效数字零分配精确快路径 + `decimal` 任意精度回退）
  - `Email`（RFC 5321/5322 严格实用校验，零分配）
  - `HttpUrl`（基于 `url.Parse` 的 `http`/`https` 绝对 URL 校验，零分配协议头预检）
  - `Ipv4`、`Ipv6`（RFC 4291，支持 `::` 压缩与内嵌 IPv4）、`Cidr`
  - `Uuid`（标准 `8-4-4-4-12` 十六进制格式）
  - `IsoDate`（`YYYY-MM-DD`，含完整公历闰年校验）
  - `LuhnCard`（ISO/IEC 7812 Luhn mod-10 校验，零分配逆序扫描）
  - `CnMobile`（`1[3-9]\d{9}`）、`E164Phone`（`+[1-9][0-9]{6,14}`）
  - `CnResidentId18`（GB 11643-1999：O(1) 位图 GB/T 2260 省级代码、出生日期与 `.rodata` ISO 7064 Mod 11-2 校验位）
  - `CnUscc18`（GB 32100-2015：O(1) 字符映射与 `.rodata` Mod-31 校验位）
  - `MatchesRegex` / `MatchesCompiled`（基于 `regex` 线性时间 NFA/PikeVM）

## 使用示例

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

## 安装

要求 **Lin `>=0.22.0`**。

```toml
[dependencies]
"lin-community/validator" = ">=0.1.4"
```

## 性能基准

测于官方 `Lin 0.22.0`（`aarch64-macos`，`lin bench --opt speed --time 100ms --samples 3 .`，零 `unsafe`，按 `rules.lin` / `rules_net.lin` / `rules_id.lin` 拆分且均 `<= 360L`）：

| 基准项 | 中位数 | 吞吐 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: |
| `BenchValidateCnResidentId18` | `45.8 ns` | `374.9 MB/s` | `0 B` | `0` |
| `BenchValidateFormPipeline`（6 项组合） | `738.9 ns` | — | `48 B` | `1` |
| `BenchValidateCnUscc18` | `82.6 ns` | `207.8 MB/s` | `0 B` | `0` |
| `BenchValidateLuhnCard` | `42.6 ns` | `425.4 MB/s` | `0 B` | `0` |
| `BenchValidateRangeDecimal` | `133.6 ns` | — | `0 B` | `0` |

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
