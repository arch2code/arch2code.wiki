# Overview

Release 2.0 introduces **one IP block instantiated many times at different widths or variants, from a
single source of truth**. Before 2.0, a block was sized exactly once, at project-global scope; building
the same IP at a second width required forking the YAML.

Three ideas underpin the feature.

- **Variants are Configs.** Each declared variant maps one-to-one to a C++ `Config` policy struct and to
  one SystemVerilog parameter set. A parameterizable block is emitted once, as a
  `template<typename Config>` class in C++ and as a parameterized module in SystemVerilog.
  Differently-sized instances coexist as distinct template instantiations or parameter bindings.
- **IP-local parameter ownership.** The parameters that size an IP belong to that IP's root YAML file,
  not to a shared global file. Shared include files must not declare `ipParameters:`.
- **Worst-case sizing.** Because addresses and memory depths are allocated once across all variants,
  every parameterizable knob carries a worst-case bound — `maxValue` for constants and `maxBitwidth` for
  types — and the generator sizes invariant artifacts from that worst case.

The canonical reference examples are `examples/ip_test`, which instantiates one `ip` block at two
widths, and `examples/simple_ip`, which is the simpler common case.

# Core rules

1. Declare a block's **root parameters** — the constants named in `params:` and bound per variant — in
   `ipParameters:` in the block's own YAML file.
1. List the block parameters in the block's `params:` field.
1. Bind concrete values in the top-level `parameters:` mapping, by block and then by variant.
1. Use `maxValue` and `maxBitwidth` to describe the largest supported generated shape.
1. Use explicit `ports:` on parameterizable blocks, so the block owns its port shape.
1. Do not write generated metadata such as `isParameterizable`, structure `maxBitwidth`, or register
   `maxBytes`.

# ipParameters

`ipParameters:` holds the block's root parameter constants: the variant knobs listed in `params:` and
bound per variant. These must live in the IP-root YAML file, the same file as the block's `params:`
declaration, because that is how the generator identifies them as the variant-bound parameters.

```yaml
ipParameters:
    constants:
        IP_DATA_WIDTH: { value: 70, maxValue: 128, desc: "Per-instance data width" }
        IP_MEM_DEPTH:  { value: 16, maxValue: 32,  desc: "Per-instance memory depth" }

types:                                   # regular section - the conventional home
    ipDataT: { width: IP_DATA_WIDTH, maxBitwidth: 128, desc: "IP data word, parameterizable" }
```

The section delegates to the existing `constants` and `types` schemas and then marks those entries as
parameterizable. `_mapto` aliases such as `enums` are also accepted.

**Types and derived constants should not normally be placed in `ipParameters`.** Parameterizability
propagates from the referenced root parameter, so a type whose width is a parameter, and a derived
constant that references a parameter, generate identically whether they sit in `ipParameters.types` or
`ipParameters.constants` or in the regular `types:` and `constants:` sections. The convention is to keep
them in the regular sections and let `ipParameters` hold only the root parameter constants.

Rules:

- Direct parameterizable constants require `maxValue`.
- Direct literal-width parameterizable types require `maxBitwidth`.
- Derived constants and types inherit worst-case bounds from the parameterizable constants they
  reference. A type whose width references a parameterizable constant inherits that constant's
  `maxValue` as its bound and needs no explicit `maxBitwidth`.
- Do not put `ipParameters:` in a shared include file that only defines common constants, types, or
  structures.

# Parameterized structures

Structures become parameterizable when they reference parameterizable types, sub-structures, or array
sizes. The structure definition remains normal; the generator derives the metadata.

```yaml
structures:
  ipDataSt:
    data: {varType: ipDataT, desc: "Parameterized payload"}
  ipBurstSt:
    samples: {varType: ipDataT, arraySize: IP_MEM_DEPTH, desc: "Parameterized burst"}
```

For parameterizable structures, address allocation and generated packed forms use the declared worst-case
bounds.

# Block declaration

A parameterizable block names its parameters with `params:`. Explicit `ports:` are preferred, so that the
block's reusable YAML declares its external contract.

```yaml
blocks:
  ip:
    desc: "Parameterized IP"
    params: [IP_DATA_WIDTH, IP_MEM_DEPTH]
    hasVl: true
    ports:
      ipDataIf: {interface: ipDataIf, direction: dst}
```

A `params:` entry may be backed by an `ipParameters` constant, or it may be a **pure block parameter**
whose values are supplied only in `parameters:`. A pure block parameter used as a memory or register
`wordLines` is sized from the maximum value bound across variants.

# Variant bindings

Concrete values are bound in the top-level `parameters:` mapping, keyed by block and then by variant.
Each variant maps its parameter names to values.

```yaml
parameters:
  ip:
    variant0:
      IP_DATA_WIDTH: 8
      IP_MEM_DEPTH: 16
    variant1:
      IP_DATA_WIDTH: 12
      IP_MEM_DEPTH: 8
```

Instances select a variant with `variant:`.

```yaml
instances:
  uIp0: {container: top, instanceType: ip, variant: variant0}
  uIp1: {container: top, instanceType: ip, variant: variant1}
```

Every variant must bind **all** of the block's declared parameters; there is no default fill for an
omitted parameter. Avoid label-only variants unless the generator flow explicitly requires one.

Binding identity is keyed by block, variant, and parameter, so two different blocks may each declare a
parameter named `WIDTH` without collision.

# Emitted Config

A block with `ipParameters` always emits configuration types: a default `Config` for the block, plus one
`Config` per variant, with no folding of common values. The block class is templated on that Config, and
each instance's variant selects which per-variant Config binds the class.

The generated per-context header is `<context>VariantConfig.h`, containing one struct of
`static constexpr` members per variant. This artifact is new in release 2.0 and is purely additive; no
user action is required to adopt it.

Only **instance-bound** variants receive a Config. A parameterizable block that is never instantiated
produces no Config. Variants whose resolved value signature is byte-identical fold onto a single
canonical struct, and all-default bindings collapse onto the shared context default, which keeps direct
cross-block channel binds well-typed.

# Container config inheritance

A contained instance may set `inheritContainerParam: true` **in place of** `variant:`. That instance is
then typed with the **container** block's active `Config` template symbol rather than with one of the
child's own per-variant Config structs. Because a contained child renders inside the container's
templated class scope, C++ template instantiation resolves the concrete struct — including the
container's own variant, transitively — at the container's instantiation site. No configuration value is
plumbed. The child block still keeps its own `params:` and still emits its own default Config for
standalone use.

Use this when **two sibling contained blocks share one configuration context** and must bind a
Config-parameterized channel payload between them. Without inheritance, each sibling is typed with its
own distinct block-named Config struct — byte-identical but distinct C++ types — so no single Config
satisfies both the producer and consumer ports and the channel cannot bind. Typing both siblings on the
container's Config unifies them.

```yaml
instances:
  u_preprocess:  {container: debayer, instanceType: preprocess,  inheritContainerParam: true}
  u_interpolate: {container: debayer, instanceType: interpolate, inheritContainerParam: true}
```

Preconditions, all checked at `make db` time:

- the child's `params:` must be a by-name subset of the container's params;
- `inheritContainerParam:` is mutually exclusive with `variant:` on one instance;
- the container block must be parameterized, that is it must declare `params:`;
- the child block must declare `params:`;
- container and child must be in the same owning project; cross-project inheritance is not supported;
- the instance must be contained in a block, not the root top instance.

# Per-port parameters

When one producer block has multiple output ports that feed consumers with different parameter values,
declare one parameter per output port rather than one shared output parameter.

```yaml
ipParameters:
  constants:
    OUT0_DATA_WIDTH: {value: 8,  maxValue: 16, desc: "Width for out0"}
    OUT1_DATA_WIDTH: {value: 12, maxValue: 16, desc: "Width for out1"}

types:
  out0DataT: {width: OUT0_DATA_WIDTH, desc: "Out0 data"}
  out1DataT: {width: OUT1_DATA_WIDTH, desc: "Out1 data"}

blocks:
  src:
    desc: "Producer with independently sized outputs"
    params: [OUT0_DATA_WIDTH, OUT1_DATA_WIDTH]
    ports:
      out0: {interface: out0If, direction: src}
      out1: {interface: out1If, direction: src}

parameters:
  src:
    srcVariant0:
      OUT0_DATA_WIDTH: 8
      OUT1_DATA_WIDTH: 12
```

Use this pattern only when the output ports genuinely carry different parameter values. If all consumers
share the same shape, use one shared parameter.

# Cross-parameter connections

When a parameterized producer interface connects to a consumer interface with a different interface name,
both sides must be structurally compatible:

- the same interface meta-protocol;
- the same structure list and `structureType` ordering;
- the same field names and field ordering;
- exact active field-width agreement under the bound variants;
- matching active packed bit positions.

Keep cross-parameter binds on the consumer's destination side; producer-side cross-interface binding is
not a supported authoring shape.

Templated and untemplated structures may be compatible at the active packed-bit level while remaining
incompatible C++ types. The generated thunker is the explicit bridge for those cases. See
`STRUCTURES_AND_DATA_TYPES_REFERENCE.md`.

A documented limitation applies to Config-strict links: a Config-strict link from a multi-variant parent
to a parameterized child is unsupported. Use a single-variant child, a Config-agnostic interface, or a
thunker bind.

# Registers and memories

Registers and memories may reference parameterizable structures or word counts. Address allocation uses
worst-case sizing, taken from `maxValue`, `maxBitwidth`, or the maximum variant-bound value.

```yaml
memories:
  - memory: dataMem
    block: ip
    structure: ipDataSt
    addressStruct: ipAddrSt
    wordLines: IP_MEM_DEPTH     # allocated from maxValue
    regAccess: true
    desc: "Parameterized memory"
```

# Generated artifacts for parameterizable blocks

| Artifact | Purpose |
| --- | --- |
| `<context>VariantConfig.h` | Per-variant `Config` structs of `static constexpr` members |
| `<block>Registrar.cppm` | Per-assembler, per-child registration translation unit, placed under the `registrar` directory |
| `<block>VlRegistrar.cpp` | Verilated counterpart, guarded by `#ifdef VERILATOR` |
| `<project>.<block>VariantConfig.cppm` | Owner-qualified Config module for a variant declared by an assembling project |
| `<block>_hdl_sv_wrapper.svh` | Canonical parameterized SystemVerilog wrapper body, include-only |
| `<block>_hdl_sv_wrapper.sv` | Small per-variant trampoline that includes the body and binds the variant's literals |

Standalone testbench artifacts carry a file-level directive such as
`// GENERATED_CODE_PARAM --block=ip --variant=variant0`. The `--variant=` option selects an existing
Config and factory key; it is not a runtime knob and does not fan out files. One testbench is generated
per block regardless of the number of variants, and the default is the first variant in declaration
order. See [Generator Control](Generator-Control).

# Validation

Run `make db` after YAML edits. Common errors:

- missing `maxValue` on a direct parameterizable constant;
- missing `maxBitwidth` on a literal-width parameterizable type;
- forgetting to list a parameter in the block's `params:`;
- binding a variant value that exceeds the declared worst-case bound;
- omitting explicit `ports:` on a block whose port structures depend on parameters;
- cross-parameter connections whose payload fields do not match exactly.
