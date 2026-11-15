# ECC 8T SRAM Using Error Direction to Detect Silent Miscorrections

A 16-word × 8-bit 8T SRAM test chip for measuring how ECC handles real low-voltage bit errors. It combines extended Hamming (8,4) SEC-DED, on-chip fault injection and a direction-aware decoder that detects the 3-bit errors a standard SEC-DED decoder silently miscorrects.

ETRI 0.5 µm CMOS (5 V), 1.9 × 1.9 mm, 28 pins. Designed with open-source tools for the MyChip MPW, 2026 round 4.

![Chip block diagram with the write and read paths](docs/img/block_en.png)

## The idea

An extended Hamming (8,4) code corrects any 1-bit error and detects any 2-bit error. A 3-bit error is different: the syndrome points to a bit that was never wrong, the decoder flips it, and the output is wrong data with SEC = 1. From outside this looks like a normal single-bit correction, so the error goes unnoticed (silent miscorrection).

When VDDA or VDDW is lowered, reads and writes in this 8T SRAM fail in one direction only: a bit that should be 0 comes back as 1. A bit that reads 0 can therefore be trusted. The direction-aware decoder uses this. It only corrects bits that read 1, and when the syndrome points to a bit that reads 0, it reports the word as detected instead of miscorrecting it.

All 0 → 1 error patterns on the 16 codewords:

| Wrong bits | Patterns | Standard SEC-DED | Direction-aware |
|---|---|---|---|
| 1 | 64 | 64 corrected | 64 corrected |
| 2 | 112 | 112 detected | 28 corrected, 84 detected |
| 3 | 112 | 112 miscorrected (wrong data, SEC = 1) | 112 detected |

The chip makes real failures by lowering the cell supplies and reads the same stored words with both decoders, so the two can be compared on silicon.

## How it works

Storage is 16 words × 8 bits (4 data + 4 check). Addresses 0–14 are in the full-custom 8T array (15 rows × 8 columns). Address 15 is a reference word made of 8 standard-cell flip-flops, so the ECC and fault injection can still be shown if the array does not work.

- Write path (top row): DIN[3:0] → encoder → write fault injection → write driver → 8T cells in the row chosen by the row decoder. Bits flipped here are stored in the cells (stored error).
- Read path (bottom row): 8T cells → read circuit (precharge, keeper, sense) → read fault injection → decoder block → DOUT[3:0], SEC, DED. Bits flipped here leave the stored value unchanged (transient error).
- Decoder: normal reads use standard SEC-DED. Read mode 11 selects, through FI_POS, the direction view (direction-aware decoding) or the raw view (the stored 8 bits, 4 at a time, without correction).
- Supplies: only the cell supply VDDA and the write-driver supply VDDW have their own pins and are lowered in tests. The control and decoder blocks, the read circuit and the word lines stay at VDD = 5 V, so a failure made in the cells is always judged at the nominal voltage.

| FI_MODE | Write (WE = 1), k = FI_POS | Read (WE = 0) |
|---|---|---|
| 00 | store the codeword | normal read |
| 01 | flip bit k | flip bit k after sensing |
| 10 | flip bits k, k^1 | flip bits k, k^1 |
| 11 | flip bits k, k^1, k^2 | FI_POS 011: direction view (0 → 1), 010: direction view (1 → 0), others: raw view |

Standard decoding gives {SEC, DED} = 10 for a corrected single error and 01 for a detected double error. The direction view adds 11 for two corrected bits. The code, every mode and the pinout are in [docs/spec.md](docs/spec.md).

## Layout

<p align="center"><img src="docs/img/chip_en.png" alt="Chip layout with pad names" width="600"></p>

| Part | Details |
|---|---|
| Die | 1.9 × 1.9 mm standard frame (MPW_PAD_28pin), core 1.016 × 1.016 mm |
| Pads | 28 ETRI GPIO cells: 15 inputs (PIC), 6 outputs (POB8), 2 PVDD, 3 PVSS, 2 PANA for VDDA and VDDW (PADR port) |
| Control block `ecc_fi_ctrl` | encoder, fault injection, row decoder, reference word. Verilog → Yosys → qflow, 308 standard cells, 483.6 × 517.15 µm |
| SRAM macro | 8T array and column circuits, full custom (Python generators for Magic), 181.5 × 498.9 µm |
| Decoder block `ecc_dec` | combinational logic, 182 standard cells, 456.6 × 225.9 µm |
| Decoupling | 28.5 pF on VDDA, 57 pF on VDDW (NMOS gate capacitance) |
| 8T cell | 18.0 × 27.3 µm. Read current does not pass through the storage nodes, so a read does not disturb the cell (1.5 mV at most in simulation) |

## Verification

Simulations use ngspice with the ETRI PDK 260820 models.

| Check | Result |
|---|---|
| Cell write and read, 5 corners × 0/27/125 °C, VDD 4.5–5.5 V | all 45 conditions pass: write ≤ 0.41 ns, read ≤ 1.23 ns, hold SNM ≥ 1.26 V |
| Failure points at TT 27 °C | retention 0.37 V (corners 0.25–0.49 V), read Vmin (VDDA) 1.42 V (1.27–1.50 V), write Vmin (VDDW) about 1.35 V (1.2–1.5 V, extracted macro with bit-line parasitics) |
| Whole core after layout (4,236 devices, 12,041 parasitic capacitors) | TT 27 °C 5 V, SS 125 °C 4.5 V, FF 0 °C 5.5 V and VDDA = VDDW = 2.0 V: all 25 reads match the ECC model |
| Logic | 235,865 comparisons on RTL, gate-level and placed netlists; all 2,048 inputs of `ecc_dec` |
| DRC | full chip 0 violations (KLayout, 115 ETRI rules); 73 Calibre-only rules and antenna rules checked by script: 0 |
| LVS | chip core matches at transistor level (Netgen: 2,224 nfet, 1,758 pfet, 1,909 nets) |
| Operation | a few kHz to 1 MHz clock for measurement (simulated with a 200 ns period), about 0.9 mA average VDD current (FF 0 °C 5.5 V) |

All checks use open-source tools; the official ETRI Calibre deck was not run. Parasitics come from Magic extraction (capacitance only, scaled by 1.5).

## Measurement plan

The packaged chip (28-pin SOP) sits in a socket board and is shielded from light during low-voltage tests. VDD stays at 5 V. VDDA and VDDW are set in mV steps between 0 and 5 V and never go above VDD. A 5 V MCU board drives the 15 inputs and reads the 6 outputs at a few kHz to 1 MHz, and a PC program runs the supplies and the MCU together.

1. Basic operation at VDD = VDDA = VDDW = 5 V: every word reads back with SEC = DED = 0.
2. Logic fault injection at every bit position: 1 bit is corrected (SEC), 2 bits are detected (DED), 3 bits are miscorrected (SEC). The raw view confirms the stored bits.
3. Retention: write at 5 V, hold VDDA = VDDW at V_hold for 30 s or more, read at 5 V. V_hold goes down in 10 mV steps from 0.60 V.
4. Read and write Vmin: read with VDDA (= VDDW) lowered; write with VDDW lowered and read back at 5 V.
5. Direction-aware decoding: under the conditions of step 4, read the same word as a normal read, in the direction view and in the raw view, and sort each result into corrected, detected or silent (wrong data).
6. If the array does not work, run steps 2 and 5 on address 15.

About 20 packaged chips go through the same steps, giving per-chip retention voltage and Vmin, and for both decoders the share of corrected, detected and silent results.

## Submission

- Run: MyChip 2026 round 4 (design database due 2026-12-07)
- File: [`designs/etri050/chip/final/ecc_sram_Top.zip`](designs/etri050/chip/final), one uncompressed GDSII `ecc_sram_Top.gds`, top cell `ecc_sram_Top`
- GDS sha256: `14540645e848601ef3632b1caaeb947d719e1383ceb974edd8282521dd72a1eb`
- The same folder holds the gzipped GDS, the full check log (`check_report.txt`) and the DRC and LVS screenshots.

## Repository

| Path | Contents |
|---|---|
| `designs/etri050/gen/` | layout generators: 8T cell and array (`sram8t.py`), column circuits and SRAM macro (`colper.py`), decaps (`decap.py`) |
| `designs/etri050/ctrl/` | `ecc_fi_ctrl` and `ecc_dec`: RTL, testbenches, synthesis, qflow place and route; `macro/` holds the frozen blocks |
| `designs/etri050/chip/` | pad ring (`pins.csv`), chip assembly (`assemble.py`), core LVS (`core_lvs.py`), `check_all.sh`; `final/` holds the submission |
| `designs/etri050/sim/` | transistor-level simulation of the cell (`cell/`), array and macro (`post/`) and whole core (`chip/`) |
| `scripts/` | setup (`setup-all.sh`, `etri050-env.sh`, `smoke-test.sh`), extra rule checks (`extra_checks.sh`), qflow clean-up (`fill_notches.py`, `snap_grid.py`), GDS checks (`mychip_gds_check.py`, `tap_check.py`, `float_metal.py`, `gds_xor.py`), figures (`render_gds.py`, `doc_figures.py`) |
| `docs/` | report, spec, verification log, guide and figures (`img/`) |
| `.devcontainer/` | GitHub Codespaces setup (IIC-OSIC-TOOLS image with a noVNC desktop) |

PDK files (models, original rule decks, GPIO, pad frame) are not in this repository. `scripts/get-models.sh` extracts the models from the PDK archive in the design kit, and `.gitignore` keeps that folder out. Standard cells come from the public design kit (GPL-3.0); `ctrl/macro` only holds placed-and-routed results built from them.

## Environment

GitHub Codespaces (recommended): create a codespace from this repository. `.devcontainer` pulls `hpretl/iic-osic-tools-devcontainer:2026.10` and runs `scripts/setup-all.sh`. Use 4 cores or more. GUI tools (Magic, KLayout, Xschem) open on the noVNC desktop on port 6080.

```bash
bash scripts/smoke-test.sh          # tools, kit, models, one DRC/LVS round
```

<details>
<summary>Local Linux</summary>

The same image under Docker is the easiest. With distribution packages you need:

- magic 8.3, netgen, klayout 0.28 or later (with its Python module), ngspice 42, iverilog 12, yosys, python3 + numpy
- if the distribution's KLayout Python module is built for a different Python than `python3`, install the module alone with `pip install klayout` (Ubuntu 24.04 + Python 3.13: klayout 0.30.13)
- qflow build: `libxt-dev libx11-dev`; graywolf runtime: `libgsl27 libgslcblas0`
- Ubuntu installs netgen as `netgen-lvs`: `ln -s /usr/bin/netgen-lvs /usr/local/bin/netgen`

Then run `bash scripts/setup-all.sh` and `source scripts/etri050-env.sh`.

</details>

## Run

```bash
source scripts/etri050-env.sh
# rebuild every block and the chip from source and run all checks
# (with --save, a chip that passes everything is stored in chip/final)
bash designs/etri050/chip/check_all.sh
```

<details>
<summary>Step by step</summary>

```bash
source scripts/etri050-env.sh

# 8T cell and array: generate, Magic DRC, KLayout DRC (kit deck), LVS
python3 designs/etri050/gen/sram8t.py all --check
python3 designs/etri050/gen/colper.py --check   # array + column circuits = sram_macro
bash scripts/extra_checks.sh designs/etri050/sram/build/sram_array.gds \
    designs/etri050/sram/build/sram_macro.gds

# cell simulation (results in designs/etri050/sim/cell/build)
# 45 conditions: write, read, trip point, keeper
python3 designs/etri050/sim/cell/sweep_basic.py
# read Vmin (VDDA), current that flips a cell
python3 designs/etri050/sim/cell/sweep_vdda.py
# hold SNM, retention voltage (corners)
python3 designs/etri050/sim/cell/drv_butterfly.py nominal
# retention voltage spread (assumed Vt mismatch)
python3 designs/etri050/sim/cell/drv_mc_small.py TT 27 200 12 15
# how long data survives with VDDA lowered
python3 designs/etri050/sim/cell/retention_time.py
# write failure direction with VDDW lowered (0 → 1 only)
python3 designs/etri050/sim/cell/write_dir.py

# post-layout: array (column circuits as schematic), macro (drawn column circuits)
python3 designs/etri050/sim/post/array_post.py
python3 designs/etri050/sim/post/array_post.py --macro

# decoupling
python3 designs/etri050/gen/decap.py --check

# control and decoder blocks
# RTL, exhaustive decoder test, synthesis, gate level, mutated RTL
make -C designs/etri050/ctrl sim dec_sim synth gatesim mutants
# qflow place and route, checks, placed-netlist test
make -C designs/etri050/ctrl flow dec_flow qflowsim
bash designs/etri050/ctrl/freeze_macro.sh   # update ctrl/macro
TOP=ecc_dec bash designs/etri050/ctrl/freeze_macro.sh
bash scripts/extra_checks.sh \
    designs/etri050/ctrl/build/qflow/layout/ecc_fi_ctrl_F_grid.gds \
    designs/etri050/ctrl/build/qflow_ecc_dec/layout/ecc_dec_F_grid.gds

# pad ring, chip assembly and checks
bash designs/etri050/chip/run_pad_ring.sh
python3 designs/etri050/chip/assemble.py   # build/ecc_sram_Top.gds
etri-drc-klayout designs/etri050/chip/build/ecc_sram_Top.gds
BASELINE=designs/etri050/chip/build/ecc_sram_Pad.gds \
    bash scripts/extra_checks.sh designs/etri050/chip/build/ecc_sram_Top.gds
python3 designs/etri050/chip/core_lvs.py
python3 scripts/mychip_gds_check.py --top ecc_sram_Top \
    designs/etri050/chip/build/ecc_sram_Top.gds
python3 designs/etri050/sim/chip/chip_sim.py
```

</details>

Before committing a block, check that DRC (Magic, the kit KLayout deck and `extra_checks.sh`) is 0 and LVS matches, and record simulation numbers in `docs/verification.md`.

## Documents (Korean)

- [docs/report.md](docs/report.md): final report (goal, structure, operation, verification, submission, measurement)
- [docs/spec.md](docs/spec.md): specification, code, fault-injection modes, pinout, timing, measurement plan
- [docs/verification.md](docs/verification.md): verification log with every number and decision
- [docs/guide.md](docs/guide.md): what each part does and how to open the results in Codespaces
