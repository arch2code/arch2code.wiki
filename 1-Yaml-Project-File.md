# Overview

The YAML project file is the top level definition of the project.
It references the data schema as well as other configuration information for the project.

A project file may be referenced from a higher level project file. In release 2.0 this is the
mechanism used for IP reuse and project composition, and the referenced project retains ownership
of the artifacts it declares. See [IP Reuse and Project Composition](7-IP-Reuse-And-Project-Composition).

Comprehensive defaults are supplied by the base configuration at `$a2c/config/project.yaml`.
Most projects declare only the keys that differ from those defaults. In particular, do **not** copy the
whole `dirs:`, `fileMap:`, or `templates:` sections into a project file: under `dirs:` it is recommended
that only `root` is supplied, and the remaining segments, template mappings, and file map entries are
inherited.

# yamlFormat:

**Required.** Marks the project as using the current YAML authoring format.

```yaml
yamlFormat: 2
```

The generator applies a hard-stop gate before any YAML is parsed. A project without this key, or
with a different value, aborts with a remediation message directing the user to `make migrate`.
See [Migrating to 2.0](10-Migrating-To-2.0).

# projectName:

The project name is used in multiple places in the project. Under project composition it is also the
ownership token: every context (YAML file) is owned by exactly one project name, and generation of a
context's artifacts is performed only by its owning project.

# projectFiles:

A list of the YAML files that are parsed to build the database. An entry may be:

- a regular architecture YAML file;
- a regular architecture YAML file that itself carries a `projectFiles:` section;
- another project file, which composes that project as a child project.

Lower level YAML files may add additional files through their own `include:` sections.
Relative path names are resolved based on the location of the project file, including sub projects.
When a child project file is referenced, its top level controls other than `projectFiles:` are ignored
by the parent.

```yaml
projectFiles:
    - ../../common/prj/yaml/commonProject.yaml   # child project: shared types and CPU master
    - ../../ip/prj/yaml/ipProject.yaml           # child project: reusable IP
    - ../../yaml/simple_ip.yaml                  # this project's own top design file
```

# projectOverrides:

Optional. Selects the canonical provider for a project name when a composition can reach the same
project name by more than one path, for example through a vendored copy or a symlink. The highest
ancestor that declares the override wins, so every reference to that project name in the composition
resolves to one provider and its contexts are not duplicated.

```yaml
projectOverrides:
    ip: ../../ip/prj/yaml/ipProject.yaml
    common: ../../common/prj/yaml/commonProject.yaml
```

# topInstance:

This key indicates the top level block of the design.

# dbSchema:

Optional. Path to the schema file. The default is `$a2c/config/schema.yaml`. A project should
override this only when it genuinely extends the schema.

# systemFiles:

Supplied by the base configuration. This is the list of system-level interface definition files that
are loaded automatically in every project and are processed first into the `_a2csystem` context.
The base configuration lists the interface definitions under `$a2c/interfaces/`. Projects do not
normally declare this key.

# dirs:

This is the list of locations that can be referenced as `basePath` in the `fileMap` section.

> **Recommended: declare `root` only.** Every other segment is supplied by the Arch2code defaults in
> `$a2c/config/project.yaml` and is merged in per key, so a project that adopts the standard layout needs
> nothing else. Declare an individual segment only where that project genuinely places those artifacts
> elsewhere; do not copy the default block in order to restate the defaults.

```yaml
dirs:
  root: ../..    # project root directory relative to project file - the only required key
```

`root` is required because it is the anchor for every other segment and is resolved relative to the
location of the project file. An additional key `a2c` is created automatically and is the path to the
Arch2code directory structure. A path may start with `$<key>` to perform path substitution.

The inherited defaults are as follows. This block is shown for reference, to explain where generated
artifacts are placed; it is not a block to copy into a project file.

```yaml
dirs:                          # inherited from $a2c/config/project.yaml - reference only, do not copy
  base: $root/base             # block base classes
  registrar: $root/registrar   # per-assembler block-registration trampolines and selected configs
  model: $root/model           # SystemC model implementation
  rtl: $root/rtl               # RTL implementation
  vl_wrap: $root/verif/vl_wrap # Verilator wrapper files
  tb: $root/tb                 # testbench definition files
  fwInc: $root/fw/include      # firmware include files
```

Overriding one segment leaves the others inherited, because the merge is per key:

```yaml
dirs:
  root: ../..
  rtl: $root/hdl   # this project keeps its RTL in hdl/; every other segment stays at its default
```

The `registrar` segment is new in 2.0. It holds the per-assembler registration translation units that
allow a parameterizable block to be instantiated by more than one assembling block or project.

Under the hierarchical layout, these `dirs` entries remain the compatibility surface, while the
node-relative segments actually created beside each block come from `fileGeneration.hierarchicalDirs`,
which is likewise inherited. See [layout:](#layout) below.

# templates:

A single unified map from template key to template implementation. This replaces the separate
`cppConfig.yaml`, `svConfig.yaml`, and `docConfig.yaml` files, which have been deleted. Projects that
copied those files must remove them.

The complete default map is supplied by `$a2c/config/project.yaml`. A project declares only the
entries it overrides.

```yaml
templates:
  # override one SystemC template with a project-local implementation
  testbench: templates/systemc/testbench_custom.py
```

The mapping is expanded and validated once, during database creation, and is then persisted in the
database as the `TEMPLATES` configuration blob. Generators load that saved mapping; they never
re-merge project YAML or search alternate template directories. A missing mapping is a configuration
error, not a condition for a generator fallback.

# fileGeneration:

The `fileGeneration` section provides information about the project directory structure to simplify
maintenance of the project, and drives the creation of files for new blocks.

## template:

Path to the file generation template, normally `$a2c/templates/fileGen/fileGen.py`.

## layout:

`layout:` chooses which axis comes first in the generated directory tree. Every project has two axes:

- the **functional** axis — what kind of artifact it is: `model`, `rtl`, `base`, `tb`, and so on;
- the **decomposition** axis — where the block sits in the design: `ip`, `common/cpu`, and so on.

| Value | Axis order | Path shape | Use for |
| --- | --- | --- | --- |
| `functional` | functional axis first | `$root/<segment>/<decomposition>/file` | The default, and the release 1.x behaviour. Single-project designs |
| `hierarchical` | decomposition axis first | `$root/<decomposition>/<segment>/file` | Reusable IP and multi-project compositions, where each node must be self-contained |

The setting is per project file, so a child project may use a different layout from its parent.

### functional layout

Each functional segment is a top-level directory, and the decomposition path appears beneath it.

```
myProject/
├── arch/
│   └── yaml/                        <-- authored YAML
│       ├── project.yaml
│       ├── top.yaml
│       └── b/
│           └── blockB.yaml
├── base/                            <-- one segment, all blocks
│   ├── topBase.cppm
│   └── b/
│       └── blockBBase.cppm
├── model/
│   ├── top.cppm
│   └── b/
│       └── blockB.cppm
└── rtl/
    ├── top.sv
    └── b/
        └── blockB.sv
```

### hierarchical layout

Each decomposition node is a directory that holds its own authored YAML and its own generated segments,
so a node can be lifted into another project as a unit.

```
simple_ip/
├── prj/yaml/project.yaml            <-- parent project file
├── yaml/simple_ip.yaml              <-- parent's own authored YAML
├── base/  model/  rtl/  registrar/  verif/  tb/   <-- parent's own generated segments
├── ip/                              <-- one node: the reusable IP
│   ├── prj/yaml/ipProject.yaml
│   ├── yaml/ip.yaml
│   ├── base/  model/  rtl/  registrar/  verif/  fw/  tb/
│   ├── include/make/shared.mk
│   └── rundir/
└── common/                          <-- another node: shared definitions
    ├── prj/yaml/commonProject.yaml
    ├── yaml/shared_types.yaml
    ├── model/  rtl/  fw/
    └── cpu/                         <-- nodes nest
        ├── yaml/cpu.yaml
        ├── base/  model/
        └── ...
```

Each node that is a project in its own right also carries its own `include/make/shared.mk` and `rundir/`,
so it can be built and simulated standalone. See
[IP Reuse and Project Composition](7-IP-Reuse-And-Project-Composition).

Relocating an existing functional-layout project to the hierarchical layout is an opt-in migration, run
with `make migrate-hierarchical` once the project is already at `yamlFormat: 2`. See
[Migrating to 2.0](10-Migrating-To-2.0).

### The generated tree mirrors the authored YAML tree

This applies to **both** layouts, and is automatic — there is no setting to enable it.

| Authored YAML | Functional layout output | Hierarchical layout output |
| --- | --- | --- |
| `arch/yaml/ip/ip.yaml` | `model/ip/`, `rtl/ip/`, `base/ip/`, `verif/vl_wrap/ip/` | `ip/model/`, `ip/rtl/`, `ip/base/`, `ip/verif/` |

Per-context artifacts, such as `<context>Includes.cppm` and `<context>_package.sv`, follow the same rule.
Testbench files nest one extra level, by block name: a `hasTb` block declared in `arch/yaml/top/ipTop.yaml`
generates its testbench files into `tb/top/ipTop/`.

Put YAML into subdirectories purely to organize the design. The mirror is taken relative to the authored
YAML root of the **owning** project, so in the functional layout the project file sits at the root of the
authored YAML tree (`arch/yaml/project.yaml`), while in the hierarchical layout each node's project file
sits in its own `prj/yaml/` and its authored YAML in its own `yaml/`. Update relative `include:` and
`projectFiles:` paths accordingly, for example `include: [../common/shared_types.yaml]`.

Source discovery follows automatically: database creation records the layout's source and include
directories in the build manifest, so no Makefile change is needed when a subdirectory is added. See
[Build and Make Targets](9-Build-And-Make-Targets).

### Overriding the mirror

Two overrides exist, for genuine exceptions only. **Do not add either in order to reproduce the default
mirroring.**

| Override | Scope | Effect |
| --- | --- | --- |
| `blockDir:` at the top level of a YAML file | Every block and context artifact declared in that file | Replaces the mirrored subdirectory, relative to each `dirs` base path. `blockDir: .` forces a flat layout |
| `dir:` on a single block | That one block | Replaces the mirrored subdirectory for that block only |

## hierarchicalDirs:

The node-relative segment names used when `layout: hierarchical` is selected. Like `dirs:`, this is
inherited from the base configuration and is not normally authored.

Two points are worth knowing when reading a hierarchical tree.

**Multi-level functional tails are flattened**, because a node's segments sit directly beneath the node:

| `dirs:` segment (functional) | `hierarchicalDirs:` segment (per node) |
| --- | --- |
| `$root/verif/vl_wrap` | `verif` |
| `$root/fw/include` | `fw` |
| `$root/base`, `$root/model`, `$root/rtl`, `$root/tb`, `$root/registrar` | `base`, `model`, `rtl`, `tb`, `registrar` |

**Four keys are project-scope conventions rather than `fileMap` segments:**

| Key | Meaning | Anchored at |
| --- | --- | --- |
| `yaml` | The node's authored YAML subdirectory | the node |
| `prj` | Container for generated orphan artifacts | `$root` |
| `rundir` | The per-project build directory | `$root` |
| `include` | The user-owned build configuration | `$root` |

`rundir` and `include` stay at the project root because they are user-owned entry points; only the
generated orphans live under `prj/`.

## buildGroups:

Maps each `fileMap` `basePath` segment to a build group (`sc`, `sv`, or `vl`). This records how each
segment participates in generated build discovery. It is supplied by the base configuration.

## fileMap:

`fileMap` provides information for how to create all the appropriate implementation files. The
section contains one key per file type. Each key holds parameters that drive the file generation.
Generated file names take the form `[basePath]/[objectPath]/[objectName][name].[ext]`.

The default map is supplied by the base configuration; the table below lists the keys it defines.

| Key | Ext | Mode | Description |
| --- | --- | --- | --- |
| `blockBase` | cppm | block | C++ base class interface unit (Base, Inverted, Channels) |
| `blockModule` | cppm | block | Block model implementation module interface unit, one per block |
| `blockRegistrar` | cppm | registrar | Per-assembler, per-child registration translation unit for parameterizable blocks |
| `blockVlRegistrar` | cpp | registrar | Verilated counterpart of `blockRegistrar`, guarded by `#ifdef VERILATOR` |
| `foreignConfig` | cppm | registrar | Owner-qualified per-variant `Config` module interface unit for a reused child |
| `rtlModule` | sv | block | RTL block implementation |
| `vlSvWrap` | sv | block | SystemVerilog wrapper for Verilator, per variant |
| `vlSvWrapBody` | svh | block | Canonical parameterized wrapper body, include-only, parameterizable blocks |
| `vlScWrap` | h | block | SystemC Verilated wrapper header |
| `vlSvWrapForeign` | sv | registrar | Owner-qualified per-variant Verilated wrapper top for a reused child |
| `testBench` | h, cpp | block | C++ testbench implementation |
| `tbConfig` | cpp | block | C++ testbench configuration |
| `tbExternal` | h, cpp | block | C++ testbench interface wrappers |
| `include` | cppm | context | SystemC include module interface unit, one per YAML file |
| `config` | h | context | Per-context `VariantConfig` header |
| `package` | sv | context | SystemVerilog package, one per YAML file |
| `rtlDotF` | f | project | Per-project Verilator file list (`rtl.f`) |
| `includeFW` | h, cpp | context | Firmware include files (commented out in the base configuration; opt in per project) |

Note that the legacy `block` entry, which produced a `.h` and `.cpp` pair per block, has been retired.
Every block model is now a single C++20 module interface unit, `<block>.cppm`.

### mode:

Generation has four modes.

- **`block`** creates a file per design block. The block name becomes the `objectName` part of the
  filename and `objectPath` reflects the block hierarchy. In block mode, `cond:` is matched against
  the block definition.
- **`context`** creates a file per YAML file. The YAML file name becomes the `objectName` part of the
  filename and `objectPath` reflects the YAML hierarchy. In context mode, `cond:` is matched against
  YAML file data. Context mode is typically used for includes and packages.
- **`registrar`** iterates each assembling block and emits one artifact per distinct instantiated
  child that satisfies the condition, placed under the assembler's directory in the registrar root.
  The `cond:` and `condAnd:` predicates are applied to the instantiated child.
- **`project`** creates exactly one artifact per project at the `basePath` segment root, keyed to the
  project's top context. `rtlDotF` uses this mode.

### name:

The part of the filename that follows the object name.

### basePath:

The path to the file, referencing a key in the `dirs:` section.

### ext:

A set of keys appropriate for the file extensions generated, as per the table above. The `cppm` key
routes the artifact into the C++20 module file set.

### cond: and condAnd:

`cond:` is a set of fields that must all be true for the file to be generated. `condAnd:` adds a
second predicate that must also hold; it is used where the two predicates apply to different objects,
for example a registrar entry whose `cond:` tests the child's `isParameterizable` and whose `condAnd:`
tests the child's `hasMdl`.

The fields available are those of the block definition (block mode), the YAML context (context mode),
or the instantiated child (registrar mode). `smartInclude: true` in context mode generates the file
only when there is content to include.

### variant: and foreignConfig:

`variant: true` fans the artifact out once per variant. `foreignConfig: true` owner-qualifies the
basename so that a variant of the same reused child declared by two projects remains distinct.

### blockDir:

`blockDir: true` places the file in an additional directory named after the block. The testbench
entries use this.

### fileMap example

```yaml
fileGeneration:
  template: $a2c/templates/fileGen/fileGen.py
  fileMap:
    # Opt in to firmware header generation; everything else is inherited.
    includeFW: { name: "IncludesFW", ext: {hdr: "h", src: "cpp"}, cond: {smartInclude: true}, mode: context, basePath: fwInc, desc: "yaml based fw include file" }
  fileCopyrightStatement: "Copyright Your Company 2026"
```

## scaffold:

Create-once, user-owned build makefiles. This is not a `fileMap` section: the files carry no
`GENERATED_CODE` regions, so `make gen` never touches them and the build manifest never lists them.
`make newmodule` writes each only if it is absent, and never rewrites or deletes it thereafter.

```yaml
  scaffold:
    template: $a2c/templates/fileGen/scaffold.py
    files:
      topMakefile : { place: root,    sub: "Makefile" }
      sharedMk    : { place: include, sub: "make/shared.mk" }
      rundirMk    : { place: rundir,  sub: "Makefile" }
      rtlMk       : { place: rtl,     sub: "Makefile" }
```

## fileCopyrightStatement:

A copyright statement added to all generated files. This should conform to whatever the project or
company requires.

## regBlockNaming:

Naming convention for the automatically generated register handler blocks. `instancePrefix` is the
prefix applied to instance names, `blockSuffix` is the suffix applied to block names, and
`camelCase` selects camel-case joining.

```yaml
  regBlockNaming: {instancePrefix: 'u_', blockSuffix: '_regs'}            # snake_case projects
  regBlockNaming: {instancePrefix: 'u', blockSuffix: 'Regs', camelCase: true}  # camelCase projects
```

# instanceGroups:

Project-level ID enumeration groups. Each key is a group name. Instances are assigned an ID within
their group, and a type plus enumeration is generated. This carries no address space implications and
is commonly used for error reporting and debug IDs.

```yaml
instanceGroups:
    top:
        varType: inst_top
        enumPrefix: INST_TOP_
    blocks:
        varType: blockID
        enumPrefix: BLOCK_TOP_
```

# addressObjects:

Project-level register and memory packing policy. The order of the keys is significant, because it
dictates which objects are allocated space first. For packing and decoding efficiency, memories should
be placed before registers.

## alignment:

Alignment used when generating addresses. This may be a number of bytes, for example registers
aligned to 4 or 8 bytes, or the token `memsize`, in which case the object size is used to derive the
alignment.

## sizeRoundUpPowerOf2:

Optional, defaults to `false`. When `true`, the object size is rounded up to the next power of two.

## sortDescending:

Optional, defaults to `false`. When `true`, objects are sorted into descending size order before
space is allocated. The default presents objects in YAML specification order. There is currently no
ascending sort option.

For maximum efficiency of memory decode logic, the recommended policy is:

```yaml
addressObjects:
    memories:   # memories first: they are typically larger and have alignment restrictions
        alignment: memsize
        sizeRoundUpPowerOf2: true
        sortDescending: true
    registers:
        alignment: 8
        sortDescending: true
```

# postProcess:

Scripts that run after all YAML input files are processed. They are used to add records
programmatically or to perform other post-parse operations. The base configuration supplies the
standard pair, so a project does not normally declare this key:

```yaml
postProcess:
  - $a2c/config/postParseRegisterPorts.py   # register-bus distribution and handler synthesis
  - $a2c/config/postParseChecks.py          # consistency checks
```

`postParseRegisterPorts.py` replaces the 1.x `postParseRegister.py`. It is a no-op when no block
declares `addressBlock:`; otherwise it builds the router index, routes register-owning leaves, and
synthesizes the register handler blocks. Projects that referenced `postParseRegister.py` explicitly
must drop that override.

# createArtifacts:

Scripts that emit build artifacts derived from the database. The base configuration supplies the
build manifest generator, which records the layout's source and include directories and the generated
file set, and emits them to `.gen/build.mk`:

```yaml
createArtifacts:
  - $a2c/config/createBuildManifest.py
```

Because discovery is manifest-driven, no Makefile change is required when subdirectories or blocks
are added. See [Build and Make Targets](9-Build-And-Make-Targets).

# Removed in 2.0

The following project file keys no longer exist.

| Removed key | Replacement |
| --- | --- |
| `addressControl:` | Per-block `addressBlock:` and `registerPorts:`, plus `instanceGroups:` and `addressObjects:` in this file. See [Address Space and Register Decode](5-Address-Space-And-Register-Decode). |
| `cppConfig:` | The unified `templates:` map |
| `svConfig:` | The unified `templates:` map |
| `docConfig:` | The unified `templates:` map |

The legacy `addressControl.yaml` loader and its validator have been deleted. The file is read only by
the migration tool, which converts it. See [Migrating to 2.0](10-Migrating-To-2.0).

# Complete example

```yaml
yamlFormat: 2
projectName: simple_ip

projectFiles:
    - ../../common/prj/yaml/commonProject.yaml
    - ../../ip/prj/yaml/ipProject.yaml
    - ../../yaml/simple_ip.yaml

topInstance: simple_ip_tb

instanceGroups:
    top:
        varType: inst_top
        enumPrefix: INST_TOP_
    blocks:
        varType: blockID
        enumPrefix: BLOCK_TOP_

addressObjects:
    memories:
        alignment: memsize
        sizeRoundUpPowerOf2: true
        sortDescending: true
    registers:
        alignment: 8
        sortDescending: true

dirs:
    root: ../..    # recommended: root only. All other segments inherit the base configuration

fileGeneration:
    layout: hierarchical
    template: $a2c/templates/fileGen/fileGen.py
    fileMap:
        includeFW: { name: "IncludesFW", ext: {hdr: "h", src: "cpp"}, cond: {smartInclude: true}, mode: context, basePath: fwInc, desc: "yaml based fw include file" }
    fileCopyrightStatement: "copyright the arch2code project contributors"
    regBlockNaming: {instancePrefix: "u", blockSuffix: "Regs", camelCase: true}
```
