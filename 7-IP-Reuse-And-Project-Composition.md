# Overview

Release 2.0 supports composing a design from several projects, so that a reusable IP is authored,
generated, and verified once in its own project, and then embedded by any number of assembling projects.

Two mechanisms make this work:

- **Project composition** — a parent project references a child project file from its `projectFiles:`
  list. The child's design closure resolves in the parent, while the child retains ownership of its own
  artifacts.
- **Parameterizable blocks** — the reused block is emitted once and instantiated at different widths or
  variants. See [Parameterizable IP and Variants](6-Parameterizable-IP-And-Variants).

The reference examples are `examples/simple_ip`, the common case, and `examples/ip_test`, which is
deliberately complex and exercises duplicate providers, nested routers, and multi-project ownership.

# Composing a project

A parent project lists child project files alongside its own architecture files.

```yaml
yamlFormat: 2
projectName: simple_ip

projectFiles:
    - ../../common/prj/yaml/commonProject.yaml   # child project: shared types and reusable CPU master
    - ../../ip/prj/yaml/ipProject.yaml           # child project: reusable IP
    - ../../yaml/simple_ip.yaml                  # this project's own top design

topInstance: simple_ip_tb
```

When a project file appears in `projectFiles:`, its top level controls other than its own
`projectFiles:` are ignored by the parent. Relative paths are resolved from the location of the project
file that references them, including for sub projects.

# Ownership

Every context, meaning every YAML file, is owned by exactly one project name. Ownership is recorded
per context during database creation, so the identity is independent of which project performed the build.

The consequences are:

- The parent generates only the artifacts of the contexts it owns. Generation and scaffolding are gated
  at the ownership boundary, so a parent build never rewrites a child's files.
- A child project's package, include, firmware, and implementation artifacts are generated in the
  **child project's** directory tree, using the child's own layout and directory configuration.
- The parent still resolves the child's blocks, instances, interfaces, and types, and still instantiates
  them. This is cross-project block resolution.

A reusable IP project is therefore a real, standalone, buildable project rather than a design-only shim.
Each of the reference IP projects can be built and simulated on its own, with its own `rundir`.

# projectOverrides

A composition can sometimes reach the same project name by more than one path, for example when a child
vendors its own copy of a shared project, or when a path is a symlink onto the same directory.
`projectOverrides:` selects the canonical provider for a project name.

```yaml
projectOverrides:
    ip: ../../ip/prj/yaml/ipProject.yaml
    common: ../../common/prj/yaml/commonProject.yaml
```

- The **highest ancestor** that declares the override wins, so every reference to that project name in
  the composition resolves to one provider.
- Providers are deduplicated by real path, so a symlinked provider path normalizes onto the same
  underlying project and a shared context remains a single owned context rather than a duplicate.
- Where a composition names two genuinely different providers for one project name and no override
  resolves it, a duplicate-provider error is raised.

`examples/simple_ip` needs no overrides, because each vendored sub-project is a single self-contained
provider. `examples/ip_test` uses them, because the root and a vendored bridge copy both provide the
`ip` and `common` project names.

# Project layout for reuse

IP-reuse compositions normally select the hierarchical layout, so that each node in the decomposition
carries its own implementation directories beside its authored YAML:

```yaml
fileGeneration:
    layout: hierarchical
```

A typical reusable-IP tree therefore looks like the following.

```
examples/simple_ip/
├── prj/yaml/project.yaml         # parent project file
├── yaml/simple_ip.yaml           # parent's own top design
├── Makefile
├── include/make/shared.mk        # parent build configuration
├── rundir/Makefile               # parent run directory
├── common/                       # child project: shared types and CPU master
│   ├── prj/yaml/commonProject.yaml
│   ├── yaml/shared_types.yaml
│   ├── cpu/yaml/cpu.yaml
│   ├── model/, rtl/, fw/
│   ├── include/make/shared.mk
│   └── rundir/Makefile
└── ip/                           # child project: reusable IP
    ├── prj/yaml/ipProject.yaml
    ├── yaml/ipTop.yaml
    ├── base/, model/, rtl/, registrar/, tb/, fw/
    ├── include/make/shared.mk
    └── rundir/Makefile
```

Each child project has its own `include/make/shared.mk` and `rundir/Makefile`, and can be built and run
independently. The layout choice is per project file: a child may use a different layout from its parent.

Converting an existing functional-layout project to the hierarchical layout is an opt-in migration, run
with `make migrate-hierarchical` after the project is already at `yamlFormat: 2`. See
[Migrating to 2.0](10-Migrating-To-2.0).

# The registrar directory

A parameterizable block that is instantiated by more than one assembling block or project cannot
self-register from its own translation unit, because the set of configurations it must register depends
on the assemblers. The `registrar` directory therefore holds per-assembler registration translation
units:

| Artifact | Purpose |
| --- | --- |
| `<child>Registrar.cppm` | One per assembling block, per distinct parameterizable child it instantiates |
| `<child>VlRegistrar.cpp` | The Verilated counterpart, guarded by `#ifdef VERILATOR` |
| `<child>VariantConfig.cppm` | Owner-qualified Config module, emitted only when the assembling project declares a foreign variant of the child |
| `<child>_hdl_sv_wrapper.sv` | Owner-qualified per-variant Verilated wrapper top for a reused child |

These artifacts are emitted by `mode: registrar` file map entries and are generated automatically. The
owner qualification ensures that a variant of the same reused child declared by two different projects
remains a distinct Config identity and a distinct Verilator top.

A pure non-templated SystemC-only block self-registers from its own translation unit and gains no
trampoline.

# Foreign variants

An assembling project may declare its own variant of a reused child, by adding a `parameters:` binding
for that child's block. Such a variant is a **foreign variant**: it is owned by the declaring project,
not by the child. The generator qualifies the resulting Config and Verilated wrapper by the declaring
project, so two assemblers that each declare a variant of the same child do not collide.

Same-project and default variants continue to use the child's own context Config header and the child's
bare Verilated wrapper top.

# Shared definitions

Shared types, constants, structures, and interfaces belong in a `common` child project, included
downward by the projects that use them. Two constraints apply:

- The shared project owns those contexts, so its packages, includes, and firmware headers are generated
  in its own tree. Use `projectOverrides:` where necessary so that the shared context is owned once.
- Shared include files must **not** declare `ipParameters:`. Root parameters belong in the IP-root YAML
  file of the block they size. See
  [Parameterizable IP and Variants](6-Parameterizable-IP-And-Variants).

# Register decode across projects

A reusable IP leaf declares its own register-bus port with `registerPorts:`, so that its generated base
class remains self-contained across the projects that instantiate it. The assembling project supplies the
router, by declaring a block with `addressBlock:` and instancing it in the container of the leaves it
serves. See [Address Space and Register Decode](5-Address-Space-And-Register-Decode).

Container config inheritance with `inheritContainerParam:` does **not** cross a project boundary: the
container and the child must be in the same owning project.

# Validation

- `make db` in the parent validates the whole composition, including cross-project resolution and
  provider selection.
- `make db` in a child validates the child standalone.
- Duplicate provider errors and unresolved project names are reported at database creation time.
