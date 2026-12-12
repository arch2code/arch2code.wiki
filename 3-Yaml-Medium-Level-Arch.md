# Overview

The mid-level architectural elements are the design objects that make up a block: registers and
memories, and the connections that forward them to contained instances.

Register and memory addresses are calculated automatically from the address map. How the address map
is declared changed in release 2.0: see
[Address Space and Register Decode](5-Address-Space-And-Register-Decode).

# Registers

Registers allow firmware to configure and operate the hardware.

## Keys

| Key | Required | Description |
| --- | --- | --- |
| `register:` | yes | Register name |
| `block:` | yes | Block that owns the register |
| `regType:` | yes | Access type, see [regType values](#regtype-values) |
| `structure:` | yes | Data structure of the register |
| `desc:` | yes | Description |
| `addressStruct:` | `regType: memory` only | Structure used to index into the register's rows |
| `wordLines:` | `regType: memory` only | Number of rows; a literal, a constant, an `ipParameters` constant, or a pure block parameter |
| `defaultValue:` | no, defaults to `0` | Reset value |
| `offset:` | no, defaults to `0` | Overrides the automatically generated address |

`decodeSize`, `maxBytes` and `accessType` are generated metadata and must not be authored.

## regType values

| Value | Meaning |
| --- | --- |
| `ro` | Read only, typically status |
| `rw` | Read and write |
| `ext` | External: the write of the register can trigger activity in the block |
| `memory` | Memory-style register, requiring `wordLines:` and `addressStruct:` |

`regType: memory` is new in release 2.0. It provides a memory-shaped register without declaring a
separate `memories:` entry.

`regType` also accepts the access types that IP-XACT, SystemRDL and UVM name. The generators build each
of them as `ext`, so the owning block implements the behavior, and the model, RTL, firmware header and
UVM register model are the same as for `regType: ext`.

| Value | Behavior |
| --- | --- |
| `wo` | Write sets the value; read returns 0 |
| `w1c` | Write 1 clears a bit; hardware sets it |
| `w1s` | Write 1 sets a bit; hardware clears it |
| `w1p` | Write 1 sends a one-cycle pulse; read returns 0 |
| `w1t` | Write 1 toggles a bit |
| `w0c` | Write 0 clears a bit |
| `w0s` | Write 0 sets a bit |
| `w0t` | Write 0 toggles a bit |
| `wc` | Any write clears all bits |
| `ws` | Any write sets all bits |
| `rc` | Read returns the value, then clears it |
| `rs` | Read returns the value, then sets all bits |
| `wrc` | Read and write; a read clears all bits |
| `wrs` | Read and write; a read sets all bits |
| `w1` | Only the first write after reset takes effect |
| `wo1` | Only the first write after reset takes effect; reads return 0 |

`rc`, `rs`, `wrc` and `wrs` cannot clear or set on read yet: `external_reg_if` has no read strobe,
so a read never reaches the owning block. `make db` refuses a `w1c` register wider than the register
bus, and an unknown `regType` stops with the list of accepted names.

The database keeps the name as written in the generated `accessType` field and sets `regType` to the
type the generators build. The [register specification](Register-Specification) shows the name as
written.

## Worst-case sizing

When the referenced structure or `wordLines` is parameterizable, address space is allocated from the
worst case: the structure's generated `maxBitwidth`, a constant's `maxValue`, or the largest value
bound across the variants of a pure block parameter. Authors should therefore always supply explicit
bounds. See [Parameterizable IP and Variants](6-Parameterizable-IP-And-Variants).

## Registers example

```yaml
registers:
  - {register: myReg,  regType: rw, block: blockB, structure: myRegSt, desc: example register}
  - {register: status, regType: ro, block: blockB, structure: statusSt, desc: status register}
  - {register: kick,   regType: ext, block: blockB, structure: kickSt, desc: write triggers activity}
  - register: lookupTable
    regType: memory
    block: lutCore
    structure: lutEntrySt
    addressStruct: lutAddrSt
    wordLines: 256
    desc: "Lookup table memory register"
```

## Automatic register handler generation

When a block owns one or more registers, **or** owns one or more memories with `regAccess: true`,
Arch2code automatically generates a register handler block for it and instantiates it inside that
block. The naming convention is controlled by `fileGeneration.regBlockNaming` in the project file, for
example `dma_controller` produces `dma_controller_regs` with instance `u_dma_controller_regs`, or
`dmaController` produces `dmaControllerRegs` with instance `uDmaControllerRegs` in a camel-case
project.

Never author a register handler block or its instance, and never set `isRegHandler` by hand.
Register-only blocks do receive a synthesizable handler.

# registerConnections

When a block owns a register whose value must be consumed by a contained instance, a
`registerConnections:` row forwards it down. This is also how a container block that owns
configuration registers distributes them to its children.

| Key | Required | Description |
| --- | --- | --- |
| `register:` | yes | Register name |
| `block:` | yes | Block that owns the register |
| `instance:` | yes | Contained instance that receives the register value |

```yaml
registers:
  - {register: rwD, regType: rw, block: blockB, structure: dRegSt, desc: A read/write register}

registerConnections:
  - {register: rwD, block: blockB, instance: uBlockD }
  - {register: rwD, block: blockB, instance: uBlockF0 }
```

This pattern, taken from `examples/mixed`, is the recommended approach when a container block owns a
configuration register. Do not invent a leaf block purely to hold the register.

# Register APIs

The SystemC model instantiates a `hwRegister` object, see
[hwRegister.h](https://github.com/arch2code/arch2code/blob/main/common/systemc/hwRegister.h).
Inside the model, the hardware register value is accessed directly, for example `myReg.m_val`.
Register access for firmware is handled automatically.

For the complete user-facing SystemC register API, see `SYSTEMC_API_USER_REFERENCE.md` in the
repository.

## External registers

The `registerEvent(sc_event *)` method attaches an `sc_event` to the register in order to capture
external writes, for example firmware writes.

```c++
void test(void)
{
   sc_event regWriteEvent("myRegWriteEvent");
   myReg.registerEvent(&regWriteEvent);
   while(true) {
      wait(regWriteEvent);
      // handle regWrite event ...
   }
}
```

RTL-side implementation of `ext`, `ro`, and `rw` registers is covered by the `rtl-registers` skill in
the repository.

# Memories

Memories are defined by a data structure, a number of rows, and the block they belong to. A memory may
additionally be made firmware accessible, in which case addresses are calculated automatically from
the address map.

## Keys

| Key | Required | Description |
| --- | --- | --- |
| `memory:` | yes | Name by which the memory is accessed |
| `block:` | yes | Block that contains the memory |
| `structure:` | yes | Structure used for every word line |
| `wordLines:` | yes | Number of rows; a literal, a constant, an `ipParameters` constant, or a pure block parameter |
| `addressStruct:` | yes | Structure or type used to index into the memory rows |
| `desc:` | yes | Description |
| `regAccess:` | no, defaults to `false` | Defines whether the memory consumes address space and is accessible through the register interface |
| `local:` | no, defaults to `false` | For memories that need to be in flops with fast array access |
| `memoryType:` | no, defaults to `dualPort` | One of `singlePort`, `dualPort`, `register` |
| `count:` | no, defaults to `1` | Defines arrays of memories |
| `offset:` | no, defaults to `0` | Modifies address generation within register space |
| `ports:` | no | Named ports on the memory, used by `memoryConnections` |

`decodeSize` and `isParameterizable` are generated metadata and must not be authored.

`regAccess: true`, with `local:` absent, is the single switch that makes a memory firmware accessible.
No custom streaming or load interface is needed. Setting it triggers generation of the block's
register handler, exactly as declaring a register does, and requires that the owning instance is
served by a router. See [Address Space and Register Decode](5-Address-Space-And-Register-Decode).

## Memories example

```yaml
memories:
  - {memory: myName, block: blockA, structure: aMemSt, wordLines: MEMORYA_WORDS, addressStruct: aMemAddrSt, regAccess: true, desc: "memory access from cpu"}
  - memory: fifoStorage
    block: fifo
    structure: fifoEntrySt
    addressStruct: fifoAddrSt
    wordLines: 16
    desc: "FIFO storage in flops"
    local: true
```

# memoryConnections

`memoryConnections:` associates a memory port with a contained instance, allowing an instance to access
a memory owned by its container.

| Key | Required | Description |
| --- | --- | --- |
| `memory:` | yes | Memory name |
| `block:` | yes | Block that owns the memory |
| `port:` | yes | Memory port name, which must be declared in the memory's `ports:` list |
| `instance:` | no | Contained instance that accesses the memory through this port |

# Address generation for registers and memories

Within a block, registers and memories consume space in the block-level address scheme. Memories
consume space based on a power-of-two rounded number of bytes per word line, subject to a minimum; a
five-byte word line therefore consumes eight bytes per word line. Registers consume space based on
their size, similarly rounded.

The ordering, alignment, and rounding policy is set once for the project by the `addressObjects:`
section of the project file. See [YAML Project File](1-Yaml-Project-File).

# SystemC memory APIs

The generators instantiate a `hwMemory` object, as defined in
[hwMemory.h](https://github.com/arch2code/arch2code/blob/main/common/systemc/hwMemory.h).
The memory can be accessed in several ways from the SystemC code.

```c++
template <class MEM_DATA>
class hwMemory : public memBase
{
public:
    hwMemory(const char * hierarchicalName_, const char * memName_, memories &memories_, uint64_t rows_, hwMemoryType memType_ = HWMEMORYTYPE_NORMAL);
    constexpr int _size(void);
    MEM_DATA& operator[] (uint64_t index);
    MEM_DATA read(uint64_t index);
    void write(uint64_t index, MEM_DATA val);
    void writeNoDelay(uint64_t index, MEM_DATA val);
    void setTimed(uint64_t nsec, timedDelayMode mode);
    MEM_DATA readRMW(uint64_t index, uint64_t magicNumber);
    void lock(uint64_t index, uint64_t magicNumber);
    void writeRMW(uint64_t index, MEM_DATA val);
    void releaseRMW(uint64_t index);
    MEM_DATA * data(void); // return pointer to memory - not for model access
    std::string name(void); // get the memory name
    void configureSynch(std::string synchLockNameBase, std::function<std::string(const arraySynchRecord &value)> prt);
    void statusPrint(void);  // useful debug info on assert
}
```

### Untimed backdoor access

The bracket operators directly access the memory. They are available for debug and logging purposes
and should not be used for real model access.

### read()

Non-locking access to memory.

### write()

Non-locking access to memory.

### readRMW()

Performs a read, obtaining a row lock.

### writeRMW()

Performs a write, releasing the row lock.

### releaseRMW()

Releases the row lock without a write.

### writeNoDelay()

For datapath memories without any delay.

### lock()

Obtains a row lock.

### configureSynch()

Sets up the memory for locking access. A print function may be supplied to provide readable output for
the row access, allowing the row being accessed to be printed with more meaningful information than a
row number.
