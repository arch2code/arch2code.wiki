# Overview

The flow gives you evidence. Closure is still an argument you make against your verification plan. This
page lists the evidence a review can ask for, the order to read a failing run in, and what the flow does
not verify, so your plan can cover it some other way.

See [12 - UVM Verification](12-UVM-Verification) for the modes and
[14 - Writing UVM Tests](14-Writing-UVM-Tests) for the tests and knobs named here.

# Sign-off checklist

Every item applies per block, on the regression of record.

| Item | Evidence |
| --- | --- |
| Every output has an independent check, and it ran on both lanes | A scoreboard, a video contract or an assertion per output, written from the specification and the stimulus. The paired-mode compare does not count: it passes a defect the RTL and the model share. A `raw` output, which paired mode never compares, needs one of its own |
| Functional coverage closes against your plan | A `UVM_COV=1` regression merged with `make uvm_cov_merge`, once per vendor. Argue closure on the covergroups you add for the features the specification names. Use the generated bins and code coverage to find what the tests never reached |
| Every compared port compared something | A clean paired-mode run, since a comparator that paired nothing is an `A2C_NO_PAIRS` error. Quote the `A2C_DIGEST` item counts for the ports the plan cares about. List each `no_stimulus_expected` or `allow_no_pairs` waiver with its reason. In single mode nothing checks how much was compared, so the independent checks report their own counts |
| Real-time bounds are measured, stated and proven wired | A real-time test per stream whose timing is a contract, each bound set from the `A2C_RT` summary plus a margin stated in a comment, and `<block>_rt_fire_test` passing in `rtl_dut` and `both_dut`. No `A2C_MODEL_THROTTLE` in any paired-mode run, and no lane bound raised to hide a trailing model lane |
| Registers pass the register test in every mode | `<block>_reg_test` passing on the model, the RTL and both. A volatile register on the skip list is named with its reason. Register coverage shows every offset written and read |
| Seeds pass on both vendors and reproduce | Random and corner tests at fresh seeds on Xcelium and VCS, and the `seed_repro` group passing on each. A failing seed is recorded with its simulator and its `A2C_RERUN` line, since a seed reproduces on one simulator only |
| The self-checking tests pass | `<block>_fail_test` in every group, `<block>_model_mismatch_test` in `both_dut` and the rt-fire test. A failure in any of them means a check stopped reporting, and no other result counts until it is fixed |
| The flow version passed its own gate | The builder pin you sign off on passed the commit gate: `make unittest` with the licence-free SystemVerilog parse, and the full agent loopback on Xcelium. The reduced VCS loopback runs when a licence is free, before or after the commit, so check that it passed at your pin too. If your project adds an interface type or a foreign agent, give it loopback tests of its own |
| Each interface type has run against a design | The "Run against" column of the interface table in [14 - Writing UVM Tests](14-Writing-UVM-Tests#serving-dut-outputs). A loopback-only type has had no design behind it, so plan its bring-up as new work |
| Each known limit is covered elsewhere | For each item under [Not covered](#not-covered) that applies to the block, the check that covers it |

# When a run fails

A run fails through its exit code. The SystemC side counts every `UVM_ERROR` and `UVM_FATAL` and sets
the code. An X/Z checker and a model assertion fail the run the same way, without a UVM report. Work
from the first error, because later errors often follow from it.

![Reading a failing run, from top to bottom: read the exit summary line, check whether a run timeout or single-mode joint stall ended the run early, in paired mode find the first lane death or throttle, read the first data failure, then read the check_phase reports; each step lists the messages to look for and what they mean, and the last step is to repeat the run with its A2C_RERUN line and record waveforms](images/uvm-debug-flow.svg)

1. **Read the exit summary line.** `UVM reported n UVM_ERROR/UVM_FATAL` sends you to the UVM log.
   `UVM testbench did not finish: uvm_done never rose`, or on VCS
   `simulation ended by $finish before the end of test`, means a `UVM_FATAL` stopped the test. Find it
   first.
1. **Find what ended the run.** An `A2C_RUN_TIMEOUT`, or a single-mode `A2C_JOINT_STALL`, ends the run phase
   early and names the ports still waiting. Later reports that end with "which may account for this"
   follow from it.
1. **In paired mode, find the first lane death or throttle.** The first `A2C_SKEW`, `A2C_JOINT_STALL` or
   `A2C_MODEL_THROTTLE` is usually the root cause. It names the port, item, lane and bound, and says
   which lane is behind. Reports that end with "which may be related" point back to it.
1. **Read the first data failure.** The first `A2C_MODEL_CMP` prints both items, each lane's sample time
   and the fields that differ, so you can go straight to the waveform. An independent check that fails on
   both lanes with no `A2C_MODEL_CMP` is a defect the RTL and the model share.
1. **Read the `check_phase` reports.** Counts per output and lane, `A2C_REPLAY` per responder port,
   unpaired items, `A2C_NO_PAIRS`, missing video frames, the `A2C_RT` summaries, and the `A2C_CUT` and
   `A2C_DRAIN` warnings.

Raise a bound only when the message shows a slow but correct DUT or model, never to hide a missing
transaction.

## Common messages

The table covers the messages a first-time reader meets most. Section 9.17, "Messages", of the
[base specification](https://github.com/arch2code/arch2code/blob/feature/160-uvm-flow/specs/SIMULATOR_INTEGRATION.md)
is the full catalogue.

| ID | Meaning | What to do |
| --- | --- | --- |
| `A2C_TXN_COUNT` | An output had fewer or more transactions than declared, per lane in paired mode | Check the DUT and the counts. Raise the deadline only for a slow DUT |
| `A2C_HOLD`, `A2C_PROTO`, `A2C_STALL` | A source dropped or changed a pending request, a protocol rule broke, or a sink stalled a `backpressure: false` port | Fix the side that drives the signal, RTL or model |
| `A2C_VIDEO` | A frame broke its contract, beats fell outside any frame, or a frame never came out | Fix the DUT, or the contract where the specification says otherwise |
| `A2C_RT_GAP`, `A2C_RT_DEADLINE`, `A2C_RT_REFUSAL` | An output unit stalled, ended too late, or the DUT refused too much input | Find the stall or back-pressure. A deadline followed by an info that the unit ended is a slow design; without one, a hang |
| `A2C_CFG` | An impossible knob or width, an over-limit AXI item, a broken video rule, overlapping register map entries, or incomplete wiring | Correct what the message names. Drop a corner the stream cannot carry |
| `A2C_MODEL_CMP` | An RTL item and a model item differ, items were left unpaired, or a status lane reported nothing by a stable point | Debug the first mismatch at the printed times and decide which side is wrong |
| `A2C_NO_PAIRS` | A paired-mode comparator compared nothing | Send traffic through the port, or waive it and say why |
| `A2C_MODEL_THROTTLE` | A paired-mode master held the RTL's next item for the model lane | A model defect: shallower queuing than the RTL, or a wait on the clock. Raising the bound hides it |
| `A2C_SKEW` | A lane trailed too long, or stalled alone after the other died | A trailing model lane is a model defect. A trailing RTL lane points at the RTL or its input. "A memory access held for its credit" is a model defect no knob fixes |
| `A2C_REPLAY` | A lane owes transactions, holds an AXI pick, or held a memory access to the end | See rules 1 to 3 in [13 - UVM Paired Mode and the Model](13-UVM-Paired-Mode-And-The-Model#rules-for-the-systemc-model). After a drain cut with no pick named, raise `drain_catchup_cycles` |
| `A2C_JOINT_STALL` | No port handshook for `joint_stall_cycles` while a master held an item | Look for a deadlock or an event nothing produces |
| `A2C_RUN_TIMEOUT` | The run phase outlasted its budget | Read the waiting ports. For a longer test, raise the factor or fix the budget |
| `A2C_MIDSTREAM` | A paired-mode register write or volatile read while outputs were pending | Move the access after `wait_for_outputs()`, or skip the read's address |
| `A2C_FAIL_TEST`, `A2C_MISMATCH_TEST`, `A2C_RT_FIRE` | A self-checking test did not see exactly the errors it provoked | A check stopped reporting or was never wired. Fix it before trusting other results |
| `A2C_REG` | `write_reg()` or the register test read back the wrong value, or got a bad status | The named register decodes wrongly, or another register aliases it |
| `A2C_BFM_CONTRACT` | A SystemC BFM's contract broke, such as a model stalling a `backpressure: false` port | Fix the model, or in co-simulation the RTL's combinational ready or read data |
| `PH_TIMEOUT` | UVM's own `+UVM_TIMEOUT` fired, so `check_phase` did not run | Keep `+UVM_TIMEOUT` above the run timeout |

## Failures with no message ID

- **Wrong snapshot.** `--uvmDut <dut> does not match the snapshot` means the snapshot holds another DUT
  set. Rebuild, or fix the regression group.
- **"the test list is empty".** The model registers tests of its own. Move the test logic into the
  testbench.
- **Job timeout.** The launcher stopped the run, so no `check_phase` report exists and the JUnit entry
  reads `Test execution error`. The job limit is below the test's budget, the test does not extend the
  base test, or the first clock stopped. Set the job limit above the run timeout.
- **An X/Z line.** `A2C_XZ <time> <path>: <signal> is X or Z` from a checker in the HDL wrapper fails the
  run with no UVM report. Fix the RTL that drives the signal.
- **Model assertion.** A `Q_ASSERT` in the model fails the run as in any arch2code flow, and the log has
  no UVM report summary.

## Repeating a run and adding waveforms

Every run prints an `A2C_RERUN` line with the seed and the exact command at the start, and again beside
its first error. Pasting it repeats the run on the same snapshot with the same stimulus. To see more:

- rebuild with `WAVES=1`, then repeat the run. Xcelium writes `waves.shm` and VCS writes `waves.fsdb`, in
  the directory the run starts from. Add `WAVES_SCOPE=<scope>` to narrow what is recorded;
- add `+UVM_VERBOSITY=UVM_HIGH` to see each beat, or `+uvm_set_verbosity` to raise one component's IDs;
- raise `--verbosity` to follow the SystemC model.

Recording slows the run and its file grows with the run, so do not build a regression with `WAVES=1`.

# Limits

The base specification's section 10, "Limits and open items", keeps the full lists. This is a summary of
what to plan around.

## Not covered

The flow does not verify these. A plan that needs one covers it with a hand-written check, another flow
or another tool.

| Area | What is not verified | Cover it with |
| --- | --- | --- |
| Reset | A reset of the model during a test; a reset of one clock domain alone; asynchronous or short reset pulses; a reset inside a video run | Reset tests on the RTL in the `rtl_dut` group, between video runs |
| Coverage closure | Mapping to a plan; interface assertion coverage; error responses; register-mapped memories; `notify_ack`, `status`, `external_reg` and `raw` ports; the model's code | Project covergroups and a plan kept outside the flow |
| Reconfiguration under traffic | Registers that change while data flows, such as a status that software clears or a flow-control threshold | A single-mode scoreboard that samples the register state itself |
| Timing-dependent outputs | A block whose outputs depend on when its inputs arrive | An independent check on the RTL |
| Order across ports | The relative order of transactions on two ports, such as an interrupt against the data that caused it | A project scoreboard on both ports |
| `raw` outputs in paired mode | Monitored on both lanes, never compared | A scoreboard or video contract on each lane |
| Data-dependent counts in single mode | An output whose count depends on the data; how much a single-mode run compared | Counts computed from the stimulus; checks that report their own counts |
| Request-response timing | Real-time rules and latency bounds on `pop_ack`, `req_ack`, AXI and `memory` | A project check |
| Composed roots | The model's internal connections; connections inside a nested child | Checks in the child's own bench |
| Gate level and power | SDF, timing checks, netlists, UPF and CPF | Another flow |
| Clocks | Clock-domain crossings at other phases, jitter, clock changes during a run | A CDC tool |

## Framework limits

These are known limits of what a bench can do.

- **Front-door registers on `apb` only.** No backdoor access and no HDL paths, so the built-in sequences
  that need them are unavailable. A register or memory row wider than 64 bits stops `make db`.
- **One a2c env per simulation.** The watchdogs, the drain and the run timeout are shared statics, so a
  composed root reuses its children's packages, not their envs.
- **One regression file per simulator.** Nothing checks that the Xcelium and VCS files agree.
- **The video corner list is fixed.** Another shape goes through `edit_plan()`. A video test drives one
  video input; a second is driven by the test's own sequences, outside the plan and the contract. Each
  planned pixel takes 4096 bits by default, so a large frame's plan uses far more memory than its pixels.
- **No automatic real-time wiring.** Until a project wires a checker, `<block>_rt_fire_test` fails.
- **Accellera UVM 1.2 only.** The library compiles and elaborates against an IEEE 1800.2-2020 kit, but
  nothing has run on one, and IEEE 1800.2-2017 kits reject it.
- **Active-low resets only.** A block whose RTL takes an active-high reset inverts it inside its own RTL
  top.
- **Clocks above 200 ps.** Drivers change pins 100 ps after the rising edge, so `make db` rejects a faster
  clock on a `hasUvm` block.
- **AXI.** The slaves do not interleave R beats of different bursts, and the burst limit counts bytes.
- **A model left waiting.** A UVM failure that leaves the model's end-of-test vote waiting hangs the run.
  Pass `--scTimeLimit` on runs with a model.
- **Models that register tests** cannot run as a model DUT under UVM.
- **RTL-only blocks.** A `hasMdl: false` block's C++ does not compile in a VCS or Xcelium build.
- **Verilator** cannot host the UVM testbench. The flow needs Xcelium or VCS.

## Paths no base run has exercised

Treat these as new, and budget bring-up time for agent or BFM defects as well as design ones:

- the status comparator policies, and `status` and `external_reg` ports, run only in the loopback;
- `req_ack`, `pop_ack` and AXI agents have run only against the loopback and scratch model-DUT benches;
- no base bench draws a random ready level on a DUT output;
- no base example has a `backpressure: false` input, so no base run raises `A2C_BFM_CONTRACT`;
- the register model's multi-word path is generated by unit tests but never simulated;
- a second `hasUvm` block in one project is checked on VCS by unit tests only;
- no base example resets RTL behind request-response or AXI ports.

## Still to come

The base specification names these as not yet built:

- for real-time checks, a generated gap-only checker per output that needs no wiring, unit markers
  declared in YAML, and a request-to-response latency bound for `pop_ack`, `req_ack`, AXI and `memory`;
- running on an IEEE 1800.2 library, not only compiling against one.
