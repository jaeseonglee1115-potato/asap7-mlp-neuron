# MLP neuron in ASAP7: full-custom layout and circuit design

![Final layout](docs/neuron_layout.png)

One neuron, `z = max(0, x0·w00 + x1·w10 + w20)`, with 2-bit signed inputs and weights (−1, 0, +1). Full-custom layout in the ASAP7 7 nm predictive PDK. Built for ECE 555 (Digital Circuits and Components) at UW–Madison, Fall 2026.

## What I did

### Physical design

- **Top-level placement:** 7 blocks in 6 rows of 270 nm cells, for a near-square outline that keeps the longest routes short.
- **Top-level routing:** flattened the blocks into one cell and routed between them in M1 to M3. Removed the leftover sub-block labels that caused LVS mismatches after flattening.
- **NOR2 layout:** about 3 fins per device fit in the 270 nm cell height, so the 6-fin PMOS is drawn as 2 fingers of 3 fins. This keeps β = 1.5.
- **Multiplier layout:** 4 cells abutted in one row with shared VDD/VSS rails.
- **AND2 layout:** a smaller NAND2 + INV cell that replaced the first version.
- **DRC fix:** cleared `FIN.S.1` in the full adder by extending the top-row fins.

### Circuit design

- **Multiplier (20 transistors):** with operands limited to −1, 0, +1, the product needs only a nonzero bit and a sign bit.
  - `P<0> = A0·B0`, built from NAND2 + INV
  - `P<1> = A0·B0·(A1 ⊕ B1)`, built from XNOR + NOR2
- **Late input near the output:** the XNOR output arrives last, so it drives the NOR2 PMOS closest to the output.
- **Verification:** all 9 valid input combinations checked in HSPICE with an FO4 load, 25 ps edges and VDD = 0.9 V ([testbench](Multiplier/tb_mult_func.sp)).

## The finished neuron

| | |
|---|---|
| Transistors | 112 |
| Bounding box | 1.620 µm × 1.664 µm (2.696 µm²) |
| Function | 243 / 243 input states correct, before and after extraction |
| Worst-case delay | 49.2 ps schematic, 100.8 ps extracted (VDD = 0.9 V, FO4 load) |
| LVS | Correct |
| DRC | Only `ACTIVE.LUP.1` (latch-up rule, no well taps in the cells) |

Tools: Cadence Virtuoso, Calibre, HSPICE.

## Credits

- **Josh Amann:** optimized neuron logic, adders, XNOR, NAND2, INV, Positive Logic and Z<0> cells, final top-level DRC/LVS
- **Karol Yan:** MUX, Majority cell, full-neuron testbench, extraction and delay measurement

Equations, truth tables and sizing are in [DESIGN_NOTES.md](DESIGN_NOTES.md). Reports are in [docs/](docs).
