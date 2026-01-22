# Overview
The low level architectural components are the building blocks for the design
# Constants
Constants are needed for all platforms, as well as architectural definitions within arch2code yaml files.

Constants are either discrete values themselves or calculated from other constants. For discrete values, 
the `value:` key is used. For values calculated from other constants the `eval:` key is used. To reference 
another defined constant, the name is prefixed by **$**. The eval statement will accept any valid Python statement.
Note that `/` will create floating point numbers causing problems - use `//` integer divide if needed.

Note that enum values can also be referenced in this manner

## Constants Examples
```yaml
constants:
  BYTE_MAX:  {value: 0xFF, desc: "Example Maximum value of a byte"}
  BYTE_LOG2: {eval: "($BYTE_MAX).bit_length()", desc: "Example Number bits in a byte"}
  WORD_LOG2: {eval: "((2^16)-1).bit_length()", desc: "Example word size"}
```
# Types / enums
Types are used in all the platforms as a building block for data structures. Types are defined to 
have a fixed bit width. Types are also used to create enums.
There can be two types sections - one called `types:` and one called `enums:`
There is no functional difference, this is just to allow specifying some types before the `constants:` section
and some after in case there are any dependencies

## width:
The `width:` field defines the number 
of bits and can either be a number or a predefined constant.

## enums:
For the SystemC platform, there are generated print functions to print an enum as the enum name
### enumName:
This is the name of the enum
### value:
The value

## Types Examples 
```yaml
types:
  byteT:
    width: BYTE_LOG2
    desc: Example byte size
  validT:
    desc: Example enum Valid bit-width automatically calculated from enum
    enum:
      - {enumName: VALID_VALID,   desc: Entry is valid,   value: 1}
      - {enumName: VALID_INVALID, desc: Entry is invalid, value: 0}
  wordT:
    desc: Example word size
    width: WORD_LOG2
```
# Variables
Variables are an optional convenience feature to create a name for something that is used multiple times in structures. 

```yaml
variables:
  byte:
    type: byteT
    desc: example var name
```

# Structures
Structures are the highest-level data structure element. Higher-level architectural objects typically 
use structures in there definition.
## Basic use
Structure definitions are a list of member names followed by a definition of the type and description. 
If there is no type definition and it matches a named variable that it used. For every item either
the item should have a `varType:`, `subStruct`, or correspond to a predefined variable
## varType:
The `varType:` key is used to specify a predefined type. 
## subStruct
`subStruct:` references a previously defined structure. 
## arraySize:
An optional key `arraySize:` defines an array, and the value can be a number or a predefined constant.
## Generator:
There are some additional optional keys that may be specified in the variable definition. `generator:` allows passing of parameters to the template files.
### Tracker
`generator: tracker(xxx)` allows the automatic linkage of a field in the structure to the `xxx` tracker object. This allow the logging of additional context information in an interface. See tracker. For this automated usage the variable that identifies the tracker value internal to the structure must be identified to the system.
### Register
`generator: register` on any of the fields identifies that this structure has additional optional generated functionality 
## Structures Examples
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

```
# Interfaces
Interfaces define the protocol and data structure used to communicate between instances. 
A list of structures is used to define the data used in the interface protocols

## interfaceType:
There are several interface types supported. The complete list can be found in the `schema.yaml`
The interface type is defined using the `interfaceType:` key. For a given interface type, data structures need to be defined for the different protocol pieces 
### Control interface protocols
The four basic control interfaces are defined based on the direction of data transfer. 
These interfaces are blocking, requiring a request and response,  even if there is no data transfer. 

| Interface     | Data out | Data in  | structureTypes |
| ------------- | -------- | -------- | ----- |
| push_ack      | Yes      | No       | data_t |
| req_ack       | Yes      | Yes      | out: data_t <br> in: rdata_t |
| pop_ack       | No       | Yes      | rdata_t |
| notify_ack    | No       | No       | N/A |

For the control interface protocols, The handshake takes a clock cycle.

### Other interface protocols

| Interface | Description      | structureTypes |
| --------- | ---------------- | ----- |
| rdy_vld   | Data transfer. Data can be transferred every clock cycle | data_t |
| apb       | Standard APB interface, for register access etc | data: data_t<br>addr: addr_t |
| axi_read  | Standard AXI4 read | data: data_t<br>addr: addr_t |
| axi_write | Standard AXI4 write | data: data_t<br>addr: addr_t<br>strobe: strb_t |
| status    | For non-transactional data | data_t |

## structures:
The structures key contains a list of the various structures used in the interface
### structure:
Specifies which structure is used for the interface
### structureType:
Specifies how the strucure maps to the interface usage
There are 4 types of data transfer supported in interfaces, indicated by the `structureType:`

| type   | Description   |
| ------ | ------------- |
|data_t  | outbound data |
|rdata_t | return data   |
|addr_t  | address       |
|strb_t  | strobe data   |

## maxTransferSize
`maxTransferSize:` is used to provide architectural context to a data transfer interface 
and is supported by axi_read, axi_write and rdy_vld
## multiCycleMode
For modelling purposes, where multi-cycle interfaces are used for data transfer. The transfer 
still is transactional. This means the model needs to provide information on what the transaction is. 
This also effects (and reduces) logging output
### fixed_size
The transaction size is fixed based on maxTransferSize
### api_list_tracker
If a tracker is associated with an interface, the tracker can provide the length context
### api_list_size
The model provides a transaction-by-transaction size via the write API or the `push_context()` 
API on the read side. Note that both source and destination modelling code should provide the size 
for the transaction. Both sides provide this information as either end may be RTL not systemC. 
Note if not provided, it collapses to a clock-by-clock mode

## Interfaces Example
```yaml
interfaces:
  myFirstInterface:
    interfaceType: rdy_vld
    desc: "Replace this with your own definition"
    structures:
      - {structure: nestedSt, structureType: data_t}
  axiDatapathWr:
    interfaceType: axi_write
    desc: "AXI Write interface for datapath"
    multiCycleMode: api_list_size
    maxTransferSize: 256 #for axi this is number of beats
    structures:
      - {structure: axiDataBusSt, structureType: data_t}
      - {structure: axiAddrSt,    structureType: addr_t}
      - {structure: axiStrobeSt,  structureType: strb_t}
```