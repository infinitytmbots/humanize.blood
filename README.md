<div align="center">

# humanize

**Numbers, sizes and times that people can read.**

[Get started](#get-started) · [Examples](#examples) · [Reference](#reference) · [Changelog](CHANGELOG.md)

</div>

> [!WARNING]
> **Blood is early pre-alpha and will change a lot, with no backward compatibility before 1.0.**
> This version is built and tested with Blood 0.0.19.

humanize is a library for the [Blood](https://github.com/anomalyco/blood) programming language. It writes `1.5 GB`, `3 minutes ago` and `2 hours, 5 minutes`, and reads sizes, durations and short numbers back.

- **Integer arithmetic.** Sizes, durations and counts avoid floating-point errors. Rounding promotes 999,950 bytes to `1 MB`.
- **Strict.** `1,5 GB` is an error, not 15 GB, and errors say where the problem is.
- **Self-contained.** It has no dependencies and needs no capabilities (`caps: []`). You pass in the current time.

## Get started

Use Blood 0.0.19. From your app's package directory, install the tagged release and lock its contents.

```sh
blood pkg add github:infinitytmbots/humanize.blood@v0.1.0 --name humanize
blood pkg lock
```

In an app named `app`, put this in `main.blood`.

```rust
namespace app

pub fn main() fails { std.sys.IoError } {
    provide { std.sys.Host } {
        let now = std.sys.Clock.wall()
        let saved = std.time.Timestamp { ns: now.ns - 180_000_000_000 }
        std.sys.Stdio.write_out("${humanize.bytes(1536)}, saved ${humanize.relative(saved, now)}\n")?
    }
}
```

Run `blood run` to print `1.5 KB, saved 3 minutes ago`. On Linux x86-64, use `BLOOD_CPU=generic blood run` with Blood 0.0.19 to avoid a [linker issue](https://github.com/anomalyco/blood/issues/82).

To test a source checkout directly, run `blood test` from the library directory. Use `BLOOD_CPU=generic blood test` on Linux x86-64. If you make this package a local workspace member, move the `toolchain` pin from `package.blood` to the root `workspace.blood`.

## Examples

### Format with options

Most `_with` functions take an options struct. Set only the fields you need. `plural_with` takes the singular and plural words directly.

```rust
test "options" {
    let took = std.time.seconds(7_509)
    assert humanize.duration(took) == "2 hours, 5 minutes"
    assert humanize.duration_with(took, humanize.DurationOptions { style: .Short, max_units: 3 }) == "2h 5m 9s"
    assert humanize.bytes_with(1536, humanize.ByteOptions { decimals: 2, units: .Binary }) == "1.5 KiB"
}
```

### Read a setting and report mistakes

Parsers report `Malformed { at }` with a zero-based byte offset, or `std.Overflow` when the value is too large.

```rust
fn read_limit(text: str) -> str {
    try {
        "limit is ${humanize.bytes(humanize.parse_bytes(text)?)}"
    } catch {
        Malformed { at } => "can't read the size at position $at",
        std.Overflow {} => "that size is too large",
    }
}

test "a decimal comma is refused" {
    assert read_limit("1.5 GB") == "limit is 1.5 GB"
    assert read_limit("1,5 GB") == "can't read the size at position 1"
}
```

## Reference

| Call | Result |
|---|---|
| `bytes(1536)` | `1.5 KB` |
| `bytes_binary(1536)` | `1.5 KiB` |
| `parse_bytes("1.5 GiB")?` | `1610612736` |
| `duration(std.time.seconds(7509))` | `2 hours, 5 minutes` |
| `clock(std.time.seconds(7509))` | `2:05:09` |
| `parse_duration("1h30m")?` | 5,400 seconds, as a `std.time.Duration` |
| `relative(then, now)` | `3 minutes ago`, `in 2 weeks`, `just now` |
| `day(date, today)` | `yesterday`, `Jun 5`, `Jun 5, 2007` |
| `comma(1234567)` | `1,234,567` |
| `comma_u64(1234567)` | `1,234,567` |
| `comma_f64(1234.5, 2)` | `1,234.50` |
| `ordinal(22)` | `22nd` |
| `compact(3400000)` | `3.4M` |
| `parse_compact("10k")?` | `10000` |
| `metric(0.0047, "A")` | `4.7 mA` |
| `plural(3, "file")` | `3 files` |
| `plural_with(3, "child", "children")` | `3 children` |
| `list(["Ada", "Bo", "Cam"])` | `Ada, Bo and Cam` |

| Options | Fields and defaults |
|---|---|
| `ByteOptions` | `units: .Decimal`, `decimals: 1`, `keep_zeros: false`, `space: true` |
| `CompactOptions` | `style: .Short`, `decimals: 1`, `keep_zeros: false` |
| `DurationOptions` | `style: .Long`, `max_units: 2`, `smallest: .Nanosecond` |
| `ListOptions` | `word: "and"`, `final_comma: false` |
| `MetricOptions` | `digits: 3`, `keep_zeros: false` |
| `RelativeOptions` | `style: .Long` |

- `KB` is 1,000 bytes and `KiB` is 1,024, both when writing and when reading.
- For sizes and compact numbers, `keep_zeros` pads scaled values such as `1.0 MB`. Counts below the first unit stay whole, as in `42 B` and `42`.
- Durations truncate omitted units and stop at days. In `parse_duration`, `m` means minutes. Each part drops fractions of a nanosecond before addition, so `0.5ns 0.5ns` gives zero.
- `relative` counts 30 days per month, capped at 11 months until the first 365-day year.
- `decimals` goes up to 18, `digits` from 1 to 17, and `max_units` starts at 1. Other values trap, so check them first if they come from a user.
- Names, units and list items are copied as they are. Escape them yourself for HTML or a terminal.
- Output is English only.

### Reading formatted values back

Keep the original value for storage. Rounded sizes and compact numbers can lose precision or exceed the parser's range. For example, the largest `u64` displays as `16 EiB` in binary units, one byte above the limit. Even with 18 places, 1,048,577 bytes in MiB parses back as 1,048,576 bytes.

For an exact round trip, use these settings.

| Value | Format | Parse |
|---|---|---|
| Bytes | `comma_u64(n)` or `bytes_with` with decimal units and `decimals: 18` | `parse_bytes` |
| Signed count | `comma(n)` or `compact_with` with `decimals: 18` in either style | `parse_compact` |
| Duration | `duration_with` with `max_units: 7` and `smallest: .Nanosecond` | `parse_duration` |

## Coming from another language

| [go-humanize](https://github.com/dustin/go-humanize) | [Python humanize](https://github.com/python-humanize/humanize) | This library |
|---|---|---|
| `Bytes`, `IBytes` | `naturalsize` | `bytes`, `bytes_binary` |
| `ParseBytes` | | `parse_bytes` |
| `Comma` | `intcomma` | `comma` |
| | `intword` | `compact` |
| `Ordinal` | `ordinal` | `ordinal` |
| `Time`, `RelTime` | `naturaltime` | `relative` |
| | `precisedelta` | `duration` |
| | `naturalday` | `day` |
| `SI` | `metric` | `metric` |

Sizes use `KB` where both of those use `kB`, and zeros at the end are dropped: `1 MB`, not `1.0 MB`. Set `keep_zeros` to keep them.

## Issues and license

Bug reports and ideas are welcome in [issues](https://github.com/infinitytmbots/humanize.blood/issues). This is an independent project, not made by the Blood team.

humanize is [MIT licensed](LICENSE).
