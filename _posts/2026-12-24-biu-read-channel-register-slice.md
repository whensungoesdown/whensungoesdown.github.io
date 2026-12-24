---
layout: post
title: "Registering the CPU7B BIU Read Channel"
date: 2026-12-24 14:00:00 +0800
categories: [hardware, fpga, timing, debugging]
tags: [timing-closure, cyclone-iv, quartus, loongarch, biu, axi, register-slice]
---

# Registering the CPU7B BIU Read Channel

The SoC2 load-use timing experiments cut the critical path enough to see what
was really left: the SRAM M9K and the AXI crossbar were still in the same
clock cycle as the CPU's load alignment, bypass and ALU/BRU logic. Local RTL
rewrites stopped short of closing 50 MHz because the start of the path was
outside the CPU.

The CPU7B bus interface unit (`c7bbiu`) already registered the AR, AW and W
channels, but the AXI R channel was combinational: an external read beat went
through the BIU ID decode and straight to the LSU, IFU or ICU in the same
cycle. The BIU modification adds a one-cycle register slice on the R channel,
couples the read arbiter's busy state to the registered completion pulse, and
fixes an IFU fetch/handshake race that the extra cycle exposed.

The cost is one extra cycle on uncached reads and instruction fetches. The
benefit is that the M9K clock-to-out and crossbar read mux leave the core
cycle: the core now sees registered read data.

## The BIU before and after

`c7bbiu` connects the LA32R core to one 64-bit AXI master port. It has three
read requesters (ICU linefill, LSU load, IFU uncached fetch) and one write
requester (LSU store).

| AXI channel | Direction | Before | After |
|---|---|---|---|
| AR | master -> slave | registered valid + payload | unchanged |
| R | slave -> master | **combinational** | **one-cycle register slice** |
| AW | master -> slave | registered valid + payload | unchanged |
| W | master -> slave | registered valid + payload | unchanged |
| B | slave -> master | combinational decode | unchanged |

The read side is arbitrated by `c7bbiu_rd_arb` with fixed priority
LSU > IFU > ICU. Only one read transaction may be outstanding, tracked by
`busy_q`:

```verilog
lsu_select = lsu_biu_rd_req;
ifu_select = ~lsu_biu_rd_req & ifu_biu_rd_req;
icu_select = ~lsu_biu_rd_req & ~ifu_biu_rd_req & icu_biu_req;

biu_ifu_rd_ack = axi_ar_ready & ifu_select & ~busy_q;
biu_lsu_rd_ack = axi_ar_ready & lsu_select & ~busy_q;
biu_icu_ack    = axi_ar_ready & icu_select & ~busy_q;
arb_rd_val     = biu_ifu_rd_ack | biu_lsu_rd_ack | biu_icu_ack;

busy_in        = (busy_q & ~r_last_int) | arb_rd_val;
```

AR/AW/W use the same register-slice pattern: a valid flop plus a payload
register loaded when the request is accepted, held while the external
`*ready` is low. `axi_ar_ready`, `axi_aw_ready` and `axi_w_ready` are
combinational handshake/back-pressure signals derived from the registered
valid and the external ready inputs.

The R channel was different because its only back-pressure is `rready`, and
the BIU simply tied `rready` to 1. Requesters never send ready back; they
sample the data-valid pulse. That made it tempting to leave R as a wire:

```verilog
// old combinational R path
assign biu_ext_r_ready = 1'b1;
assign r_fin           = ext_biu_r_valid & biu_ext_r_ready;

assign rdata_val       = r_fin & ~(|ext_biu_r_resp);
assign axi_rdata_ifu_val = rdata_val & ext_biu_r_last
                         & (ext_biu_r_id == AXI_RID_IFU);
assign axi_rdata_lsu_val = rdata_val & ext_biu_r_last
                         & (ext_biu_r_id == AXI_RID_LSU);
assign axi_rdata_icu_val = rdata_val
                         & (ext_biu_r_id == AXI_RID_ICU);
assign axi_rdata       = ext_biu_r_data;
assign axi_rdata_last  = ext_biu_r_last;
```

This is the path that hurt timing. `ext_biu_r_data` comes from the SRAM M9K
or SD read-buffer M9K through the AXI crossbar, and from there it went
combinationally through the BIU decode to the LSU/IFU/ICU and the CPU EXU.
Any timing fix inside the CPU could only shorten part of the path; the M9K
and crossbar at the head remained.

There was also a correctness wart in the old path: the fault outputs were
decoded from `rid`/`rresp` without checking that an R beat was actually
valid. A slave that leaves `rresp` non-zero while `rvalid` is low could
raise a spurious fault.

An old, commented-out `r_reg` block in the file was not usable as-is: it
assumed a 32-bit read bus (`r_in[38:0]`, `r_data_q[31:0]`), while the AXI
R data is 64-bit, and it was enabled by `ext_biu_r_valid` rather than by an
actual handshake.

## The R register slice

The new R channel captures every accepted AXI beat into flops and decodes
the registered fields:

```verilog
wire r_fin;
assign biu_ext_r_ready = 1'b1;
assign r_fin = ext_biu_r_valid & biu_ext_r_ready;

wire        r_valid_q;
wire [63:0] r_data_q;
wire [3:0]  r_id_q;
wire        r_last_q;
wire [1:0]  r_resp_q;

dffrl_ns #(1) r_valid_reg (
   .din   (r_fin),
   .clk   (clk),
   .rst_l (resetn),
   .q     (r_valid_q));

dffrl_ns #(1) r_last_reg (
   .din   (r_fin & ext_biu_r_last),
   .clk   (clk),
   .rst_l (resetn),
   .q     (r_last_q));

dffrle_ns #(64) r_data_reg (
   .din   (ext_biu_r_data),
   .en    (r_fin),
   .clk   (clk),
   .rst_l (resetn),
   .q     (r_data_q));

dffrle_ns #(4) r_id_reg (
   .din   (ext_biu_r_id),
   .en    (r_fin),
   .clk   (clk),
   .rst_l (resetn),
   .q     (r_id_q));

dffrle_ns #(2) r_resp_reg (
   .din   (ext_biu_r_resp),
   .en    (r_fin),
   .clk   (clk),
   .rst_l (resetn),
   .q     (r_resp_q));

wire rdata_val = r_valid_q & ~(|r_resp_q);

assign axi_rdata_ifu_val = rdata_val & r_last_q
                         & (r_id_q == AXI_RID_IFU);
assign axi_rdata_lsu_val = rdata_val & r_last_q
                         & (r_id_q == AXI_RID_LSU);
assign axi_rdata_icu_val = rdata_val
                         & (r_id_q == AXI_RID_ICU);

assign axi_rdata      = r_data_q;
assign axi_rdata_last = r_last_q;

assign axi_rdata_ifu_fault = r_valid_q
                           & (r_id_q == AXI_RID_IFU) & (|r_resp_q);
assign axi_rdata_lsu_fault = r_valid_q
                           & (r_id_q == AXI_RID_LSU) & (|r_resp_q);
assign axi_rdata_icu_fault = r_valid_q
                           & (r_id_q == AXI_RID_ICU) & (|r_resp_q);

assign axi_rdata_ifu_fault_code = r_resp_q;
assign axi_rdata_lsu_fault_code = r_resp_q;
assign axi_rdata_icu_fault_code = r_resp_q;
```

Several details matter.

**One beat per cycle, no back-pressure.** `rready` is tied to 1, so the
register captures a new beat on every cycle where the slave presents
`rvalid`. The consumers sample their valid pulse one cycle later and never
stall the BIU. A 4-beat ICU linefill therefore still transfers one 64-bit
beat per cycle; the slice adds one cycle of latency, not four. If the slave
pauses `rvalid`, the payload registers keep their previous value and the
registered valid/last pulses go low because they are loaded every cycle from
`r_fin` and `r_fin & rlast` (not held). Only the data/id/resp payload
registers have an enable.

**Last is a registered pulse aligned with the beat.** `r_last_q` goes high
for one cycle on the cycle after the external last beat handshake, together
with the registered data and `r_id_q`. IFU and LSU are single-beat
transactions, so their data valid requires `r_last_q`. ICU accepts every
beat with `r_id_q == AXI_RID_ICU` and uses `biu_icu_data_last` for the end
of the linefill.

**Errors suppress the data valid but still complete the burst.** The
registered `rresp` is decoded into `rdata_val` and the per-requester fault
outputs. A non-zero `rresp` suppresses `*_data_valid` for that beat and
raises the corresponding fault with `fault_code = r_resp_q`. The BIU does
not abort the burst early; `r_last_q` still marks the final beat and ICU
aborts its linefill on the fault. Fault outputs are qualified by
`r_valid_q`, so an invalid cycle with stale non-zero `id`/`resp` cannot
raise a spurious fault.

**The shared data bus is registered once.** One 64-bit register drives
IFU, LSU and ICU; only one read is outstanding, so a single shared payload
register is sufficient. The requester's valid tells it which beat belongs
to it.

## Coupling the arbiter busy state to the internal last pulse

Registering R moves the beat and the last pulse one cycle later at the
internal requester boundary. The read arbiter must clear `busy_q` on that
same internal completion, not on the external AXI handshake.

In `c7bbiu.v`, the arbiter connection was changed from the raw external
`ext_biu_r_last` to the registered `axi_rdata_last` from the AXI interface:

```verilog
c7bbiu_rd_arb u_read_arbiter(
   ...
   // Use the registered R-channel last pulse from the AXI interface so
   // busy_q clears when the last beat is delivered internally.
   .ext_biu_r_last (axi_rdata_last)
);
```

The port name in `c7bbiu_rd_arb` is historical; the AXI interface still
receives the real external `ext_biu_r_last` to capture `r_last_q`. The
arbiter sees only the internal last pulse.

With that connection, `busy_q` stays high through the cycle in which the
registered last beat is delivered to the requester; the next read can be
acknowledged on the following cycle. That preserves the "one read
outstanding" rule at the requester boundary and keeps the request ack,
internal data/last, and busy release aligned.

The AR payload is already registered, so the sequence for an LSU read is:

```
cycle               t     t+1    t+2    t+3    t+4    t+5
lsu_biu_rd_req      1     0      0      0      0      0
biu_lsu_rd_ack      1     0      0      0      0      0
busy_q              0     1      1      1      1      0
arvalid             0     1      0      0      0      0
arready             x     1      x      x      x      x
rvalid/rlast (rid=1) 0    0      0      1/1    0      0
biu_lsu_data_valid  0     0      0      0      1      0
biu_lsu_data        -     -      -      -      rdata  -
```

The external R beat at `t+3` is captured at the end of `t+3`; the LSU sees
`biu_lsu_data_valid` and the registered `rdata_q` in `t+4`. `busy_q` clears
at the end of `t+4`, and the next read can be accepted in `t+5`.

For a 4-beat ICU linefill:

```
cycle               t     t+1    t+2    t+3    t+4    t+5    t+6    t+7    t+8
icu_biu_req         1     0      0      0      0      0      0      0      0
biu_icu_ack         1     0      0      0      0      0      0      0      0
busy_q              0     1      1      1      1      1      1      1      0
arvalid             0     1      0      0      0      0      0      0      0
arready             x     1      x      x      x      x      x      x      x
rvalid (rid=2)      0     0      0      1      1      1      1      0      0
rlast               0     0      0      0      0      0      1      0      0
biu_icu_data_valid  0     0      0      0      1      1      1      1      0
biu_icu_data_last   0     0      0      0      0      0      0      1      0
```

The external beats at `t+3..t+6` appear internally at `t+4..t+7`. The
registered last pulse is high in `t+7` and clears `busy_q` at the end of
that cycle.

## The IFU race exposed by the extra cycle

Adding a cycle to the BIU read path exposed a race in the IFU fetch control
that had existed but was difficult to hit before. `test39_ic_en` hung in
reset until timeout; the VCD showed `ic_en` rising while an uncached BIU
fetch was still outstanding.

`c7bifu_fcl` waits for the bus to drain when the icache is being enabled:
`csr_ifu_ic_en_pls` starts `wait_bus_clr`, and the new `ic_en` value is
taken when the wait ends. The old logic only looked at `data_stall`:

```verilog
assign wait_bus_clr_bgn = csr_ifu_ic_en_pls;
assign wait_bus_clr_end = ~data_stall;
assign wait_bus_clr_in  = (~wait_bus_clr_end)
                        & (wait_bus_clr_bgn | wait_bus_clr_q);
```

and it also gated an already pending fetch request:

```verilog
assign fcl_req = req_q & ~iq_full & ~wait_bus_clr_in & ~hold_fcl_req;
```

If a fetch request happened to be accepted on the same edge as
`csr_ifu_ic_en_pls`, `data_stall` was still 0 at that edge, so the wait
ended immediately. One cycle later `ic_en` switched to 1 while the uncached
BIU fetch was still in flight. The IFU data mux then selected ICU data
instead of the returning BIU beat, dropped the beat, and left `data_stall`
stuck at 1. The R register slice shifted the timing enough to make this
reproducible.

The fix has two parts:

```verilog
// Also wait if a request is pending (req_q) at the ic_en-change cycle:
// it may be accepted on the same edge, so data_stall alone misses it
// and ic_en would switch while the outstanding uncached fetch is still
// returning.
assign wait_bus_clr_end = ~(data_stall | req_q);

// Do not gate an already pending request with wait_bus_clr_in: it must
// complete so the bus drains; req itself is held off while waiting.
assign fcl_req = req_q & ~iq_full & ~hold_fcl_req;
```

`req` is still held off while `wait_bus_clr` is high, but a request already
settled in `req_q` is allowed to finish. `test39_ic_en` (545 ns) and
`test51_fetch_address_violation_icu` (735 ns) pass again.

## Verification

A standalone `c7bbiu` testbench drove the external AXI side and checked:

- LSU single read: `rready` is high, the internal valid is not asserted in
  the same cycle as the external beat, and it appears one cycle later with
  the registered data.
- IFU error beat: with `rvalid` low, a non-zero `rresp`/`rid` does not raise
  a fault; with a valid error beat, the fault is delayed one cycle, the data
  valid is suppressed, and the fault pulse is not held.
- ICU 4-beat burst: four consecutive external beats produce four internal
  beats at one per cycle, and `biu_icu_data_last` is aligned with the last
  registered beat.
- Busy/arbitration: an LSU request held while an ICU read is active is not
  acknowledged in the external last cycle or in the cycle where the
  registered last beat is delivered; it is accepted on the following cycle.

At the CPU level, the BIU/IFU changes are covered by `test39_ic_en` and
`test51_fetch_address_violation_icu`, plus the load/store/stall regressions
that exercise the LSU read path (`test1_ld.w`, `test24_beq_ld.w`,
`test25_lsu_stall`, `test32_ext_intr_during_ld`, `test110_stb_ld_fwd`, and
others). The `c7bifu` standalone tests (`test0_fcl`, `test1_ifu`, `test2_iq`,
`test3_ifu_dataflow`, `test4_dec`, `test5_ifu_flush_stall`) also pass.

## Timing impact

All builds below are `soc2_top` on EP4CE30F23C8, Quartus II 13.1, Slow
1200 mV 85 °C, 50 MHz `clk` (20 ns), `sys_clk = clk`.

| Build | R slice | EXU experiment | Worst setup slack | TNS | LEs |
|---|---|---|---|---|---|
| Baseline | no | none | −1.490 ns | −85.242 ns | 27,276 |
| Variant 3 | no | BRU/ALU bypass copies + `keep` | −0.737 ns | −1.512 ns | 27,223 |
| R slice + Variant 3 | yes | BRU/ALU bypass copies + `keep` | +0.895 ns | 0.000 ns | 27,222 |
| Final committed cpu7b RTL | yes | no bypass copies, no `keep` | **+0.441 ns** | **0.000 ns** | 27,203 |

The R slice did its job: the SRAM M9K -> AXI crossbar -> LSU -> EXU paths
are no longer in the failing set. The final committed cpu7b RTL closes 50 MHz
with **+0.441 ns** setup slack, **0.000 ns** TNS, 27,203 LEs (94 %), 22,164
combinational functions (77 %) and 13,790 registers.

The worst path is now internal TLB/LSU/EXU logic, 23 logic levels and
19.925 ns of data delay:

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

That path is the subject of the companion zero-latency post. The earlier
+0.895 ns result included experimental BRU/ALU bypass copies and
`(* keep *)`; the committed RTL keeps neither and still closes timing, with
0.441 ns of setup margin.

One caveat: an earlier scratch fit of the same RTL landed at −0.163 ns on a
TLB -> SC -> shared bypass -> BRU -> `lsu_vld_e` path. Fit-to-fit placement
variance is on the order of 0.6 ns, so the +0.441 ns result is specific to
this committed `soc2` fit; re-fitting or changing constraints should be
re-checked.

## Latency and throughput trade-offs

- Uncached LSU loads and IFU fetches see their data one cycle later than
  before. The pipeline already tolerates variable read latency through the
  BIU handshake, and the standalone EXU timing notes and load-stall timeline
  were updated to show data in cycle 6 instead of cycle 5.
- ICU linefills see each beat one cycle later, but still one beat per cycle:
  a 4-beat linefill is shifted by one cycle, not lengthened by four.
- Write traffic is unchanged: AW/W are already registered and B is still
  combinational, so store completion/fault timing is untouched.
- `rready`/`bready` remain tied to 1. There is no back-pressure from the
  BIU to the AXI slave; if a future slave needs R back-pressure or if B
  timing becomes critical, a B slice or ready/valid handshake must be added
  with the corresponding STB timing update.

The BIU change is small in code, but it moves a whole class of external
memory timing paths out of the CPU cycle. The lesson is that when the
critical path starts at an SRAM and an interconnect, the most effective fix
may be to put the register at the module boundary that already exists,
rather than continuing to rewrite logic downstream of it.
