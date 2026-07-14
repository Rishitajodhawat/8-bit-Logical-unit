# 8-bit Logical Unit

## Overview

The 8-bit Logical Unit is a digital circuit that performs all standard bitwise logical operations (AND, NAND, OR, NOR, XOR, XNOR, NOT) on two 8-bit serial inputs. The design is built using a combination of:

- **SIPO** (Serial-In Parallel-Out) shift register
- **PISO** (Parallel-In Serial-Out) shift register
- **D Flip-Flops** (with enable/load)
- **Logic gates**
- **8:1 Multiplexers**

The design operates at a nominal supply voltage of **1.8V** and communicates serially on both input and output.

## Key Features

- 8-bit serial data processing
- Performs all logical operations (AND, NAND, OR, NOR, XOR, XNOR, NOT) via a single opcode-selectable unit
- Fully custom schematic and layout (DRC/LVS/PEX clean)

## Architecture

1. **SIPO (19 bits):** Serially loads 19 bits of input — 3-bit opcode followed by two 8-bit operands (A and B).
2. **DFF A / DFF B (8 bits each) + SEL (3 bits):** Latch the parallel data from the SIPO once loading completes.
3. **Gates + 8:1 MUX (×8):** Each bit-slice computes all 7 logical operations on the corresponding A/B bits; the opcode selects which result passes through.
4. **PISO:** Latches the 8-bit MUX output in parallel, then shifts it out serially, MSB first.

## Pin Configuration

| Pin | Description | Layout Location |
|-------|--------------------------------------------------|---------------------------|
| VDD | Supply voltage (1.8V) | Common VDD |
| GND | Ground (0V) | Common GND |
| CLK | Clock input | Common Clock |
| INPUT | Serial data input | SIPO (rightmost part) |
| LOAD | Load enable (active high) | 8-bit and 3-bit DFF |
| SHIFT | PISO control (0 = load, 1 = shift) | PISO (rightmost) |
| OUT | Serial output (MSB first) | PISO (leftmost part) |
| LSR | Debug pin — check SIPO contents after 19 cycles | SIPO (leftmost part) |

## Opcode (MUX Select) Table

The 3-bit select line (S2 S1 S0) chosen via the SIPO's SEL bits determines the operation:

| S2 (MSB) | S1 | S0 (LSB) | Operation |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | AND |
| 0 | 0 | 1 | NAND |
| 0 | 1 | 0 | OR |
| 0 | 1 | 1 | NOR |
| 1 | 0 | 0 | XOR |
| 1 | 0 | 1 | XNOR |
| 1 | 1 | 0 | NOT |

## Operation Sequence

1. **Load (19 cycles):** Serially shift in the 19-bit word into the SIPO — first the 3-bit opcode, then operand B (8 bits), then operand A (8 bits).
2. **Latch to DFFs (1 cycle):** On the next positive clock edge, data is latched into the internal D flip-flops and `LOAD` is de-asserted (`LOAD = 0`).
3. **Latch to PISO (1 cycle):** With `SHIFT = 0`, one clock pulse loads the MUX output into the PISO register.
4. **Serial output (8 cycles):** With `SHIFT = 1`, the PISO shifts out the result serially over `OUT`. The MSB appears immediately (does not wait for a clock edge); each subsequent bit is output on the following rising clock edges.

`LSR` can be probed to verify the SIPO's latched contents after the 19-cycle load phase.

### Timing Summary

| Operation | Clock Pulses |
|----------------|:---:|
| Load Input | 20 |
| Load (PISO) | 1 |
| Output | 8 |
| **Total** | **29** |

- Clock period, T = 20 ns
- Pulse width, PW = 10 ns
- Total transaction time, T_total = 29 × 20 ns = **580 ns**

## Area

```
Area = Width × Height
     = 309.175 µm × 504.449 µm
     = 155,977.24 µm²
```

## Electrical Characteristics

| Parameter | Symbol | Pre-Layout | Post-Layout | Unit |
|--------------------|-----------|-----------|-------------|------|
| Average Current | I_avg | 185 | 322.2 | µA |
| Peak Current | I_peak | 11.34 | 13.83 | mA |
| Average Power | P_avg | 333 | 579.96 | µW |
| Energy Consumption | E | 193.1 | 336.37 | pJ |
| Clock-to-Q Delay | T_cq | 237 | 372.2 | ps |

## Example Simulations

- **AND of A and B:** Verifies correct opcode decoding and bitwise AND output.
- **NOT of A:** Verifies single-operand inversion path through the MUX.

## Key Observations

- Peak current occurs during switching transitions.
- Low average power consumption, attributable to the CMOS implementation.

## Verification

Schematic and layout design for all modules were verified together, including DRC, LVS, Antenna checks, and PEX of the final integrated module.
