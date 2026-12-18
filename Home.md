# Introduction

Arch2code is a toolchain and methodology to create and manage architecture for hardware design.
The toolchain allows the management of a single source of truth (SSoT) definition of an architecture.
It is intended to improve productivity for Architects, Designers, Modellers, Verification, and Firmware Engineers.
The toolchain supports the generation of all headers for SystemVerilog, SystemC, UVM, and FW platforms, and of a register specification site.
It manages all interconnections between instances, allowing developers to focus on design implementation and eliminating engineering effort on plumbing.

The toolchain is extendible and customizable for specific use cases.
Out of the box, Arch2code supports [Verilator](https://www.veripool.org/verilator/), however, other simulators are supported.

# Arch2Code Pro

A licensable closed-source extension is available that adds additional functionality, such as tape-out ready hardware components, and verification addons such as tandem mode that allow cross verification between model and RTL.
For licensing and pricing enquiries, please contact the sales team.

# Arch2Code 2.0

Release 2.0 is a breaking change to the YAML authoring format. Every project declares the format explicitly:

```yaml
yamlFormat: 2
```

A project without this sentinel is rejected before any YAML is parsed. Existing projects are converted with a single command, `make migrate`. See [Migrating to 2.0](10-Migrating-To-2.0).

## Summary of 2.0 changes

| Area | Release 1.x | Release 2.0 |
| --- | --- | --- |
| Project format marker | implicit | `yamlFormat: 2` required in `project.yaml` |
| Address decode | project-wide `addressControl.yaml` | per-block `addressBlock:` routers and `registerPorts:` leaves, plus address policy in `project.yaml` |
| `eval:` expressions | Python expressions | frozen SystemVerilog integer constant-expression subset (`$clog2`, `/`) |
| Parameterized IP | one global size per block | `ipParameters:`, block `params:`, per-variant `parameters:` bindings, one block instantiated at many sizes |
| Generated SystemC includes | `<context>Includes.h` and `.cpp` | `<context>Includes.cppm` C++20 module interface units |
| Generated block model | `<block>.h` and `<block>.cpp` pair | single `<block>.cppm` module interface unit |
| Per-variant configuration | none | generated `<context>VariantConfig.h` with one `Config` struct per variant |
| Template configuration | `config/cppConfig.yaml`, `svConfig.yaml`, `docConfig.yaml` | unified `templates:` map in `project.yaml` |
| Register post-processing | `postParseRegister.py` | `postParseRegisterPorts.py`, supplied by the base configuration |
| Project layout | functional only | `functional` or `hierarchical` layout, selected per project |
| IP reuse | single project | project composition through `projectFiles:` and `projectOverrides:` |
| AI assistant support | none | `AGENTS.md`, skill files, and `make agents-setup` / `make cursor-setup` |

Full detail is provided in [Migrating to 2.0](10-Migrating-To-2.0).

# Install and Test

## Install and run in a Docker container environment

1. Create or update the local user Docker image from the generic base image, `arch2code/a2c-dev:2.0`, with
   the current user credentials:
   `make -f docker/Makefile dockerImage`
   The base image may be overridden with `DOCKER_BASE_IMAGE`, and additional build options may be passed
   through `DOCKER_USER_BUILD_OPTS`.
1. Start the Docker container from the local user Docker image:
   `make -f docker/Makefile dockerRun`
1. From the running Docker container prompt, build and run the `helloWorld` example from the `/work` directory:
   `make hello-world`

## Verify a wider set of examples

- `make systemc` builds and runs the `nested`, `helloWorld`, and `axiDemo` examples.
- `make ip-test` and `make simple-ip` exercise the parameterized IP and IP-reuse reference examples.
- `make pipeline-test` runs the full example and lint sweep used by continuous integration.

# Examples

The `examples/` directory of the repository holds the reference projects. The most useful starting points are:

| Example | Demonstrates |
| --- | --- |
| `helloWorld` | Minimal project: two blocks, one interface, one testbench |
| `simple` | Basic project structure |
| `mixed` | Hierarchical design, registers on a container block, encoders, memories |
| `apbDecode` | Single register-bus router serving two routed leaves |
| `simple_ip` | The common-case IP-reuse composition: one reusable IP embedded once |
| `ip_test` | Parameterized IP instantiated at two widths, nested router, multi-project composition |
| `axiDemo`, `axi4sDemo` | AXI read/write and AXI4-Stream interfaces |
| `hierInclude`, `nested`, `inAndOut` | Include hierarchies and connection patterns |

# Documentation

Architecture consists of three elements:

- **High-Level** — hierarchical elements such as blocks, instances, and connections
- **Mid-Level** — design objects that make up a block, such as memories and registers
- **Low-Level** — data structure elements, such as interfaces, structures, types, and constants

## Wiki page index

### Authoring the architecture

- [1 - YAML Project File](1-Yaml-Project-File)
- [2 - YAML Low Level Architecture](2-Yaml-Low-Level-Arch)
- [3 - YAML Medium Level Architecture](3-Yaml-Medium-Level-Arch)
- [4 - YAML High Level Architecture](4-Yaml-High-Level-Arch)
- [5 - Address Space and Register Decode](5-Address-Space-And-Register-Decode)
- [6 - Parameterizable IP and Variants](6-Parameterizable-IP-And-Variants)
- [7 - IP Reuse and Project Composition](7-IP-Reuse-And-Project-Composition)
- [8 - Eval Expressions](8-Eval-Expressions)

### Running the toolchain

- [9 - Build and Make Targets](9-Build-And-Make-Targets)
- [10 - Migrating to 2.0](10-Migrating-To-2.0)
- [11 - AI Agent Support](11-AI-Agent-Support)
- [Command Line Options](Command-Line-Options)
- [Generator Control](Generator-Control)
- [Register Specification](Register-Specification)
- [Trackers](Trackers)

### Modelling

- [16 - Model Structures and Memories](16-Model-Structures-And-Memories)

### Verification

- [12 - UVM Verification](12-UVM-Verification)
- [13 - UVM Paired Mode and the Model](13-UVM-Paired-Mode-And-The-Model)
- [14 - Writing UVM Tests](14-Writing-UVM-Tests)
- [15 - UVM Sign-off, Debugging and Limits](15-UVM-Sign-Off-Debugging-And-Limits)

## Reference documents in the repository

The repository carries reference material that is deliberately not duplicated in this wiki:

| Document | Content |
| --- | --- |
| `ARCH2CODE_AI_RULES.md` | Consolidated authoring rules and worked patterns, written for AI agents and human readers alike |
| `STRUCTURES_AND_DATA_TYPES_REFERENCE.md` | Definitive representation contract for YAML types and structures, generated SystemVerilog packed structs, generated SystemC storage, `_packedSt`, pack and unpack behaviour, and thunkers |
| `SYSTEMC_API_USER_REFERENCE.md` | User-facing SystemC APIs: logging, register and memory access, channels, trackers, and implementation patterns |
| `design-parameterized-types.md` | Design record for the 2.0 parameterized types and variants work |
| `rules/skills/*.md` | Task-scoped skill files deployed to AI assistants by `make agents-setup` |
