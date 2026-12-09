# Anatomy of a Failing Timing Path: The c7btlb Search Port

*A case study in how a "timing optimization" can create the very critical path it was meant to remove.*

---

## Background

In the `soc2_top` design (Cyclone IV E, EP4CE30F23C8), a change was made to `c7btlb` — the 32-entry TLB shared by the IFU and LSU — intended to shorten the TLB-to-LSU critical path. The change removed the registered search inputs (`s_vppn_g`, `s_asid_g`, `s_odd_page_g`, `s_vld_g`) and moved the pipeline register to the output side instead (`s_found_reg`, `s_pfn_reg`, etc.). The reasoning, as written in the README:

> *"The registered TLB inputs, originally added to 'improve timing,' actually concentrated all logic into one cycle, creating the longest path in the design."*

The result of the change was, to put it mildly, not what was hoped for:

| Metric | Before | After |
|--------|--------|-------|
| Fitter time | 17 min | **58 min** |
| Fmax (clk[1]) | 44.13 MHz | **34.83 MHz** (−21%) |
| Worst slack | −9.326 ns | **−15.378 ns** |

This post is a post-mortem of one of the resulting failing paths — `tlb_op_e_reg[2] → s_pfn_reg[15]` with **−9.745 ns** of negative slack — and of the design principle that was quietly violated in the process.

---

## The Path

From the Slow 1200mV 85C setup report, `clk[1]` (13.333 ns period, 75 MHz):

```
Slack      : -9.745
From Node  : c7bexu:u_exu | dff_ns:tlb_op_e_reg | q[2]
To Node    : c7blsu:u_lsu | c7btlb:u_dtlb | dff_ns:s_pfn_reg | q[15]
Launch     : clk[1]  (13.333 ns)
Latch      : clk[1]  (13.333 ns)
Skew       : -0.119 ns
Data delay : 22.960 ns      <-- ~1.7x the clock period
```

`Data delay = 22.960 ns` in a `13.333 ns` cycle. Not a small miss — a wholesale violation of the clock budget. The same starting register, `tlb_op_e_reg[3]`, drives a sibling path to `s_pfn_reg[18]` with `-9.826 ns` of slack; they are copies of the same logical cone, with different bits surviving placement and routing.

---

## Tracing the Path

I traced the path through `c7bexu.v` and `c7blsu.v`. It turns out to be **very shallow in LUT levels** — but with enormous fanout — and it ends in a completely unsegmented combinational block inside `c7btlb`.

### Step 1 — `tlb_op_e_reg` *is* `tlb_op_e`

In `c7bexu.v`:

```verilog
dff_ns #(4) tlb_op_e_reg (
   .din (ifu_exu_tlb_op_d),
   .clk (clk),
   .q   (tlb_op_e));          // Q of the register is tlb_op_e
```

So `tlb_op_e_reg[2]` == `tlb_op_e[2]`.

### Step 2 — 4-bit compare generates `tlbsrch_vld_e`

```verilog
assign tlbsrch_vld_e          = tlb_vld_e & (tlb_op_e == `LTLB_TLBP);
assign exu_dtlb_tlbsrch_vld_e = tlbsrch_vld_e;
```

This is why bits `[2]` and `[3]` appear on the same failing path: `== LTLB_TLBP` compares all 4 bits, so both participate. This is a single LUT4 level (plus the AND with `tlb_vld_e`).

### Step 3 — The 19-bit `s_vppn` mux

In `c7blsu.v`, at the `u_dtlb` instantiation:

```verilog
c7btlb u_dtlb(
   ...
   .s_vppn (exu_dtlb_tlbsrch_vld_e ? csr_dtlb_tlbehi_vppn   // TLBSRCH: CSR.TLBEHI
                                   : tlb_s_vppn),           // normal: lsu_addr_ls1[31:13]
   .s_asid (exu_dtlb_tlbsrch_vld_e ? csr_dtlb_asid_asid
                                   : tlb_s_asid),
   ...
```

**`tlb_op_e_reg[2]` is simply the select of a 19-bit 2:1 mux on `s_vppn` and a 10-bit 2:1 mux on `s_asid`.** That's 30 total mux select fanouts from a single control bit, which is why the routing along this net is nontrivial.

### Step 4 — Inside `c7btlb.v`: all combinational

Here's what awaits `s_vppn` on the other side:

```verilog
// 32 parallel comparators
assign match[i] = (s_vppn == tlb_vppn[i]) &&
                  ((s_asid == tlb_asid[i][9:0]) || tlb_g[i]) &&
                  tlb_e[i];

// Priority encoder (enc32 = enc16 x 2 + 2:1)
enc32 u_enc32 (.in(match), .out(match_index));

// 32:1 output mux, 20 bits wide
wire [19:0] sel_ppn = s_odd_page ? tlb_ppn1[match_index]
                                 : tlb_ppn0[match_index];

// The only register on the whole path
dff_ns #(20) s_pfn_reg (
   .din (sel_ppn),
   .clk (clk),
   .q   (s_pfn));
```

Putting it all together — this is the entire path, top to bottom:

```
tlb_op_e_reg[2]
   |
   +-- LSU 19-bit mux select -------------> s_vppn (19 bits)
   |                                            |
   |                                            v
   |                          +----- 32 parallel comparators -----+
   |                          |       match[31:0]                |
   |                          |             v                    |
   |                          |       enc32 (4 levels of LUT)    |
   |                          |       match_index[4:0]           |
   |                          |             v                    |
   |                          |       32:1 mux (20 bits wide)    |
   |                          +---------- sel_ppn[19:0] ---------+
   |                                            |
   +--------------------------------------------+--> s_pfn_reg[15]
```

No register anywhere between `tlb_op_e_reg` and `s_pfn_reg`. That's the whole story.

### Rough delay budget (Cyclone IV E, ~65 nm LUT4)

| Stage | Est. delay |
|-------|------------|
| EXU -> LSU routing, TLB input mux | 3–5 ns |
| 19-bit + 10-bit parallel comparators, x32 | 4–6 ns |
| `enc32` (three LUT levels, 16->8->4) | 3–4 ns |
| 32:1 mux (20-bit field, 2–3 LUT levels) | 4–6 ns |
| Routing and clock tree | 5–8 ns |
| **Total** | **19–29 ns** (matches 22.96 ns) |

This is 30+ LUT levels in a 13.333 ns cycle. No amount of incremental tweaking will close it.

---

## The Real Problem: No Pipeline Cut Point

The phrase *"the path has no cut point inside the DTLB"* needs unpacking, because it's the heart of why this path fails.

### What a cut point is

The delay of a timing path is the sum of LUT-level delays and routing along it. A clock cycle can only accommodate so many levels of logic. A **cut point** (pipeline register, or *pipeline boundary*) is a register inserted in the middle of a long path to split it into two shorter paths, each of which must individually fit into the cycle:

```
No cut point -- one cycle, too long:
  R1 --[logic A: 8 ns]--[logic B: 8 ns]--[logic C: 8 ns]--> R2
                         (------ 24 ns > 13.333 ns, FAIL ------)

Cut point inserted -- two cycles, each fits:
  R1 --[A: 8 ns]--> R_mid --[B: 8 ns]--[C: 8 ns]--> R2
        (- 8 ns OK -)          (-- 16 ns, still FAIL but only 1 stage --)
```

A register is a **time-domain break**: signals reaching a register are frozen for one cycle, then released from the register's Q output. Designers deliberately place registers in the middle of long combinational chains so each segment still fits inside a clock period.

### What `c7btlb` looks like without one

The revised `c7btlb` has exactly one register between input and output: the output register itself.

```
s_vppn / s_asid
      |
      v
+---------------------------------------------+
|  32 comparators (VPPN + ASID + G + E)       |  combinational
|              v                              |
|  enc32 priority encoder                     |  combinational
|              v                              |
|  32:1 mux for PPN / D / V / MAT / PLV       |  combinational
+---------------------------------------------+
      |
      v
dff_ns #(20) s_pfn_reg    <-- only register on the path
```

From `s_vppn` in to `s_pfn_reg` out, there is not a single register. **That is the "no cut point."** And because `s_vppn` itself is generated combinationally by the LSU mux from `tlb_op_e_reg`, the whole sequence — LSU mux + 32 comparators + encoder + output mux — is evaluated in the same cycle and ends in the same register.

### What the pre-change design did

The pre-change design had a register on the **input** side, `s_vppn_g` / `s_asid_g`:

```
[tlb_op_e_reg] --mux--> s_vppn --> [s_vppn_g register] --> comparators --> enc32 --> mux --> s_pfn (combinational output)
                                        ^
                                        +- cut point here
```

That single register broke the path into:

- **Segment 1:** `tlb_op_e_reg -> s_vppn_g` — just the LSU mux, *short*.
- **Segment 2:** `s_vppn_g -> s_pfn` — comparators + encoder + mux, *long*, but terminating at a downstream LSU consumer with different pipeline allocation.

The comment in the README said the registered inputs *"concentrated all logic into one cycle"*. In fact, the opposite was true: they **distributed** the logic across two cycles, and the removal of those registers **re-merged** the two segments back into one.

---

## Why Fanout Amplifies the Problem

The control signal is not the delay by itself — it's the control *combined with fanout*:

- `exu_dtlb_tlbsrch_vld_e` fans out to **30 mux selects** (19 bits of `s_vppn`, 10 of `s_asid`, and `s_vld` itself).
- Inside `c7btlb`, `s_vppn` fans out to **32 comparators**, each of which is a 19-bit compare.
- The `match_index` fans out to a 32:1 mux across **5 output fields** (PPN, D, V, MAT, PLV).

Each fanout leg is a physical routing path with its own buffering. Quartus inserts replicated drivers to meet fanout targets, and those drivers add levels of delay. The long path we see is partly control-path delay and partly *the physical cost of reaching 30 destinations across a large device*.

---

## Remedies

Four options were considered. They trade off latency, area, and interface changes.

### Option A — Restore input registers `s_vppn_g` / `s_asid_g`

```verilog
always @(posedge clk) if (s_vld) begin
   s_vppn_g <= s_vppn;
   s_asid_g <= s_asid;
end
assign match[i] = (s_vppn_g == tlb_vppn[i]) && ...;
```

- **What it fixes:** LSU mux and DTLB comparator logic now live in different cycles. Estimated new path: ~9–13 ns per segment, both fit.
- **Cost:** Search latency changes from 1 cycle to 2. The LSU handshake, CSR TLBSRCH timing, and testbench test 3 all need adjustment. (See section *Implications for Software and Verification*.)
- **Effort:** Moderate. Reverts part of the December 2025 change.

### Option B — Drop `s_pfn_reg`, restore combinational `s_pfn`

```verilog
assign s_pfn = sel_ppn;
// dff_ns #(20) s_pfn_reg removed
```

- **What it fixes:** Removes this specific failing path from inside the DTLB.
- **Cost:** The path doesn't disappear — it reappears downstream, in the LSU consumer. Whether that helps depends on the LSU's own register allocation. **Likely just moves the problem.**
- **Effort:** Trivial RTL change, but requires careful downstream analysis. Not recommended in isolation.

### Option C — Pipeline after `match[]` or after `match_index`

```verilog
// Variant C1 -- after match[]
reg [31:0] match_q;
always @(posedge clk) if (s_vld) match_q <= match;
enc32 u_enc32 (.in(match_q), .out(match_index));
```

```verilog
// Variant C2 -- after enc32; only output fields get an extra cycle
reg [4:0] match_index_q;
always @(posedge clk) if (s_vld) match_index_q <= match_index;
// use match_index_q to index 32:1 mux
```

- **What it fixes:** Splits the internal combinational block into two segments of ~8–10 ns each. Both fit.
- **Cost:** Search latency +1 cycle. **C2 is interesting** because `s_found` and `s_index` are available one cycle earlier than `s_pfn`/`s_d`/`s_v`/`s_mat`/`s_plv`, so a two-stage design where the *found* signal arrives 1 cycle after the request and the *page fields* arrive 2 cycles after may be less disruptive than uniformly doubling latency.
- **Effort:** Moderate; requires coordination with the LSU handshake.

### Option D — Reduce TLB entries from 32 to 16

```verilog
`define TLB_ENTRIES 16
```

- **What it fixes:** Halves the number of comparators, one fewer encoder level (enc16 vs enc32), 16:1 instead of 32:1 mux. Saves ~3–5 ns.
- **Cost:** TLB miss rate increases. Kernel typically uses fewer than 16 active mappings for most workloads, so functional impact is small.
- **What it does *not* fix:** `-9.7 ns` slack only becomes `-5~-6 ns`. **Still fails.** Not sufficient alone.
- **Effort:** Trivial in RTL; a small functional regression risk to be measured.

### The realistic combination

**Option A (restore input registers) + keep `s_pfn_reg`** is the cheapest path to closure with the least functional risk. The 2-cycle search latency is a real pipeline change, but it's the only single change that reduces path length by a factor of two.

If two-cycle latency is unacceptable, **Option D + Option C2** gives ~6–8 ns of combined improvement with a smaller latency impact — but requires careful timing analysis and is not guaranteed to close at 75 MHz.

---

## Implications for Software and Verification

Any pipelining change to the TLB search port has ripple effects:

1. **CSR.TLBIDX.Index timing after TLBSRCH.** The architecture defines TLBSRCH as taking effect within a bounded number of cycles (typical implementations complete in 1–2). Going from 1 to 2 cycles is architecturally permissible but requires the CSR/TLBSRCH controller to wait one extra cycle before reading `TLBIDX`.

2. **Testbench contract.** The `test3_search_port_top_tb.v` tests check that (a) results appear exactly one cycle after request, (b) back-to-back searches are pipelined, and (c) a same-cycle write/INVTLB is *not* visible in that cycle's result but becomes visible in the next. All three need rewrites if the search latency becomes two cycles. The test comments, the model in `c7btlb_tb_common.vh`, and the test timing all need consistent updates.

3. **LSU handshake.** In `c7blsu.v`, `tlb_s_found` is currently available one cycle after `tlb_s_vld_ls1`. If the latency becomes two, the LSU's exception checks (`tlbr_exception_ls2`, `pil_exception_ls2`, etc.) move from LS2 to LS3, and `lsu_paddr_ls2` generation gets one extra stage. That's a much larger change than it first appears.

**This is why pipelining decisions must be made *with* the verification plan in hand, not after.**

---

## What We Learned

1. **A "timing optimization" that removes a register from a combinational block is almost never a net win.** It moves the register and creates a longer single-cycle path. It may or may not distribute the load more evenly — you need to *measure* that, not assume it.

2. **The critical path is the critical path of the whole block, not of the register that happens to be at the input.** Pre-change, the registered inputs served as cut points that made each half of the TLB small enough for the cycle. Removing them merged both halves back into one, and the merged path is far too long.

3. **Fanout matters as much as logic depth.** A 30-fanout control signal driving a 19-bit mux and 32 parallel comparators is not free. Sizing the mux correctly (`s_vppn`/`s_asid` separated by purpose) can help.

4. **A failing path is a *system* concern.** This path affects the TB contract, the CSR timing, and the LSU handshake. Any fix must be considered against all three.

5. **Watch out for whack-a-mole.** When the fix targets path `tlb_op_e_reg -> s_pfn_reg` but the *actual* worst path is `SRAM -> mul33_res` at `-10.924 ns`, closing the TLB path doesn't help Fmax unless the multiplier path is fixed too. **Always look at the top-N failing paths, not just the one you set out to fix.** The December change did improve the TLB path from `-15.378 ns` to `-9.745 ns` — real progress — but both paths still fail, and the chip does not boot above 41 MHz until both are addressed.

---

## Appendix: Locating Intermediate Nodes

To reproduce this analysis in Quartus TimeQuest:

1. Open the report -> **Slow 1200mV 85C Model Setup** table.
2. Locate the path of interest (e.g., `-9.745 ns`).
3. Right-click -> **Report Timing...** -> check **Show Intermediate Nodes**.
4. TimeQuest will list every LUT and net between source and destination, including the exact `.s_vppn[k]` bits, which mux, and which comparator.

To inspect the source side:

```bash
grep -rn "s_vppn" /home/u/prjs/soc2/rtl/cpu7b/rtl/c7blsu/rtl/c7blsu.v
grep -rn "tlb_op_e" /home/u/prjs/soc2/rtl/cpu7b/rtl/c7bexu/rtl/c7bexu.v
```

The resulting chain — `tlb_op_e` -> `tlbsrch_vld_e` -> `exu_dtlb_tlbsrch_vld_e` -> `s_vppn` mux -> comparators -> `enc32` -> `sel_ppn` — is exactly what we reconstructed above.

---

*Path values and node names taken from `soc2_top.sta.rpt` (TimeQuest, Cyclone IV E, EP4CE30F23C8, Slow 1200mV 85C model, December 9, 2026).*
