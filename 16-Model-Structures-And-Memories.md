# Overview

This page explains how a generated SystemC model holds the structures and memories declared in the architecture YAML, and why it holds them that way. It is written for model authors. The behaviour described here exists to make model bugs fail early and loudly, so knowing it saves debugging time.

The definitive representation contract, including field ordering, `_packedSt`, the bit-copy helpers and thunkers, is `STRUCTURES_AND_DATA_TYPES_REFERENCE.md` in the repository. The memory APIs are listed in `SYSTEMC_API_USER_REFERENCE.md`. The YAML keys are on [Low Level Architecture](2-Yaml-Low-Level-Arch) and [Medium Level Architecture](3-Yaml-Medium-Level-Arch).

# Structures in the model

## Two forms of the same data

A YAML structure is a list of fields, each with a hardware bit width. The generated SystemVerilog package turns it into a `typedef struct packed`, which is already bit-accurate. The generated SystemC structure holds the same fields differently: each field is stored in the next native C++ integer type that is wide enough.

![A YAML structure with a 6-bit field a and a 10-bit field b. In the model, a sits in a uint8_t with 2 spare bits and b in a uint16_t with 6 spare bits. pack() places the fields side by side without masking to make the 16-bit hardware form; unpack() takes each field back masked to its width. The hardware form is used only at boundaries: RTL channels, firmware registers and memories, thunkers and tandem comparison.](images/model-struct-storage.svg)

| Field width | C++ storage, unsigned | C++ storage, signed |
| --- | --- | --- |
| 1 to 8 bits | `uint8_t` | `int8_t` |
| 9 to 16 bits | `uint16_t` | `int16_t` |
| 17 to 32 bits | `uint32_t` | `int32_t` |
| 33 to 64 bits | `uint64_t` | `int64_t` |
| over 64 bits | array of `uint64_t` words | array of `uint64_t` words |

The bits of the storage type above the field width are **spare host bits**. They have no hardware behind them.

The model uses native types rather than `sc_uint<N>`, `sc_int<N>` or `sc_bv<N>` for two reasons:

- **Speed.** Model arithmetic runs as ordinary C++ arithmetic. The SystemC types are templates, and models are usually compiled without optimisation, so a single add on an `sc_uint` expands to many instructions: variable manipulation is one to two orders of magnitude slower than on native integers. A published study ([Rissa, Donlin and Luk, *Evaluation of SystemC Modelling of Reconfigurable Embedded Systems*, DATE 2005](https://arxiv.org/abs/0710.4845)) measured a 2.3 times whole-model speed-up from moving to native C++ types alone. Once the types stop being the bottleneck, other costs such as the SystemC scheduler dominate.
- **Debugging.** A native field shows its value directly in a stock C++ debugger. The SystemC types are hard to view in a debugger.

The cost is that a field can hold more bits than the hardware has. The rest of this page is about how arch2code deals with that.

## Hardware form: pack and unpack

Every generated structure `S` carries its hardware dimensions and a bit-accurate packed form:

| Member | Meaning |
| --- | --- |
| `S::_bitWidth` | Hardware width in bits |
| `S::_byteWidth` | Hardware width in bytes, `(_bitWidth + 7) >> 3`, used for address maps |
| `sizeof(S)` | C++ storage size, used for buffers and `memcpy` |
| `S::_packedSt` | The packed form: a native integer up to 64 bits, an array of `uint64_t` words above |
| `pack(_packedSt &)` / `unpack(const _packedSt &)` | Convert between the C++ fields and the packed form |
| `sc_pack()` / `sc_unpack(sc_bv<_bitWidth>)` | The same conversion through `sc_bv`, the bit-precise reference path |

The packed form is used only where data crosses a boundary: channels to RTL, firmware register and memory access, thunkers between interfaces, and tandem comparison. Model code works on the fields.

The two directions are deliberately not symmetric:

- `unpack()` takes each field back masked to its width. A signed field is then sign-extended into its storage.
- `pack()` clears the packed form, then copies each field into place **without masking it** to its width.

## An overflow fails loudly

In RTL, writing `0x80` to a 6-bit field drops bit 7, because the wire does not exist. In the model, the `uint8_t` that holds the field keeps bit 7. If the generator masked every field on `pack()`, the model would match the RTL and no test would fail, but the algorithm that produced the over-wide value would stay in the model until it misbehaved somewhere much later.

arch2code treats an overflow in the model as an algorithm bug, and makes it visible:

![Two ways to handle a model writing 0x80 into a 6-bit field. If the generator masked the value, bit 7 would be dropped as in RTL, nothing would fail and the bug would stay hidden. What arch2code does: pack() copies every stored bit, so bit 7 lands in neighbouring field b and shows up as a mismatch, or, past the top of the word, sc_pack() asserts.](images/model-struct-fail-loud.svg)

- Inside the packed word, the stray bit lands in the neighbouring field. That field then reads wrong downstream, and a scoreboard, output comparison or tandem check reports the mismatch.
- Past the top of the packed word, `sc_pack()` asserts on the spot with `a field holds more bits than its type`.
- For parameterizable structures, the generated `test_ip_structs` check runs at testbench startup and compares `pack`/`unpack` with `sc_pack`/`sc_unpack`. Any divergence fails the run.

Where the hardware truncates a value on purpose, the model must truncate it explicitly, for example `a = sum & 0x3F;`. Do not rely on the storage type or on `pack()` to do it.

## No automatic zeroing

Generated structures have empty default constructors. A newly constructed structure holds whatever its memory held, just as hardware state is undefined at power-up. A model that reads a field before writing it would pass if the structure started at zero and then fail on silicon. Leaving the fields uninitialised lets a tool such as Valgrind memcheck report the use of an unwritten value instead. Every writer must fill in every field it produces.

# Memories in the model

## From YAML to `hwMemory`

A `memories:` entry gives a row structure, a row count (`wordLines:`) and an owning block. The generated block holds it as `hwMemory<RowStruct>`, a vector of rows in the native form described above. Model code reads and writes whole rows:

| API | Use |
| --- | --- |
| `read(index)`, `write(index, row)` | Normal functional access, with the configured access delay |
| `writeNoDelay(index, row)` | Write without the delay, for streaming data on a clocked interface |
| `readRMW(index, magic)`, `writeRMW(index, row)`, `releaseRMW(index)`, `lock(index, magic)` | Atomic read-modify-write when several threads or instances share the memory. Call `configureSynch()` once in the constructor first |
| `mem[index]` | Backdoor access with no delay and no locking. For testbench setup and logging only; never in model code |

## Firmware access

`regAccess: true` places the memory in the address map. Each row takes a power-of-two address stride of at least 4 bytes that holds the whole row. Bytes of a row past the structure's width read as 0 and drop writes.

Firmware works in 32-bit words, while a row can be wider or narrower than a word. A firmware write is therefore a read-modify-write of the packed row: `sc_pack()` the row, replace the addressed 32 bits, `sc_unpack()` it back. A firmware read packs the row and returns the addressed 32 bits. A memory reached through a memory port rather than owned by the block uses `hwMemoryPort`, which does the same read-modify-write over the port. Either can be built read-only or write-only. A dropped access is then logged rather than performed.

## Spare bits in memory rows

A memory row is a structure, so it has spare host bits, and like any structure it is not zeroed. Model code never writes the spare bits. When the rows are allocated, those bits hold whatever the allocator returned.

That matters on the firmware path. The first firmware write to a row packs the row as it stands, and `sc_pack()` checks every field for bits beyond its width:

![A memory row stores a 17-bit field in a 32-bit word. The 15 upper bits have no hardware behind them and hold leftover heap bytes. A firmware write packs the row and the out-of-range check fires. Row memory from fresh operating-system pages starts as zero and hides the bug; memory reused from the heap keeps leftover bytes and the assertion fires.](images/model-memory-spare-bits.svg)

Whether the assertion fires depends on the allocator, not on the model. Fresh pages from the operating system are zero, so the same model can pass on one run and fail on another, on any platform, depending on what was allocated and freed before the memory was built.

There are three ways to remove the leftover bits. Only one keeps both of the guarantees above:

![Three options. Zero every row: rejected, because hardware does not power up as zero. Mask inside pack(): rejected, because it would also trim over-wide values a model wrote. Clear only the bits hardware does not have: chosen; spare bits become zero once and field bits stay uninitialised.](images/model-memory-clear-options.svg)

`hwMemory` clears only the spare bits, once, when the memory is built. Once per row type, it passes an all-ones row through `pack()` and `unpack()`. The bits that survive the round trip are exactly the bits the hardware has, and the result is a byte mask. Every row is ANDed with that mask by a plain byte loop in a library compiled at `-O3`, so the clearing costs little even for very large memories.

| After construction | State |
| --- | --- |
| Field bits, the bits the hardware has | Uninitialised, as in hardware. Memcheck still treats them as undefined |
| Spare bits of unsigned fields | Zero |
| Spare bits of signed fields | Left as allocated. `pack()` masks signed fields, so they never reach the packed form |
| Padding between fields | Left as allocated. `pack()` never reads it |
| `pack()` | Unchanged: still unmasked, so an over-wide value written by the model still fails loudly |

> **Availability.** Spare-bit clearing in `hwMemory` is added by [arch2code#259](https://github.com/arch2code/arch2code/issues/259). In releases without it, the spare bits of a row stay as allocated, and a firmware write to a row that the model has never written can assert as shown above.

# Guidance for model authors

- Work on structure fields. Leave `pack()` and `unpack()` to channels, thunkers and the firmware path.
- Where the hardware truncates or wraps a value, write the mask in the model. An unmasked overflow is reported as a bug.
- Do not rely on a new structure or a new memory row being zero. Write every field before it is read, or initialise the memory explicitly through the backdoor in the testbench.
- Do not use backdoor access, `mem[index]`, inside the model. It skips the access delay and the row locking, so the model no longer behaves like the hardware memory it describes. Use `read`, `write` and the RMW calls, and keep `mem[index]` for testbench setup and logging.
- When a field reads wrong after a boundary, check the neighbouring field in the packed word first: an over-wide write to the neighbour is the usual cause.
