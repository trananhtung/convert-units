# convert-units

[![crates.io](https://img.shields.io/crates/v/convert-units.svg)](https://crates.io/crates/convert-units)
[![docs.rs](https://docs.rs/convert-units/badge.svg)](https://docs.rs/convert-units)
[![CI](https://github.com/trananhtung/convert-units/actions/workflows/ci.yml/badge.svg)](https://github.com/trananhtung/convert-units/actions/workflows/ci.yml)
[![license](https://img.shields.io/crates/l/convert-units.svg)](#license)

**Convert between units of measurement** — length, area, mass, volume, temperature, time,
digital, speed, pressure, energy, power, frequency, angle, and more (**23 measures, 185
units**), with a fluent API.

A faithful Rust port of the popular
[`convert-units`](https://www.npmjs.com/package/convert-units) npm package.

- **Zero dependencies**
- `to_best` to pick the most readable unit
- `describe`, `list`, `measures`, and `possibilities` introspection
- Differential-tested against the reference `convert-units` implementation (all 185 × 185
  unit pairs)

## Install

```toml
[dependencies]
convert-units = "0.1"
```

## Usage

```rust
use convert_units::convert;

assert_eq!(convert(1.0).from("kg").unwrap().to("lb").unwrap(), 2.2046244201837775);
assert_eq!(convert(100.0).from("cm").unwrap().to("m").unwrap(), 1.0);
assert_eq!(convert(0.0).from("C").unwrap().to("F").unwrap(), 32.0);
assert_eq!(convert(1.0).from("GB").unwrap().to("MB").unwrap(), 1024.0);

// Cross-measure conversions are rejected:
assert!(convert(1.0).from("kg").unwrap().to("m").is_err());
```

Pick the most appropriate unit:

```rust
use convert_units::convert;

let best = convert(12000.0).from("mm").unwrap().to_best().unwrap();
assert_eq!((best.val, best.unit), (12.0, "m"));
```

Introspect the available units:

```rust
use convert_units::{convert, describe, measures, list};

assert_eq!(describe("kg").unwrap().singular, "Kilogram");
assert_eq!(measures().len(), 23);
assert_eq!(list(Some("length")).len(), 9);
assert_eq!(convert(1.0).from("kg").unwrap().possibilities(), ["mcg", "mg", "g", "kg", "mt", "oz", "lb", "t"]);
```

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE) at your option.
