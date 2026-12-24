---
layout: post
title: "Zero-Latency Timing Surgery on the SoC2 Load-Use Path"
date: 2026-12-24 10:00:00 +0800
categories: [hardware, fpga, timing, debugging]
tags: [timing-closure, cyclone-iv, quartus, loongarch, exu, bypass, zero-latency]
---

# Zero-Latency Timing Surgery on the SoC2 Load-Use Path

After the TLB fixes moved `enc32` before the pipeline register, the TLB was no
longer the limiting block in the 50 MHz SoC2 build. The critical path became
the load-use path through the external SRAM:

```
sram:ram M9K
  -> AXI crossbar read mux
  -> LSU load alignment
  -> EXU rd_data_m
  -> bypass mux
  -> BRU compare (or ALU result)
  -> flush / PIC / exception registers
```

The baseline report (50 MHz `clk`, EP4CE30F23C8, Quartus II 13.1, Slow
1200 mV 85 °C) had worst setup slack **−1.490 ns**, TNS **−85.242 ns**, 31
logic levels on the worst path, and 27,276 / 28,848 LEs (95 %).

This post walks through four zero-latency RTL experiments on the path:
splitting `rd_data_m`, moving the late store-conditional result term, and two
bypass-mux duplication experiments (for the BRU and for the ALU). None of
them adds a clock cycle. The first two are kept in the final cpu7b RTL; the
bypass duplicates were measured and then reverted to keep the original
shared bypass logic. The experiments reduced TNS from −85.2 ns to **−1.5 ns**
and worst slack from −1.490 ns to **−0.737 ns**. That was close but still not
closed; the remaining SRAM-to-ALU path was subsequently removed from the core
cycle with a one-cycle BIU R-channel register slice. The final 50 MHz SoC2
build with the committed cpu7b RTL (no bypass copies, no `keep`) closes timing
with **+0.441 ns** setup slack and 0.000 ns TNS, as reported at the end.

## The starting critical path

The worst path in the baseline report:

| Segment | Arrival | Delta | What it is |
|---|---|---|---|
| M9K `portb_re_reg` -> `portbdataout[1]` | 3.627 -> 6.878 ns | 3.251 ns | M9K clock-to-out |
| AXI crossbar `u_axi_stom_m0\|M_RDATA[55]` | 6.878 -> 10.350 ns | 3.47 ns | Crossbar R mux + routing |
| LSU `data_rdata_input_ls3[23]` -> alignment | 10.350 -> 12.520 ns | 2.17 ns | Load alignment |
| EXU `rd_data_m[18]~242 ... ~250` | 12.520 -> 16.021 ns | 3.50 ns | 9-source OR mux, 5 LUT levels |
| Bypass `u_byp\|mux_rs2_data\|Mux13` | 16.021 -> 16.994 ns | 0.97 ns | Shared bypass mux, fanout 75 |
| BRU `LessThan0` carry chain | 16.994 -> 20.523 ns | 3.53 ns | 32-bit branch comparison |
| `bru_taken` -> `flush` -> PIC -> `exc_vld_e_reg` | 20.523 -> 24.876 ns | 4.36 ns | Branch result -> exception control |

The path is 31 logic levels, 21.543 ns of data delay (12.689 ns routing,
8.560 ns cells), against a 20 ns clock. All top 100 failing paths started at
either the main SRAM M9K or the SD read-buffer M9K. The TLB lookup paths were
not the worst anymore.

Two structural details stand out:

1. `rd_data_m` is a flat OR of several sources, and the late memory load data
   is just one term in that OR. Quartus mapped the whole expression as a
   5-level chain and put a 1.66 ns routing hop inside it.
2. The bypass outputs (`rs1_data_byp_e`, `rs2_data_byp_e`) are shared by the
   ALU, LSU, MUL, DIV, CSR and BRU paths. The BRU input mux output had fanout
   75, and the path from the LSU load data to the BRU took several long
   routing hops.

## Method 1: split `rd_data_m` into early and late terms

The original expression in `c7bexu.v`:

```verilog
assign rd_data_m = ({32{alu_vld_m}}               & alu_res_m) |
                   ({32{lsu_data_vld_ls3}}        & lsu_data_ls3) |
                   ({32{bru_vld_m}}               & bru_link_pc_m) |
                   ({32{mul_vld_m}}               & mul_res_m) |
                   ({32{csr_vld_m}}               & csr_rdata_m) |
                   ({32{div_vld_m &  div_mod_m}}  & div_r_m) |
                   ({32{div_vld_m & ~div_mod_m}}  & div_s_m) |
                   ({32{lsu_sc_fin_m}}            & 32'b0) |
                   ({32{lsu_wr_fin_ls3 & lsu_sc}} & 32'b1);
```

Most sources (ALU result, BRU link PC, MUL, CSR, DIV) come from M-stage
registers or short combinational logic and are ready early. The load data
from `lsu_data_ls3` is the late one: it comes from the SRAM through the AXI
crossbar, the LSU and the load aligner.

The change is to keep the early sources on their own net and combine the late
sources at the final OR level:

```verilog
wire [31:0] rd_data_m_early;
assign rd_data_m_early = ({32{alu_vld_m}}               & alu_res_m) |
                         ({32{bru_vld_m}}               & bru_link_pc_m) |
                         ({32{mul_vld_m}}               & mul_res_m) |
                         ({32{csr_vld_m}}               & csr_rdata_m) |
                         ({32{div_vld_m &  div_mod_m}}  & div_r_m) |
                         ({32{div_vld_m & ~div_mod_m}}  & div_s_m);

assign rd_data_m = rd_data_m_early
                 | ({32{lsu_data_vld_ls3}} & lsu_data_ls3)
                 | {31'b0, (lsu_wr_fin_ls3 & lsu_sc)};
```

The Boolean function is unchanged (OR is associative and commutative, and
the constant-zero `lsu_sc_fin_m & 32'b0` term was removed). The early/late
grouping documents the arrival-time difference and keeps the final OR shallow:
per bit the final expression is at most three or four inputs (`early`,
`vld & data`, and for bit 0 the SC result), which fits one LUT4.

The experiment used `(* keep *)` on `rd_data_m_early` to stop Quartus from
flattening the expression back into one 8-term tree. The final RTL uses plain
Verilog with no synthesis attribute; the tool is free to re-associate the
equivalent OR. If a particular flow must preserve the cone, a flow-specific
constraint belongs outside the RTL.

## Method 2: move the late SC result term to the final OR

The single-bit store-conditional result is:

```verilog
lsu_wr_fin_ls3 & lsu_sc
```

It looks harmless, but `lsu_wr_fin_ls3` is not early:

```
lsu_wr_fin_ls3 = st_fin_ls2
               = (stb_push_ls2 & ~lsu_so_ls2) | (stb_lsu_so_done & ~stb_lsu_so_fault)
stb_push_ls2   = st_pend_ls2 & ~stb_lsu_full
st_pend_ls2    = (lsu_valid_ls2 & lsu_store_ls2 & ~tlb_exc_ls2) | st_wait_q
tlb_exc_ls2    = tlbr | pil | pis | ppi | pme
```

`tlb_exc_ls2` depends on the DTLB outputs (`s_plv`, `s_v`, `s_d`, `s_mat`).
So the TLB lookup path and the SC result bit are coupled: TLB -> `s_plv` ->
`tlb_exc_ls2` -> `stb_push_ls2` -> `st_fin_ls2` -> `lsu_wr_fin_ls3 & lsu_sc`
-> `rd_data_m[0]` -> bypass -> BRU -> `flush` -> PIC -> `exc_code_e_reg`.

That is why the two variants are cumulative, not alternatives:

- **Variant 1** introduced `rd_data_m_early` and kept the SC term inside the
  early tree, and duplicated the BRU bypass mux. Result: −1.490 -> −0.855 ns,
  TNS −85.242 -> −20.664 ns. The worst path moved to the TLB -> SC result ->
  `rd_data_m_early` -> BRU -> `exc_code_e_reg` path.
- **Variant 2** is Variant 1 **plus** moving `lsu_wr_fin_ls3 & lsu_sc` to the
  final OR alongside the load data. Result: TNS −13.339 ns, LEs 27,220, and
  the worst path moved to the SRAM -> ALU path. Variant 2 is a strict
  superset of Variant 1.

So: **yes, both can and are applied together.** The retained RTL contains the
`rd_data_m_early` split and the SC term placement at the final OR. They
operate on different terms of the same OR expression and do not conflict.
Variant 1's BRU bypass copies were part of the experiment only and are not in
the final RTL.

## Method 3: dedicated bypass muxes for the BRU (experimental, not retained)

`c7bexu_byp.v` originally produced two bypass buses shared by every EXU
consumer:

```verilog
mux3ds #(32) mux_rs2_data (
   .dout(rs2_data_byp_e),
   .in0(rs2_data_e),
   .in1(rd_data_m),
   .in2(rd_data_w),
   .sel0(rs2_mux_sel_rf),
   .sel1(rs2_mux_sel_m),
   .sel2(rs2_mux_sel_w)
);
```

The BRU inputs were wired to the same `rs1_data_byp_e` / `rs2_data_byp_e`
that drive the ALU, LSU, multiplier, divider and CSR paths. The shared
output's fanout was 75, and the BRU comparison was at the end of the
memory-to-EXU path.

The change adds two more `mux3ds` instances with the same data inputs and the
same one-hot select signals, guarded by `(* keep *)` wires:

```verilog
(* keep *) wire [31:0] rs1_data_bru_mux;
(* keep *) wire [31:0] rs2_data_bru_mux;

mux3ds #(32) mux_rs1_data_bru (
   .dout(rs1_data_bru_mux),
   .in0(rs1_data_e), .in1(rd_data_m), .in2(rd_data_w),
   .sel0(rs1_mux_sel_rf), .sel1(rs1_mux_sel_m), .sel2(rs1_mux_sel_w)
);

mux3ds #(32) mux_rs2_data_bru (
   .dout(rs2_data_bru_mux),
   .in0(rs2_data_e), .in1(rd_data_m), .in2(rd_data_w),
   .sel0(rs2_mux_sel_rf), .sel1(rs2_mux_sel_m), .sel2(rs2_mux_sel_w)
);

assign rs1_data_byp_bru_e = rs1_data_bru_mux;
assign rs2_data_byp_bru_e = rs2_data_bru_mux;
```

In `c7bexu.v`, `bru_a_e` and `bru_b_e` connected to
`rs1_data_byp_bru_e` / `rs2_data_byp_bru_e` in the experiment. The original
shared outputs remained for the other consumers. The values are logically
identical; the change only gives the BRU its own short route and reduces the
fanout on the shared bypass nets.

The copies were not retained in the final RTL. Duplicating an equivalent mux
creates a second copy of one piece of bypass logic that must stay in sync
whenever a forwarding source changes; ASIC synthesis may merge it anyway.
The final `c7bexu_byp.v` keeps the two original shared muxes, and any
dedicated bypass cone needed by an ASIC or FPGA flow is better requested with
a flow-specific constraint or synthesis directive.

## Method 4: dedicated bypass muxes for the ALU (experimental, not retained)

After Variant 2, the remaining worst path was SRAM -> load data -> bypass ->
ALU. The ALU operands had the same sharing problem:

```verilog
assign alu_a_e = alu_a_pc_e  ? pc_e         : rs1_data_byp_e;
assign alu_b_e = alu_b_imm_e ? imm_shifted_e : rs2_data_byp_e;
```

The ALU-specific experiment added `rs1_data_byp_alu_e` /
`rs2_data_byp_alu_e` with two more kept `mux3ds` copies and changed the
operand muxes to:

```verilog
assign alu_a_e = alu_a_pc_e  ? pc_e         : rs1_data_byp_alu_e;
assign alu_b_e = alu_b_imm_e ? imm_shifted_e : rs2_data_byp_alu_e;
```

The result confirms the routing/fanout hypothesis: the worst path now clearly
uses `u_byp|rs1_data_alu_mux[8]` -> `alu_a_e[8]` -> ALU, and TNS collapses to
−1.512 ns. The remaining path is still SRAM -> load data -> bypass -> ALU
(now a 40-level path through the ALU shift/leading counter/add chain), but
the bypass part of the path is much shorter.

Like the BRU copies, the ALU copies were reverted from cpu7b; `c7bexu.v` uses
the original shared `rs1_data_byp_e` / `rs2_data_byp_e` operands again.

## Synthesis results

All builds: SoC2 `soc2_top`, EP4CE30F23C8, Quartus II 13.1, Slow 1200 mV
85 °C, 50 MHz `clk` (20 ns), `sys_clk = clk`.

| Build | Worst setup slack | TNS | LEs | Comb. functions | Registers |
|---|---|---|---|---|---|
| Baseline (Dec 23 report) | −1.490 ns | −85.242 ns | 27,276 (95 %) | 22,196 (77 %) | 13,721 |
| Variant 1: `rd_data_m` split + BRU bypass copies | −0.855 ns | −20.664 ns | 27,368 (95 %) | 22,136 (77 %) | 13,721 |
| Variant 2: V1 + SC result at final OR | −1.038 ns | −13.339 ns | 27,220 (94 %) | 22,117 (77 %) | 13,721 |
| Variant 3: V2 + ALU bypass copies | **−0.737 ns** | **−1.512 ns** | 27,223 (94 %) | 22,087 (77 %) | 13,721 |
| Final: committed cpu7b RTL (no bypass copies, no `keep`) + BIU R slice | **+0.441 ns** | **0.000 ns** | 27,203 (94 %) | 22,164 (77 %) | 13,790 |

Fit-to-fit variance is real: Variant 1 and Variant 2 differ by one late term
yet the worst slack moved by ~0.18 ns after placement, and their LEs moved in
opposite directions. TNS is the more reliable summary here: it falls from
−85.2 to −13.3 ns with V2 and to −1.5 ns with the ALU copies.

The worst paths in each build:

- **Variant 1:** `u_dtlb|tlb_plv0[1][1]` -> `s_plv` -> `tlb_exc_ls2` ->
  `stb_push_ls2` -> `rd_data_m_early` -> BRU -> flush/PIC ->
  `exc_code_e_reg` (−0.855 ns). The SRAM-sourced worst path was −0.413 ns.
- **Variant 2:** SRAM M9K -> crossbar -> LSU -> `rd_data_m` -> bypass -> ALU
  (`leading_counter_32`) -> `alu_res_m_reg[0]` (−1.038 ns). TLB lookup paths
  are no longer the worst.
- **Variant 3 (ALU copies):** SRAM M9K -> crossbar -> LSU -> `rd_data_m` ->
  `rs1_data_alu_mux` -> ALU (`ShiftLeft0` / `Add1` chain) ->
  `alu_res_m_reg[0]` (−0.737 ns). The worst TLB-sourced path in this build is
  `match_index_q[2] -> lsu_addr_ls3_reg` at +0.505 ns.
- **Final committed build:** `u_dtlb|match_index_q[3]` -> `s_d` page mux ->
  `tlb_exc_ls2` -> `stb_push_ls2` -> `rd_data_m[0]` -> shared
  `u_byp|mux_rs1_data` (fanout 86) -> ALU leading-counter/add chain ->
  `alu_res_m_reg[3]` (+0.441 ns, 23 logic levels, 19.925 ns data delay).
  The SRAM/crossbar paths are no longer in the failing set.

## Verification and caveats

- The final `rd_data_m` expression is Boolean-equivalent to the original and
  the bypass logic is unchanged from the original. After restoring the shared
  muxes, the `c7bexu` standalone tests (`test0_byp`, `test1_ecl`, `test2_exu`,
  `test3_intr_sync`, `test4_intr_sync_delay`, `test5_pic`) and representative
  `cpu7b` / `c7bifu` regressions (load-use, branch-load, LSU stall, interrupts
  during loads, icache enable, TLB refill/exception, STB, IFU fetch control)
  pass. The BIU/IFU changes were covered by the standalone BIU R-slice test and
  `test39_ic_en` / `test51_fetch_address_violation_icu`. A full SoC-level
  regression was not rerun for the synthesis build.
- `(* keep *)` is a synthesis directive. For an ASIC or another flow, use the
  equivalent synthesis constraint (`set_dont_touch` / `set_max_fanout` /
  buffer insertion) rather than relying on the Quartus attribute. The final
  RTL has no vendor attribute; the split net is simply written as a separate
  `rd_data_m_early` net with a comment.
- The duplicated bypass muxes cost area (~several dozen LEs), and an ASIC
  synthesis tool may merge equivalent copies unless constrained. The final
  RTL keeps one shared pair of bypass muxes.
- Before the BIU R-channel register slice, zero-latency surgery had a floor:
  the SRAM M9K clock-to-out (3.25 ns) and the AXI crossbar read mux (~3.5 ns)
  were still in the same cycle as the LSU alignment, bypass and ALU/BRU
  logic. Variant 3 was only 0.737 ns short of 50 MHz, but placement noise is
  of the same order.

## Follow-up: BIU R-channel register slice and final decision

The remaining path in Variant 3 was:

```
SRAM M9K (3.25 ns cell + crossbar)
  -> LSU load aligner
  -> rd_data_m (now one LUT)
  -> ALU bypass copy
  -> ALU shift/leading-counter/Add1 chain
  -> alu_res_m_reg[0]
```

The clean way to cut it was architectural rather than more local RTL
duplication: register the AXI/BIU read data in `c7bbiu_axi_interface.v`. The
R-channel register slice adds one cycle to uncached SRAM/peripheral reads and
instruction fetches, while removing the M9K + crossbar delay from the core
cycle. Because the CPU already tolerates variable read latency through the BIU
handshake, the only functional issue was an IFU `wait_bus_clr` race exposed by
the extra cycle: an uncached fetch accepted on the same edge as
`csr_ifu_ic_en_pls` could leave `data_stall` asserted after the icache was
enabled. `c7bifu_fcl.v` now also checks the pending `req_q` in the wait
condition and does not gate an already-pending request with `wait_bus_clr_in`;
`test39_ic_en` and `test51_fetch_address_violation_icu` pass.

The final `cpu7b` RTL therefore has:
- the `rd_data_m_early` split and SC term at the final OR (no `keep`),
- the original shared BRU/ALU bypass muxes (no duplicated copies),
- the BIU R-channel register slice and the IFU wait-bus-clear fix.

Final 50 MHz SoC2 build (actual `soc2` synthesis with the committed cpu7b
RTL): worst setup slack **+0.441 ns**, TNS **0.000 ns**, 27,203 LEs (94 %),
22,164 combinational functions (77 %), 13,790 registers. The worst path is
23 logic levels and 19.925 ns of data delay:

```
u_dtlb|match_index_q[3]
  -> TLB s_d page mux
  -> tlb_exc_ls2 -> stb_push_ls2
  -> rd_data_m[0]
  -> u_byp|mux_rs1_data (fanout 86)
  -> alu_a_e[0]
  -> ALU LSOC1k_leading_counter_32 / add chain
  -> alu_res_m_reg[3]
```

The SRAM M9K -> AXI crossbar -> LSU -> EXU paths are gone thanks to the
R-channel register slice; the remaining worst path is internal TLB/LSU/EXU
logic and meets 50 MHz with +0.441 ns margin. The earlier **+0.895 ns** build
depended on the experimental BRU/ALU bypass copies and `(* keep *)`; the
committed RTL keeps neither and still closes timing.

One caveat from the experiments: an earlier scratch fit of the same RTL
landed at **−0.163 ns** on a TLB -> SC -> shared bypass -> BRU -> `lsu_vld_e`
path. Fit-to-fit placement variance is therefore on the order of 0.6 ns.
The committed `soc2` fit closes at +0.441 ns, but re-fitting or changing
constraints should be re-checked rather than assuming the margin is fixed.

If more margin is needed later, the worst path still starts at the DTLB
`match_index_q` (fanout 276 on bit 3); reducing that select fanout or
preserving the `rd_data_m_early` cone through an FPGA-flow constraint are
the least invasive options.
