# Overview

Arch2code generates a UVM testbench for any block whose YAML sets `hasUvm: true`. The same testbench
runs against the block's SystemC model, its RTL, or both at once, under Xcelium or VCS. With both, the
RTL is the DUT under test and the model runs beside it as its reference, compared port by port.

The generator writes everything that follows from the YAML: the testbench module, one agent per DUT
port, the environment, a register model, a base test and three self-checking tests. It cannot know what
the block should compute, so the stimulus, the output checks, the coverage tied to your plan and the
tests stay yours.

This page covers what the flow is, which blocks qualify, the three DUT modes, and what is generated
compared with what you write. [13 - UVM Paired Mode and the Model](13-UVM-Paired-Mode-And-The-Model) explains
the model-against-RTL comparison, [14 - Writing UVM Tests](14-Writing-UVM-Tests) covers the test code,
and [15 - UVM Sign-off, Debugging and Limits](15-UVM-Sign-Off-Debugging-And-Limits) covers closure and
failing runs.

UVM terms follow IEEE 1800.2-2020. The flow runs the vendor-bundled Accellera UVM 1.2 library; see
[Departures from common UVM practice](#departures-from-common-uvm-practice) for what that means.

![The flow from block YAML to a verdict: describe the block, make db checks it, make gen writes the generated spans, uvm_snapshots builds the model, rtl and both snapshots, dutRun.py runs a test and the UVM error count sets the exit code](images/uvm-flow.svg)

# Which blocks qualify

`make db` accepts a `hasUvm` block only when all of these hold, and names the cause when one does not:

- The block has `hasVl: true`, because the testbench drives its HDL wrapper.
- The block declares `ports:`.
- Every boundary port's interface type has a UVM agent. All 13 base interface types have one, and so does
  the Arch2Code Pro `lmmi` type. A project-defined type needs an agent of its own first, flagged with
  `uvmAgent: true` in its interface definition.
- The block has no output clock or reset. The testbench drives every clock and reset.
- Every input clock's period is above 200 ps. Drivers change pins 100 ps after the rising edge and
  monitors sample at the falling edge.
- A parameterized block has a standalone variant. Each standalone variant gets its own testbench top.
- No register or memory row is wider than 64 bits. The decoder's row stride does not count.
- The register bus is `apb`, the only type that ships a register adapter.
- A top that owns no registers itself but reaches them through a router or a passthrough names its
  register bus port, through `registerPorts:` or exactly one boundary port that a `connectionMaps` row maps
  onto the router.
- No port, clock, reset or register name collides with a name the testbench module or the UVM register
  classes use.

A block with `hasMdl: false` gets the RTL DUT only. Its C++ currently fails to compile under VCS and
Xcelium (see [Limits](15-UVM-Sign-Off-Debugging-And-Limits#limits)).

# The bench

![Bench architecture: sc_main holds the clocks and resets, the SystemC model behind generated BFMs and the verdict; the generated UVM testbench module holds your tests extending the generated base test, your tb_env extending the generated env with one agent per port, counters, digests and the register model, and the RTL in its generated HDL wrapper with an X and Z checker on every port](images/uvm-bench-architecture.svg)

The SystemC simulation stays the root. `sc_main` instantiates the UVM testbench module the way it
instantiates any HDL top, so the arch2code run options, exit summary and regression launcher work as
they do for every other arch2code testbench. This choice has three consequences for a plan:

- SystemC generates every clock at a fixed period from time 0 and drives every reset. A test asks for a
  reset with `reset_dut()` and never drives the reset pin itself.
- The same testbench module can hold the SystemC model as its DUT. Generated BFMs connect the model to the
  testbench pins.
- The testbench pins are two-state. The X and Z checks sit in the HDL wrapper on the four-state RTL side
  and fail the run outside the UVM report summary.

At the end of the run the testbench module writes the `UVM_ERROR` plus `UVM_FATAL` count to the
`uvm_errors` pin and raises `uvm_done`. The SystemC side reads both and sets the exit code. It also
fails the run on a model assertion, a broken BFM contract, or a snapshot that holds a different DUT from
the one the run names.

# The three DUT modes

The model, the RTL and both are three snapshots, because the DUT changes what the testbench module
elaborates. Tests and sequences do not change between them.

![The three DUT modes side by side: model as DUT through generated BFMs, RTL as DUT in its HDL wrapper, and paired mode where one a2c_lane_driver drives the RTL lane and the model lane and model_cmp pairs item n of one lane with item n of the other; each panel lists what the mode checks and does not check](images/uvm-dut-modes.svg)

| Mode | Use it to | Cost |
| --- | --- | --- |
| Model as DUT, `--uvmDut model` | Bring up sequences, output checks and tests before the RTL exists, and check the model against your independent check | Needs a model. Cheapest to run |
| RTL as DUT, `--uvmDut rtl` | Verify the RTL against your independent check under random back-pressure, delays, reordering, error responses, framing corners and resets mid-test. Catch X and Z, and judge throughput and latency | Your checks must predict every output, or the test must compute each output's count |
| Paired mode, `--uvmDut both` | Check at every port that the RTL matches the model, with no hand-written reference model. Find model defects as well as RTL defects. Take a data-dependent output count from the model lane | The model must queue, keep requests outstanding and arbitrate as the RTL does. Register writes and volatile reads only while the datapath is quiescent. No reset during the test. Two DUTs per run |

Single mode is the arch2code name for a run with one DUT, `model` or `rtl`. Paired mode is the run with both.

## Where each mode sits in the plan

![Four plan stages: model ready runs the model group, the first RTL drop adds the rtl group, both stable adds the both group, and sign-off keeps all three groups on Xcelium and VCS](images/uvm-plan-stages.svg)

1. **Model ready.** Write the sequences, the independent output checks and the test list against the model.
   Fix model protocol and contract breaks here, where runs are cheapest. The tests run unchanged in the
   later stages.
1. **First RTL drop.** Run the same tests on the RTL. Add random back-pressure, delays, error responses,
   the framing corners, reset tests, the real-time bounds and the coverage that closes the plan. The X and
   Z checks run from the first drop.
1. **RTL and model both stable.** Add the paired-mode group. Each test now also proves at every port that the
   RTL matches the model. A difference is a defect in one of them, and you decide which. A defect both
   share fails only the independent check.
1. **Regression and sign-off.** Keep all three groups in the regression, on both vendors. Paired mode keeps the
   model trustworthy for firmware bring-up and architecture studies.

A block without a model stops at the second stage.

# What is generated and what you write

![Generated and written files: the test package holds a generated header, user span 1 with tb_env, the generated tests section with the base test, user span 2 with the smoke test and your tests, and a generated footer whose fail, rt-fire and model mismatch tests extend the smoke test; the variant package holds generated items with the env, which tb_env extends, and a user span for parent benches; the testbench module, SystemC wrapper, config and registrar are fully generated; the agents and libraries are base library; the regression files are yours](images/uvm-files.svg)

Your code sits in two files, and `make gen` rewrites only their generated sections:

- **The test package**, `uvm/<block>_uvm_test_pkg.sv`. User span 1 holds `<block>_tb_env` with your
  checks, coverage and helper tasks. User span 2 holds your tests. The base test creates
  `<block>_tb_env` directly, with no factory override.
- **The variant package's user span**, in `uvm/<stem>_uvm_pkg.sv`. Code a parent bench reuses goes here:
  output contracts, adapters and configuration sequences. A composed root compiles this span and nothing
  else of the block, so it must not name anything in the test package.

`make newmodule` scaffolds the test package once, with a working `<block>_tb_env` and an empty
`<block>_smoke_test`, so the generated tests compile and pass before any user code exists. Do not
rename `<block>_smoke_test`: the generated negative tests extend it.

| Piece | Owner | Notes |
| --- | --- | --- |
| Testbench module, interfaces, clocks and resets | generated | User regions take imports, assertions and binds |
| Agents | generated per port from base library classes | Sequencer `env.<port>_agent.sqr`, analysis port `env.<port>_agent.mon.ap` |
| Register model | generated | Front door only, explicit prediction. `write_reg()` writes and reads back |
| Transaction counters | generated | You declare the counts, the video test does, or in paired mode the model lane supplies them |
| Base test, fail test, rt-fire test, model mismatch test | generated | The mismatch test runs only in paired mode |
| Paired-mode comparators, drain, lane rules, register guard | generated | Paired mode only. You set their bounds |
| Register test | base library | `class <block>_reg_test extends a2c_reg_test #(<block>_base_test)`, nothing more |
| Video test, video checkers, corner tests | base library | You write the adapter (none for `axi4_stream`), the contract, the hooks and one macro line |
| Real-time checker | base library | You create, wire and bound one per output whose timing is a contract |
| Coverage subscribers and merge | base library | `UVM_COV=1` and `make uvm_cov_merge`. Generic bins, not tied to your plan |
| `<block>_tb_env`, smoke test | scaffolded once | Yours after `make newmodule` |
| Independent output checks | you | At least one per output |
| Sequences, tests, plan coverage | you | Covergroups that state what your plan needs |
| Responders on `req_ack` and `pop_ack` | you, if needed | The default answers with random read data and no delay |
| Regression files | you | One per vendor, not generated |

## Effort per block

These figures come from one ten-block video pipeline in which every block has one video input, one
video output and an APB register bus. The count is the hand-written SystemVerilog under each block's
`uvm/` directory: every non-blank line outside the generated regions. The size follows the output
check, not the port count. The ten blocks share one port shape, yet their totals differ by 3.5 times.

| Kind of block | Hand-written lines | What the lines are |
| --- | --- | --- |
| A streaming block whose output the specification gives value by value, such as a per-channel scale or a format converter | 240 to 440 | About 30 for the env subclass, 25 for the video hooks, 50 to 120 for the contract and 10 to 40 per directed test |
| A block whose reference needs lookup tables or neighbourhoods, or a dozen directed tests | 500 to 860 | The table classes and an interpolating contract can reach 310 lines on their own |
| Shared project code, once | about 160 | Video adapters, a frame real-time checker, a shared video test base and a configuration sequence base |
| Regression files, per block | 450 to 540 lines of JSON | Two files, one per vendor, near copies of each other |

Budget extra for a vendor VIP on a paired-mode port, which needs a lane-aware driver; for a project interface
type, which needs an agent, a checker and loopback tests; and for covergroups that map coverage to your
plan. The register test and the rt-fire test cost one class line or nothing.

# Building and running

Run these from the project's `rundir` with the simulator set-up sourced. Use `USE_VCS=1` and `build/run`
on VCS where these show `USE_XCELIUM=1` and `build_xrun/run`.

```text
make gen                                                # writes the generated sections
make -j8 USE_UVM=1 USE_XCELIUM=1 uvm_snapshots           # model, rtl and both snapshots
../builder/dutRun.py build_xrun/run <block>_uvm --seed 7 --verbosity=low \
    --uvmTop <stem> --uvmDut rtl +UVM_TESTNAME=<block>_smoke_test
```

- `UVM_DUT=model|rtl|both` with the `all` target builds one snapshot instead of all three.
- `--uvmDut` must match the snapshot, and `--uvmTop` takes the stem, `<block>_<variant>` or `<block>`.
- `--seed N` seeds the SystemC side and the SystemVerilog solver. A seed reproduces a run only on the same
  simulator and build.
- A passing run exits 0 and ends with `UVM finished with 0 UVM_ERROR/UVM_FATAL`.
- In a base example the runner is `../../../dutRun.py`.

Verilator cannot host the UVM testbench: `USE_UVM` needs `USE_XCELIUM` or `USE_VCS`. Its model,
Verilated RTL and tandem flows are unaffected, and `make gen` still writes the UVM files. See
[9 - Build and Make Targets](9-Build-And-Make-Targets) for the rest of the make targets.

# Terms

These arch2code terms appear in messages and code. A "port" is always a DUT port; a TLM port is named in
full.

| Term | Meaning |
| --- | --- |
| Role, `A2C_SRC`, `A2C_DST` | The side an agent plays. An `A2C_SRC` agent drives a DUT input, a YAML `dst` port. An `A2C_DST` agent serves a DUT output |
| Counted output | A DUT output with a handshake, whose transaction count a generated counter checks |
| Single mode, paired mode | Single mode runs one DUT, `model` or `rtl`. Paired mode runs both: the RTL is the DUT under test and the model is its reference |
| Lane | In paired mode each agent serves two pin sets: the DUT lane, which reaches the RTL, and the model lane, whose names carry a `model_` prefix |
| Replay | In paired mode, the testbench's answer to the RTL, recorded and played back to the model in the same order |
| Memory credit | In paired mode, the number of accesses the RTL lane has made on a memory port. The model's access n waits until the credit exceeds n |
| Drain, cut | The paired-mode wait at the end of the test for the model lane to catch up, and its cut of a port whose traffic never pauses |
| Model throttle | In paired mode, a master holding the RTL's next input back because the model lane is not ready for it |
| Foreign agent | A UVM agent arch2code does not ship, such as a vendor VIP |
| Stable point | A moment when every counted output has its count on both lanes. Status levels are compared there |
| Independent check | A check of an output written from the specification and the stimulus, never from the model |

The "Terms" table at the start of the "UVM testbenches" section of the
[base specification](https://github.com/arch2code/arch2code/blob/feature/160-uvm-flow/specs/SIMULATOR_INTEGRATION.md)
is the full list.

# Departures from common UVM practice

The base specification keeps the one list of departures, under "Departures from UVM convention". Most
are naming and class-structure choices. These are the ones that change a plan:

| Departure | What it means for the plan |
| --- | --- |
| SystemC is the top. It generates the clocks, drives the resets and reads the verdict from the testbench module's pins | Clocks run at fixed periods from time 0. A test asks for a reset with `reset_dut()`, and only in an RTL-only run, because the model has no mid-run reset |
| The generated base test uses `run_phase` only. Tests fill `run_body()`, and the end of test comes from the output counts the test declares | Every test must know how many transactions each output owes, except in paired mode with `expect_from_model`. Hand-written runtime-phase tests are possible but get no help |
| The flow runs Accellera UVM 1.2. The library also compiles and elaborates against Xcelium's IEEE 1800.2-2020 kit, but nothing has run on it | A project that mandates an IEEE 1800.2 library has a compile, not a qualified flow |
| The boundary pins are two-state, and the X and Z checks fail the run outside the UVM report summary | An X shows as a failed run with an `A2C_XZ` line in the log, not as a `UVM_ERROR` a test can expect |
| In paired mode one agent drives both lanes of a port through `a2c_lane_driver` | A vendor VIP's monitors are reusable unchanged; its driver is not. Budget a lane-aware driver for any VIP on a paired-mode port |
| Agent and video knobs are `rand` with soft defaults, and serving drivers take ready levels and delays from `a2c_ready_policy`. Per-line blanking, per-beat gaps, AXI master ready and the AXI reorder pick are drawn with `$urandom_range()` inside the knob ranges | Constrain knobs with `randomize() with {...}` and replace ready patterns through the factory. A directed blanking pattern is an `edit_plan()` edit |
| The paired-mode comparators sit inside the agents and are not `uvm_scoreboard`s | The comparison against the model is free. The check against the specification is still your scoreboard or contract |
| Shared run state, such as the drain, the joint stall record and the run timeout, is package-static | One env per simulation. A composed root reuses its children's packages, not their envs |
| The register model has front-door access only | Backdoor access and the sequences that need it are project work |

# Further reading

| Source | Content |
| --- | --- |
| [`specs/SIMULATOR_INTEGRATION.md`](https://github.com/arch2code/arch2code/blob/feature/160-uvm-flow/specs/SIMULATOR_INTEGRATION.md) | Section "UVM testbenches" is the reference, with "A first test" as a walk-through. "Limits and open items" lists what the flow does not do. Section numbers change, so look sections up by title |
| [`rules/skills/verify-uvm.md`](https://github.com/arch2code/arch2code/blob/feature/160-uvm-flow/rules/skills/verify-uvm.md) | The user skill: where code goes, sequences, directed and register tests, scoreboards, video streams, running and debugging |
| [`rules/skills/run-regression-tests.md`](https://github.com/arch2code/arch2code/blob/feature/160-uvm-flow/rules/skills/run-regression-tests.md) | Section "UVM regressions": rule-file order, JUnit precedence and the `seed_repro` group |
| [`examples/uvmMem`](https://github.com/arch2code/arch2code/blob/feature/160-uvm-flow/examples/uvmMem) | The first bench to read: a scoreboard, one sequence, smoke and random tests, two memory ports on one shared memory model |
| [`examples/uvmRegs`](https://github.com/arch2code/arch2code/blob/feature/160-uvm-flow/examples/uvmRegs) | A routed top with a nested router and a passthrough, two variants of one block, a memory narrower than its stride, the library register test |
| [`examples/uvmVideo`](https://github.com/arch2code/arch2code/blob/feature/160-uvm-flow/examples/uvmVideo) | A raw video input, an `axi4_stream` output, an exact-pixel contract and the corner macro |
| [`examples/uvmReuse`](https://github.com/arch2code/arch2code/blob/feature/160-uvm-flow/examples/uvmReuse) | A parameterized leaf reused twice in a composed root, chained contracts, a passive agent on an internal connection and a mid-run reset of the leaf's RTL |
| [`common/systemVerilog/uvm/loopback`](https://github.com/arch2code/arch2code/blob/feature/160-uvm-flow/common/systemVerilog/uvm/loopback) | One loopback test file per interface type |
