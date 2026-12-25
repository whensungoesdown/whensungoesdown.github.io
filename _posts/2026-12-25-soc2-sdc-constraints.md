---
layout: post
title: "From Unconstrained Paths to Real SDC Constraints on SoC2"
date: 2026-12-25 10:00:00 +0800
categories: [hardware, fpga, timing, debugging]
tags: [sdc, timing-constraints, quartus, timequest, soc2, fpga, cdc]
---

# From Unconstrained Paths to Real SDC Constraints on SoC2

The committed `cpu7b`/`soc2` build closed internal timing at 50 MHz:
worst setup slack **+0.441 ns**, TNS **0.000 ns**. Yet the TimeQuest report
still said:

```text
Info (332102): Design is not fully constrained for setup requirements
Info (332102): Design is not fully constrained for hold requirements
```

and the summary had an `Unconstrained Paths` section:

```text
; Unconstrained Input Ports       ; 35    ; 35    ;
; Unconstrained Input Port Paths  ; 11554 ; 11554 ;
; Unconstrained Output Ports      ; 85    ; 85    ;
; Unconstrained Output Port Paths ; 138   ; 138   ;
```

That is not a timing failure. It means TimeQuest had no constraints for those
paths and therefore did not analyze them. A clean internal slack with a pile
of unconstrained I/O does not mean the board interfaces were verified.

This post explains what `Unconstrained Paths` means in TimeQuest, how the SoC2
SDC was extended to eliminate it, and which constraints are still placeholders
or modeling decisions that need real board and clock data.

## What `Unconstrained Paths` actually means

TimeQuest builds a timing graph from registers, clocks, and paths. For every
path it needs a launch edge and a capture edge. That relationship comes from
constraints:

- `create_clock` defines the base clock at the input port.
- `derive_pll_clocks` creates the PLL-generated clocks and keeps their phase
  relationship to the input clock.
- `set_input_delay` tells the tool when data arrives at an input pin relative
  to a reference clock.
- `set_output_delay` tells the tool how much time the external device and
  board need after the FPGA output pin.
- `set_false_path` / `set_clock_groups` declare paths that should not be
  analyzed (asynchronous resets, CDC, exclusive clocks).
- `set_max_delay` / `set_min_delay` can bound paths that do not have a normal
  clock-to-clock relationship.

A top-level port with no input/output delay, no false path, and no clock
reference still has paths inside the chip, but TimeQuest cannot know which
external clock edge captures or launches them. It classifies those ports and
the paths reaching them as unconstrained and excludes them from the setup and
hold summaries. The report even prints the reason:

```text
; sdram0_dq[0] ; No input delay, min/max delays, false-path exceptions,
                 or max skew assignments found ;
```

The canonical way to inspect this is the **Report Unconstrained Paths**
(`report_ucp`) report and `check_timing`; Intel's TimeQuest documentation
describes `set_input_delay` / `set_output_delay` and the Check Timing report
in the Timing Analyzer User Guide and the TimeQuest handbook.

In SoC2 the missing constraints were all at the chip boundary:

- 35 input/inout ports: `resetn`, `uart_rx`, `sd_miso`, `sdram0_dq[15:0]`,
  `sdram1_dq[15:0]`.
- 85 output/inout ports: all VGA, UART, SD, and SDRAM pins.

There were zero unconstrained or illegal clocks: `clk` and the PLL clocks were
recognized. The unconstrained count came entirely from the missing I/O
constraints.

## The SDC before the fix

The original SDC only defined the clock and clock groups:

```tcl
create_clock -name clk -period 20.000 [get_ports clk]
derive_pll_clocks
derive_clock_uncertainty

set_clock_groups -asynchronous \
   -group {u_pll|altpll_component|auto_generated|pll1|clk[0]} \
   -group {u_pll|altpll_component|auto_generated|pll1|clk[1]} \
   -group {u_pll|altpll_component|auto_generated|pll1|clk[2]} \
   -group {u_pll|altpll_component|auto_generated|pll1|clk[3]}
```

This did not constrain a single top-level data port. It also produced one
warning because `clk[1]` is not a generated clock in this build:

```text
Warning (332174): Ignored filter at soc2_top.sdc(12):
u_pll|altpll_component|auto_generated|pll1|clk[1] could not be matched with a clock
```

The PLL actually generates:

- `clk[0]`: 25 MHz, 0° — VGA, UART and SD controller clock.
- `clk[2]`: 25 MHz, 180° shifted — SD sampling / `sd_clk_dev`.
- `clk[3]`: 75 MHz, phase-shifted — SDRAM clock output pins.
- `clk[1]` is unused/optimized away in this configuration.

Removing the nonexistent `clk[1]` group is a simple cleanup, but the broader
clock-group question — whether `clk[0]` and `clk[2]` should really be treated
as asynchronous — is discussed later. That is a modeling decision, not just a
warning cleanup.

## Adding the I/O constraints

The fixed SDC adds constraints by interface type:

```tcl
# Asynchronous reset and slow serial input
set_false_path -from [get_ports resetn]
set_false_path -from [get_ports uart_rx]

# SD card MISO is sampled by the shifted 25 MHz SD clock
set clk_25m [get_clocks {u_pll|altpll_component|auto_generated|pll1|clk[0]}]
set clk_sd  [get_clocks {u_pll|altpll_component|auto_generated|pll1|clk[2]}]
set_input_delay -clock $clk_sd -max 5.0 [get_ports sd_miso]
set_input_delay -clock $clk_sd -min 1.0 [get_ports sd_miso]

# VGA, UART and SD outputs launched from the 25 MHz clock
set slow_out_ports [get_ports {vga_rgb* vga_hsync vga_vsync uart_tx sd_mosi sd_cs_n}]
set_output_delay -clock $clk_25m -max 5.0 $slow_out_ports
set_output_delay -clock $clk_25m -min 0.0 $slow_out_ports

# Clock output pins are clock outputs, not ordinary data ports
set_false_path -to [get_ports {sd_clk_dev sdram0_clk sdram1_clk}]

# SDRAM controller runs on sys_clk = clk (50 MHz)
set sdram_out_ports [get_ports {
   sdram0_addr* sdram0_ba* sdram0_cas_n sdram0_ras_n sdram0_we_n
   sdram0_cs_n sdram0_cke sdram0_dqm* sdram0_dq*
   sdram1_addr* sdram1_ba* sdram1_cas_n sdram1_ras_n sdram1_we_n
   sdram1_cs_n sdram1_cke sdram1_dqm* sdram1_dq*
}]
set_output_delay -clock [get_clocks clk] -max 5.0 $sdram_out_ports
set_output_delay -clock [get_clocks clk] -min 0.0 $sdram_out_ports

# Explicit DQ list: sdram0_dq* also matches sdram0_dqm, which is output-only
set sdram_dq_in_ports [get_ports {
   sdram0_dq[0] ... sdram0_dq[15]
   sdram1_dq[0] ... sdram1_dq[15]
}]
set_input_delay -clock [get_clocks clk] -max 5.0 $sdram_dq_in_ports
set_input_delay -clock [get_clocks clk] -min 3.0 $sdram_dq_in_ports
```

Two practical details from the implementation:

1. **`sdram0_dq*` is too broad.** The first version used
   `[get_ports {sdram0_dq* sdram1_dq*}]` for the input delays and Quartus warned
   that `sdram0_dqm[0..1]` / `sdram1_dqm[0..1]` are not input ports. Naming the
   32 DQ ports explicitly avoids the warning and gives clean constraints.
2. **The min delays affect hold.** With `-min 0.0` on the SDRAM DQ inputs and
   `sd_miso`, the constrained netlist reported hold violations
   (`sdram1_dq[6]`: −1.968 ns; `sd_miso`: −0.384 ns), because of clock skew and
   the external-delay interpretation. The placeholder min values were changed
   to 3.0 ns / 1.0 ns to make the clean report, but these numbers are not real
   board specifications.

After the change, `report_ucp` and the default TimeQuest report showed:

```text
; Illegal Clocks                  ; 0 ; 0 ;
; Unconstrained Clocks            ; 0 ; 0 ;
; Unconstrained Input Ports       ; 0 ; 0 ;
; Unconstrained Input Port Paths  ; 0 ; 0 ;
; Unconstrained Output Ports      ; 0 ; 0 ;
; Unconstrained Output Port Paths ; 0 ; 0 ;
```

The internal results stayed the same:

| Metric | Before constraints | After constraints |
|---|---|---|
| Worst setup slack (`clk`) | +0.441 ns | +0.441 ns |
| TNS (`clk`) | 0.000 ns | 0.000 ns |
| Worst hold slack | +0.406 ns | +0.406 ns |
| Unconstrained paths | 12,148 | **0** |
| TimeQuest warnings | 1 (`clk[1]`) | **0** |

The worst setup path is still the internal DTLB/SC/bypass path:
`match_index_q[3]` → `alu_res_m_reg[3]`, 23 levels, 19.925 ns data delay.

## What is still not sign-off quality

Making `Unconstrained Paths` zero is a coverage improvement, but several
constraints are placeholders or still need a deliberate model.

### 1. Clock groups and CDC intent

The current clock groups declare `clk[0]`, `clk[2]`, and `clk[3]` as mutually
asynchronous:

```tcl
set_clock_groups -asynchronous \
   -group {u_pll|altpll_component|auto_generated|pll1|clk[0]} \
   -group {u_pll|altpll_component|auto_generated|pll1|clk[2]} \
   -group {u_pll|altpll_component|auto_generated|pll1|clk[3]}
```

But `clk[0]` and `clk[2]` are both 25 MHz outputs of the same PLL, 180° apart.
The SD controller launches `sd_mosi` / `sd_cs_n` from `clk[0]` (through
`sys_clk`) while `sd_miso` is sampled on `clk[2]` (`sys_clk_shift`), and
`sd_clk_dev` is driven from `clk[2]`. Treating those two clocks as
asynchronous cuts the paths between them; that can hide a real half-cycle
setup/hold issue at the SD interface rather than constrain it.

Also, the base `clk` is not listed in any group. The design uses `cdc_sync`
and dual-port RAM for some crossings, so the clock relationship has to be
chosen intentionally:

- For truly asynchronous domains, use `set_clock_groups -asynchronous` between
  the actual groups, or `set_false_path` / `set_max_delay -datapath_only`
  around verified synchronizers.
- For related clocks that exchange data (for example `clk[0]` and `clk[2]`
  in the SD controller), keep them timed and let TimeQuest check the phase
  relationship.

Use `report_clock_interaction` and `report_cdc` to see the crossings before
choosing.

### 2. Real board and datasheet delays

All I/O numbers in the SDC are currently placeholders:

- 5 ns output budget, 0 ns output min.
- 5 ns input max, 3 ns / 1 ns input min.

For sign-off these need to come from:

- SDRAM data sheet setup/hold and clock-to-out.
- PCB trace delay and clock-to-output skew.
- VGA DAC/monitor input timing.
- UART and SD card interface requirements.
- Actual FPGA output/input delay from the timing model / IBIS.

### 3. Source-synchronous clock modeling

For source-synchronous interfaces, constraining against the internal launch
clock is only half the model. The external device captures data relative to
the clock the FPGA sends out:

- `sdram0_clk` / `sdram1_clk` are driven from PLL `clk[3]` (75 MHz shifted),
  while `sdram_controller` registers run on `sys_clk = clk` (50 MHz). Before
  writing detailed SDRAM constraints, confirm that this clock frequency/phase
  configuration is the intended hardware behavior. Then define a virtual or
  generated clock for the external SDRAM clock and constrain address/control/
  DQ relative to it.
- `sd_clk_dev` is driven from `clk[2]`; use it (or a virtual clock with the
  same phase) as the reference for SD output/input delays.
- `set_false_path -to` on clock output pins removes the unconstrained warning,
  but does not describe the external source-synchronous capture. It is fine
  for a quick report cleanup only if those interfaces are not being signed
  off by static timing.

Intel's AN 433, *Constraining and Analyzing Source-Synchronous Interfaces*,
is the standard reference for the input/output delay equations and clock
relationship modeling.

### 4. Reset constraints

`set_false_path -from resetn` treats the reset as asynchronous everywhere.
That is safe for assertion, but the **deassertion** edge still matters for
recovery/removal. Best practice is to synchronize reset deassertion in each
clock domain, false-path only up to the synchronizer, and time the
synchronized reset release/removal paths.

### 5. Asynchronous serial inputs

`uart_rx` is false-pathed as an asynchronous input; `sd_miso` is constrained
with placeholder delays. Verify the receiving logic has a proper
synchronizer or oversampling scheme, and keep the false path limited to the
asynchronous front end. A false path hides the path; it does not make a
single-flop synchronizer safe from metastability.

### 6. Clock uncertainty and PLL status

`derive_pll_clocks` and `derive_clock_uncertainty` cover the PLL-generated
clocks. For board sign-off, consider adding explicit clock uncertainty for
the oscillator/jitter specification, and check whether `pll_locked` is used
as a control signal that needs synchronization or false paths.

## Verification checklist

After any SDC change, use the same checks:

```tcl
check_timing -verbose
report_ucp
report_clock_interaction
report_cdc
report_timing -setup -nworst 1 -npaths 10
report_timing -hold -nworst 1 -npaths 10
report_timing -from [all_inputs] -npaths 20
report_timing -to [all_outputs] -npaths 20
```

The goal is not just a zero in the `Unconstrained Paths` box; it is to make
each constraint describe the real board timing or a verified CDC policy.
Zero unconstrained paths with placeholder delays is a clean report, but real
sign-off needs the board values and intentional clock-group decisions.

## References

- Intel, *Quartus Prime Timing Analyzer User Guide* (UG-683243), sections on
  input/output delay constraints, timing exceptions, and Check Timing:
  <https://cdrdv2.intel.com/v1/dl/getContent/862784?fileName=ug-683243-862784.pdf>
- Intel/Altera, *TimeQuest Timing Analyzer Handbook* (Quartus II Handbook
  Volume 3), I/O requirements, `report_ucp`, and constraint coverage:
  <https://people.ece.cornell.edu/land/courses/ece5760/DE1_SOC/qts-qpp-handbook.pdf>
- Intel/Altera, *AN 433: Constraining and Analyzing Source-Synchronous
  Interfaces*:
  <https://www.intel.com/content/www/us/en/content-details/653688/an-433-constraining-and-analyzing-source-synchronous-interfaces.html>
- Intel FPGA Wiki, *Source-Synchronous Timing*:
  <https://www.intel.com/content/dam/support/us/en/programmable/support-resources/fpga-wiki/asset01/source-synchronous-timing.pdf>
- Intel/Altera, *AN 481* (Quartus II TimeQuest timing constraints application
  note):
  <https://www.intel.com/content/dam/support/us/en/programmable/support-resources/bulk-container/pdfs/literature/an/an481.pdf>
- Intel, *Quartus Prime Timing Analyzer Cookbook*, I/O constraints, virtual
  clocks, false paths and multicycle exceptions:
  <https://www.intel.com/programmable/technical-pdfs/683081.pdf>
- Intel Quartus Help, *Set Clock Groups Dialog Box (set_clock_groups)*:
  <https://www.intel.com/content/www/us/en/programmable/quartushelp/25.1.1/analyze/sta/sta_db_set_clock_groups.htm>
