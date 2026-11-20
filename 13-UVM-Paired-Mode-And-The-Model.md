# Overview

Paired mode, `--uvmDut both`, builds one snapshot that holds the RTL and the SystemC model. The RTL is the
DUT under test. The model runs beside it on the same stimulus and is the reference its outputs are
compared with, port by port, in order. You write no reference model to get this comparison, and the
tests, sequences and register model are the ones you already run in single mode.

Paired mode passes no transaction through DPI. Both DUTs see the same values on the same clocks, and each
lane completes on its own handshake. That suits a block whose outputs depend on the order of its inputs
and its registers. A block whose outputs depend on *when* its inputs arrive cannot be compared in paired mode.

This page explains how the two lanes stay in step, what a paired-mode pass proves, why you still need an
independent check, and the rules your SystemC model must follow. See
[12 - UVM Verification](12-UVM-Verification) for the modes and the bench.

# How the two lanes stay in step

Each port has two pin sets, called lanes. The DUT lane reaches the RTL. The model lane, `<port>_model`,
reaches the model through the testbench module's pins and the SystemC BFMs. One agent per port drives
and monitors both lanes, so `<port>_agent.sqr`, `<port>_agent.mon.ap` and `<port>_counter` keep their
single-mode names.

![Three paired-mode mechanisms: for a DUT input, a2c_lane_driver drives the RTL lane and the model lane from one drive point and its watchdog moves on only when both finish; for a DUT output the testbench answers, the agent draws the answer on the RTL lane, records it in the replay log, and the model lane gets the same answer; for a memory port, the agent applies the RTL access and raises the credit, and the model BFM holds the model's access until the credit allows it, so the access reads the RTL's word](images/uvm-paired-lanes.svg)

- **A DUT input.** Every base driver except `raw` and `status` is built on one class, `a2c_lane_driver`,
  which owns both lanes, the drive point, the replay log and the lane watchdog. A master puts the same
  item on both lanes and moves on only when both have finished it. The watchdog bounds how far the lanes
  drift apart.
- **A DUT output the testbench answers.** The RTL lane gets the answer first. The agent draws the delay,
  applies the memory write or picks the AXI order on the RTL lane, records the answer, and replays it to
  the model lane in the same order. Independent answers would give false mismatches.
- **A memory port the DUT drives.** A memory port has no handshake to hold, so the model's BFM waits
  before the pins. The agent drives a credit equal to the number of accesses the RTL lane has made, and
  the model's access n waits until the credit exceeds n. The access then returns the RTL's word.

Decisions are shared and timing is not. The model lane trails or waits, and the watchdog reports it when
it trails too far or holds the RTL up:

| Rule | Fires when | Report |
| --- | --- | --- |
| Lane skew | One lane finished the item and the other has not, `lane_skew_cycles` [200000] later. The trailing lane dies | `A2C_SKEW` |
| Lone lane | The lane left after a death makes no progress for `lone_lane_cycles` [200000] | `A2C_SKEW` |
| Joint stall | No port anywhere handshakes for `joint_stall_cycles` [200000] while a master holds an item. Applies in single mode too | `A2C_JOINT_STALL` |
| Model throttle | The RTL lane is ready and the model lane is not, for `model_throttle_cycles` [1]. No lane dies | `A2C_MODEL_THROTTLE` |

The model is untimed, so a conforming model never holds the RTL back: the BFMs answer a zero-time model
on the clock a zero-wait RTL would. Leave `model_throttle_cycles` at 1. Without the throttle rule, paired
mode would slow the RTL's input to the model's pace with no message and leave back-to-back input untested.

# What a paired-mode pass proves

Paired mode compares payloads, per port, in order. It does not compare when things happen.

| Mechanism | What a pass proves |
| --- | --- |
| Per-port compare | Item n on the RTL lane equals item n on the model lane, in order, at every port where the type compares something. On AXI the order is per ID |
| One drive point for both lanes | Both DUTs received the same items |
| Model throttle rule | The model lane never held the RTL's input back, so the RTL took its stimulus at the pace the sequence set |
| No-pairs check | Every comparator paired at least one item, or an `A2C_NO_PAIRS` error names the port that went unchecked. A test that sends nothing on purpose waives it |
| Responder replay | The model received the RTL's delays, AXI reorder picks and memory contents, never choices of its own |
| Memory rendezvous | Each model memory access came after the RTL's matching access and read the RTL's word |
| Register reads | Every register-bus read is compared. A skip list exempts the data of reads that can never match |
| Status levels | At each stable point, the latest RTL value equals the latest model value, or lies in bounds, under the port's policy |

Paired mode does **not** compare:

- handshake timing, wait states, latency or throughput;
- order across ports;
- `raw` outputs, which raise one `A2C_UNCOMPARED` warning each;
- intermediate status values;
- the model's own order of memory accesses across ports, which a single-mode model run covers;
- a block whose outputs depend on when its inputs arrive.

Each agent package header, `interfaces/<type>/<type>_uvm_pkg.sv`, states exactly what its comparator
covers. The table under "Paired mode: the model against the RTL" in the
[base specification](https://github.com/arch2code/arch2code/blob/feature/160-uvm-flow/specs/SIMULATOR_INTEGRATION.md)
gathers them.

# The independent-check rule

Paired mode and tandem compare the RTL with the model, so both pass a defect the two share. Every output
therefore needs at least one check that is written from the specification and the stimulus and never
reads the model.

![Two panels: the paired-mode compare uses the model as reference, so a defect both lanes share passes; the independent check computes the expected output from the stimulus and the specification, so the shared defect fails on both lanes](images/uvm-independent-check.svg)

Plan the check per output port, before the RTL exists. It is one of:

- a scoreboard that computes the expected value from the stimulus and the register mirror;
- a contract-style check you write, which compares each output unit, such as a packet, with what the
  specification says it must be;
- an assertion, such as an SVA property on the port.

The check runs in every mode. In paired mode, connect a second instance to `<port>_agent.model_mon.ap` so a
model defect fails on the model lane in its own right, not only as a mismatch. Nothing in the flow warns
about an output with no such check; whether the checks are complete is your plan's call.

Two kinds of defect are easy to share between an RTL and a model written from the same understanding,
and are worth a directed test each:

- **An accumulator that wraps before it saturates.** Size an accumulator for the largest sum of its terms,
  plus the carry bits, and point a directed test at the extreme of each term.
- **Per-unit state that resets only when a unit ends normally.** State such as a phase that toggles on each
  beat or line carries over into the next packet when one is cut short. Nothing in the flow cuts a unit
  short for you. Write a directed test that ends a unit early, once after an odd and once after an even
  number of beats, and checks the unit that follows.

# Agents arch2code does not ship

A vendor VIP's monitors can watch the two lanes unchanged, but its driver holds one pin set and cannot
keep two DUTs on one stimulus. In paired mode such a port needs a hand-written driver, most easily built on
`a2c_lane_driver`, and joins the comparison through `a2c_paired_port`, which raises
`A2C_PAIRED_CONTRACT` for each rule the agent breaks. Outside paired mode any UVM agent works. The section
"An agent a2c does not provide" in the base specification gives the contract.

# Rules for the SystemC model

Paired mode compares the RTL against the model, so the model must be able to follow the RTL. Each rule below
states what you see when it is broken and what to do. Most of them are also good model practice outside
UVM.

| Rule | Broken, it shows as | What to do |
| --- | --- | --- |
| 1. Queuing, outstanding depth and arbitration match the RTL | `A2C_REPLAY` naming a held AXI pick, `A2C_SKEW` with the model lane trailing, or `A2C_MODEL_THROTTLE` on the first clock | Issue each request ahead of its response, from a thread other than the one that takes responses, with a `synchLock` where those threads contend. Setting `reorder` to 0 on the port hides the defect and ends that port's reorder coverage |
| 2. The RTL makes every responder decision; the model replays | `A2C_REPLAY` next to `A2C_TXN_COUNT` and `A2C_MODEL_CMP` when the model makes more or fewer transactions than the RTL | Read all three reports and decide which side is wrong |
| 3. A memory access happens at the RTL's point in the input | `A2C_SKEW` or `A2C_JOINT_STALL` naming "a memory access held for its credit" | Buffer and queue input as the RTL does, for example through a thread of its own or a FIFO as deep as the RTL's. No knob fixes it |
| 4. Configuration writes and volatile reads only while quiescent | `A2C_MIDSTREAM` | Program registers before the stream starts or after `wait_for_outputs()`. Skip reads that never match with `skip_reg()`, `skip_mem()` or `skip_address()` under `if (dual_dut)` |
| 5. Status levels settle by a stable point | `A2C_MODEL_CMP` on a status port | Clear `auto_stable` and call `stable_point()` from your own event, or choose the `bounds` or `off` policy |
| 6. The model honours its interface contracts | `A2C_BFM_CONTRACT`, for example a model that stalls a `backpressure: false` producer or a memory model whose `request()` consumes time | Fix the model |
| 7. The model does not own tests or the end of the test | "the test list is empty" | Move the test logic into the testbench |
| 8. Outputs depend on the order of inputs, not their timing | Mismatches that move with input timing | Verify the block in the `rtl` group against your independent check |
| 9. The model is transactional and matches the RTL's FIFO depths | `A2C_MODEL_THROTTLE` for a model that waits on the clock between port calls; overruns that drop different beats | Never wait on the clock between port calls. Use `registeredFifo` where the RTL FIFO has a registered full flag |

Some notes on these rules:

- **Rule 1 is not a flow limit.** The model lane never chooses; it replays the RTL's decisions in the
  RTL's order. A model that keeps fewer requests outstanding than the RTL cannot follow an AXI slave that
  answers a later burst first, and the flow never relaxes replay to hide that.
- **A `synchLock` guards but does not replay in paired mode.** In the Pro tandem mode, two copies of the
  model run side by side, and a `synchLock` records each `lock()` and `arb()` decision of the first copy
  so the second copy replays them. Paired mode runs one copy of the model, so there is nothing to replay to:
  `lock()` is a plain mutex and `arb(v)` returns `v`. The RTL never records into a `synchLock` either, so
  no flow steers the model's internal arbitration from the RTL. Paired mode shares only the testbench's
  answers at the ports, and paces memory accesses with the credit. Keep the locks for the ordering they
  protect, and make the model reach the RTL arbiter's choice by itself. A difference is a model defect
  that paired mode reports, never one that replay hides.
- **Rule 3 describes a real ordering difference.** A write to that memory between the two points reaches
  one design and not the other. A memory access inside a register callback couples the register bus the
  same way; the generated register handler runs in its own thread.
- **Rule 4 exists because the RTL pipelines a transfer and the model does not.** A register write during
  traffic can take effect at different points in the two streams. Plan mid-stream reconfiguration tests
  for the `rtl` group only. `+a2c_predict_midstream=1` turns such accesses into log lines while you
  debug; no regression should set it.
- **Rule 9 follows from the BFMs holding no beat of their own.** A model accepts exactly the beats its
  own queues hold, so a paired-mode depth test such as an overrun compares like for like. An `sc_fifo` frees a
  slot at once, so a model built on it takes input a clock before the RTL could.

In co-simulation the RTL has a precondition too: an HDL ready, ack or read data on a BFM port must not
depend combinationally on a pin another BFM drives. RTL that breaks it fails the run with
`HDL lowered ready after the sample point where the model's call completed` or
`HDL changed read data after the sample point where the model received it`, naming the candidate ports.
On the UVM model lane the agents face the BFMs instead and answer each BFM from its own pins only.

Under UVM the SystemC watchdog's stall check is off, because a model can idle while UVM waits. A model
that reports progress only through watchdog tickles must report its own stall with `errorCode::fail`, or
expose progress on a port.
