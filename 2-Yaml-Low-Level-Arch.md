# Overview

The low level architectural components are the building blocks for the design. They are defined in
dependency order: constants, then types, then structures, then interfaces.

For the definitive representation contract — how a YAML type or structure maps to a generated
SystemVerilog packed struct and to generated SystemC storage, including `_bitWidth`, `_byteWidth`,
`_packedSt`, pack and unpack behaviour, field ordering, and thunkers — see
`STRUCTURES_AND_DATA_TYPES_REFERENCE.md` in the repository. This page is an authoring reference and
does not duplicate those semantics.

Parameterizable constants and types, declared under `ipParameters:`, are covered in
[Parameterizable IP and Variants](6-Parameterizable-IP-And-Variants).

# Constants

Constants are needed for all platforms, as well as for architectural definitions within Arch2code YAML
files.

A constant is either a discrete value or is calculated from other constants. For discrete values the
`value:` key is used. For calculated values the `eval:` key is used. To reference another defined
constant, the name is prefixed with **$**. Enum values may also be referenced in this manner.

> **Breaking change in 2.0.** `eval:` expressions are no longer Python. They are a frozen
> SystemVerilog integer constant-expression subset. `.bit_length()` becomes `$clog2(...)`, and floor
> division `//` becomes `/`, which truncates toward zero. See [Eval Expressions](8-Eval-Expressions)
> for the complete grammar. `make migrate` converts legacy expressions automatically, except for
> real-valued expressions, which must be converted by hand.

## Keys

| Key | Required | Description |
| --- | --- | --- |
| `value:` | one of `value:` or `eval:` | Discrete value |
| `eval:` | one of `value:` or `eval:` | Expression evaluated to produce the value |
| `desc:` | yes | Description, used in generated documentation and comments |
| `maxValue:` | for direct parameterizable constants | Worst-case value used for invariant sizing |
| `isParameterizable:` | no, defaults to `false` | Marks the constant as parameterizable |
| `valueType:` | no, defaults to `uint` | One of `uint`, `int`, `real` |

`maxValue` must be greater than or equal to the nominal `value`. For an `eval:` constant that
references a parameterizable constant, `maxValue` is derived automatically and must not be written by
hand. `evalCanonical` is a generated field that stores the canonical serialization of the parsed
expression; it is not authored.

## Constants example

```yaml
constants:
  BYTE_MAX:  {value: 0xFF, desc: "Example maximum value of a byte"}
  BYTE_LOG2: {eval: "$clog2($BYTE_MAX + 1)", desc: "Example number of bits in a byte"}
  BUFFER_SIZE: {value: 1024, desc: "Buffer size in words"}
  BUFFER_ADDR_WIDTH: {eval: "$clog2($BUFFER_SIZE)", desc: "Address width for the buffer"}
  ENTRIES_PER_LINE: {eval: "$HORIZONTAL_SIZE / $PIXELS_PER_CLOCK", desc: "Entries per line"}
```

# Types and enums

Types are used on all platforms as a building block for data structures. A type has a fixed bit width.
Types are also used to create enums.

There may be two sections, `types:` and `enums:`. There is no functional difference; the second name
exists so that some types may be declared before the `constants:` section and some after, in case of
dependencies.

## Keys

| Key | Required | Description |
| --- | --- | --- |
| `desc:` | yes | Description |
| `width:` | yes for non-enum types | Number of bits; a number or the name of a constant |
| `widthLog2:` | alternative to `width:` | Bit width needed for values up to the referenced size |
| `widthLog2minus1:` | alternative to `width:` | Bit width needed to index `0..N-1` |
| `enum:` | no | List of enum entries; the width is calculated automatically |
| `isSigned:` | no, defaults to `false` | Generates a signed type |
| `maxBitwidth:` | for direct parameterizable types | Worst-case bit width |
| `isParameterizable:` | no, defaults to `false` | Marks the type as parameterizable |

Width is mandatory for non-enum types; omitting it is an error. For enum types the width is calculated
from the largest enum value.

## enum entries

Each enum entry has:

- `enumName:` — the name of the enum value;
- `value:` or `eval:` — the value;
- `desc:` — the description.

For the SystemC platform, print functions are generated to print an enum as its name.

## Types example

```yaml
types:
  byteT:
    width: BYTE_LOG2
    desc: Example byte size
  validT:
    desc: Example enum, bit width automatically calculated from the enum
    enum:
      - {enumName: VALID_VALID,   desc: Entry is valid,   value: 1}
      - {enumName: VALID_INVALID, desc: Entry is invalid, value: 0}
  wordT:
    desc: Example word size
    width: WORD_LOG2
  signedOffsetT:
    width: 12
    isSigned: true
    desc: Example signed offset
  bufferIndexT:
    widthLog2minus1: BUFFER_SIZE
    desc: Example index able to address 0..BUFFER_SIZE-1
```

# Variables

Variables are an optional convenience feature that names something used repeatedly in structures.

```yaml
variables:
  byte:
    type: byteT
    desc: example var name
```

# Structures

Structures are the highest-level data structure element. Higher-level architectural objects typically
use structures in their definition.

## Basic use

A structure definition is a list of member names, each followed by a definition of the type and
description. Every item must have a `varType:`, a `subStruct:`, or a name that corresponds to a
predefined variable.

Field order is hardware-significant. The first YAML field is the most significant side of the
generated SystemVerilog packed struct.

## Field keys

| Key | Description |
| --- | --- |
| `varType:` | A predefined type |
| `subStruct:` | A previously defined structure, nested into this one |
| `arraySize:` | Defines an array; a number or a predefined constant |
| `desc:` | Description |
| `align:` | Optional alignment for the field, defaults to `0` (no explicit alignment) |
| `generator:` | Passes a parameter to the template files, see below |

`entryType` is derived automatically. Structure-level `width`, `maxBitwidth`, and `isParameterizable`
are generated metadata and must not be written by hand.

A structure becomes parameterizable automatically when any field uses a parameterizable type, a
parameterizable sub-structure, or a parameterizable `arraySize` constant.

## generator tags

| Tag | Meaning |
| --- | --- |
| `address` | Marks the field as an address; consumed by register-bus generation |
| `data` | Marks the field as data; consumed by register-bus generation |
| `register` | Marks the structure as having additional optional generated register functionality |
| `tracker(xxx)` | Links the field to the `xxx` tracker object, so that an interface can log additional context and perform automated checking. See [Trackers](Trackers) |
| `tracker(length)` | The special length tracker, indicating that the field is a length field; used by the `header_size` multi-cycle mode |

## Structures example

```yaml
structures:
  exampleSt:
    byte: {}
    otherBytes: {varType: byteT, arraySize: 2, desc: "Example array of bytes"}
    myWord:     {varType: wordT, desc: "Example word"}
    valid:      {varType: validT, desc: "Example valid bit"}
  nestedSt:
    byte: {}
    example: {subStruct: exampleSt, desc: "Example nested structure"}
  apbAddrSt:
    address: {varType: apbAddrT, generator: address, desc: "APB address"}
  apbDataSt:
    data:    {varType: apbDataT, generator: data, desc: "APB data"}
  commandSt:
    cmdid:  {varType: cmdidT,  generator: tracker(cmdid), desc: "Tracked command ID"}
    length: {varType: lengthT, generator: tracker(length), desc: "Transfer length"}
```

# Encoders

Encoders describe how several ranges of values are packed into a single encoded value. All encoded
items are a power of two in size, but different items may have different sizes. The generator sorts
items into descending size order for efficient encoding, and creates the encoded type, an enumeration
that distinguishes the items, and base constants for each item.

## Keys

| Key | Required | Description |
| --- | --- | --- |
| `desc:` | yes | Description |
| `encoderType:` | yes | Name of the type that holds an encoded value; the type is created in the `types` section |
| `encoderTypeDesc:` | yes | Description of the generated encoder type |
| `encoderTypeWidth:` | yes | Width of the generated encoder type; a number or a constant |
| `zeroBased:` | no, defaults to `true` | When `false`, encoded values are placed at the end of the number range |
| `enumType:` | no | Type name for the item-selector enum; defaults to the encoder name plus `keyTypeT` |
| `enumPrefix:` | no | Prefix for enum values; defaults to the encoder name plus `KEY_TYPE_` |
| `enumDesc:` | no | Description of the item-selector enum |
| `baseConstPrefix:` | no | Prefix for the base constant of each item |
| `extendedRangeItem:` | no, `zeroBased: false` only | Allows specification of values outside the encoded range |
| `extendedRangeDesc:` | no, `zeroBased: false` only | Description of the extended range item |
| `items:` | yes | The encoded items |

Each item has `desc:`, `varName:`, and `numBits:`. The fields `totalBits`, `itemOrder`,
`encodingValue`, and `encodeMax` are filled in by the generator.

## Encoders example

```yaml
encoders:
  tag:
    desc: "Tag Encoder"
    encoderType: tagT
    encoderTypeWidth: NUM_TAGS_LOG2
    encoderTypeDesc: Read Tag
    enumType: tagTypeT
    enumPrefix: TAGTYPE_
    enumDesc: type of tag for encode
    baseConstPrefix: TAGBASE_
    items:
      firstTag:  { numBits: NUM_FIRST_TAGS_LOG2,  desc: "Tag type 1", varName: firstTag }
      secondTag: { numBits: NUM_SECOND_TAGS_LOG2, desc: "Tag type 2", varName: secondTag }
      thirdTag:  { numBits: NUM_THIRD_TAGS_LOG2,  desc: "Tag type 3", varName: thirdTag }
```

# Interfaces

Interfaces define the protocol and data structure used to communicate between instances. A list of
structures defines the data used by the interface protocol.

## interfaceType:

The interface type is selected with the `interfaceType:` key and must name an `interface_defs` entry.
The definitive list is the set of interface definition files under `$a2c/interfaces/`, which the base
configuration loads into every project through `systemFiles:`.

### Control interface protocols

The four basic control interfaces are defined by the direction of data transfer. These interfaces are
blocking, requiring a request and a response even when there is no data transfer. The handshake takes
a clock cycle.

| Interface | Data out | Data in | structureTypes |
| --- | --- | --- | --- |
| `push_ack` | Yes | No | `data_t` |
| `req_ack` | Yes | Yes | out: `data_t`, in: `rdata_t` |
| `pop_ack` | No | Yes | `rdata_t` |
| `notify_ack` | No | No | none |

### Other interface protocols

| Interface | Description | structureTypes |
| --- | --- | --- |
| `rdy_vld` | Data transfer; data can be transferred every clock cycle | `data_t` |
| `apb` | Standard APB interface, for register access; marked `addressBus` | `addr_t`, `data_t` |
| `axi_read` | Standard AXI4 read | `addr_t`, `data_t` |
| `axi_write` | Standard AXI4 write | `addr_t`, `data_t`, `strb_t` |
| `axi4_stream` | AXI4-Stream | `tdata_t`, and optionally `tid_t`, `tdest_t`, `tuser_t`; `tstrb_t` and `tkeep_t` are derived |
| `status` | Non-transactional data; allows multiple destinations | `data_t` |
| `memory` | Memory access | `addr_t`, `data_t` |
| `external_reg` | External register access | `data_t` |
| `raw` | Raw signals for custom protocols | `data_t` |

The `apb` definition carries `addressBus: true`. Only an interface whose type is an address bus may be
named by a router's `addressBlock.upstreamPort` or by a leaf's `registerPorts:` entry. See
[Address Space and Register Decode](5-Address-Space-And-Register-Decode).

The `status`, `memory`, and `external_reg` definitions carry `mappedFrom:` lists, which is how the
register generation maps `ro`, `rw`, `ext`, and `memory` register types onto concrete protocols. Every
other access type is built as `ext`.

## structures:

The `structures:` key contains a list of the structures used by the interface.

- `structure:` — the structure used;
- `structureType:` — how the structure maps to the interface usage. Valid values are the parameters
  declared by the chosen `interface_defs` entry, as listed in the tables above.

The common structure types are:

| Type | Description |
| --- | --- |
| `data_t` | Outbound data |
| `rdata_t` | Return data |
| `addr_t` | Address |
| `strb_t` | Strobe data |

## maxTransferSize:

Provides architectural context to a data transfer interface. It is supported by `axi_read`,
`axi_write`, `axi4_stream`, and `rdy_vld`. This value may be overridden per connection.

## multiCycleMode:

For modelling purposes, where multi-cycle interfaces are used for data transfer. The transfer remains
transactional, so the model must provide information about what the transaction is. This also reduces
logging output.

| Mode | Description |
| --- | --- |
| `fixed_size` | The transaction size is fixed, based on `maxTransferSize` |
| `api_list_size` | The model provides a per-transaction size through the write API or the `push_context()` API on the read side. Both source and destination modelling code should provide the size, because either end may be RTL rather than SystemC. If not provided, the behaviour collapses to clock-by-clock |
| `api_list_tracker` | The tracker associated with the interface provides the length context |
| `header_size` | The size comes from a structure field carrying `generator: tracker(length)` |
| `header_tracker` | The tracker tag comes from a structure field carrying `generator: tracker(xxx)` |

## trackerType:

Names a valid tracker in the design. For cases where the tracker value comes from the header, this
field is optional.

## Interfaces example

```yaml
interfaces:
  myFirstInterface:
    interfaceType: rdy_vld
    desc: "Replace this with your own definition"
    structures:
      - {structure: nestedSt, structureType: data_t}
  apbReg:
    interfaceType: apb
    desc: "Register bus"
    structures:
      - {structure: apbAddrSt, structureType: addr_t}
      - {structure: apbDataSt, structureType: data_t}
  axiDatapathWr:
    interfaceType: axi_write
    desc: "AXI Write interface for datapath"
    multiCycleMode: api_list_size
    maxTransferSize: 256   # for AXI this is the number of beats
    structures:
      - {structure: axiDataBusSt, structureType: data_t}
      - {structure: axiAddrSt,    structureType: addr_t}
      - {structure: axiStrobeSt,  structureType: strb_t}
```

# specialStructures

`specialStructures` declares a structure derived from a base structure, used where the generators need
a distinguished variant of an existing structure. Each entry names the derived `structure:` and its
`baseStruct:`. This section is consumed by the SystemC generator and is rarely authored directly.
