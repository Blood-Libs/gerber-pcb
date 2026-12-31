# Changelog

All notable changes to `gerber_pcb` (`Blood-Libs/gerber-pcb`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy & Exact Fixed-Decimal Utilities (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `GerberError` covering syntax, format specifications,
    coordinate range/overflow, duplicate definitions, macro expressions, attributes, and writer inputs.
  - Exact `10^-6` fixed-decimal nano-unit coordinate conversion (`coord_to_f64`, `f64_to_coord_nano`,
    `pow10_i64`, `checked_mul_i64`) and zero-alloc byte comparison helpers (`slice_eq`, `slice_eq_ascii_ci`).
- **Core Zero-Alloc Views & Owned AST (`types.blood`):**
  - `@derive(Copy, Eq, Show)` streaming types (`Span`, `CoordFormat`, `Unit`, `InterpolationMode`,
    `QuadrantMode`, `Polarity`, `Mirroring`, `ApertureShapeView`, `ApertureDefView`, `MacroPrimView`,
    `AttrView`, `GerberEvent`) and Gerber X2 attribute classifiers (`classify_file_attr`,
    `classify_aperture_attr`, `classify_object_attr`).
  - Owned high-level AST (`GerberDoc`, `GerberCommand`, `ApertureDef`, `ApertureShape`,
    `ApertureMacro`, `MacroPrimitive`, `AttributeEntry`).
- **Zero-Allocation Lexer, Sub-Iterators & Macro Evaluator (`lexer.blood`):**
  - Exact fixed-decimal coordinate parser (`parse_coord_nano` with Leading & Trailing zero omission
    and strict digit-range validation), fast `parse_f64_span`, and zero-alloc sub-iterators
    (`AttrArgIter`, `MacroArgIter`, `MacroPrimIter`, `OutlinePointIter`) supporting all standard
    RS-274X macro primitives (`0`, `1`, `4`, `5`, `6`, `7`, `20`, `21`, `22`, `$n=<expr>`).
  - Zero-allocation recursive-descent arithmetic expression evaluator (`eval_macro_expr`,
    `eval_macro_val`) with standard operator precedence, parentheses, unary signs, `$1..$n` variables,
    division-by-zero rejection, and recursion depth bounds.
- **Streaming Parser & High-Level AST Builder (`parser.blood`):**
  - Compact 56-byte `@derive(Copy)` `GerberCommandIter` over `[u8]` parsing all RS-274X / Gerber
    X2/X3 extended commands (`FS`, `MO`, `AD`, `AM`, `LP`, `LM`, `LR`, `LS`, `SR`, `AB`, `TF`, `TA`,
    `TO`, `TD`, plus deprecated `IN`/`IP`/`IR`/`MI`/`OF`/`SF`/`AS`) and function codes (`D01`–`D03`,
    `D10+`, `G01`–`G04`, `G36`/`G37`, `G54`, `G70`/`G71`, `G74`/`G75`, `G90`/`G91`, `M02`/`M00`)
    with zero heap allocations.
  - High-level `parse_gerber` (strict `M02*` and duplicate aperture checks) and `parse_gerber_lenient`.
- **Modal Geometric State Machine & PCB Bounding-Box Engine (`state.blood`):**
  - `GraphicsState` & `BoundingBox` tracking active format, units, interpolation, quadrant mode,
    polarity, mirroring, rotation, scaling, step-and-repeat, active aperture, exact `(x, y)` nano
    cursor, and exact PCB bounding box (including `G74`/`G75` circular arc cardinal extrema and
    aperture half-extents) via `simulate_doc` and zero-alloc `simulate_bytes_zero_alloc`.
- **Canonical Gerber X2 Writer (`writer.blood`):**
  - `GerberWriter` and `write_gerber` emitting spec-compliant Gerber X2 files (`%FSLAX...*%`,
    `%MOMM*%`, `%TF`/`%TA`/`%TO`/`%TD`, `%AM`, `%ADD`, `%LP`/`%LM`/`%LR`/`%LS`, `%SR`, `%ABD`,
    `G01`–`G04`/`G36`/`G37`/`G74`/`G75`, `D01`–`D03`/`D10+`, `M02*`) 100% readable by Rust
    `gerber_parser 0.5.0`.
- **Verification Suite (`parser_tests.blood`, `state_writer_tests.blood`, `property_tests.blood`):**
  - 21 tests covering unit tests across all RS-274X/X2 commands and errors, exact arc/region/SR
    bounding boxes, canonical writer round-trip idempotence, `@budget(max_heap_allocs: 0)` proofs,
    `std.Tape` property round-trip tests, and zero-trap arbitrary/mutated fuzzing.
