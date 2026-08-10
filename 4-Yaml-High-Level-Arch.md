# Overview

These are the high level elements of an architectural definition in Arch2code and are defined in the
YAML files: blocks, instances, connections, and connection maps.

# Blocks

Blocks are the basic architectural container of behaviour. A block contains registers, memories, ports,
and instances. Ports are normally extrapolated from the connections defined, although a block may also
declare them explicitly. Blocks are instantiated through instances, and there may be multiple instances
of a block.

As a good architectural rule, a block should be considered either as a hierarchical block containing
only instances of other blocks — a container block — or as a design block.

## Keys

| Key | Required | Description |
| --- | --- | --- |
| `block:` | yes | Name of block and class definition (the mapping key) |
| `desc:` | yes | Description |
| `hasRtl:` | no, defaults to `true` | Generate a SystemVerilog file with `--newmodule` |
| `hasMdl:` | no, defaults to `true` | Generate a model definition file |
| `hasVl:` | no, defaults to `false` | Generate a Verilator wrapper with `--newmodule` |
| `hasTb:` | no, defaults to `false` | Generate a standalone testbench |
| `params:` | no | Names of the block parameters that can be bound per variant |
| `ports:` | no | Explicit port map, keyed by port name |
| `addressBlock:` | no | Marks the block as a register-bus router (decoder) |
| `registerPorts:` | no | Declares a reusable IP leaf's own register-bus port |
| `dir:` | no | Overrides the output directory for this one block |
| `isRegHandler:` | generated | Set automatically on generated register handler blocks; never author it |

`blockID`, `maxAddress`, `isParameterizable`, `defaultConfig`, and `configContext` are generated
metadata and must not be authored.

## Implementation flags

- `hasRtl: true` generates a SystemVerilog module skeleton.
- `hasMdl: true` generates a SystemC model skeleton, which since release 2.0 is a single C++20 module
  interface unit, `<block>.cppm`, rather than a `.h` and `.cpp` pair.
- `hasVl: true` generates the Verilator wrappers. This is recommended for user-authored blocks that
  have `hasRtl: true`. The default is `false`, so it must be set explicitly.
- `hasTb: true` generates the testbench artifacts. Set it on the **device under test** block, not on
  the `_tb` wrapper block.

**RTL hierarchy is closed.** If a parent block has `hasRtl: true`, every block instantiated inside it
must also have `hasRtl: true`. A `hasRtl: false` child is valid only under a model-only parent;
otherwise the generated RTL instantiates modules that do not exist.

## ports:

Optional in general, and recommended for parameterizable blocks so that the block's reusable YAML
declares its own external contract. The map is keyed by port name, and each entry names an `interface:`
visible in the block's YAML context and a `direction:` of `src` or `dst` from the block's point of
view.

```yaml
blocks:
  streamFilter:
    desc: "Filter with explicit ports"
    ports:
      inData:  {interface: streamIf, direction: dst}
      outData: {interface: streamIf, direction: src}
```

## addressBlock: and registerPorts:

These keys replace the release 1.x project-wide `addressControl.yaml`. A router block declares
`addressBlock:`; a reusable IP leaf declares `registerPorts:`. The two are mutually exclusive on one
block. Both are documented in
[Address Space and Register Decode](5-Address-Space-And-Register-Decode).

```yaml
blocks:
  apbDecode:
    desc: The block to decode apb addresses
    addressBlock:
      addressGroup: top
      addressIncrement: 0x01000000
      maxAddressSpaces: 16
      varType: addr_id_top
      enumPrefix: ADDR_ID_TOP_
      upstreamPort: apbReg
      registerDecoderPort: apbReg
```

## params:

Names the block parameters that are bound per variant under the top-level `parameters:` section. A
parameterizable block is emitted once as a `template<typename Config>` class in C++ and as a
parameterized module in SystemVerilog. See
[Parameterizable IP and Variants](6-Parameterizable-IP-And-Variants).

## Blocks example

```yaml
blocks:
  mixed:
    desc: The top most block
    hasVl: true
    hasMdl: true
    hasTb: true
  mixed_tb:
    desc: Testbench container for mixed
    hasVl: false
    hasMdl: false
    hasTb: false
    hasRtl: false
  cpu:
    desc: A RISC-V CPU model
    hasRtl: false
  blockF:
    desc: The block named F
    params: [bob, fred]
    hasVl: true
```

# Instances

Instances create blocks within the hierarchy. The block definition defines what an instance is; the
instance defines where it is in the hierarchy, and with which parameters.

## Keys

| Key | Required | Description |
| --- | --- | --- |
| `instance:` | yes | Instance name (the mapping key) |
| `instanceType:` | yes | The block this is an instance of |
| `container:` | yes | The block that is the parent of the instance |
| `variant:` | no | Selects a variant of a parameterizable block |
| `inheritContainerParam:` | no, defaults to `false` | Types the instance with the container block's active `Config` instead of a variant selector; mutually exclusive with `variant:` |
| `addressGroup:` | required for routed leaves | Names the serving router's `addressBlock.addressGroup` |
| `addressMultiples:` | no, defaults to `1` | Consumes multiple address increments, for blocks with large memories |
| `instGroup:` | no | Names an `instanceGroups:` entry from the project file, for ID enumeration |
| `count:` | no, defaults to `1` | Number of instances; not fully supported yet |
| `offset:` | no, defaults to `0` | Overrides address generation; not recommended |
| `color:` | no | Colour hint for diagrams |

`addressID` and `instID` are assigned by the generator; any value written in the YAML is overridden.

The top level instance is self-referential: its `container` and `instanceType` are the same block.

Instance naming conventionally prefixes with `u` or `u_`, matching the project's naming style.

## Instances example

```yaml
instances:
  mixed_tb:
    container: mixed_tb   # self reference for the top instance
    instanceType: mixed_tb
    instGroup: top
  u_mixed:    {container: mixed_tb, instanceType: mixed,     instGroup: top}
  uCPU:       {container: mixed_tb, instanceType: cpu,       instGroup: top, color: pink}
  uAPBDecode: {container: mixed,    instanceType: apbDecode, instGroup: top}
  uBlockA:    {container: mixed,    instanceType: blockA,    instGroup: top, addressGroup: top}
  uBlockF0:   {container: blockB,   instanceType: blockF,    instGroup: top, variant: variant0}
  uBlockF1:   {container: blockB,   instanceType: blockF,    instGroup: top, variant: variant1}
```

> **Removed in 2.0.** The instance key `addressMap:` no longer exists. A leaf now selects its serving
> router with `addressGroup:` alone. `make migrate` removes the obsolete key.

# parameters

The top-level `parameters:` section binds concrete values to a block's declared `params:`, keyed first
by block and then by variant.

```yaml
parameters:
  blockF:
    variant0:
      bob: BOB0
      fred: 0
    variant1:
      bob: BOB1
      fred: 1
```

Every variant must bind all of the block's declared parameters; there is no default fill for an omitted
parameter. Binding identity is keyed by block, variant, and parameter, so two different blocks may each
declare a parameter of the same name without collision. See
[Parameterizable IP and Variants](6-Parameterizable-IP-And-Variants).

# Connections

Connections are how different instances in a design communicate. A connection is based on an interface
definition and indicates how one instance communicates with another. Connections must be defined
between instances that share a common container. Hierarchical connections require connection maps
through the hierarchy.

## Keys

| Key | Required | Description |
| --- | --- | --- |
| `interface:` | yes | The interface definition used for the connection |
| `src:` | yes | Instance that drives the interface |
| `dst:` | yes | Instance on the receiving end of the interface, which is the responder |
| `name:` | no | Overrides the interface name; used for disambiguation when multiple connections use the same interface |
| `srcport:` | no | Forces the source port name, allowing it to differ at each end |
| `dstport:` | no | Forces the destination port name, allowing it to differ at each end |
| `interfaceName:` | no | Forces the interface instance name in the hardware case, or the channel name in SystemC |
| `maxTransferSize:` | no | For multi-cycle operation; overrides the interface definition |
| `tracker:` | no | Indicates that the interface sees the first or last use of a tracker tag, so the interface manages the tracker rather than raising an error |

The typical use case for `srcport:` and `dstport:` is a common block instantiated multiple times to
drive an interface, where the other end arbitrates between them.

`tracker:` accepts `alloc`, `dealloc`, `allocReq`, `deallocReq`, `allocAck`, or `deallocAck`. The use
case is to automate the tracker where the hardware implementation performs the allocation or
deallocation.

## Naming precedence

| Generated name | Precedence, first found wins |
| --- | --- |
| Source port | `srcport` → `name` → `interface` |
| Destination port | `dstport` → `name` → `interface` |
| Interface instance or channel | `interfaceName` → `srcport` → `name` → `interface` |
| Internal port through a connection map | `instancePort` when specified |

# connectionMaps

Connection maps create a hierarchical connection. Where a connection is defined between two instances,
a mapping of that connection to a lower level in the hierarchy can be made to an instance defined
within the block.

## Keys

| Key | Required | Description |
| --- | --- | --- |
| `interface:` | yes | The interface definition; must match the connection definition |
| `block:` | yes | The block that is the container of the instance where the higher level interface is |
| `direction:` | yes | Whether this hierarchical mapping is for a source or destination port, `src` or `dst` |
| `instance:` | yes | The instance the remapping goes to |
| `name:` | no | Must match the connection definition when used there |
| `port:` | no | Must match `srcport` or `dstport` in the connection definition |
| `instancePort:` | no | Defines the port name in the target instance |

```yaml
instances:
  uCPU:         {container: top,        instanceType: cpu}
  uSomeRapper:  {container: top,        instanceType: someRapper}
  uAPBDecode:   {container: someRapper, instanceType: apbDecode}

connections:
  - {interface: apbReg, src: uCPU, dst: uSomeRapper}

connectionMaps:
  - {interface: apbReg, block: someRapper, direction: dst, instance: uAPBDecode, instancePort: apbReg}
```

Note that the register-bus fan-out below the primary router is synthesized. Do not author connection
maps for it. See [Address Space and Register Decode](5-Address-Space-And-Register-Decode).

# Connection and connectionMap example 1

Here is a visual representation of a simple `connections:` entry with a `connectionMap:`.
More examples can be found in the examples directory.

```yaml
blocks:
  top:   {...}
  adam:  {...}
  bob:   {...}
  colin: {...}

instances:
  u_top:   {container: top,   instanceType: top}
  u_adam:  {container: top,   instanceType: adam }
  u_bob:   {container: top,   instanceType: bob  }
  u_colin: {container: adam,  instanceType: colin}

connections:
  - {interface: xxx, src: u_bob, dst: u_adam}

connectionMaps:
  - {interface: xxx, block: adam, direction: dst, instance: u_colin}
```

![Connection2](images/a2c_connection.png)

# Connection and connectionMap example with named ports

Here is a visual representation of a more complex `connections:` entry with a `connectionMap:`.
Note that the port definition in `connectionMap` must match the connection port specification.

```yaml
blocks:
  top:   {...}
  adam:  {...}
  bob:   {...}
  colin: {...}

instances:
  u_top:   {container: top,   instanceType: top}
  u_adam:  {container: top,   instanceType: adam }
  u_bob:   {container: top,   instanceType: bob  }
  u_colin: {container: adam,  instanceType: colin}

connections:
  - {interface: xxx, src: u_bob, srcport: dave, dst: u_adam, dstport: eric}

connectionMaps:
  - {interface: xxx, block: adam, direction: dst, port: eric, instance: u_colin, instancePort: fred}
```

<img alt="a2c connection2" src="https://github.com/user-attachments/assets/c78c0d7b-4546-47a4-bdb0-68f833c6a876" />

# Cross-interface binds and thunkers

Where a connection's parent interface differs from the child block's own declared port interface —
including the case where each side carries a different per-variant `Config` type — the generator emits
a *thunker* to bridge the two. The thunker is driven by the interface definition: a protocol with no
structure parameters, such as `notify_ack`, produces no thunker.

Cross-parameter connections must be structurally compatible: the same interface meta-protocol, the same
structure list and `structureType` ordering, the same field names and ordering, exact active field-width
agreement under the bound variants, and matching active packed bit positions. Keep cross-parameter binds
on the consumer's destination side. See
[Parameterizable IP and Variants](6-Parameterizable-IP-And-Variants) and
`STRUCTURES_AND_DATA_TYPES_REFERENCE.md`.
