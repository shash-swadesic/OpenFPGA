# Custom Fabric Creation Guide

How to build a custom OpenFPGA fabric by (a) sizing the CLB grid, (b) changing the
CLB's LUT count, and (c) sizing the routing channel width — with a verification
procedure to prove the result is actually correct, not just "ran without crashing."

Worked example used throughout: a **128 CLB columns x 250 CLB rows (32,000 CLB)**
fabric, with each CLB built from **4 fracturable 6-input LUTs** (K=6, N=4), based on
`openfpga_flow/tasks/basic_tests/generate_fabric`.

---

## 1. The three independent knobs

| Knob | Controlled by | Lives in |
|---|---|---|
| Grid size (CLB rows x columns) | `<fixed_layout>` in the VPR architecture XML | `openfpga_flow/vpr_arch/*.xml` |
| CLB composition (LUT size K, LUT count N) | `<pb_type name="clb">` in the same VPR architecture XML | `openfpga_flow/vpr_arch/*.xml` |
| Routing channel width | `--route_chan_width` passed to VPR | `openfpga_vpr_route_chan_width` in `task.conf` |

The `openfpga_arch_file` (OpenFPGA-side XML, `openfpga_flow/openfpga_arch/*.xml`) does
**not** contain grid or LUT-count information — it only defines circuit-level models
(transistors, muxes, buffers) and physical/mode bindings. It still needs to point at
a file whose `pb_type` structure matches the VPR arch file it's paired with, but you
usually don't need to change its logic, only its filename/comments to keep the pair
consistent.

---

## 2. Sizing the grid

VPR's `--device <name>` flag does an **exact name match** against
`<fixed_layout name="...">` entries in the VPR arch XML — it does not accept an
arbitrary `WxH` string unless that literal name is declared. (Verified by reading
`vpr/src/base/setup_grid.cpp` — unmatched names hit `VPR_FATAL_ERROR`.)

Convention already used throughout this repo: the layout `name` equals the *interior*
CLB grid size, and the raw `width`/`height` = interior + 2 (a 1-tile I/O perimeter on
each side, e.g. `name="3x2"` -> `width="5" height="4"`).

For **128 columns x 250 rows**:

```xml
<fixed_layout name="128x250" width="130" height="252">
  <perimeter type="io" priority="100"/>
  <corners type="EMPTY" priority="101"/>
  <fill type="clb" priority="10"/>
</fixed_layout>
```

- `width` = columns + 2 = 130
- `height` = rows + 2 = 252
- Set `task.conf`'s `openfpga_vpr_device_layout=128x250` to select it.

**Never edit an existing `<fixed_layout>` in a shared arch file** — check how many
`task.conf` files reference that arch file first:

```bash
grep -rl "your_arch_file.xml" openfpga_flow/tasks/ | wc -l
```

If it's shared (most base arch files are, by many tasks), add a **new** sibling
`<fixed_layout>` entry instead of modifying/renaming an existing one. If you need to
change the CLB itself too (see below), you'll be forking a new arch file anyway — in
that case you own the whole file and can add your custom layout freely.

---

## 3. Changing the CLB's LUT count (N)

The `k6_frac_N*` architecture family scales the BLE count (`N`) mechanically. This was
verified by diffing the repo's own `k6_frac_N10_tileable_40nm.xml` against
`k6_frac_N8_tileable_40nm.xml` — the entire delta between two different N values is
exactly these six spots, nothing else changes:

| In `<tile name="clb">` and `<pb_type name="clb">` | Formula | N=10 (base) | N=4 (target) |
|---|---|---|---|
| `input name="I"` port `num_pins` | `4 * N` | 40 | 16 |
| `output name="O"` port `num_pins` | `2 * N` | 20 | 8 |
| `pb_type name="fle"` `num_pb` | `N` | 10 | 4 |
| crossbar/clock interconnect refs | `fle[N-1:0]` | `fle[9:0]` | `fle[3:0]` |
| `clbouts1` (single-output half of each fle) | `fle[N-1:0].out[0:0]` -> `clb.O[N-1:0]` | `clb.O[9:0]` | `clb.O[3:0]` |
| `clbouts2` (second-output half of each fle) | `fle[N-1:0].out[1:1]` -> `clb.O[2N-1:N]` | `clb.O[19:10]` | `clb.O[7:4]` |

Everything inside the `fle` pb_type itself (the fracturable-6-LUT internal modes,
`n1_lut6` / `n2_lut5`) is untouched — N only controls *how many* `fle` copies exist in
the CLB, not their internals.

To change K (LUT input size) instead of/in addition to N, you'd need a different base
architecture family (e.g. `k4_frac_N4`) — check `openfpga_flow/vpr_arch/` for an
existing `k{K}_frac_N{N}` pair before hand-editing; only fork+hand-edit if the exact
combination doesn't already exist.

The OpenFPGA-side arch file (`openfpga_arch/k6_frac_N10_40nm_openfpga.xml`) needs no
functional change for an N-only edit — only update its header comment (`K = 6, N = 4,
I = 16`) so it doesn't lie about what it describes.

---

## 4. Wiring it into `task.conf` — check for dependent tasks

Three lines typically change together in the owning task's `task.conf`:

```ini
openfpga_arch_file=.../openfpga_arch/k6_frac_N4_40nm_openfpga.xml
openfpga_vpr_device_layout=128x250
arch0=.../vpr_arch/k6_frac_N4_tileable_40nm.xml
```

**Before renaming any output path** (e.g. `openfpga_verilog_output_dir`), check
whether another task consumes it:

```bash
grep -rl "generate_fabric/latest" openfpga_flow/tasks/
```

In this repo, `basic_tests/generate_testbench` hardcodes the exact fabric-output path
from `basic_tests/generate_fabric` (it reads the Verilog netlist that task produces)
and also independently sets its own `arch0`/`openfpga_arch_file`/
`openfpga_vpr_device_layout` to match. If you rename or resize the fabric, update the
dependent task's config too, or it will silently point at a stale/mismatched
architecture.

---

## 5. Sizing the routing channel width

**There is no formula from grid dimensions to channel width.** Channel width is
driven by the routing congestion of whatever circuit is placed on the fabric — it has
to be determined empirically per (architecture, benchmark) pair, not derived from
rows x columns.

Procedure:

1. Pick a benchmark that's reasonably representative of what you'll actually route
   (bigger/denser = more meaningful signal; a 2-input AND gate tells you nothing).
2. Run plain VPR on your arch + device layout **without** `--route_chan_width` — VPR
   then runs its own binary search for the minimum feasible width:
   ```bash
   vpr path/to/your_arch.xml path/to/benchmark.blif \
       --clock_modeling route --device <layout_name>
   ```
3. Read the result from the log:
   ```
   Circuit successfully routed with a channel width factor of <Wmin>.
   ```
4. Apply a safety margin — standard VPR architecture-evaluation practice is
   **~1.3x**, rounded up to an even number (real designs, placement variance, and
   floorplanning slack all eat into headroom beyond the bare minimum):
   ```
   chan_width = round_up_even(Wmin * 1.3)
   ```
5. Set that value as `openfpga_vpr_route_chan_width` in `task.conf`.

Sanity check the result: look at "Segment occupancy" utilization in the log. If it's
near-zero (e.g. well under 1%), your benchmark is far too small relative to the
fabric to stress it — the minimum width you found is dominated by pin/Fc feasibility,
not real congestion, and is only a weak signal. Use a bigger benchmark, or treat the
number as a rough floor rather than a validated production value.

**Worked example** (128x250, K6/N4, benchmark `alu4`):
- Min feasible width: 30 (utilization ~0.46% — alu4 barely stresses a 32,000-CLB
  fabric, this is expected and fine as a first check)
- With 1.3x margin: 30 x 1.3 = 39 -> rounds to **40**

---

## 6. Verifying the result is actually correct

"It ran without an error" is not proof the CLB is structurally what you intended.
Two levels of verification, weakest to strongest:

1. **VPR pack/place/route only** (fast, catches architecture-file typos/inconsistencies):
   ```bash
   vpr your_arch.xml benchmark.blif --clock_modeling route \
       --device <layout_name> --route_chan_width <chosen_width>
   ```
   Look for `Circuit successfully routed with a channel width factor of N.` and
   `VPR succeeded` at the end. Also check the packing summary — for an N-BLE CLB
   edit, confirm both fracturable modes got used (e.g. for K6/N4, look for nonzero
   counts of both `lut6` (single-LUT mode) and `lut5` (dual-LUT mode) in the
   "Pb types usage" section — if only one mode ever gets used, something about the
   mode wiring may be broken even though it "routed successfully").

2. **Full OpenFPGA fabric build + Verilog generation** (stronger — exercises the
   actual pb_type-to-circuit-model bindings that plain VPR doesn't touch):
   ```bash
   openfpga -f your_script.openfpga   # read_openfpga_arch, link_openfpga_arch,
                                       # build_fabric, write_fabric_verilog, ...
   ```
   Then **inspect the generated Verilog directly** rather than trusting "0 errors":
   ```bash
   grep -n "fle_[0-9]* (" SRC/lb/logical_tile_clb_mode_clb_.v
   ```
   For a K6/N4 CLB you should see exactly 4 `fle` instances (indices 0-3) inside the
   `clb` module, each wrapping a `frac_lut6`. This is the one artifact that directly
   proves "the CLB really is N LUTs of size K," independent of what any config value
   claims.

Also confirm the grid actually came out the size you intended — VPR prints this
early in its log:
```
FPGA sized to <width> x <height>: <total tiles> grid tiles (<interior W>x<interior H>)
```

---

## 7. Checklist for the next fabric variant

- [ ] Does a `k{K}_frac_N{N}` pair already exist in `vpr_arch/` +
      `openfpga_arch/`? If yes, reuse it — don't hand-edit.
- [ ] If forking: apply the N-scaling table in section 3 (6 spots, all mechanical).
- [ ] Add a new named `<fixed_layout>` sized `(cols+2) x (rows+2)` — never touch a
      `<fixed_layout>` you don't own if other tasks reference the same arch file.
- [ ] Update `task.conf`: `openfpga_arch_file`, `arch0`,
      `openfpga_vpr_device_layout`.
- [ ] `grep -rl` for any other task that consumes this task's output path or
      references the old arch files; update those too.
- [ ] Run VPR's min-width search on a representative benchmark; set
      `openfpga_vpr_route_chan_width` to `round_up_even(Wmin * 1.3)`.
- [ ] Verify: plain VPR route succeeds + both LUT modes get used; full OpenFPGA
      fabric build succeeds; generated Verilog shows the expected N instances of
      the LUT sub-block inside the CLB module; log-reported grid size matches spec.
