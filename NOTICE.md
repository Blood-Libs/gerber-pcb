# NOTICE

`gerber_pcb` (`Blood-Libs/gerber-pcb`) is an independent, clean-room pure Blood implementation of
the RS-274X / Gerber X2/X3 PCB manufacturing CAM format codec, featuring zero-allocation streaming
iterators, a high-level AST, a modal geometric state machine with exact arc bounding boxes, a
macro arithmetic expression evaluator, and a canonical Gerber X2 serializer.

## Upstream References Studied

- **Project:** `MakerPnP/gerber-parser` (crate `gerber_parser` `0.5.0`)
  - **Repository:** <https://github.com/MakerPnP/gerber-parser>
  - **Commit SHAs studied:** `8a07cc6064894cbf63978012969af5c1f656a30b` (crates.io `v0.5.0`) and `2a4a16edd08254cda667564d089fea89f491fc74` (trunk)
  - **Original Authors:** Nemo Andrea, Dominic Clifton
  - **Original License:** `MIT OR Apache-2.0`
- **Project:** `MakerPnP/gerber-types` (crate `gerber-types` `0.7.0`)
  - **Repository:** <https://github.com/MakerPnP/gerber-types>
  - **Commit SHAs studied:** `ffd48c9a689b1f6acb95970c81fb52d670cc4404` (crates.io `v0.7.0`) and `dde5837ba1039ed880516cc3d010dd2527c0f8ab` (trunk)
  - **Original Authors:** Danilo Bargen, Dominic Clifton
  - **Original License:** `MIT OR Apache-2.0`

## Specifications Implemented

- **Ucamco Gerber Layer Format Specification (RS-274X / Gerber X2 / X3):**
  - Extended commands: `FS` (Coordinate Format Specification, Leading/Trailing zero omission,
    Absolute/Incremental mode, `1..=6` integer & decimal digits), `MO` (`MM`/`IN`), `AD`
    (`C` Circle, `R` Rectangle, `O` Obround, `P` Regular Polygon, and custom Macro instantiation),
    `AM` (Aperture Macro with primitives `0` Comment, `1` Circle, `4` Outline, `5` Polygon,
    `6` Moire, `7` Thermal, `20` Vector Line, `21` Center Line, `22` Lower Left Line, plus
    `$n=<expr>` variable definitions and standard-precedence arithmetic expressions), `LP` (`LPD`/`LPC`),
    `LM` (`N`/`X`/`Y`/`XY`), `LR`, `LS`, `SR` (Step & Repeat), `AB` (Aperture Block), and Gerber X2
    attributes (`TF`, `TA`, `TO`, `TD`) plus deprecated image parameters (`IN`, `IP`, `IR`, `MI`,
    `OF`, `SF`, `AS`).
  - Function codes: `D01` (Interpolate/Draw), `D02` (Move), `D03` (Flash), `D10+` (Select Aperture),
    `G01`/`G02`/`G03` (Linear/CW/CCW Circular interpolation, including deprecated combined and modal
    `D01` forms), `G04` (human & `#@!` standard comments), `G36`/`G37` (Region Begin/End), `G54`,
    `G70`/`G71` (Legacy Units), `G74`/`G75` (Single/Multi-quadrant circular interpolation),
    `G90`/`G91` (Legacy Coordinate Mode), and `M02`/`M00` (End of File).

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT License
(see `LICENSE`).
