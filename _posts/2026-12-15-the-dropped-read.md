---
layout: post
title: "The Dropped Read: How a Store Buffer Exposed an AXI Handshake Bug"
date: 2026-12-15 18:30:00 +0800
categories: [hardware, fpga, axi, debugging]
tags: [store-buffer, axi, sdram, loongarch, handshake, soc2, cpu7b]
---

# The Dropped Read: How a Store Buffer Exposed an AXI Handshake Bug

I enabled the new store buffer (`STB_BUFFER=1`) in my LoongArch CPU and Linux stopped booting. It printed a few characters after entering paging mode (`crmd=0x10`) and then hung. The bootloader, running with paging off (`crmd=0x8`), worked perfectly.

The obvious suspect was the store buffer itself — it was the new code, and it was enabled by the flag I had just flipped. **It turned out to be innocent.** The store buffer had merely made the CPU fast enough to exercise something the rest of the system had never done before: presenting a read and a write to the SDRAM bridge in the same clock cycle.

The culprit was a single `if / else if` in the SDRAM AXI bridge that asserted both `AWREADY` and `ARREADY` at once, but only had one FSM to serve them.

## Background: What the Store Buffer Changed

The store buffer (STB) is an in-order queue (`STB_DEPTH = 4`) between the LSU and the BIU write port:

- **MAT = CC** stores (cached memory) are pushed into the STB and retire in LS2. The core moves on immediately.
- **MAT = SUC / IOCSR** stores are strongly ordered: they stay in LS2 until their own B response returns.
- Entries drain to the BIU write port **one at a time**, and are freed on their B response, not on the AW/W handshake.
- Loads check the STB for forwarding; strongly-ordered loads wait until the STB is empty.
- `IBAR` / `DBAR` complete only when the STB is empty.

Before the STB (`STB_BUFFER=0`), every store was strongly ordered. The LSU stalled in LS2 until the write had been acknowledged all the way through AXI, so the CPU essentially never had a write and a read in flight at the same time.

With `STB_BUFFER=1`, it does. A buffered store drains over the write channel while the IFU keeps fetching instructions (I-cache fills) and the LSU keeps issuing loads over the read channel. The BIU has separate read and write arbiters, and AXI has independent `AW` and `AR` channels — so from the bridge's point of view, **`AWVALID` and `ARVALID` can now arrive in the same cycle.**

## The Symptom

The system setup:

- Custom LoongArch32r CPU (CPU7B) on a SoC2 FPGA system, 75 MHz system clock.
- Kernel linked at `0xa2000000`, reached through `DMW0 = 0xa0000011` (window `0xa000_0000`, **MAT=CC**).
- Physical address `0xa200_0000 - 0xa000_0000 = 0x0200_0000`, i.e. **SDRAM**.
- DMW1 maps `0x8000_0000` with **MAT=SUC** for devices.

So with paging on, the kernel executes from SDRAM and its data (including stack spills and the like) also goes to SDRAM through the MAT=CC window — and its stores are now buffered.

Observed behaviour:

| Configuration | Result |
|---|---|
| `STB_BUFFER=0`, any mode | Boots |
| Bootloader, DA mode (`crmd=0x8`), `STB_BUFFER=1` | Runs fine, UART works |
| Kernel, PG mode (`crmd=0x10`), `STB_BUFFER=1` | Prints a few characters, then freezes |

The bootloader runs from on-chip SRAM with strongly-ordered stores; it never generates concurrent SDRAM read/write traffic. The kernel does — and stops as soon as it does.

A first full-core simulation reproducing the kernel's early sequence (PG on, DMW0 CC code/data, DMW1 SUC device, A/B/C stores + `dbar` + status load, stack spills, forwarding) ran on the CPU7B SRAM test top and **passed**. That told us the LSU and STB were behaving as designed, and pointed the finger down the memory path — at the SDRAM bridge.

## The Bug: Two READYs, One FSM

`rtl/sdram_bridge.v` in the `sdram` submodule contains `axi_burst_master_to_avalon16`, a 64-bit AXI4 slave bridged to a 16-bit Avalon master. It is used for both SDRAM banks (`0x0200_0000` and friends). Each AXI transaction is split into/assembled from four 16-bit Avalon sub-accesses.

It has **one** FSM with states `IDLE`, `WRITE_RECV`, `WRITE_FLUSH`, `WRITE_RESP`, `READ_ADDR`, `READ_AVALON`, `READ_COMBINE`, `READ_DATA`. The original `IDLE` state looked like this (abridged):

```verilog
IDLE: begin
    s_awready <= 1'b1;
    s_arready <= 1'b1;
    s_wready  <= 1'b0;
    ...
    if (write_response_pending) begin
        state <= WRITE_RESP;
    end
    // Write request
    else if (s_awvalid && s_awready) begin
        ...
        s_awready <= 1'b0;
        s_arready <= 1'b0;
        state <= WRITE_RECV;
    end
    // Read request
    else if (s_arvalid && s_arready) begin
        ...
        s_arready <= 1'b0;
        s_awready <= 1'b0;
        state <= READ_ADDR;
    end
end
```

Two problems, one fatal:

1. **Both READY outputs are high at the same time in `IDLE`.** AXI defines a transfer as `VALID && READY` at a clock edge. If the master presents `AWVALID` and `ARVALID` together, the bridge tells the master **both** transactions were accepted.
2. **The code only takes one branch.** The `else if` gives writes priority; the read branch is simply not evaluated.

So when `AWVALID` and `ARVALID` are both high in the same `IDLE` cycle:

| Cycle | State | AWVALID | ARVALID | AWREADY | ARREADY | What happens |
|---|---|---|---|---|---|---|
| N | `IDLE` | 1 | 1 | 1 | 1 | Both handshakes complete; FSM takes the write branch only |
| N+1 | `WRITE_RECV` | 0 | 0 | 0 | 0 | Master saw ARREADY=1 and dropped ARVALID. The read address was never captured |

The read is now in a black hole. The master (via the crossbar, the CPU BIU) believes the read was accepted and waits for its `R` beat. The bridge never recorded the read, so it will never return an `R` beat. There is no error, no timeout on the read side that recovers it — just silence.

In CPU7B, the BIU read arbiter holds its request state (`busy_q`) until it sees `RLAST`. Since IFU, ICU and LSU reads all funnel through that one read arbiter, **a single dropped read blocks every subsequent read in the core**: no instruction fetches, no load completions. The kernel freezes mid-`printk()`.

### Why This Was Hidden Before

The bug had been sitting in the bridge the whole time. Nothing had ever presented `AWVALID` and `ARVALID` together until the STB existed:

- **Without STB (`STB_BUFFER=0`)**: stores are strongly ordered and held in LS2 until the write has fully completed, so the core basically never has a read outstanding alongside a write.
- **Bootloader (DA mode)**: runs from on-chip SRAM and uses strongly-ordered stores; SDRAM read and write traffic never overlap.
- **Linux kernel (PG mode, MAT=CC)**: buffered stores drain through the STB while the IFU fetches and the LSU loads from the same SDRAM. The first time a buffered write and a read hit the bridge in the same `IDLE` cycle, the read vanished.

The store buffer did not introduce the bug. It removed the accidental mutual exclusion that had been masking it.

## The Fix

Make `READY` assert **only for the transaction the FSM will actually accept**. Since the FSM gives writes priority, writes get `AWREADY`; reads get `ARREADY` only when no write is being offered and no write response is pending:

```verilog
// AXI READY may not be asserted for a transaction the FSM will not take.
// In IDLE the FSM accepts a write first, so ARREADY is held low while
// AWVALID is high; otherwise a simultaneous AW/AR would complete the AR
// handshake and the read would be dropped (the BIU then waits forever for
// R).  A read is also held while a write response is pending.
assign s_awready = reset_n & (state == IDLE) & ~write_response_pending;
assign s_arready = reset_n & (state == IDLE) & ~write_response_pending & ~s_awvalid;
```

Concretely, the change was:

- `s_awready` and `s_arready` changed from `output reg` to combinational `output`.
- **All** procedural assignments to them were removed — in the reset branch, in `IDLE`, in both accept branches, and in every subsequent state (`WRITE_RECV`, `WRITE_FLUSH`, `WRITE_RESP`, `READ_ADDR`, `READ_AVALON`, `READ_COMBINE`, `READ_DATA`).

Now, with `AWVALID` and `ARVALID` both high in `IDLE`:

- `AWREADY = 1`, `ARREADY = 0`.
- The write handshake completes and the FSM goes to `WRITE_RECV`.
- The master is required to keep `ARVALID` high until it sees `ARREADY`.
- When the write finishes (`WRITE_FLUSH` → `WRITE_RESP` → B accepted → `IDLE`) and `AWVALID` is low, `ARREADY` asserts and the waiting read is accepted and served normally.

A combinational `READY` that depends on `VALID` is legal in AXI: only `VALID` is forbidden from waiting on `READY` (that would deadlock). Here `AWVALID → ARREADY` is a short combinational path inside one clock domain with the crossbar, and it mirrors the priority the FSM already had.

## Verification

### Bridge unit test: `soc2_test11_sdram_bridge`

A self-checking testbench drives the bridge with a trivial Avalon slave model (read data valid one cycle after each read), in two phases:

1. **Phase 1 — read alone**: expects 4 Avalon sub-reads, 1 `R` beat, `RLAST`, and data `0xBEEF...`.
2. **Phase 2 — `AWVALID` and `ARVALID` asserted together on the first `IDLE` cycle**: expects the write to complete (4 Avalon sub-writes, 1 `B`) **and** the read to complete (4 Avalon sub-reads, 1 `R` beat with the same data).

On the fixed bridge:

```
PHASE1: avalon reads=4, R beats=1, rlast=1, rdata=0xbeefbeefbeefbeef
PHASE2: Avalon writes=4, B beats=1, Avalon reads=4, R beats=1, rlast=1, rdata=0xbeefbeefbeefbeef
PASS!
```

On the original bridge, the same test fails exactly where it should:

```
PHASE2: Avalon writes=4, B beats=1, Avalon reads=0, R beats=0
ERROR: the read was dropped
ERROR: the read did not complete
FAIL! 2 error(s)
```

The test lives at `simulation/soc2_test11_sdram_bridge/` with the bench at `tb/soc2_test11_sdram_bridge_top_tb.v`, and is listed in the SoC2 README's Simulation Tests table.

### Full-core test: `test111_pg_stb_kseq`

To confirm the store buffer itself was sound, I added a whole-core CPU7B test that walks through the kernel's early-boot sequence: PG enable, DMW0 MAT=CC code/data, DMW1 MAT=SUC device window, device stores + `dbar` + status load, 64 CC stores/loads with stack spills, forwarding from a word store, word+byte stores into the same word, a younger partial store that does not cover the loaded byte, interleaved CC/SUC traffic, and final visibility. Result: `PASS!` (`r5 = 0x5a`). The existing `test109_stb_write_error` and `test110_stb_ld_fwd` also pass.

### On hardware

With the fixed bridge and `STB_BUFFER=1`, Linux boots past the old freeze point and reaches the shell.

## Two Small Post-Fix Observations

**Why the log printed `A` but not `ABCLZ`.** After the fix, the debug stores I had left in `start_kernel()` (`*0x80020000 = 'A'`, `'B'`, `'C'`, `'L'`, `'Z'` separated by `dbar 0`) produced only `A`. That was not a failure: `dbar` waits for the STB to drain, which means the stores got their AXI B responses — it does **not** wait for the UART to finish shifting bytes. The SoC2 UART has no TX FIFO, and one byte at 115200 baud takes ~87 µs, while all five raw stores land within a few hundred nanoseconds. `A` went out while the transmitter was idle; the rest arrived while it was busy and were dropped. The `printk()` path polls `UART_STATUS` before each byte, so real output was never affected. The kernel continuing past those stores to print `crmd=0x10` and `smp_setup_processor_id()` was itself the proof that reads were completing again.

**Device registers must stay strongly ordered.** The STB decides ordering from the access's MAT: a store to a device through the cached DMW0 window (MAT=CC) is buffered and can be reordered relative to a following load, which is invalid for a stateful device like the UART. Devices (UART at `0x20000`, VGA RAM at `0x10000`) must be accessed through the SUC window (`0x8002_0000` / `0x8001_0000`). The kernel's UART driver and `printk` already did this; a couple of leftover bring-up debug lines using the `0xa002_0000` alias had to be removed.

## Lessons Learned

1. **A READY is a promise.** Asserting `READY` completes the handshake whether or not you latch the payload. If your hardware can serve one channel at a time, only one `READY` may be high at a time — the arbitration in your `if / else if` has to be visible on the interface. "Accept and drop" is worse than backpressure: backpressure only costs latency; a silent drop hangs the bus.
2. **Registered READYs make it easy to lie.** With `s_awready <= 1'b1; s_arready <= 1'b1;` as separate statements, the two signals look independent. Writing them as combinational expressions of the state and of the deciding conditions makes the exclusion explicit and hard to reintroduce.
3. **A new feature often exposes an old bug elsewhere.** When the store buffer was blamed, the STB passed every isolated and full-core test. The failure came from a capability the STB unlocked (concurrent reads and writes), not from the STB's own logic. When a new component "causes" a regression, check which assumption about the rest of the system it invalidates.
4. **Test the concurrent case, not just the sequential one.** The bridge worked for reads alone and writes alone. The bug only appeared when both were valid in the same cycle — a case no existing test created because no existing master could create it.
5. **A hang tells you *where*, not *why*.** The `dbar`-separated device stores plus the status load were a good breadcrumb: once the log showed the core stopped issuing or completing reads, the search narrowed to the read path rather than the new write path.

## Technical Details

**Files modified:**
- `rtl/sdram/rtl/sdram_bridge.v` (`sdram` submodule, commit `db76132`): combinational `s_awready` / `s_arready` in `axi_burst_master_to_avalon16`; all procedural assignments removed; ports changed from `output reg` to `output`.
- SoC2 parent (commit `93234cd`): updates the `sdram` and `cpu7b` submodule pointers and adds `soc2_test11_sdram_bridge`.

**Related CPU7B commits:**
- `f4c704c` — store buffer (STB), STBERR/STBEVA CSRs, STB error interrupt, and tests `test109_stb_write_error`, `test110_stb_ld_fwd`, `test111_pg_stb_kseq`.

**Key parameters:**
- Kernel link address `0xa2000000` → physical `0x0200_0000` (SDRAM), `DMW0 = 0xa0000011` (MAT=CC), `DMW1 = 0x80000001` (MAT=SUC).
- `STB_DEPTH = 4`, `STB_BUFFER = 1`.
- AXI 64-bit slave, Avalon 16-bit master, 4 sub-accesses per AXI beat.

---

*This post describes a debugging session on a custom LoongArch CPU (CPU7B) and SoC (SoC2) implemented in Verilog on a Cyclone IV FPGA. The same reasoning applies to any bridge that serves multiple handshaking channels from a single FSM: make READY tell the truth.*
