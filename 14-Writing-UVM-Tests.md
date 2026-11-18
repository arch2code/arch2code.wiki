# Overview

This page covers the code you write for a generated UVM bench: sequences, directed tests, register
tests, scoreboards, video framing tests, real-time checks and the regression file. It also explains how
a test ends, because every test must declare what each output owes. The
[`verify-uvm` skill](https://github.com/arch2code/arch2code/blob/feature/160-uvm-flow/rules/skills/verify-uvm.md)
holds the same rules in checklist form.

[12 - UVM Verification](12-UVM-Verification) shows which file and span each piece goes in.

# A first test

[`examples/uvmMem`](https://github.com/arch2code/arch2code/blob/feature/160-uvm-flow/examples/uvmMem) is
the first bench to read. Its DUT takes commands on `cmd`, reads and writes one memory through the memory
ports `wr` and `rd`, and sends each word it read on `out`. Its test package holds a scoreboard, one
sequence and the env task that starts it:

```systemverilog
// uvmMem_uvm_test_pkg.sv, user span 1
class uvmMem_scoreboard extends uvm_component;                // expected word from the commands and the memory
class uvmMem_copy_seq extends uvm_sequence #(cmd_item_t);     // n commands, random addresses
class uvmMem_tb_env extends uvmMem_env;
    a2c_mem_model #(uvmMemWordSt) mem;                        // one store behind the wr and rd ports
    uvmMem_scoreboard sb;                                     // on cmd_agent.mon.ap and out_agent.mon.ap
    task send(int unsigned n, int unsigned max_gap = 0);
        out_counter.expect_count(n);                          // the output owes one word per command
        seq.start(cmd_agent.sqr);
    endtask
endclass
// generated: uvmMem_base_test
// user span 2
class uvmMem_smoke_test extends uvmMem_base_test;             // run_body(): env.send(32)
class uvmMem_random_test extends uvmMem_base_test;            // run_body(): env.send(256, 3)
// generated footer: uvmMem_fail_test, uvmMem_rt_fire_test, uvmMem_model_mismatch_test
```

A passing run exits 0. Near the end of its log it prints the counter's
`[A2C_TXN_COUNT] out: received the 32 expected transactions`, the scoreboard's own summary, one
`A2C_DIGEST` line per port, the UVM report summary with no errors, and the SystemC verdict
`UVM finished with 0 UVM_ERROR/UVM_FATAL`.

# Sequences

The variant package gives each port the typedefs `<port>_item_t`, `<port>_agent_t`, `<port>_config_t`
and `<port>_vif_t`, typed by the port's YAML payload. A new block needs no item class. Use the typedefs
and never spell an agent's parameters by hand.

Draw item fields with `randomize() with {...}`, not `$urandom()`, so a derived test can constrain them.
Every item except `apb`, `raw` and `status` has a `rand` `gap`, the idle clocks before the transfer.
`req_ack` and `pop_ack` items also carry `delay`, the responder's wait before `ack`. Neither field is
compared.

```systemverilog
class cmd_burst_seq extends uvm_sequence #(cmd_item_t);
    int unsigned n = 16;
    `uvm_object_utils(cmd_burst_seq)

    function new(string name = "cmd_burst_seq");
        super.new(name);
    endfunction

    virtual task body();
        repeat (n) begin
            cmd_item_t it = cmd_item_t::type_id::create("it");
            start_item(it);
            if (!it.randomize() with { gap inside {[0:3]}; }) `uvm_error("SEQ", "randomize failed")
            finish_item(it);
        end
    endtask
endclass
```

- **Pipelined masters.** On `memory`, `axi_read` and `axi_write` an item completes when the DUT accepts it,
  and the response arrives later. Extend `memory_base_seq`, `axi_read_base_seq` or `axi_write_base_seq` and
  call `wait_for_reads()` or `wait_for_writes()` before the sequence ends, or late responses are dropped.
- **AXI burst size.** `<type>_base_seq::new_item()` keeps each burst within the port's effective
  `maxTransferSize`. A larger item is an `A2C_CFG` error. The limit counts bytes, so on a 32-bit bus a
  limit of 256 stops INCR bursts at 64 beats.
- **No virtual sequences are generated.** Add one where ports need coordinating.

# Directed tests

1. Extend `<block>_base_test`, or `<block>_smoke_test` to reuse its configuration.
1. Put the stimulus in `run_body()`. Start sequences on `env.<port>_agent.sqr`.
1. Declare every output's transactions with `env.<port>_counter.expect_count(n)`.
1. Never raise or drop objections. The base test owns its one objection, the reset wait, the end-of-test
   wait and the run timeout.
1. Set knobs in the constructor. Their plusargs override them at run time.

```systemverilog
class blk_burst_test extends blk_base_test;
    `uvm_component_utils(blk_burst_test)

    function new(string name, uvm_component parent);
        super.new(name, parent);
        quiet_cycles = 2000;
    endfunction

    virtual task run_body();
        cmd_burst_seq seq = cmd_burst_seq::type_id::create("seq");
        seq.n = 64;
        env.out_counter.expect_count(64);
        seq.start(env.cmd_agent.sqr);
    endtask
endclass
```

`expect_count(n)` counts beats on `rdy_vld`, pops on `pop_ack` and bursts on AXI. A test that
coordinates phases, for example frames, calls `wait_for_outputs()` between them; in paired mode each return
is a stable point.

# How a test ends

The base test ends a test by counts, not by a drain time. The progress rules catch a run that stops or
falls behind, and the run timeout makes sure every run reaches `check_phase`.

![How a test ends: resets released, run_body sends stimulus and declares counts, the base test waits for the counts and then a quiet window, paired mode drains the model lane, check_phase reports and the UVM error count sets the exit code; joint stall, lane skew, model throttle, real-time rules and the run timeout watch the whole run, and a stopped run still reaches check_phase](images/uvm-end-of-test.svg)

After a lane death, a real-time failure or a paired-mode joint stall, the test goes on to `check_phase`. A
single-mode joint stall or the run timeout ends the run phase, and `check_phase` still runs once.

## Decisions for every block

- **Declare every output's count** with `expect_count()`, or let the video test do it. Without one the test
  ends when `run_body()` returns. In paired mode, `expect_from_model` takes the count from the model lane for an
  output whose count depends on the data. The base test clears it in a run with one DUT, so the same test
  in the `rtl` group still declares the count.
- **Set `output_deadline_cycles`** [200000] above the longest legitimate time from the end of `run_body()`
  to the last output.
- **Set `quiet_cycles`** [1000] above the longest gap the design can leave in an output, its latency
  included. With `expect_from_model` the quiet window is the only end of the model's output, so a short
  window ends the wait while output is still due.
- **Set `no_stimulus_expected`** in a test meant to send nothing, or it gets an `A2C_NO_STIMULUS` warning.
- **Pass `--scTimeLimit`** on runs with a model, since a UVM failure can leave the model's end-of-test
  vote waiting.

## The run timeout

Every test that extends the base test has a run timeout, counted in clocks of the block's first clock.
The default budget is `run_timeout_floor_cycles` [2500000] plus `run_timeout_factor` [20] clocks per unit
of declared work, the items sent plus the transactions expected. When it runs out, `A2C_RUN_TIMEOUT`
names the waiting ports and objectors and ends the run phase. A run that ends in time logs its length
and budget, which you can read to size your own.

- **Short tests need nothing.**
- **Long frame tests fix the budget.** Two 1920x1080 frames at one pixel per clock derive a budget of about
  168 million clocks. `run_timeout.fix(n)` with the computed frame time, called in `run_body()` before the
  test configures and sends, reports the same hang at about 9.9 million.
- **DUTs that pull their own work**, such as memory traffic, declare little. Raise the factor or fix the
  budget.
- **Keep `+UVM_TIMEOUT` above the run timeout.** UVM's own `PH_TIMEOUT` fatal skips `check_phase`.

The joint stall rule is not a liveness check. A free-running output keeps it from firing while another
port waits for ever; the run timeout ends such a partial stall.

# Serving DUT outputs

The agent serves each DUT output with no sequence from you, except on `req_ack` and `pop_ack`, which run a
default responder sequence. You plan the responder's behaviour through its knobs. Agent and video knobs
are `rand` with soft defaults; the env randomizes each config once at build, so a test that constrains
nothing gets the defaults. A value a test assigns afterwards still wins.

```systemverilog
// in <block>_tb_env
virtual function void build_phase(uvm_phase phase);
    super.build_phase(phase);
    // per port: uvm_config_db#(<port>_config_t)::get(this, "<port>_agent", "cfg", cfg), then set knobs
endfunction
// or, in connect_phase: cfg.randomize() with { ready_pct inside {[30:60]}; }
```

| Type | Serving knobs [default] | Paired mode compares | Run against |
| --- | --- | --- | --- |
| `rdy_vld` | `ready_pct` [100], `burst` [0], `burst_max` [8] | each beat on a DUT output | base RTL |
| `axi4_stream` | `ready_pct` [100] | each beat on a DUT output | base RTL, output role |
| `raw` | none | nothing; one `A2C_UNCOMPARED` warning per output | base RTL, as a clocked video input |
| `status` | input holds `cfg.value` [0] | the level at stable points, under a policy | loopback only |
| `apb` | slave: `max_wait` [0], `error_ranges` [none] | direction, address, data and `pslverr`, in order | base RTL as master; slave loopback only |
| `push_ack` | `ack_delay_min`, `ack_delay_max` [0] | pushed data on a DUT output | loopback only |
| `notify_ack` | `ack_delay_min`, `ack_delay_max` [0] | the number of events | loopback only |
| `req_ack` | responder sequence [random data, no delay] | returned data on an input, request data on an output | loopback only |
| `pop_ack` | responder sequence [random data, no delay] | returned data on an input, the number of pops on an output | loopback only |
| `memory` | memory-backed | every access in order, read data included | base RTL, paired-mode rendezvous included |
| `external_reg` | `value` [0], `update_on_write` [1] | `rdata` under a status policy; writes in order | loopback only |
| `axi_read` | slave: `arready_pct` [100], `resp_delay_min`, `resp_delay_max` [0], `reorder` [0], `error_ranges`; master: `max_outstanding` [1], `rready_pct` [100] | per ID, in order: AR fields, every beat, `rresp`, `ruser` | loopback only |
| `axi_write` | slave: `awready_pct`, `wready_pct` [100], delays, `reorder`, `error_ranges`; master: `max_outstanding` [1], `bready_pct` [100] | per ID, in order: AW fields, every beat with strobes, `bresp`, `buser` | loopback only |

"Base RTL" means a base example has run the type against its own RTL. "Loopback only" means only the
agent loopback tests and scratch model-DUT benches have run it: treat it as new, budget bring-up time,
and expect agent or BFM defects as well as design ones. No base example draws a random ready level, so
random back-pressure on a DUT output has run only in the loopback.

- **Back-pressure.** Plan random back-pressure on the `backpressure: true` ports. Ready stays high on a
  `backpressure: false` port, where random ready breaks the interface contract rather than finding a bug.
- **Patterns the percentages cannot express**, such as a long stall at a frame boundary, take a factory
  override of `a2c_ready_policy` for that driver. `a2c_always_ready_policy` and `a2c_pattern_ready_policy`
  ship with the library.
- **Memories behind ports.** The memory, APB and AXI responders serve from `a2c_mem_model`, a sparse store
  you preload with `write()`. Each port gets its own store. To put one memory behind two ports, create one
  store in `<block>_tb_env` and set `cfg.mem` on both, as `examples/uvmMem` does.
- **Impossible knobs**, such as a delay minimum above its maximum or an AXI ready rate of 0, stop the build
  with an `A2C_CFG` fatal.

# Registers

The env holds `regmodel`, built from the same address rows as the RTL decoder and the firmware headers,
so offsets cannot disagree. Prediction is explicit: the mirror follows what the bus monitor saw, not what
the test asked for. Access is front door only, and only `apb` ships a register adapter.

- Reach a register as `env.regmodel.<reg>`, with `write()`, `read()` and `mirror()`.
- `env.write_reg(rg, value)` writes through the front door, reads back, and raises `A2C_REG` on a bad status
  or a read-back that differs. Use it for registers whose fields are all read-write.
- A register wider than 32 bits becomes consecutive 4-byte accesses.
- In paired mode, configure, stream, call `wait_for_outputs()`, then configure again. A write, or a read of a
  volatile register, while outputs are pending is an `A2C_MIDSTREAM` error.

A register access test is one class. `a2c_reg_test` runs `uvm_reg_hw_reset_seq`, an aliasing walk that
writes each read-write register with its complement and reads every register back, then
`uvm_reg_bit_bash_seq`. Neither UVM sequence writes one register and reads another, so only the walk
catches two registers that decode to one word. Its reads grow with the square of the register count.

```systemverilog
class blk_reg_test extends a2c_reg_test #(blk_base_test);
    `uvm_component_utils(blk_reg_test)

    function new(string name, uvm_component parent);
        super.new(name, parent);
    endfunction
endclass
```

## Register model for a routed top

A top that owns no registers itself, because it hosts a router or passes its register bus through, gets
a hierarchical register model with no YAML beyond what the decoder already needs. See
[5 - Address Space and Register Decode](5-Address-Space-And-Register-Decode) for routers.

- Each routed instance is a child `uvm_reg_block` named after the instance, at its slot offset: `addressID`
  times the router's `addressIncrement`. A test writes `env.regmodel.uBridge.uDeep.cfg` and never a raw
  bus address.
- Each instance's widths and depths follow its own variant. Offsets and strides stay worst case, as the
  decoder lays them out.
- The generated root calls `check_overlaps_once()` after `lock_model()`, so overlapping registers and
  strided memory ranges are an `A2C_CFG` fatal at build, naming both elements.
- A register-mapped memory can be narrower than its row stride. UVM 1.2 alone would step it by its width
  and miss every row after the first, so any block with a memory gets an `a2c_reg_map` and
  `set_mem_stride()` gives each memory the decoder's stride. A `uvm_mem` keeps no mirror, so a check that
  needs table contents keeps its own copy of what the test wrote.
- Under UVM 1.2, building child blocks raises one `UVM/RSRC/NOREGEX` warning per child. The generated root
  installs a report catcher that turns exactly those warnings into `UVM_HIGH` infos.

[`examples/uvmRegs`](https://github.com/arch2code/arch2code/blob/feature/160-uvm-flow/examples/uvmRegs)
covers all of this, including a nested router, a passthrough and a memory walk.

# Scoreboards

1. Write the scoreboard in user span 1 and create it in `<block>_tb_env`'s `build_phase`, after
   `super.build_phase(phase)`.
1. In `connect_phase`, connect `<port>_agent.mon.ap` of each input and output it needs, using
   `` `uvm_analysis_imp_decl `` for several imports. `uvmMem_scoreboard` is the reference.
1. Predict from the stimulus and the register mirror, never from the model.
1. Run the check in every mode. In paired mode, connect `<port>_agent.model_mon.ap` to a second instance.
1. Say in the bench why an output has no such check, if it has none.

See [The independent-check rule](13-UVM-Paired-Mode-And-The-Model#the-independent-check-rule) for why.

# Video framing tests

A block with a video stream port gets framing stimulus and an output check from the base video library,
`a2c_video_pkg`, with no YAML, schema or generator change. The library sends planned frames through the
input agent and checks each output lane against the frames a contract expects, never against the model,
so it is an independent check by construction.

![Video framing tests: a2c_video_cfg and a2c_video_seq plan frames, your adapter turns them into items for the input agent, which drives the DUT lanes; on each output lane the monitor feeds an a2c_video_checker, which compares it with the frames your contract expects of the planned frames; the model is never read](images/uvm-video-test.svg)

1. **Extend the video test.** In user span 2, import `a2c_video_pkg`, include `uvm/a2c_video_macros.svh`,
   and declare `<block>_video_test extends a2c_video_test #(<block>_base_test)`.
1. **Pick or write the adapter.** An `axi4_stream` port uses `axi4_stream_video_adapter`, with SOF on
   `tuser[0]` and EOL on `tlast`. Otherwise extend the handshaked adapter, for SOF and EOL markers and an
   optional EOF, or the clocked one, for `fv` and `lv` levels.
1. **Fill the hooks.** `video_ports()` adds the ports with their adapters and contracts and must not read
   the env. `video_connect()` names their agents and counters. `configure_video()` sets the geometry.
   `configure_dut()` programs the DUT; base never touches a register.
1. **Add the corner tests.** One line, `` `a2c_video_corner_tests(<block>_video_test) ``, defines a test
   `<block>_video_test_<corner>` for each corner.
1. **List them in the regression**, plus the odd-line cut entry described below.

`+a2c_video_<knob>=<n>` overrides any video knob, over `configure_video()` and the corner. For stimulus
the configuration cannot describe, override `edit_plan(cfg, plan)`. It edits each run's planned frames
before the contract, the counters and the checkers see them. Never copy `send_video()`'s planning into
the bench.

## The corners

Each corner changes frame `corner_frame`, the second of three by default, so the frames before and
after check recovery. A corner the stream cannot carry stops at elaboration with one `A2C_CFG` fatal,
so a regression lists only the corners that apply: seven on a handshaked input, nine on a clocked one.

| Corner | What it does to the stream | Stream | Bug class it targets |
| --- | --- | --- | --- |
| `blanking` | Random blanking: 1 to 6 clocks per line, 2 to 24 per frame | both | Logic that assumes a fixed blanking length |
| `no_blank` | No blanking | handshaked | Line and frame boundaries on consecutive beats |
| `back_to_back` | The next frame's first beat on the clock after this one's last | both | Frames merged; per-frame state not reset in time |
| `short_line` | Line 1 at half its beats | both | An early EOL; counters that assume the width |
| `long_line` | Line 1 two beats longer | both | A late EOL; overrun and crop logic |
| `cut_frame` | The frame keeps `height/2` lines, with no EOF unless `cut_eof` | both | An early SOF, a missing EOF, state carried across frames |
| `cut_lv_high` | As `cut_frame`, with `fv` falling while `lv` is high | clocked | A frame ending inside an active line |
| `fv_rise_line` | The first line starts on the clock `fv` rises | clocked | A lost first line |
| `lv_vblank` | `lv` high with `fv` low on the 2 clocks either side of the frame | clocked | `lv` taken as pixels outside the frame |
| `random` | At least 8 frames, a corner drawn for each but the first and last | both | Corners in combination, and recovery between them |

## Choosing a contract

The contract states what the specification says the output is. The default expects the same frames
out, with SOF, EOL and EOF where a well-formed frame has them, and pixel values unchecked.

| If your design | Set |
| --- | --- |
| Outputs each frame as it came in and makes its own framing | nothing: the default |
| Cuts long lines to the configured width | `crop_width` |
| Computes each output pixel from the input and registers | override `expected_frame()` and set `pixel_check = A2C_VIDEO_PIX_EXACT`. The hook may read the register mirror, so change registers only between runs |
| Drops frames, or splits one into several | override `expected_frames()` to return zero or more frames |
| Passes framing through, so a cut frame with no EOF stays without one | `markers = A2C_VIDEO_MARKERS_AS_RECEIVED` |
| Does not pair output frames one for one with input frames | `preserves_frames()` returns 0; the real-time checkers on that output are turned off |

## The cut-frame parity rule

`cut_frame` always keeps `height/2` lines. A design whose state alternates by line and does not restart
at SOF, such as a colour-filter phase, goes wrong only after a cut frame that keeps an odd number of
lines. Make sure one cut frame in the regression keeps an odd number: where `height/2` is even, add an
entry with `+a2c_video_cut_after_line=<n>`, where `n` is the lines kept minus 1. At the default height of
8 the corner keeps 4 lines, and `n` = 2 keeps 3.

## Bounding the random corner

Bound the `random` corner to what the specification accepts, not to what the design happens to survive.
`min_cut_lines` [1] sets the fewest lines a cut frame keeps. `random_exclude` [none] lists corners never
drawn; a design that needs equal line lengths excludes `short_line` and `long_line`. `cut_eof` applies to
the random corner's cut frames too. `+a2c_video_min_cut_lines=<n>` and
`+a2c_video_random_exclude=<corner>,<corner>` set the first two from a regression entry.

# Real-time checks

`a2c_rt_checker` catches a design that keeps moving but too slowly for its stream. One checker judges
one output against one input, unit by unit: a frame, a line or a packet, marked by an end flag, a beat
count or `tlast`. On a video port use `a2c_video_unit_rule`.

| Rule | Knob | Fails when | Finds |
| --- | --- | --- | --- |
| Gap | `rt_gap_cycles` | An open output unit goes this many clocks with the sink ready and no beat that testbench pacing explains | A stall inside a frame or packet |
| Deadline | `rt_lag_cycles` | Output unit k has not ended this many clocks after its input unit ended, less the clocks the testbench held the DUT up | A design that falls behind its source, or hangs |
| Refusal | `rt_refusal_cycles` | The DUT refuses this many clocks of offered input in one input unit that no hold explains | A design that keeps up only by back-pressuring its source |

- **Off by default.** Base wires no checker, because the YAML does not say which input feeds which output.
  Create one per output whose timing is a contract, in `<block>_tb_env`. Each rule stays off until a test
  sets its bound.
- **Set bounds from measurement.** Run with the rules off, read the `A2C_RT` summary's worst values and add
  a stated margin. An RTL whose worst lag is 3 clocks might take a bound of 8, with the reason in a comment.
- **The wiring proves itself.** The generated `<block>_rt_fire_test` sets the lag bound to 1 and passes only
  when every checker fails every unit it paired. A block whose env holds no checker fails it.
- **The RTL is judged.** On the model DUT the checker only measures, unless `rt_on_model` is set. In paired mode
  it judges the RTL lane only.
- **Ports.** Outputs on `rdy_vld`, `axi4_stream` and `push_ack`; inputs on those and a clocked `raw` video
  input. Request-response ports have no rule or latency bound yet.

The rules detect stalls and check throughput; they do not prove a latency.

# A reset during the test

`reset_dut()` pulses every reset of the block and returns once each clock samples its reset released
again. SystemC asserts each reset at its clock's next rising edge and releases it after its declared
cycles. Each component restarts its own run loop: monitors drop open transfers, drivers hand back held
items, counters lower each expectation to what arrived, comparators drop unpaired items and the register
model returns to its reset values. The test declares the traffic after the release.

Plan reset tests for the `rtl_dut` group only. The SystemC model has no mid-run reset, so in a model or
paired-mode run `reset_dut()` raises `A2C_RESET` and does nothing. The video library does not restart either:
reset between video runs, not inside one.

# Negative tests

A test that provokes an error on purpose expects it with `a2c_expected_error`. It demotes exactly
`count` matching `UVM_ERROR`s to info, and at `check_phase` any other number raises
`A2C_EXPECTED_ERROR`, so a missing error fails the test as an extra one does.

```systemverilog
bfm_break       = a2c_expected_error::type_id::create("bfm_break", this);   // build_phase
bfm_break.id    = "A2C_BFM_CONTRACT";
bfm_break.text  = "SystemC stalled a backpressure: false producer";
if (!uvm_config_db#(bit)::get(env, "", "a2c_model_dut", model_dut))        // connect_phase
    `uvm_error("A2C_CFG", "no a2c_model_dut config key")
bfm_break.count = (model_dut || env.dual_dut) ? 1 : 0;
```

Set `count` per DUT: an error only the model's BFMs raise is 0 on the RTL. Do not write new tests on
`a2c_error_demoter`, which demotes every match and checks no count.

# Coverage

`UVM_COV=1` on the build collects three kinds of coverage, and `make uvm_cov_merge` merges every run's
database into one report, through IMC on Xcelium and urg on VCS. Coverage is off by default. Switching it
on rebuilds the snapshot but draws the same stimulus for a seed.

| Kind | What it measures | Where it falls short of a plan |
| --- | --- | --- |
| Agent coverage | One subscriber per agent on the DUT lane: idle and stall clocks on streams, waits on request-acknowledge ports, read or write across 16 address ranges on `apb` and `memory`, burst length, size and type on AXI | Generic bins. Address ranges are slices of the address type, not your register map. No payload values, no error responses, nothing for `notify_ack`, `status`, `external_reg` or `raw` |
| Register coverage | Each register's field values and each block's address map, sampled on every access the predictor sees | Register-mapped memories are not covered |
| Code coverage | The RTL under the HDL top | The RTL lane only. The SystemC model's code is not covered |

Mapping coverage to a plan stays yours. Nothing in the YAML sets goals, bins or weights. Add covergroups
for the features the specification names by extending an agent's `cov_t` and overriding it through the
factory, or with a subscriber of your own on `mon.ap` guarded by `` `ifdef A2C_UVM_COV ``. In paired mode,
cover the DUT lane.

# Regressions and seeds

The regression file is yours, one per vendor, and the
[`examples/uvmVideo`](https://github.com/arch2code/arch2code/blob/feature/160-uvm-flow/examples/uvmVideo/rundir/regr_uvmVideo_uvm_xcelium.json)
pair is the reference. The build runs `uvm_snapshots`, the shared arguments name `--uvmTop`, the groups
`model_dut`, `rtl_dut` and `both_dut` add `--uvmDut`, and each test entry adds `+UVM_TESTNAME`. Random
tests take `count` and `"seed": "random"`. Edit both vendor files when you add a test; nothing checks
that they agree.

- **Rule files**, in this order: `config/regrRules/uvm.json`, any project rules, then `default.json` and the
  simulator file. `uvm.json` fails a run on any `UVM_ERROR` or `UVM_FATAL`, a non-zero summary count, a log
  with no UVM report summary, or a failed seed reproducibility verdict. The JUnit report keeps only the
  first failure, so the order decides which failure it shows.
- **Negative tests check themselves**, because the launcher has no expected-failure support. Put
  `<block>_fail_test` in every group, `<block>_rt_fire_test` in `rtl_dut` and `both_dut`, and
  `<block>_model_mismatch_test` in `both_dut`. The fail test also fails when the smoke test sent no
  stimulus.
- **Video blocks** list one entry per corner the input carries in each group, `blanking` and `random` at
  three random seeds, and the odd-line cut entry.
- **Seeds.** `--seed N` reaches both the SystemC side and the SystemVerilog solver. Every run prints an
  `A2C_RERUN` line with the exact command at the start and again beside its first error. Record failing
  seeds per simulator.
- **Seed reproducibility.** The env gives every port an `a2c_txn_digest`, which prints
  `A2C_DIGEST <port> <DUT|model> paired=<0|1> items=<n> digest=<hex>` at `report_phase`. A `seed_repro`
  group runs each entry twice under `seedRepro.py` and fails when the digests differ. Put a random test of
  each DUT in it and give the group twice the file's timeout. A project item whose `convert2string()`
  leaves payload out must implement `a2c_digest_fields`.

# Knob reference

A test sets these members of `<block>_base_test` in its constructor, and the plusargs override them.
Values are clocks of the port's own clock, except the run timeout's, which are clocks of the block's first
clock.

| Member | Plusarg | Default | 0 means |
| --- | --- | --- | --- |
| `output_deadline_cycles` | `+a2c_output_deadline_cycles` | 200000 | A shortfall is reported at once |
| `quiet_cycles` | `+a2c_quiet_cycles` | 1000 | No quiet window |
| `clock_stop_cycles` | `+a2c_clock_stop_cycles` | 1000 | Not an off switch |
| `run_timeout_cycles` | `+a2c_run_timeout_cycles` | -1, derived budget | No time limit |
| `run_timeout_floor_cycles` | `+a2c_run_timeout_floor_cycles` | 2500000 | The budget is the work term alone |
| `run_timeout_factor` | `+a2c_run_timeout_factor` | 20 | The budget is the floor alone |
| `drain_quiet_cycles` | `+a2c_drain_quiet_cycles` | `quiet_cycles` | Not an off switch |
| `drain_deadline_cycles` | `+a2c_drain_deadline_cycles` | `output_deadline_cycles` | Not an off switch |
| `drain_catchup_cycles` | `+a2c_drain_catchup_cycles` | the drain deadline | No catch-up after a cut |
| `drain_cut_expected` | `+a2c_drain_cut_expected=1` | 0 | Flag; set, a cut is info |
| `lane_skew_cycles` | `+a2c_lane_skew_cycles` | 200000 | Rule off |
| `lone_lane_cycles` | `+a2c_lone_lane_cycles` | 200000 | Rule off |
| `joint_stall_cycles` | `+a2c_joint_stall_cycles` | 200000, either mode | Rule off |
| `model_throttle_cycles` | `+a2c_model_throttle_cycles` | 1 | Rule off; hides a model defect |
| `expect_from_model` | `+a2c_expect_from_model=1` | 0 | Flag; set, paired mode takes output counts from the model lane |
| `rt_gap_cycles`, `rt_lag_cycles`, `rt_refusal_cycles` | `+a2c_rt_gap_cycles` and so on | -1, every rule off | Rule off |
| `rt_latency_cycles` | `+a2c_rt_latency_cycles` | -1 | The credit window takes the lag bound |
| `rt_on_model` | `+a2c_rt_on_model=1` | -1, measure only on the model | Flag; set, the model is judged |
| `no_stimulus_expected` | `+a2c_no_stimulus_expected=1` | 0 | Flag; set, no warning and no `A2C_NO_PAIRS` |

Build switches go on the make line with `USE_UVM=1`: `UVM_COV=1` builds coverage in, `WAVES=1` records
waveforms in every run (`waves.shm` on Xcelium, `waves.fsdb` on VCS), and `WAVES_SCOPE=<scope>` narrows
what is recorded. Each switch rebuilds the snapshot. `+UVM_VERBOSITY` sets the UVM side's verbosity and
`--verbosity` the SystemC side's.

Members you set on components in `<block>_tb_env`:

- every paired-mode comparator: `max_reported` [10], `midstream_beats` [64], `auto_stable` [1], `allow_no_pairs` [0];
- status comparators: `policy` [stable], and `lo` and `hi` for the bounds policy;
- the register bus comparator's skip list: `skip_reg()`, `skip_mem()`, `skip_address()`;
- each real-time checker: its unit rules, its pairing, further sources through `connect_source()`, and its
  own bounds where one value for the environment does not fit.
