![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)

# FPU-130

FPU-130 is a compact `bfloat16` floating-point coprocessor. A host sends CRC-protected commands and operands over SPI, then reads back a 16-bit result with status flags. The design targets Tiny Tapeout's IHP SG13G2 130 nm shuttle.

The full design spec is published at [140oo041.github.io/FPU](https://140oo041.github.io/FPU/); the source lives in [docs/FPU_Design_Spec_v0.5.html](docs/FPU_Design_Spec_v0.5.html).

## Design Summary

- Number format: `bfloat16` (`1` sign bit, `8` exponent bits, `7` mantissa bits)
- Physical clock constraint: `35 ns` (about `28.6 MHz`); final operating frequency is not yet characterized
- Transport: SPI Mode 0, MSB-first
- Execution model: combinational arithmetic core with a Dadda multiplier and reciprocal-LUT division
- Integrity: one `CRC-8/AUTOSAR` byte over each request
- State: one 16-bit accumulator (`ACC`) for chained operations
- Tiny Tapeout allocation: `1x2` on IHP SG13G2

## Supported Operations

| Opcode | Mnemonic | Description |
| --- | --- | --- |
| `000` | `ADD` | `a + b` |
| `001` | `SUB` | `a - b` |
| `010` | `MUL` | `a * b` |
| `011` | `DIV` | `a / b` |
| `100` | `NEG` | `-a` |
| `101` | `ABS` | `abs(a)` |
| `110` | `SLT` | returns `1.0` if `a < b`, else `0.0` |
| `111` | `NOP` | no writeback, used for status/control flow |

The arithmetic core is combinational and its result is captured after the complete request arrives. Because SPI readback is full-duplex, the host reads the completed 24-bit status/result word in a following transaction or alongside a later request.

## Number Format

All operands and results use `bfloat16`. Each value is transferred as two bytes, high byte first:

- `bit 15`: sign
- `bits 14:7`: exponent with bias `127`
- `bits 6:0`: mantissa

Because the exponent is compatible with IEEE-754 `fp32`, a host can usually get away with just truncating an `fp32` value down to its top 16 bits to produce a `bfloat16`.

## Interface

### Tiny Tapeout Pin Map

| Pin | Direction | Signal | Purpose |
| --- | --- | --- | --- |
| `uio[0]` | in | `spi_cs_n` | SPI chip select |
| `uio[1]` | in | `spi_mosi` | SPI host-to-FPU data |
| `uio[2]` | out | `spi_miso` | SPI FPU-to-host data |
| `uio[3]` | in | `spi_sck` | SPI clock |
| `uio[7:4]` | in | unused | ignored by the RTL |
| `ui_in[7:0]` | in | unused | ignored by the RTL |
| `uo_out[7:0]` | out | unused | driven to zero |

The RTL drives `uio_oe = 0x04`, making only MISO an output.

### SPI Framing

Each request starts with an 8-bit command byte:

- `bits 7:5`: opcode
- `bit 4`: accumulator select
- `bit 3`: arity (`0` unary, `1` binary)
- `bits 2:0`: request tag

A unary request is four bytes:

```text
[command] [A high] [A low] [CRC-8]
```

A binary request is six bytes:

```text
[command] [A high] [A low] [B high] [B low] [CRC-8]
```

The 24-bit response is `[status] [result high] [result low]`. Status contains the echoed three-bit tag, CRC error, a valid marker, underflow, overflow, and NaN flags.

## Microarchitecture

The implemented datapath contains:

- exponent alignment and add/subtract logic
- an 8x8 combinational Dadda multiplier
- a reciprocal lookup table used by division
- normalization and round-to-nearest-even logic
- 16-bit `ACC` register for chaining results
- synchronized SPI receive and 24-bit result serialization

## Repository Layout

- [docs/FPU_Design_Spec_v0.5.html](docs/FPU_Design_Spec_v0.5.html): implementation-aligned design spec
- [docs/FPU_Compute_Core_Documentation.html](docs/FPU_Compute_Core_Documentation.html): detailed compute-core architecture and arithmetic behavior
- [docs/index.html](docs/index.html): GitHub Pages entry page for the spec
- [docs/info.md](docs/info.md): Tiny Tapeout datasheet source
- [src/project.v](src/project.v): Tiny Tapeout top-level RTL
- [src/config.json](src/config.json): project configuration
- [test/test.py](test/test.py): cocotb tests
- [test/Makefile](test/Makefile): simulation entrypoint

## Running the Tests

Install the Python dependencies:

```sh
python -m pip install -r test/requirements.txt
```

Run the RTL simulation:

```sh
cd test
make -B
```

If you want to inspect waveforms:

```sh
gtkwave tb.fst tb.gtkw
```

## Project Status

The RTL implements the SPI transport, arithmetic datapath, accumulator, status flags, and readback path. Cocotb covers directed and randomized arithmetic, protocol behavior, status/result readback, and top-level gate simulation.

Physical sign-off is still pending. In particular, the advertised `50 MHz` in `info.yaml` conflicts with the current `35 ns` hardening constraint, and final timing/utilization/DRC/LVS evidence is not checked into the repository. See Rev 0.5 §19 for the remaining release items.
