# Overview

Arch2code manages all the addresses used in the system. In release 2.0 the address decode hierarchy is
declared **on the blocks themselves**, and only the reusable address *policy* lives in the project file.
The release 1.x project-wide `addressControl.yaml` has been removed; its loader and validator are
deleted, and the file is read only by the migration tool. See
[Migrating to 2.0](10-Migrating-To-2.0).

Address generation works in two parts:

- **Within a block** — registers and memories with `regAccess: true` consume space in the block-level
  address scheme. Ordering, alignment, and rounding are set by `addressObjects:` in the project file.
- **Across the design** — each router allocates an address increment per served instance. The gross
  allocation is declared, not inferred: a block must be identified as requiring address space, and the
  number of address space multiples is declared and checked.

Address generation also creates enumerations and address-ID types that can be used in the design.

# The mental model

- A **router**, historically called the decoder, is a block that declares `addressBlock:`. Its RTL is
  **generated** from the `apbDecodeModule` template and is scaffolded by `make newmodule`, which
  selects that template automatically because the block carries `addressBlock:`. Decode logic, demuxes,
  and top-level decoders are never hand-written.
- A **routed leaf** is a block that owns `registers:`, owns memories with `regAccess: true`, or declares
  `registerPorts:`. The framework synthesizes its register handler block and the router-to-leaf dispatch
  connection.

The single most important rule:

> A router serves the other instances in its **own container**, that is its siblings, and nested
> routers. It never decodes its own container block.

The question to ask is therefore not "container or leaf" but "is this block served by a sibling or
parent decoder?". A block that owns registers is perfectly valid as long as some *other* decoder
dispatches to it.

# The decision rule

A block that owns registers or `regAccess` memories is a routed leaf, and a decoder must dispatch to it
either from the same container, as a sibling router, or from a parent, in which case the block is itself
a routed leaf of that parent.

- **A container block may own registers or memories**, provided none of its contained leaves needs its
  own register-decode block. The container is then simply a routed leaf served by a sibling or parent
  decoder, and it forwards its own register values to sub-blocks with `registerConnections:`. This is
  the common configuration-register pattern, shown by `examples/mixed`. Do not invent a leaf block
  purely to hold the register.
- **If a contained leaf does need a register-decode block**, instance a decoder inside the container to
  serve that leaf; the container becomes a decoder host. A decoder host that *also* owns registers is
  the nested-router case: the container must itself be a routed leaf of a parent decoder, giving two
  address groups. Either nest deliberately, or move the container's registers onto a dedicated child
  leaf that the inner decoder serves.
- **The failure case** is a block that owns registers but has no decoder serving its container. The
  classic instance is a device-under-test top block that contains the only decoder *inside* itself; that
  inner decoder serves the top's children, not the top. The fix is to add a decoder in the parent or
  testbench so the top becomes a routed leaf, or to move those registers onto a child leaf that the
  inner decoder already serves. Do not attempt to fix it with a hand-authored connection map.

`regAccess: true`, with `local:` absent, is the single switch that makes a memory firmware accessible.
No custom streaming or load interface is ever required.

# Recipe

To make a block's registers or memories firmware accessible:

1. **Mark the state.** Declare registers, with any `regType` listed in
   [regType values](3-Yaml-Medium-Level-Arch#regtype-values), or memories with `regAccess: true` and
   no `local:`.
1. **Place a router in the leaf's container.** Declare a block with a populated `addressBlock:` and
   instance it as a sibling of the routed leaf. Choose an `addressGroup` name for that router.
1. **Tag the routed leaf instance** with `addressGroup:` naming that group.
1. **Author the upstream feed** into the primary router only, as described below.
1. **Reusable IP only:** add one `registerPorts:` row to the IP block. A plain top-down leaf omits it
   and infers the register bus from the serving router.
1. **Container owning a register a child consumes:** add a `registerConnections:` row forwarding it to
   the child instance.
1. Run `make db`, then `make newmodule` to scaffold the router and any new blocks, then `make gen`.

Never create register handler blocks by hand, and never set `isRegHandler` yourself.

# Authored compared with synthesized

The only register-bus wiring authored by hand is the **upstream feed into the primary router**:

1. the bus master to device-under-test `connection`, using the register bus interface;
1. the device-under-test boundary `connectionMap` routing that interface into the primary router
   instance.

When the master and the primary router share a container, the connection map is unnecessary and only the
connection is authored.

Everything below the primary router is synthesized by `postParseRegisterPorts.py`:

- each routed leaf's register handler block, its instance, and the leaf-to-handler connection map;
- the router-to-leaf dispatch connection;
- for nested routers, **both** the parent-router-to-child-container connection **and** the child
  container boundary connection map into the nested router.

For nested routers, therefore, nothing at all is authored for the register bus below the primary feed.
Over-authoring the nested boundary map is incorrect.

`registerConnections:` remains authored when a block owns a register that a child instance consumes.

# The four invariants

1. **Co-location.** A routed leaf and its serving decoder share one container. The leaf instance's
   `addressGroup:` must name the serving router's `addressBlock.addressGroup`.
1. **Decoder as generated block.** The decoder is a first-class block whose RTL is generated from
   `apbDecodeModule`. It is never hand-written.
1. **Auto-wiring below the decoder.** Once routers and routed leaves are declared and co-located, the
   entire register-bus fan-out below the primary router is synthesized. A need to hand-plumb the bus
   below the primary feed indicates a broken invariant, not a fix.
1. **Single `regAccess` switch.** `regAccess: true`, with `local:` absent, is the only switch that makes
   a memory firmware accessible.

There is no leaf-ownership invariant. Container blocks may own registers and memories; the real
constraint is the decoder-position rule above.

# addressBlock: field reference

Declared on the router block. All fields other than the two ports are required.

| Field | Description |
| --- | --- |
| `addressGroup:` | The group name this router serves; routed leaves name it in their instance `addressGroup:` |
| `addressIncrement:` | Byte spacing between address spaces, for example `0x01000000` |
| `maxAddressSpaces:` | How many address spaces exist in this group |
| `varType:` | Name of the generated address-ID type |
| `enumPrefix:` | Prefix for the generated per-instance address enumeration |
| `upstreamPort:` | The interface feeding this router; must resolve to an `interface_defs` entry with `addressBus: true`, for example an `apb` interface. Defaults to `apbReg` |
| `registerDecoderPort:` | The canonical downstream register-bus port. Defaults to `apbReg` |

```yaml
blocks:
  apbDecode:
    desc: "APB register decoder"
    addressBlock:
      addressGroup: top            # leaves name this in their addressGroup:
      addressIncrement: 0x01000000 # byte spacing between address spaces
      maxAddressSpaces: 16
      varType: addr_id_top         # generated address-ID enum type
      enumPrefix: ADDR_ID_TOP_
      upstreamPort: apbReg         # the addressBus interface feeding this router
      registerDecoderPort: apbReg  # canonical downstream register-bus port
```

A block declaring `addressBlock:` must not also declare `registerPorts:`; routers are not leaves.
A router block must be instanced exactly once. Multi-instance routers are not supported; use a distinct
router block per scope.

The primary router is **inferred** by a hierarchy walk: it is the one router not nested under another.
The release 1.x `decoderInstance:` and `primaryDecode:` keys no longer exist.

# registerPorts: field reference

Declared on a reusable IP leaf, so that the IP's generated base class remains self-contained across the
projects that instantiate it. Exactly one row is permitted.

```yaml
blocks:
  ip:
    desc: "Reusable IP"
    registerPorts:
      regs: { interface: ipReg }   # ipReg is an apb (addressBus) interface
```

A plain top-down leaf authors no `registerPorts:`; it infers its register bus from the serving router.

# Address group layout

Consider a design where blocks are distributed across separate address groups.

```mermaid
graph TB
    subgraph top["top"]
        direction TB
        subgraph ip3["ip3<br>0x02000000"]
            direction TB
            block1_3["block1_3<br>0x02000000"]
            block2_3["block2_3<br>0x02100000"]
        end

        subgraph ip2["ip2<br>0x01000000"]
            direction TB
            block1_2["block1_2<br>0x01000000"]
        end

        subgraph ip1["ip1<br>0x00000000"]
            direction TB
            block1_1["block1_1<br>0x00000000"]
            block2_1["block2_1<br>0x00100000"]
            block3_1["block3_1<br>0x00300000"]
        end
    end
```

```
top
  ip1        0x00000000 <-- first offset inside the top group
    block1_1 0x00000000 <---- first offset inside the ip1 group
    block2_1 0x00100000 <---- second offset inside the ip1 group (consumes 2 address multiples)
    block3_1 0x00300000 <---- third offset inside the ip1 group
  ip2        0x01000000 <-- second offset inside the top group
    block1_2 0x01000000 <---- first offset inside the ip2 group
  ip3        0x02000000 <-- third offset inside the top group
    block1_3 0x02000000 <---- first offset inside the ip3 group
    block2_3 0x02100000 <---- second offset inside the ip3 group
```

Each `ip` container is a routed leaf of the `top` group and hosts its own nested router for its
children. Every group is declared by exactly one router block, and each routed leaf instance names its
group.

```yaml
blocks:
  topDecode:
    desc: "Primary router"
    addressBlock: {addressGroup: top, addressIncrement: 0x01000000, maxAddressSpaces: 16,
                   varType: addr_id_top, enumPrefix: ADDR_ID_TOP_,
                   upstreamPort: apbReg, registerDecoderPort: apbReg}
  ip1Decode:
    desc: "Nested router for ip1"
    addressBlock: {addressGroup: ip1, addressIncrement: 0x00100000, maxAddressSpaces: 16,
                   varType: addr_id_ip1, enumPrefix: ADDR_ID_IP1_,
                   upstreamPort: apbReg, registerDecoderPort: apbReg}

instances:
  uTopDecode: {container: top, instanceType: topDecode}
  uip1:       {container: top, instanceType: ip1,      addressGroup: top}   # routed leaf of the top router
  uip1Decode: {container: ip1, instanceType: ip1Decode}                     # nested router inside ip1
  ublock1_1:  {container: ip1, instanceType: block1_1, addressGroup: ip1}   # served by the nested router
  ublock2_1:  {container: ip1, instanceType: block2_1, addressGroup: ip1, addressMultiples: 2}
```

A nested router's whole footprint, `addressIncrement` multiplied by `maxAddressSpaces`, must fit inside
the per-child window that the parent router allocates. This is checked at database creation time.

# Two-level decode architecture

```
CPU → [Router: addressBlock:]  → [Block-level handler] → Registers and memories
      (declared by the user,      (fully automatic,
       RTL from apbDecodeModule)   <block> plus the regBlockNaming suffix)
```

## Level 1: register-bus router — declared, RTL generated

- Routes the register bus to the correct served instance, based on high-order address bits.
- The user declares the router block with its `addressBlock:` section, and one instance of it in the
  same container as the routed leaves it serves.
- It serves its siblings and nested routers, and never decodes its own container block.

## Level 2: block-level register handler — fully automatic

- Named from the block name plus `fileGeneration.regBlockNaming`, for example `dma_controller_regs` or
  `dmaControllerRegs`.
- Handles register and memory access within one block's address space.
- Arch2code creates the block, instantiates it within the parent block, wires it to the block's
  registers and memories, and emits the router-to-leaf dispatch connection.
- Triggered by registers defined for the block, or memories with `regAccess: true`. Register-only blocks
  do receive a synthesizable handler.

# Address policy in project.yaml

The reusable, project-wide policy lives in the project file, not on the blocks.

- `instanceGroups:` — ID enumeration with no address space implication.
- `addressObjects:` — register and memory packing policy.

Both are documented in [YAML Project File](1-Yaml-Project-File). The recommended memory policy uses
`alignment: memsize` with `sizeRoundUpPowerOf2: true` and `sortDescending: true`, which allows the lower
address bits to be decoded directly inside the memory.

# Worst-case sizing for parameterizable registers and memories

Address space is allocated once across all variants, so parameterizable objects are sized from their
worst case:

- a structure's generated `maxBitwidth`;
- a parameterizable constant's `maxValue`;
- the largest value bound across variants for a pure block parameter.

Authors must therefore supply explicit bounds: `maxValue` on parameterizable constants and
`maxBitwidth` on literal-width parameterizable types. See
[Parameterizable IP and Variants](6-Parameterizable-IP-And-Variants).

# Firmware headers

Firmware-visible constants, types, structures, and address definitions are generated by opting in to the
`includeFW` file map entry in the project file:

```yaml
fileGeneration:
  fileMap:
    includeFW: { name: "IncludesFW", ext: {hdr: "h", src: "cpp"}, cond: {smartInclude: true}, mode: context, basePath: fwInc, desc: "Firmware include file" }
```

`smartInclude: true` generates a file only where there is register or memory content to export, and
`mode: context` generates one file per YAML file.

# Reference examples

| Example | Demonstrates |
| --- | --- |
| `examples/apbDecode` | Single router with two routed leaves; the master lives one level above the router |
| `examples/mixed` | Container block `blockB` owns registers and forwards them with `registerConnections` |
| `examples/ip_test` | Reusable IP with `registerPorts:`, plus a nested router in a bridge container |

The synthesis pass itself is `config/postParseRegisterPorts.py`; read it when debugging what was
auto-wired.

# Failure modes and diagnostics

Most decode problems are structural YAML misconfigurations rather than logic bugs. Match the message to
the violated rule and fix the declaration.

| Symptom or message | Root cause | Fix |
| --- | --- | --- |
| `Leaf instance '…' (block '…') is in container '…' which is not served by any router.` | The routed leaf has no decoder in its container. Classically, the top block owns registers but the only decoder is inside it | Add a router as the leaf's sibling, or make the owning block a routed leaf of a parent decoder. Not a manual connection map |
| `Leaf block '…' needs a register handler but no router was found serving any of its instances.` | The same co-location violation, seen from handler synthesis | Place the leaf in a router's container |
| `No primary router could be inferred …` | Every router is nested under another, so there is no dispatch-tree root | Ensure exactly one router is not contained in another router's served scope |
| `Multiple candidate primary routers: …` | Two or more routers are un-nested | Nest all but one under the primary, by giving the subsystem container an `addressGroup` |
| `Router block '…' has multiple instances … Multi-instance routers are not supported …` | A router block is instanced more than once | Use one instance per router block, and add distinct router blocks per scope |
| `Router blocks declare addressBlock: but have no instances in the design: …` | A router block is declared but never instanced | Instance the router in the container it serves |
| `Router block '…' names upstreamPort '…', but no visible interface has that name` or `does not resolve to an addressBus: true interfaceType` | `addressBlock.upstreamPort` does not name a visible address-bus interface in scope | Point `upstreamPort` at the real register-bus interface, for example `apbReg` |
| Decoder RTL is an empty skeleton with ports only | `make newmodule` ran before `addressBlock:` was present, so the generic template was seeded | Add `addressBlock:` and re-run `make newmodule`, which then selects `apbDecodeModule`. Never hand-write the demux |
| A register handler block is instantiated but its source file is missing | Stale generated files or an out-of-date `.gen` cache | Remove the orphaned generated files and `.gen`, then run `make db && make gen` |
| `Nested register decoder '…' … exceeds the … window that parent decoder '…' allocates to slot '…'.` | Address-containment check: a routed slot whose block contains a nested decoder must fit that decoder's whole footprint inside the parent's per-child window | Reduce the nested decoder's `addressIncrement` or `maxAddressSpaces`, or widen the parent's `addressIncrement` |
