# Overview

The generation of SystemC, SystemVerilog, and documentation files is performed with templates. A default
set of templates is supplied with Arch2code, and for many use cases these can be used as they are. Users
may add additional templates as needed.

Generation is **in place**. The generator opens an existing target file, reads the markers it contains,
re-renders only the regions between them, and preserves everything else. Files are created by
`make newmodule`, not by `make gen`.

Three marker types manage generated and user code:

| Marker | Purpose |
| --- | --- |
| `GENERATED_CODE_PARAM` | File-level parameters, such as the block name, context, or variant |
| `GENERATED_CODE_BEGIN` | Starts a generated section, naming the template and section |
| `GENERATED_CODE_END` | Ends a generated section |

## Core rules

1. **Never edit** between `GENERATED_CODE_BEGIN` and `GENERATED_CODE_END`. Regeneration overwrites the
   content.
1. **Add user code outside** the generated regions: after an `END`, or between two generated blocks.
1. **Re-running the generators preserves** all user code outside the markers.
1. **`GENERATED_CODE_PARAM` must appear before any `BEGIN`** in the file. It sets file-level defaults that
   all sections inherit.
1. **Every `BEGIN` must have a matching `END`.** An unpaired marker is a parse error.

# Template configuration

Release 2.0 replaced the separate `cppConfig.yaml`, `svConfig.yaml`, and `docConfig.yaml` files with a
single unified `templates:` map in the project file. The complete default map is supplied by
`$a2c/config/project.yaml`; a project declares only the entries it overrides.

```yaml
templates:
  testbench: templates/systemc/testbench_custom.py
```

The map is selected, expanded, and validated once during database creation, and is then persisted in the
database. Generators load that saved mapping. They never re-merge project YAML, search alternate template
directories, synthesize a missing mapping, or fall back. A missing mapping is a configuration error.

To customize generation, copy a template from `$a2c/templates/`, modify it, and reference it in
`templates:`.

# File scoping modes

A file falls into one of four scoping categories, according to the `GENERATED_CODE_PARAM` option it uses.

| Mode | Option | Generated from | Example files |
| --- | --- | --- | --- |
| Block-scoped | `--block=<name>` | One block's ports, instances, and registers | `<block>.cppm`, `<block>Base.cppm`, `<block>.sv`, testbench files |
| Context-scoped | `--context=<yaml file>` | All types and structures in one YAML file | `<context>Includes.cppm`, `<context>_package.sv` |
| Project-scoped | `--project=<name>` alone | The whole project | `rtl.f` |
| Hierarchy-scoped | `--hierarchy` | The entire design hierarchy | Verilator factory registration files |

# File level parameters

File level parameters are supplied by a comment in the file. `// GENERATED_CODE_PARAM` is parsed by the
toolchain, together with any options that follow it. The shells created by `make newmodule` prepopulate
this correctly.

**Syntax:** `// GENERATED_CODE_PARAM [options]`

| Option | Type | Description |
| --- | --- | --- |
| `--block=<name>` | string | Block name; selects block generation mode. May be abbreviated `-b <name>` |
| `--context=<yaml file>` | string, repeatable | YAML file context; for SystemVerilog packages and C++ includes this reflects the source YAML file. May appear more than once for a multi-context file |
| `--project=<name>` | string | The owning project name of the artifact. Used to resolve file ownership, so a composed build never rewrites a referenced child project's file |
| `--variant=<name>` | string | Selects the variant of a parameterizable block. Valid in block mode |
| `--parent=<block>` | string | The assembling (parent) block, giving a registrar translation unit its identity |
| `--inst=<name>` | string | Targets a specific instance. Valid in block mode |
| `--excludeInst=<name>` | string | Excludes an instance, normally the device under test, from the generated External module in a testbench |
| `--hierarchy` | flag | Generates in hierarchy mode, used mainly for build-related files |
| `--scope=<name>` | string | For hierarchy mode, identifies the scope, for example `top` |
| `--mode=<mode>` | string | Selects the emission flavour the file regenerates with |
| `--importPackages <pkg> ...` | list | SystemVerilog only. Lists packages to import, allowing packages outside the Arch2code-managed set to be named |

## The --mode token

`--mode` is a property of the artifact kind, fixed by the template that scaffolds the file, and never a
per-project choice. Changing or dropping it silently changes the flavour the file regenerates as.

| Value | Flavour |
| --- | --- |
| *(absent)* | SystemC model types |
| `module` | C++20 module interface unit |
| `fw` | Plain C++ firmware header |

## Canonical parameter lines

A context-mode artifact's parameter tail is owner first, then the canonical context key, then the mode
token if the file type carries one:

```cpp
// SystemC includes as a C++20 module
// GENERATED_CODE_PARAM --project=helloWorld --context=helloWorld_tb.yaml --mode=module

// SystemVerilog package
// GENERATED_CODE_PARAM --project=helloWorld --context=helloWorld_tb.yaml

// Firmware includes, generated in the fw_ns namespace
// GENERATED_CODE_PARAM --project=helloWorld --context=dma.yaml --mode=fw
```

Block-mode and project-mode examples:

```cpp
// Block model module interface unit
// GENERATED_CODE_PARAM --block=producer --mode=module

// RTL module
// GENERATED_CODE_PARAM --block=ip

// Verilated per-variant wrapper trampoline
// GENERATED_CODE_PARAM --block=ip --variant=variant0

// Registrar translation unit, identified by its assembling block
// GENERATED_CODE_PARAM --block=ip --parent=ipStdTop

// Testbench External, excluding the device under test instance
// GENERATED_CODE_PARAM --block=axi4sDemo_tb --excludeInst=u_axi4sDemo

// Per-project Verilator file list
// GENERATED_CODE_PARAM --project=helloWorld
```

These lines are written by `make newmodule` when it scaffolds the file, and are re-stamped in place by
`make migrate`. Both paths build the line from the same code, so a re-stamped line is byte-identical to a
fresh scaffold. Do not hand-edit them.

# Section parameters

The sections drive the actual text generation. Generated code is surrounded by
`// GENERATED_CODE_BEGIN <options>` and `// GENERATED_CODE_END` comments.

**Syntax:** `// GENERATED_CODE_BEGIN [options]`

| Option | Type | Description |
| --- | --- | --- |
| `--template=<name>` | string, **required** | Which template is used for this section. Must match a key in the `templates:` map |
| `--section=<name>` | string | Which section of the template to use, for example `init`, `body`, `header` |
| `--fileMapKey=<key>` | string | Controls the generation of includes and modules. Must match a `fileGeneration.fileMap` key plus an underscore and the extension key, for example `include_cppm` |
| `--namespace=<ns>` | string | SystemC only. Wraps the generated content in a C++ namespace, for example `fw_ns` |
| `--handler=<name>` | string | Generator handler function. Defaults to `generic` |
| `--noExternalComments` | flag | For a multi-target project, suppresses source and destination comments for external blocks, so that they do not change when a different project is compiled |
| `--noDestructor` | flag | SystemC only. Omits the destructor from the class declaration |

# Template and section reference by file type

## SystemC block base class — `base/<block>Base.cppm`

`PARAM: --block=<block> --mode=module`

| Template | Section | Content |
| --- | --- | --- |
| `moduleScaffold` | `baseModuleHeader` | Module preamble, including `export module` and the imports |
| `baseClassDecl` | *(none)* | Base, Inverted, and Channels companion classes with ports and virtual methods |

## SystemC block model — `model/<block>.cppm`

`PARAM: --block=<block> --mode=module`

| Template | Section | Content |
| --- | --- | --- |
| `moduleScaffold` | `blockModuleHeader` | Global module fragment header |
| `moduleExport` | *(none)* | `export module` declaration and the module imports |
| `classDecl` | *(none)* | The module class declaration: members, registers, memories, ports |
| `constructor` | `init` | Constructor initialization list |
| `constructor` | `body` | Constructor body, including register and memory registration |

Release 2.0 emits one module interface unit per block. A parameterizable leaf block becomes a
`template<typename Config>` class; a non-templated block emits an untemplated module class. The
`classDecl` template selects between the two forms.

User code insertion points:

- in the global module fragment zone, the seeded `// user #includes here` slot;
- in the module preamble, the seeded `// user imports here` slot. Do not place an `import` in the global
  module fragment zone, where it is illegal;
- after the class region's `END`, inside the class body, for manual members and method declarations;
- between the constructor `init` `END` and the `body` `BEGIN`, for manual member initializers, which begin
  with a comma;
- after the constructor `body` `END`, for `SC_THREAD` registrations and other constructor logic.

```cpp
// GENERATED_CODE_PARAM --block=myBlock --mode=module
// GENERATED_CODE_BEGIN --template=constructor --section=init
myBlock::myBlock(...)
    : sc_module(name)
    ,blockBase("myBlock", name(), bbMode)
    ,myBlockBase(name(), variant)
    ,configReg()                    // generated register init
// GENERATED_CODE_END
    ,myUserVar(0)                   // <-- USER: manual initializer
// GENERATED_CODE_BEGIN --template=constructor --section=body
{
    regs.addRegister(0x100, 4, "configReg", &configReg);
    SC_THREAD(regHandler);
// GENERATED_CODE_END
    SC_THREAD(mainProcess);         // <-- USER: manual thread
}
```

## SystemC includes — `model/<context>Includes.cppm`

`PARAM: --project=<owner> --context=<yaml file> --mode=module`

| Template | Section | Content |
| --- | --- | --- |
| `moduleScaffold` | `moduleHeader` | C++20 module preamble |
| `headers` | *(none)* | Module imports and `using namespace` declarations |
| `structures` | `headerIncludes` | Forward declarations and structure dependencies |
| `includes` | `constants` | `constexpr` constant definitions |
| `includes` | `types` | Type definitions |
| `includes` | `enums` | Enum definitions |
| `structures` | *(none)* | Structure class definitions |

## SystemC per-context Config header — `model/<context>VariantConfig.h`

`PARAM: --project=<owner> --context=<yaml file>`

| Template | Section | Content |
| --- | --- | --- |
| `config` | *(none)* | One `Config` struct of `static constexpr` members per variant |

## SystemC firmware includes — `fw/include/<context>IncludesFW.h` and `.cpp`

`PARAM: --project=<owner> --context=<yaml file> --mode=fw`

The same templates as the regular includes, but with `--fileMapKey=includeFW_hdr` on the header's
`headers` section and `--namespace=fw_ns` on the source's `structures` section. Firmware includes remain
header mode by design.

## SystemC register handler

`PARAM: --block=<handler block> --mode=module`

| Template | Section | Content |
| --- | --- | --- |
| `blockRegs` | `header` | Register handler class declaration |
| `blockRegs` | `init` | Register handler constructor initialization list |
| `blockRegs` | `body` | Register handler constructor body |

## SystemC address constants — user-hosted, for example `model/regAddresses.h`

`PARAM: --block=<top block>`

| Template | Section | Content |
| --- | --- | --- |
| `includes` | `addresses` | Address offset constants |
| `includes` | `regAddresses` | Register address map |

This file is user-hosted: its name and location are user-authored, and only its generated sections are
injected. It must be wired onto the `EXTRA_SC_GEN_FILES` seam. See
[Build and Make Targets](9-Build-And-Make-Targets).

## SystemC registrar units

`PARAM: --block=<child block> --parent=<assembling block>`

| Template | Section | Content |
| --- | --- | --- |
| `blockRegistrar` | *(none)* | Per-assembler, per-child registration translation unit |
| `vlRegistrar` | *(none)* | Verilated counterpart, guarded by `#ifdef VERILATOR` |

## SystemC testbench files

The testbench framework involves two YAML blocks: the device under test block, which carries
`hasTb: true`, and a `_tb` wrapper block that contains the device under test instance alongside the
surrounding test blocks. `--excludeInst` controls how the generator splits the wrapper into a Testbench
module and an External module.

| File | `--block` | `--excludeInst` | Template | Section |
| --- | --- | --- | --- | --- |
| `<dut>Testbench.h` | device under test | *(none)* | `testbench` | `header` |
| `<dut>Testbench.cpp` | device under test | *(none)* | `testbench` | `init` |
| `<dut>Config.cpp` | device under test | *(none)* | `tbConfig` | *(none)* |
| `<dut>External.h` | `_tb` wrapper | device under test instance | `tbExternal` | `header` |
| `<dut>External.cpp` | `_tb` wrapper | device under test instance | `tbExternal` | `init`, `body` |

Where the design has no separate `_tb` wrapper block holding surrounding instances, the External files
instead carry the device under test block itself and no `--excludeInst`.

The External module receives every instance from the wrapper block **except** the excluded one.
Connections between the device under test and the other instances become the External module's ports,
which the Testbench binds. Where the wrapper holds only the device under test instance, `--excludeInst` is
unnecessary.

For a parameterizable device under test, the testbench artifacts carry `--variant=<name>`. Exactly one
testbench artifact and class family is produced per block, regardless of the variant count: `--variant`
selects which Config and factory key the generated code uses, and defaults to the first variant in
declaration order.

## SystemVerilog package — `rtl/<context>_package.sv`

`PARAM: --project=<owner> --context=<yaml file>`

| Template | Section | Content |
| --- | --- | --- |
| `package` | *(none)* | The package: constants, types, enums, structures. Use `--fileMapKey=package_sv` |

Note that for a parameterizable block, the parameterizable items are emitted in module scope rather than
in the package; the package then carries only the non-parameterizable items.

## SystemVerilog module — `rtl/<block>.sv`

`PARAM: --block=<block>`

| Template | Section | Content |
| --- | --- | --- |
| `moduleInterfacesInstances` | *(none)* | Module declaration, ports, interface instances, sub-module instances |

User code goes after `GENERATED_CODE_END`, before `endmodule`. The module's begin declaration is
generator-owned and emits the project-qualified module name; the user-owned `endmodule: <label>` must
carry the same qualified name, or Verilator raises an end-label error. `make migrate` re-stamps existing
end labels.

## SystemVerilog register decoder

`PARAM: --block=<handler block>`

| Template | Section | Content |
| --- | --- | --- |
| `moduleRegs` | *(none)* | Register decoder with address decode and read/write logic |

## SystemVerilog address decode router

`PARAM: --block=<router block>`

| Template | Section | Content |
| --- | --- | --- |
| `apbDecodeModule` | *(none)* | The address decode and routing logic |

`make newmodule` selects this template automatically because the block carries `addressBlock:`. Never
hand-write the decode logic. See
[Address Space and Register Decode](5-Address-Space-And-Register-Decode).

## SystemVerilog file list — `rtl/rtl.f`

`PARAM: --project=<name>`

| Template | Section | Content |
| --- | --- | --- |
| `rtlDotF` | *(none)* | The Verilator file list for the build, listing every package on the top context's include chain |

## Verilator wrappers

| File | PARAM | Template | Section |
| --- | --- | --- | --- |
| `<block>_hdl_sv_wrapper.svh` | `--block=<block>` | `module_hdl_sv_wrapper` | *(none)* |
| `<block>_hdl_sv_wrapper.sv` | `--block=<block> [--variant=<name>]` | `module_hdl_sv_wrapper` | *(none)* |
| `<block>_hdl_sc_wrapper.h` | `--block=<block>` | `module_hdl_sc_wrapper` | `preamble`, `hdl_sc_wrapper_class`, and the variant include and template specialization sections where variants exist |

For a parameterizable block, the wrapper body is emitted once as an include-only `.svh`, and each variant
receives a small `.sv` trampoline that includes the body and binds that variant's resolved literals.

## Encoder units — user-hosted

| File | PARAM | Template |
| --- | --- | --- |
| `model/<name>Encoders.h` | `--project=<owner> --context=<yaml file>` | `cpp_encoder` |
| `rtl/<name>Encoder_package.sv` | `--project=<owner> --context=<yaml file>` | `encoder` |

These are user-hosted generated-region files and must be wired onto the `EXTRA_SC_GEN_FILES` and
`EXTRA_SV_GEN_FILES` seams.

# Quick decision guide

```
What kind of file am I working with?
│
├─ Types, structures, enums, shared definitions
│  └─ Use --project=<owner> --context=<yaml file>
│     ├─ SystemC:        <context>Includes.cppm
│     ├─ Config structs: <context>VariantConfig.h
│     ├─ SystemVerilog:  <context>_package.sv
│     └─ Firmware:       <context>IncludesFW.h/.cpp  (add --mode=fw)
│
├─ A single block's implementation
│  └─ Use --block=<block name>
│     ├─ SystemC model:  <block>.cppm       (moduleScaffold, moduleExport, classDecl, constructor; --mode=module)
│     ├─ SystemC base:   <block>Base.cppm   (baseClassDecl)
│     ├─ SystemVerilog:  <block>.sv         (moduleInterfacesInstances)
│     ├─ Register handler:               (blockRegs, moduleRegs)
│     ├─ Address router:                 (apbDecodeModule)
│     └─ Has variants? Add --variant=<name>
│
├─ Testbench files
│  └─ Testbench and Config: --block=<dut block>
│     External:             --block=<tb block> --excludeInst=<dut instance>
│
├─ Verilator wrappers for a block
│  └─ Use --block=<block name>; add --variant=<name> for a variant trampoline
│
├─ Whole-project artifacts
│  └─ Use --project=<name> alone     (rtl.f)
│
└─ Verilator factory across the hierarchy
   └─ Use --hierarchy
```

# Template locations

| Directory | Contents |
| --- | --- |
| `$a2c/templates/systemc/` | SystemC and C++ generators |
| `$a2c/templates/systemVerilog/` | SystemVerilog generators |
| `$a2c/templates/doc/` | Documentation generators |
| `$a2c/templates/fileGen/` | File generation and scaffold orchestration |
