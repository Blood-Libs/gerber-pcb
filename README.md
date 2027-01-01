# `gerber_pcb` — Pure Blood Zero-Alloc RS-274X / Gerber X2/X3 PCB Manufacturing CAM Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/gerber-pcb/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/gerber-pcb/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/gerber-pcb@v0.1.0 --name gerber_pcb`
> **Docs & Benchmarks:** [blood-libs.github.io/gerber-pcb/](https://blood-libs.github.io/gerber-pcb/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Geospatial, Geometry & 3D

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.420 ms | 3.001 ms | **Blood 7.15× faster** |
| WASM32 `Oz` gz | 32.5 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 220.8 KiB / 1968 KiB | 1884.1 KiB / 5600 KiB | -88% ELF |
| LLVM Tests | 21/21 passed (0.93s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation **RS-274X / Gerber X2/X3** PCB manufacturing CAM codec in pure
**Blood `v0.0.26`**, inspired by `MakerPnP/gerber-parser` (`gerber_parser 0.5.0`) and
`MakerPnP/gerber-types` (`gerber-types 0.7.0`).

Supported capabilities:

- **Zero-Allocation Streaming Parser (`GerberCommandIter`, `lexer.blood` + `parser.blood`):**
  - Compact 56-byte `@derive(Copy)` streaming iterator directly over `[u8]` with **0 heap allocations** (proven under `@budget(max_heap_allocs: 0)` in the Blood BIR VM).
  - **Extended Commands (`%...*%`):**
    - `FS` — Coordinate Format Specification (Leading/Trailing zero omission, Absolute/Incremental mode, `X`/`Y` integer & decimal digits `1..=6`).
    - `MO` — Units (`MM` / `IN`).
    - `AD` — Aperture Definitions (`D10`..`D2147483647`): `C` Circle, `R` Rectangle, `O` Obround, `P` Regular Polygon (vertices/rotation/hole), and custom Macro instantiation with `X`-separated parameters (`MacroArgIter`).
    - `AM` — Aperture Macros (`MacroPrimIter`, `OutlinePointIter`) supporting all standard primitives: `0` Comment, `1` Circle, `4` Outline, `5` Polygon, `6` Moire, `7` Thermal, `20` Vector Line, `21` Center Line, `22` Lower Left Line, plus `$n=<expr>` variable definitions and a zero-alloc arithmetic expression evaluator (`eval_macro_expr`, `eval_macro_val`).
    - `LP` (`LPD`/`LPC`), `LM` (`N`/`X`/`Y`/`XY`), `LR`, `LS`, `SR` (Step & Repeat), `AB` (Aperture Block), and Gerber X2 attributes (`TF`, `TA`, `TO`, `TD` with zero-alloc `AttrArgIter` and standard classifiers) plus deprecated image parameters (`IN`, `IP`, `IR`, `MI`, `OF`, `SF`, `AS`).
  - **Function Codes (`...*`):**
    - `D01` (Interpolate/Draw), `D02` (Move), `D03` (Flash) using exact scaled `10^-6` nano-unit integers (`i64`) with lossless `coord_to_f64` conversion.
    - `D10+` (Select Aperture), `G01`/`G02`/`G03` (Linear/CW/CCW Circular interpolation, including deprecated combined `G01X...D01*` and modal `D01` forms), `G04` (plain and `#@!` standard comments), `G36`/`G37` (Region Begin/End), `G54` (including `G54D10*`), `G70`/`G71` (Legacy Units), `G74`/`G75` (Single/Multi-quadrant arcs), `G90`/`G91` (Legacy Coordinate Mode), and `M02`/`M00` (End of File).
- **High-Level Owned AST (`GerberDoc`):** `parse_gerber` (strict `M02*` and duplicate aperture validation) and `parse_gerber_lenient`, with `find_aperture_index` / `find_macro_index` helpers.
- **Modal Geometric State Machine (`GraphicsState`, `state.blood`):** tracks active format, units, coordinate mode, interpolation, quadrant mode, polarity, mirroring, rotation, scaling, step-and-repeat, active aperture, exact `(x, y)` nano cursor, and exact 2D PCB `BoundingBox` across traces, pads, regions, and `G74`/`G75` circular arcs (including cardinal circle extrema) via `simulate_doc` and zero-alloc `simulate_bytes_zero_alloc`.
- **Canonical Gerber X2 Writer (`GerberWriter`, `writer.blood`):** emits canonical RS-274X / Gerber X2 files (`%FSLAX...*%`, `%MOMM*%`, `%TF`/`%TA`/`%TO`/`%TD`, `%AM`, `%ADD`, `%LP`/`%LM`/`%LR`/`%LS`, `%SR`, `%ABD`, `G01`–`G04`/`G36`/`G37`/`G74`/`G75`, `D01`–`D03`/`D10+`, `M02*`) 100% readable by `gerber_pcb` and Rust `gerber_parser 0.5.0`.

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (`std` only), zero disk/network I/O — runs identically on native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Zero-allocation streaming verified:** `GerberCommandIter`, `MacroPrimIter`, `MacroArgIter`, `OutlinePointIter`, `AttrArgIter`, `eval_macro_expr`, and `simulate_bytes_zero_alloc` perform **0 heap allocations**, proven by `@budget(max_heap_allocs: 0)` unit tests and across a full 233.60 KiB / 13,352-command multilayer PCB benchmark fixture in the Blood BIR VM.
- **Fuzz-hardened:** checked `i64` coordinate arithmetic, strict format bounds, bounded macro expression recursion depth, and `std.Tape` property/fuzz suites with zero traps on arbitrary or mutated bytes.

## Installation

Add `gerber_pcb` to your `package.blood`:

```blood
Package {
    name: "my_pcb_cam_tool"
    src: "."
    deps: [
        Dep { name: "gerber_pcb", git: "https://github.com/Blood-Libs/gerber-pcb", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Streaming Parsing (`@budget(max_heap_allocs: 0)`)

```blood
let it: gerber_pcb.GerberCommandIter = gerber_pcb.GerberCommandIter.new(gerber_bytes)
loop {
    let .Some(ev) = it.next()? else { break }
    match ev {
        .FormatSpec(cf) => { let _ = (cf.x_int, cf.x_dec) }
        .ApertureDef(av) => { let _ = av.code }
        .Interpolate { x, y, i, j } => {
            let x_mm: f64 = gerber_pcb.coord_to_f64(x ?? 0i64)
            let _ = (x_mm, y, i, j)
        }
        .Flash { x, y } => { let _ = (x, y) }
        .EndOfFile => break,
        _ => (),
    }
}
```

### Exact PCB Bounding Box & Modal State Simulation

```blood
let st: gerber_pcb.GraphicsState = gerber_pcb.simulate_bytes_zero_alloc(gerber_bytes)?
if st.bbox.valid {
    let board_w: f64 = st.bbox.width()
    let board_h: f64 = st.bbox.height()
    let _ = (board_w, board_h, st.draw_count, st.flash_count, st.arc_count)
}
```

### Generating Canonical Gerber X2 Files

```blood
let cf: gerber_pcb.CoordFormat = gerber_pcb.CoordFormat.default_mm()
let w: gerber_pcb.GerberWriter = gerber_pcb.GerberWriter.new(cf)
w.write_format_spec(cf)?
w.write_units(.Millimeters)
w.write_aperture_def(gerber_pcb.ApertureDef {
    code: 10i32,
    shape: .Circle { diameter: 0.25, hole_diameter: .None },
})?
w.write_select_aperture(10i32)?
w.write_quadrant(.Multi)
w.write_interpolation(.Linear)
w.write_move(.Some(0i64), .Some(0i64))?
w.write_interpolate(.Some(25_000_000i64), .Some(10_000_000i64), .None, .None)?
w.write_eof()
let bytes: Vec<u8> = w.finish()
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-allocation `@derive(Copy, Eq, Show)` `GerberError` taxonomy + exact fixed-decimal `10^-6` nano-unit & slice helpers |
| `types.blood` | Zero-alloc `@derive(Copy)` views (`Span`, `CoordFormat`, `ApertureDefView`, `MacroPrimView`, `AttrView`, `GerberEvent`), X2 attribute classifiers, and owned `GerberDoc` AST |
| `lexer.blood` | Zero-alloc byte scanner, `parse_coord_nano` (Leading/Trailing zero omission), `parse_f64_span`, `AttrArgIter`, `MacroArgIter`, `MacroPrimIter`, `OutlinePointIter`, and `eval_macro_expr` |
| `parser.blood` | Compact 56-byte `@derive(Copy)` `GerberCommandIter` streaming parser + `parse_gerber` & `parse_gerber_lenient` AST builders |
| `state.blood` | Modal `GraphicsState` machine & exact 2D `BoundingBox` engine (linear traces, `G74`/`G75` arcs with cardinal extrema, flashes, `G36`/`G37` regions, `SR` step-and-repeat) |
| `writer.blood` | Canonical `GerberWriter` and `write_gerber` serializer (`gerber_parser 0.5.0` compatible) |
| `parser_tests.blood` | 10 parser/lexer/macro/attribute/error unit tests |
| `state_writer_tests.blood` | 7 geometric state, arc bounding box, and writer round-trip tests |
| `property_tests.blood` | 4 `@budget(max_heap_allocs: 0)` proofs, `std.Tape` round-trip property suite, and zero-trap fuzzers |

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `gerber_parser` 0.5.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`7310231333229316014`), ABBA interleaving, and `5×` liveness gates. Full harness and all 172 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 169-gerber-pcb Benchmark Workload (RS-274X / Gerber X2 PCB Manufacturing CAM Decode)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.420 ms/call | 3.001 ms/call | **Blood 7.15× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1968 KiB | 5600 KiB | -65% |
| **Native ELF binary** (stripped release) | 220.8 KiB | 1884.1 KiB | -88% |
| **Release build time** (cold) | 2.2s | 14.8s | 6.7× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.576 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 92.0 KiB / **36.9 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 63.5 KiB / **32.5 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=21 executed=21 passed=21 failed=0 skipped=0 refused=0` (0.93s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 7.15× faster natively** (`0.420 ms` vs `3.001 ms`) and Blood runs **100% freestanding in WASM32** (`0.576 ms`, `32.5 KiB` `Oz` gz, `0` host imports), whereas `gerber_parser` 0.5.0 fails freestanding `wasm32-unknown-unknown`, with `0 unsafe`, `caps: []`, -88% native ELF, and -65% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

MIT License — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
