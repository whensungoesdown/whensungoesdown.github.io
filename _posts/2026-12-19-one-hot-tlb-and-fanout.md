---
layout: post
title: "One-Hot TLB, Stall Decoupling, and maxfan: Three Timing Fixes That Bought 1 ns"
date: 2026-12-19 10:00:00 +0800
categories: [hardware, fpga, timing, debugging]
tags: [tlb, timing-closure, cyclone-iv, quartus, loongarch, one-hot, maxfan]
---

# One-Hot TLB, Stall Decoupling, and maxfan: Three Timing Fixes That Bought 1 ns

After the multiplier rewrite, the worst path in SoC2 at 75 MHz was no longer the multiplier. It started at the DTLB's `match_q` register, went through the priority encoder `enc32` and a bank of 32:1 multiplexers, and ended in the LSU. A review of the timing report suggested three fixes that were supposed to cut about 5–6 ns, 8–9 ns, and 2 ns, and close timing.

I implemented all three. Together they improved worst setup slack from **−8.229 ns to −7.242 ns** (about 1 ns) and TNS from −11,254 ns to −9,800 ns. The design is still far from 75 MHz. What I learned along the way — about how Quartus turns priority logic into ripple chains, when a `maxfan` attribute does nothing, and why "this path starts at the TLB" does not mean "the TLB is the problem" — is the useful part.

## The starting point

The baseline is the December 16 build of `soc2_top` (EP4CE30F23C8, Cyclone IV E, Quartus II 13.1, Slow 1200 mV 85 °C model, `clk[1]` = 75 MHz = 13.333 ns):

| Metric | Dec 16 build |
|---|---|
| Worst setup slack (`clk[1]`) | −8.229 ns |
| TNS (`clk[1]`) | −11,254 ns |
| Reported Fmax | 46.38 MHz |
| Logic elements | 27,170 / 28,848 (94 %) |
| Combinational functions | 22,142 / 28,848 (77 %) |
| Embedded multipliers | 8 × 9-bit (4 × 18×18) |

The worst path (data delay 21.45 ns):

| Time (ns) | Node | What it is |
|---|---|---|
| 0.81 | `u_dtlb\|match_q[17]` | DTLB match vector, stage-2 register |
| 3.89 | `u_dtlb\|u_enc32\|out[3]~21` | priority encoder output, **fanout 270** |
| 4.45 | `u_dtlb\|u_enc32\|out[1]~19` | (other enc32 paths, **fanout 278**) |
| 11.5 | `u_lsu\|lsu_paddr_ls2[22]~388` | translated physical address (32:1 mux chain) |
| 12.7–17.1 | `u_stb\|paddr_reg…hit[0]…youngest[0]` | STB address compare, youngest match, **fo 65** |
| 17.9–18.9 | `u_stb\|WideOr5`, `ld_fwd_ls2`, `lsu_ls3_en` | load-forward select, **fo 66 / 36** |
| 21.20 | `lsu_addr_ls3_reg\|q[1]\|ena` | 32-bit register enable |
| 22.00 | `lsu_addr_ls3_reg\|q[1]` | endpoint, slack −8.229 ns |

A second family of failing paths went to the instruction queue:

```
match_q[17] → enc32 (fo 270) → s_plv[0] (5.69–10.09 ns)
  → lsu_except_ppi_ls2 → rd_data_m (11.7–12.6)
  → bypass mux (13.0) → lsu_offset_e (13.6) → lsu_addr_e (15.2)
  → Equal96 → lsu_ecl_except_ale_e (16.8)
  → u_ecl|stall_ifu (17.2) → IFU stall_iq → u_iq|rd_en → inst_reg|ena (19.8)
  → inst_reg[24] (20.64), slack −6.894 ns
```

All 300 worst paths started at `match_q` (DTLB or ITLB). The shared front end was clear: `enc32` produced a 5-bit `match_index` that fanned out to 50 bits of 32:1 muxes (LO0 and LO1 fields of the selected entry), and that fanout of ~270 was a large part of the delay.

## Fix 1: One-hot TLB selection

### How the TLB search works

`c7btlb` is a 32-entry TLB, instantiated as ITLB and DTLB. The search request is sampled in cycle N, the 32 comparator outputs are registered into `match_q`, and the result is available combinationally in cycle N+1:

```verilog
wire [31:0] match;
generate
   for (i = 0; i < 32; i = i + 1) begin : match_gen
      assign match[i] = (s_vppn == tlb_vppn[i]) &&
                        ((s_asid == tlb_asid[i][9:0]) || tlb_g[i]) &&
                        tlb_e[i];
   end
endgenerate
// match_q <= match; s_vld_q <= s_vld; s_odd_page_q <= s_odd_page;
```

In the second stage, `enc32` found the lowest set bit of `match_q`, and the five index bits selected among the entry fields:

```verilog
enc32 u_enc32 (.in(match_q), .out(match_index));
wire sel_v   = s_odd_page_q ? tlb_v1[match_index]   : tlb_v0[match_index];
wire sel_d   = s_odd_page_q ? tlb_d1[match_index]   : tlb_d0[match_index];
wire [1:0]  sel_mat = s_odd_page_q ? tlb_mat1[match_index] : tlb_mat0[match_index];
wire [1:0]  sel_plv = s_odd_page_q ? tlb_plv1[match_index] : tlb_plv0[match_index];
wire [19:0] sel_ppn = s_odd_page_q ? tlb_ppn1[match_index] : tlb_ppn0[match_index];
```

That is 25 bits × 2 pages = 50 bits of 32:1 multiplexers, all driven by the same 5-bit index. With a LUT4 architecture a 32:1 mux is about five LUT levels, but the real cost was the select fanout: `enc32` had a fanout of 270–278, and the mux chain took about 7 ns in the full design.

### The proposal and the constraints

The proposed fix: use the 32-bit `match_q` directly as a one-hot select (AND-OR over entries), select the even/odd page *per entry* before the merge so the two 32:1 muxes collapse into one, and keep `enc32` only for `s_index` (used by TLBSRCH).

Two constraints mattered:

1. **The 1-cycle search latency must not change.** LSU, IFU and CSR sample the outputs on the next rising edge.
2. **Priority must be preserved.** `match_q` is the raw match vector; several entries can match the same VPPN/ASID (software can write overlapping entries). The existing priority encoder selects the lowest matching index, and `test1_multihit_priority` and `test4_random` check that.

So the one-hot vector cannot be `match_q` itself. It has to be the lowest-set-bit vector:

```
oh[i] = match_q[i] & ~(|match_q[i-1:0])
```

### First implementation: synthesis had other plans

I wrote that literally, plus a binary OR tree:

```verilog
assign oh[g] = match_q[g] & ~(|match_q[g-1:0]);     // for g = 1..31

wire [25:0] sel_e [0:31];   // {v, d, mat[1:0], plv[1:0], ppn[19:0]}
assign sel_e[g] = {26{oh[g]}} & entry_field[g];      // page selected per entry
assign sel_1[l] = sel_e[2*l] | sel_e[2*l+1];         // 32 -> 16 -> 8 -> 4 -> 2 -> 1
...
```

It passed all TLB tests and looked reasonable. The full compile was worse than the baseline:

| Build | Worst slack | TNS | LEs |
|---|---|---|---|
| Dec 16 baseline | −8.229 ns | −11,254 ns | 27,170 |
| First one-hot attempt | **−9.199 ns** | **−15,435 ns** | 27,086 |

The new worst path showed why:

```
match_q[1] → oh[8]~3 → oh[12]~14 → oh[11] (3.47 ns, fo 44)
  → s_pfn[16]~681 → ~687 → ~688 → ~689 → ~690 → ~691 → ~692 → ~693 → ~694 → ~695 (13.55 ns)
  → u_stb|paddr_reg|q[28]~3 (14.58) → … → lsu_addr_ls3_reg|q[2]|ena (22.17) → 22.96
```

Two things went wrong:

- Quartus turned the 32 expressions `|match_q[g-1:0]` into a shared **serial ripple chain** (`oh[4] → oh[10] → oh[13] → oh[16] → oh[19] → oh[22] → oh[24]`). In a standalone benchmark the priority mask alone took 7 LUT levels, about 7.6 ns to `oh[24]`.
- The 26-bit one-hot OR was mapped as a deep chain (ten LUTs in series for one bit), not the three-level tree I had in mind, and `oh` had fanout 44.

Boolean algebra is associative. The synthesizer is free to rearrange `OR` trees, share common subexpressions across the 26 output bits, and choose an area-oriented structure. Marking the intermediate vectors with `(* keep = "true" *)` did not change the result at all in a test: same LUT count, same slack. Relying on the source structure to control depth does not work here.

### Microbenchmarks: measuring style variants in isolation

Instead of recompiling the whole SoC for every idea (15–20 minutes per fit), I extracted the TLB second stage into a small benchmark module with registered `match_q`, `s_odd_page_q`, 32 entries of 26-bit fields for both pages, and registered outputs. On EP4CE30 at 13.333 ns, single fit takes seconds.

| Variant | Standalone slack | LEs | Notes |
|---|---|---|---|
| Original `enc32` + 32:1 mux | +3.820 ns | 2,454 | baseline architecture |
| `enc32` + `(* maxfan = 16 *)` on `match_index` | +1.282 ns | 2,547 | worse; duplication did not help the mux |
| Naive one-hot (ripple prefix) + binary tree | +1.753 ns | 2,288 | what regressed the full build |
| Same + `keep` on intermediate arrays | +1.753 ns | 2,288 | identical netlist |
| One-hot in groups of 4 | +4.062 ns | 2,160 | group prefix still too deep |
| 32-bit `match_q & (~match_q + 1)` + tree | +5.016 ns | 2,165 | carry chain instead of prefix chain |
| Above + `maxfan = 16` on `oh` | +5.093 ns | 2,157 | marginal |
| **Byte-split one-hot + 4-wide tree** | **+5.341 ns** | **2,207** | best |

The key step was replacing the prefix chain with the classic lowest-set-bit trick: `x & (~x + 1)` (= `x & -x`) isolates the least significant 1. On an FPGA that maps to an incrementer carry chain, much shorter than a priority prefix network synthesized gate by gate. Splitting the 32 bits into four bytes makes the carry chains 8 bits long and computes them in parallel:

```verilog
wire [7:0] b0 = match_q[ 7: 0];
wire [7:0] b1 = match_q[15: 8];
wire [7:0] b2 = match_q[23:16];
wire [7:0] b3 = match_q[31:24];
wire [7:0] ohb0 = b0 & (~b0 + 8'd1);    // lowest set bit inside byte 0
wire [7:0] ohb1 = b1 & (~b1 + 8'd1);
wire [7:0] ohb2 = b2 & (~b2 + 8'd1);
wire [7:0] ohb3 = b3 & (~b3 + 8'd1);
wire any0 = |b0;
wire any1 = |b1;
wire any2 = |b2;
wire g1 = ~any0;
wire g2 = ~any0 & ~any1;
wire g3 = ~any0 & ~any1 & ~any2;
wire [31:0] oh = { {8{g3}} & ohb3, {8{g2}} & ohb2, {8{g1}} & ohb1, ohb0 };
```

`oh` is then one-hot for the lowest matching entry (and zero on a miss). `enc32` remains only for `s_index`.

The page select moved before the merge. Each entry's 26-bit field is selected by `s_odd_page_q` first, then gated by its one-hot bit and OR-reduced:

```verilog
wire [25:0] sel_f  [0:31];   // page-selected entry field
wire [25:0] sel_l0 [0:15];
wire [25:0] sel_l1 [0:3];
wire [25:0] sel_fields;

generate
   for (g = 0; g < 32; g = g + 1) begin : page_gen
      wire [25:0] entry_p1 = {tlb_v1[g], tlb_d1[g], tlb_mat1[g], tlb_plv1[g], tlb_ppn1[g]};
      wire [25:0] entry_p0 = {tlb_v0[g], tlb_d0[g], tlb_mat0[g], tlb_plv0[g], tlb_ppn0[g]};
      assign sel_f[g] = s_odd_page_q ? entry_p1 : entry_p0;
   end
   // leaf: (oh[a] & f[a]) | (oh[b] & f[b])  -> one LUT4 per bit
   for (l1 = 0; l1 < 16; l1 = l1 + 1) begin : leaf_gen
      assign sel_l0[l1] = ({26{oh[2*l1]}}   & sel_f[2*l1]) |
                          ({26{oh[2*l1+1]}} & sel_f[2*l1+1]);
   end
   // OR of 4 leaves -> one LUT4 per bit
   for (l2 = 0; l2 < 4; l2 = l2 + 1) begin : or_l1
      assign sel_l1[l2] = sel_l0[4*l2]   | sel_l0[4*l2+1] |
                          sel_l0[4*l2+2] | sel_l0[4*l2+3];
   end
endgenerate

assign sel_fields = sel_l1[0] | sel_l1[1] | sel_l1[2] | sel_l1[3];
```

Each level of the merge is one 4-input LUT per bit (`32 terms → 16 leaves → 4 → 1`), and the page select runs in parallel with the one-hot generation. In the standalone benchmark the critical path became:

```
match_q[0] (q at 3.29)
  → WideOr0~0 (3.90) → WideOr3~2 (5.16) → oh[21] (5.98)
  → sel_fields[12]~598 (8.38) → ~599 (10.18) → ~608 (10.75) → ~609 (11.16)
  → res_q[12] (11.44), data path 8.41 ns
```

about 1.5 ns faster than the original `enc32` + mux in the same benchmark, not the 5–6 ns that was hoped for. The reason is that the priority mask plus the 26-bit fanout of `oh` still cost several nanoseconds; a one-hot mux is not free.

Behavioral note: on a miss (`match_q == 0`, so `oh == 0`) the fields now read 0 instead of entry 0's fields. `s_found` is still the only qualified output; callers gate the rest with it. The TLB tests (`test0`, `test1_multihit_priority`, `test2_invtlb`, `test3_search_port`, `test4_random`) all pass.

## Fix 2: Decoupling ALE from the IFU stall

The second proposal was about `c7bexu_ecl.v`:

```verilog
wire lsu_end = lsu_except_ale_e | lsu_data_valid_ls3 | lsu_wr_fin_ls3
             | lsu_except_buserr_ls3 | lsu_except_tlb_related_ls2
             | lsu_ecl_ibar_fin_e | lsu_ecl_dbar_fin_e | lsu_ecl_sc_fin_e;
assign lsu_stall_in    = (~lsu_end) & (lsu_bgn | lsu_stall_q);
assign lsu_stall_ifu   = lsu_stall_in;
assign lsu_stall_reg_mw = lsu_stall_q & ~lsu_end;
```

The claim was that `lsu_except_tlb_related_ls2` is the combinational LS2 TLB exception and forms a combinational ring ending at the IFU IQ.

### What was actually wired

The proposal had one fact wrong: the `lsu_except_tlb_related_ls2` port of `c7bexu_ecl` is not connected to the LSU's combinational TLB exception. In `c7bexu.v` it is tied to `exc_vld_w` (with a `// uty: test` comment):

```verilog
//.lsu_except_tlb_related_ls2  (lsu_except_tlb_related_ls2),
.lsu_except_tlb_related_ls2    (exc_vld_w),  // uty: test
```

`exc_vld_w` is a registered W-stage exception flag, so there is no ring through that port. There was no combinational loop either: the chain is a straight path from `match_q` through the DTLB privilege check, the bypass mux, the LSU address adder, the alignment check (`lsu_except_ale_e`), the ECL stall logic, and the IFU decode enable.

But `lsu_except_ale_e` is genuinely on that long path, and decoupling it from `lsu_stall_ifu` is safe. When `lsu_except_ale_e` is high, the EXU `flush` is high in the same cycle (`flush` includes `lsu_except_ale_e`), so the D instruction is blocked anyway. When `exc_vld_w` is high, the IFU's `flush` input is high (`exu_ifu_except = exc_vld_w`), so the IFU holds/flushes regardless of `stall_ifu`. In both cycles the stall state must still clear for the next cycle, and that is driven by `lsu_end` as before:

```verilog
wire lsu_normal_end = lsu_data_valid_ls3 | lsu_wr_fin_ls3 | lsu_except_buserr_ls3
                    | lsu_ecl_ibar_fin_e | lsu_ecl_dbar_fin_e | lsu_ecl_sc_fin_e;
wire lsu_end = lsu_normal_end | lsu_except_ale_e | lsu_except_tlb_related_ls2;

assign lsu_stall_in     = (~lsu_end) & (lsu_bgn | lsu_stall_q);      // unchanged
assign lsu_stall_ifu    = (~lsu_normal_end) & (lsu_bgn | lsu_stall_q); // no ALE/exc_vld_w
assign lsu_stall_reg_mw = lsu_stall_q & ~lsu_end;                    // unchanged
```

The only difference is that `stall_ifu` stays high during the ALE / W-exception cycle instead of dropping combinationally, and drops on the following cycle because `lsu_stall_q` still went to 0.

There is one behavioral nuance, and it is a pre-existing one: for ALE, `lsu_except_ale_m` is merged into `exc_vld_w` one cycle later, so in E+1 nothing blocks issue (the hole noted in the EXU README). Before this change, the instruction issued in E+1 was the one *after* the instruction that had been held in D during the ALE cycle; now it is the instruction that was held in D. Either way it is a wrong-path instruction that is later flushed when `exc_vld_w` reaches W; the imprecision itself is not new.

Result: the worst path into `c7bifu_iq/inst_reg` went from **−6.894 ns to −5.129 ns**, and it no longer goes through ALE. It now runs through `lsu_so_ls2 → lsu_normal_end → stall_ifu → IFU dec → rd_en` — a normal-end path that still has to stay in `lsu_stall_ifu`.

All tests covering ALE and exceptions pass: `test16_ale_exception`, `test92`–`test97` (fetch TLB exceptions), `test100`, `test101`, `test30/32/37/38` (interrupts), plus the STB and multiplier tests and the `c7bexu` unit test (`test1_ecl`, 8/8).

## Fix 3: `maxfan` — right attribute, wrong net

Quartus 13.1 does support `(* maxfan = N *)`. A small test with a 64-bit register bank enabled directly by an attributed wire shows it in the map report:

```
; MAX_FANOUT                   ; 20    ; -    ; rd_en                         ;
Info (18058): Inserted 4 logic cells for Maximum Fan-Out assignment on "rd_en"
    rd_en~SynDup, rd_en~SynDup_1, rd_en~SynDup_2, rd_en~SynDup_3
```

The proposal was to put it on `rd_en` in `c7bifu_iq.v`:

```verilog
(* maxfan = 20 *) wire rd_en;
assign rd_en = !stall && !queue_empty && !flush;
```

In the full build that produced only the assignment table entry and no duplication message. Re-reading the synthesized path explained why: `rd_en` itself had a fanout of 7. The net with fanout 69 was a different LUT:

```
u_iq|rd_en → u_iq|inst_reg[16]~2 (fo=69) → inst_reg[10]|ena
```

The read logic is written as an `if / else if / else` chain with a synchronous flush clear:

```verilog
if (!resetn) ...
else if (flush) ...
else if (rd_en) ... else ...
```

Quartus folds the flush condition into the register enable (a LUT combining `rd_en` and `flush`), so the high-fanout net is that combined enable, not `rd_en`. A minimal test with the same `if (flush) … else if (rd_en) … else …` structure reproduced it: the attribute was recorded, no cells were inserted.

The fix is to make the actual enable an explicit, attributed net and let the flush clear live in the data path:

```verilog
// 70 register bits: inst_addr_reg[31:0], inst_reg[31:0], inst_exc_code_reg[5:0]
(* maxfan = 16 *) wire iq_reg_en = flush | rd_en;

always @(posedge clk or negedge resetn) begin
    if (!resetn) begin
        inst_addr_reg <= 32'b0;
        inst_reg <= 32'b0;
        inst_exc_code_reg <= 6'b0;
    end else if (iq_reg_en) begin
        inst_addr_reg     <= flush ? 32'b0 : queue_addr[rd_ptr_idx];
        inst_reg          <= flush ? 32'b0 : queue_data[rd_ptr_idx];
        inst_exc_code_reg <= flush ? 6'b0  : queue_exc_code[rd_ptr_idx];
    end
end

// inst_vld_reg / inst_exc_reg (2 bits) in a separate always block
```

`rd_en` already contains `!flush`, so `flush` and `rd_en` are mutually exclusive; `iq_reg_en` is exactly the set of cycles in which the address/data registers change. This time Quartus inserted the copies:

```
Info (18058): Inserted 4 logic cells for Maximum Fan-Out assignment on
              "c7b:u_c7b|...|c7bifu:u_iq|iq_reg_en"
```

The simulation behavior is unchanged (the new always block was verified by the multiplier, STB, ALE and TLBSRCH tests). The timing benefit is modest because the IQ enable is no longer the worst path, but it is the only version where the attribute does what it says.

## Putting the numbers together

| Build | Worst setup slack | TNS | LEs | Comb. functions |
|---|---|---|---|---|
| Dec 16 released (before) | −8.229 ns | −11,254 ns | 27,170 (94 %) | 22,142 (77 %) |
| First attempt (naive one-hot TLB) | −9.199 ns | −15,435 ns | 27,086 (94 %) | 22,432 (78 %) |
| **Final (byte-split one-hot + ECL split + `iq_reg_en` maxfan)** | **−7.242 ns** | **−9,800 ns** | **27,067 (94 %)** | **22,441 (78 %)** |

So the three fixes together gave about **1.0 ns** of worst-slack improvement and a 13 % TNS reduction, at essentially the same area. The TLB-related paths did move: the worst DTLB-sourced path is now

- −7.173 ns: `match_q[2] → lsu_addr_ls3_reg` (was −8.229),
- −7.161 ns: `match_q[2] → lsu_fwd_data_ls3_reg`,
- −7.090 ns: `match_q[2] → lsu_align_mode_ls3_reg`,

and the worst path into the IFU IQ dropped from −6.894 ns to −4.788 ns. The worst path overall is now from somewhere else entirely:

```
sram:ram M9K output (4.41 ns)
  → AXI crossbar M_RDATA (6.91)
  → u_lsu|data_rdata_input_ls3 (8.85–9.59)
  → rd_data_m (11.69)
  → bypass mux (12.42)
  → u_bru|LessThan0 carry chain (13.40–…, 32-bit compare)
  → E-stage *_vld_e registers (21.51 ns, slack −7.242 ns)
```

Of the top 400 setup paths, 163 start at the SRAM M9K output registers, 147 at `match_q`, and most of the rest at other M9K outputs. The worst paths now come in two families that are both consequences of the same pipeline style:

- **Load-use bypass chain (SRAM/crossbar → LSU LS3 → `rd_data_m` → bypass → E stage).** The M9K clock-to-out and output path (4.41 ns), the crossbar read-data mux (~2.5 ns), the LSU/LS3 data muxes and `rd_data_m` (~3 ns) and the bypass mux (~0.7 ns plus the ALU/branch logic after it) put the operand at the E-stage ALU/branch comparator more than 12 ns after the clock edge, in a 13.3 ns period.
- **DTLB second stage.** The one-hot select helped, but the second stage still takes about 10 ns from `match_q` to `lsu_paddr`, and the STB forwarding logic behind it (`paddr_reg`, `hit`, `youngest`, `ld_fwd_ls2`, 32-bit `lsu_ls3_en` enable) adds another 7–8 ns.

## What would actually close 75 MHz

The experiment makes the scale of the problem clear. At 94 % LE utilisation, a TNS of −9.8 µs and hundreds of violating endpoints, local re-coding of one module cannot close 75 MHz. The remaining violations need structural changes:

1. **Break the same-cycle load-use path.** Register the load data before it enters the bypass network (the load result is already registered into `rd_data_w` in M; the critical path is the same-cycle forward from `rd_data_m` into E). Either forward loads only from W, with an interlock/stall for a load-use hazard, or add a pipeline stage between the crossbar and LS3. The SRAM M9K and the crossbar mux alone are ~9 ns.
2. **Pipeline the TLB second stage.** The one-hot output is faster than `enc32` + mux, but a 32-entry priority select plus 26-bit merge still does not comfortably fit in the same cycle as the LSU address adder and the STB compare. Registering `s_pfn/s_plv/...` inside `c7btlb` would move the front end out of the LSU path, but it changes the 1-cycle search latency contract: ITLB fetch, DTLB and CSR TLBSRCH all have to account for an extra cycle.
3. **Reduce the enable fanouts on the other side.** `lsu_ls3_en` (fanout 36) drives the enable of the 32-bit `lsu_addr_ls3_reg` with about 2 ns of routing; the same `maxfan` technique applied to it in `c7blsu` would be a small, local win once the front end is shorter.
4. **Lower LE utilisation.** At 94 % the fitter has little freedom; freeing the ~2,600 LEs taken by the old multiplier was a step in the right direction, but the redesign still sits near the device limit.

## Lessons learned

1. **A tree in your RTL is not a tree in the netlist.** Quartus flattened both my binary OR tree and the 4-way tree to the same 2,288-LE netlist, and synthesized `~(|match_q[i-1:0])` as a serial prefix chain. If depth matters, write logic in a form that maps to the right primitive (here an incrementer carry chain, `x & (~x + 1)`), split it so the chains are short, and measure in isolation before a full fit.
2. **`keep` on array wires did nothing; `maxfan` only works on the net that drives the loads.** In the IQ the high-fanout node was the enable LUT produced by the `if (flush) … else if (rd_en)` structure, not `rd_en`. Verify attributes in the map report ("Inserted N logic cells for Maximum Fan-Out assignment on …"), not just in the assignment table.
3. **A path's starting register is not necessarily where the fix is.** The worst paths started at the DTLB `match_q`, which made the TLB look like the problem. After the TLB fix the next worst path starts at the SRAM M9K and ends at the E-stage valid registers: the common factor is the same-cycle SRAM/crossbar/LSU/bypass chain, not the TLB.
4. **Exception cycles are useful slack.** The ECL change is safe precisely because `ALE` and `exc_vld_w` already flush the pipeline; `stall_ifu` does not need to react combinationally in the same cycle. One cycle of "extra" stall in a cycle that is going to flush anyway costs nothing functionally and removes a long combinational path.
5. **The proposed savings were 5–6 ns, 8–9 ns and 2 ns; the measured result was 1 ns.** The three changes were all worth understanding, and the code is cleaner and a little faster, but the estimates confused "length of the path segment that looks attributable" with "delay that can be removed". Priority logic, 26-bit fanout and routing do not vanish because the mux structure changed.

## Technical details

**Modified worktree files (uncommitted) in `/home/u/prjs/cpu7b`:**

- `rtl/c7btlb/rtl/c7btlb.v`, `README.md` — byte-split priority one-hot, per-entry page select, 4-wide AND-OR tree; `enc32` kept for `s_index`; miss outputs now 0.
- `rtl/c7bexu/rtl/c7bexu_ecl.v`, `README.md` — `lsu_normal_end` / `lsu_end` split; `lsu_stall_ifu` no longer depends on `lsu_except_ale_e` or `lsu_except_tlb_related_ls2` (`exc_vld_w`); `lsu_stall_in/q` and `lsu_stall_reg_mw` still use `lsu_end`.
- `rtl/c7bifu/rtl/c7bifu_iq.v`, `README.md` — read logic split into two always blocks, `(* maxfan = 16 *) wire iq_reg_en = flush | rd_en` drives the 70-bit address/instruction/exception-code register bank.

**Synthesis:** Quartus II 13.1 (64-bit), EP4CE30F23C8, Slow 1200 mV 85 °C model, 75 MHz `clk[1]` (13.333 ns), scratch copy built from the SoC2 makefile flow (`preprocess_flist_multi.sh` → `quartus_map` → `quartus_fit` → `quartus_asm`/`quartus_sta`).

**Simulation tests run:**

- `c7btlb`: `test0`, `test1_multihit_priority`, `test2_invtlb`, `test3_search_port`, `test4_random` — all pass.
- `c7bexu`: `test1_ecl` (8/8, including the MUL stall test), `test2_exu`.
- `cpu7b`: `test0`, `test3_st.w`, `test4_beq`, `test16_ale_exception`, `test25_lsu_stall`, `test30_ext_intr`, `test32_ext_intr_during_ld`, `test37`, `test38`, `test41_div.w`, `test43_div.wu`, `test70_pg_mode_tlbfill`, `test74_tlbsrch_itlb`, `test75_tlbsrch_dtlb`, `test92`–`test97` (PIF/PIL/PIS/PME/PPI fetch/store), `test100`, `test101`, `test108`, `test111_pg_stb_kseq`, `test112_mul_pipe`.

**Microbenchmark (standalone TLB stage 2, EP4CE30, 13.333 ns):** registered `match_q` / `s_odd_page_q` / 32×2 entry fields → combinational select → output registers; variants ranged from +1.28 ns to +5.34 ns slack as listed above.

---

*This post describes a timing-closure experiment on the CPU7B/SoC2 FPGA system (Cyclone IV E, 75 MHz). The fixes are real but partial: the design remains over-subscribed at this frequency, and the next step is architectural — registering load data before the bypass network and deciding where to spend an extra pipeline cycle in the TLB.*
