# Custom fabric work (Shashank Nadig M)

This repo is the complete OpenFPGA project, plus a custom 32,000-CLB fabric and benchmark BLIFs added on top.
The upstream project is https://github.com/lnis-uofu/OpenFPGA, at commit `a1e51333d` ("Updated Patch Count (#2639)").
All of the work added here is in the last commit.

## What was added

| Path | What it is |
|---|---|
| `openfpga_flow/vpr_arch/k6_frac_N4_tileable_40nm.xml` | VPR architecture: CLB = 4 fracturable 6-input LUTs (K=6, N=4), fixed layout `128x250` |
| `openfpga_flow/openfpga_arch/k6_frac_N4_40nm_openfpga.xml` | Matching OpenFPGA circuit/bitstream architecture for the N=4 CLB |
| `openfpga_flow/tasks/basic_tests/generate_fabric/config/task.conf` | Points the task at the N4 arch files; layout `2x2` -> `128x250`; channel width 20 |
| `openfpga_flow/tasks/basic_tests/generate_testbench/config/task.conf` | Same change for the testbench task (needs `generate_fabric` run first) |
| `openfpga_flow/docs/custom_fabric_creation_guide.md` | Step-by-step guide: grid size, CLB composition, channel width, and how to verify each |
| `blif_bundle/blif/*.blif` | Benchmark netlists made with Yosys 0.67+135, ready for VPR |
| `results/fabric_128x250_and2/` | Key results of the 128x250 fabric run (gzipped logs included) |

## Fabric

| Parameter | Value |
|---|---|
| CLB grid | 128 columns x 250 rows = 32,000 CLB (raw grid 130 x 252 with a 1-tile I/O ring) |
| CLB | K=6, N=4 fracturable LUTs |
| Routing channel width | 20 |
| Technology | OpenFPGA 40 nm example models |

## Result of the 128x250 run (benchmark: and2)

| Item | Value |
|---|---|
| Flow | `generate_fabric` task, `MIN_ROUTE_CHAN_WIDTH` |
| Status | Pass: packed, placed, routed, fabric Verilog written |
| CLB / IO blocks used | 1 / 3 |
| Critical path | 1.05 ns |
| Total run time | 229 s |
| Generated `SRC/fpga_top.v` | 354 MB. Not stored here (GitHub limit); rerun the task to regenerate it |

## Benchmark BLIFs

| File | Source | LUT (.names) | FF (.latch) | BRAM (dual_port_ram) | DSP (mult_25x18) |
|---|---|---|---|---|---|
| `and_cell.blif` | AND cell | **empty file (header only): regenerate** | | | |
| `and_cell_reg.blif` | AND cell + register | 4 | 1 | 0 | 0 |
| `sync_fifo_bram.blif` | Sync FIFO 32 x 512, BRAM | 53 | 20 | 1 | 0 |
| `fft_1024_p3.blif` | ZipCPU dblclockfft, 1024-pt, 16 b, `-p 3` | 36,597 | 22,039 | 34 | 3 |
| `fft_1024_p30.blif` | ZipCPU dblclockfft, 1024-pt, 16 b, `-p 30` | 10,385 | 8,362 | 20 | 24 |
| `intfftk_1024.blif` | hukenovs intfftk, 1024-pt, 16 b, scaled | 8,552 | 9,218 | 14 | 32 |

The `.names` counts include up to 3 constant generators per file.

## Rebuild

```
git clone --recursive https://github.com/shash-swadesic/OpenFPGA.git
cd OpenFPGA
make all              # builds VPR, Yosys and OpenFPGA (see the upstream README for dependencies)
source openfpga.sh
run-task basic_tests/generate_fabric
```

Submodules, pinned to the versions used here:

| Submodule | Commit |
|---|---|
| vtr-verilog-to-routing | `cc2850b402` |
| yosys | `7d3819c6b` (v0.66-2) |
| yosys-slang | `76b83eb5b` |
