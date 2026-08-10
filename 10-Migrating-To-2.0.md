# Overview

Release 2.0 is a breaking change to the YAML authoring format. A project declares the format explicitly:

```yaml
yamlFormat: 2
```

The generator applies a hard-stop gate before any YAML is parsed. A project without the sentinel, or
with a different value, aborts with a remediation message:

```
Project '<...>' is not migrated to yamlFormat: 2.
       Run the migration, then rebuild:
           make migrate
           make clean && make gen
```

New projects created with `--newproject` carry the sentinel automatically.

The legacy paths are **removed, not deprecated**. The `addressControl.yaml` loader and its validator are
deleted, and Python-syntax `eval` acceptance is gone. Once a project is stamped and its legacy files are
removed, it builds only under format 2.

# Breaking changes

| Area | Release 1.x | Release 2.0 | Compatibility |
| --- | --- | --- | --- |
| Project format | implicit | `yamlFormat: 2` required | None. Hard-stop gate; run `make migrate` |
| Address control | project-wide `addressControl.yaml` | per-block `addressBlock:` and `registerPorts:`, plus `instanceGroups:` and `addressObjects:` in `project.yaml` | None. Loader and validator deleted |
| `postParseRegister.py` | user `postProcess:` entry | `postParseRegisterPorts.py`, supplied by the base configuration | Drop the user override |
| `eval:` syntax | Python (`.bit_length()`, `//`, `/2.0`) | SystemVerilog subset (`$clog2`, `/`) | Converted automatically, except real-valued, `**`, and comparison forms |
| Division semantics | Python floor `//` | SystemVerilog and C++ truncation toward zero | Differs for negative operands only |
| Generated includes | `<context>Includes.h` and `.cpp` | `<context>Includes.cppm` C++20 module | Consumers change `#include` to `import` |
| Block model files | `<block>.h` and `<block>.cpp` | single `<block>.cppm` | User code is transplanted; parameterized blocks need a hand port |
| Config header | none | new `<context>VariantConfig.h` | Purely additive; no user action |
| Template configuration | `config/cppConfig.yaml`, `svConfig.yaml`, `docConfig.yaml` | unified `templates:` in `project.yaml` | Delete the copied files |
| IP parameter location | shared constants file | `ipParameters:` in the IP-root file only | Move the parameters |
| `parameters:` bindings | per-row list | nested mapping keyed by variant | Rewritten automatically |
| Instance `addressMap:` | authored | removed; `addressGroup:` alone selects the router | Key removed automatically |
| Verilated SV wrapper | one monolithic `.sv` per block | canonical `.svh` body plus per-variant `.sv` trampolines | Regenerated |

# Running the migration

```text
make migrate
```

This is the single command. It converges: a fully migrated, orphan-free project re-runs cleanly and makes
no further migration changes. It is not, however, a literal no-op — the orphan sweep unconditionally
clears and regenerates the fully generated segments (`base`, `vl_wrap`) on every run, which is intended
wholesale cleanup, so the generated tree is deterministically recreated each pass.

The target is a five-step pipeline.

1. **Text conversion and stamp.** `migrateYaml.py --write <project.yaml>`. Standalone and text-only; it
   never opens the database, because a pre-migration project cannot pass the gate. It runs the conversion
   phases and, only when they leave no manual work, stamps `yamlFormat: 2`. A remaining manual item makes
   it exit non-zero, halting the pipeline **before** the database is built.
1. **Database build.** `make db`, which now passes the gate.
1. **Orphan sweep.** `migrateYaml.py --sweep --db <db>`. Opens the database read-only, removes the stale
   purely generated orphans that the form changes left behind, and reports the files it cannot touch.
   Every delete is guarded by the presence of a generated-code marker. This step also carries the
   database-backed re-stamp phases for the `GENERATED_CODE_PARAM` lines and for RTL module end labels,
   which are reachable only through `make migrate`.
1. **Scaffold.** `make newmodule`, create-only, producing the new-form files such as the
   `<context>Includes.cppm` module interfaces. It runs after the sweep, so the orphans are gone before
   regeneration.
1. **Generate.** `make gen`, filling the generated regions of the scaffolded files.

The first two steps halt the target on a non-zero exit. The sweep does not halt: it applies its deletes,
then `newmodule` and `gen` always run to rescaffold the purely generated blocks, and only afterwards is
the sweep's exit code re-raised. A remaining hand port therefore leaves the tree scaffolded while
`make migrate` still signals non-zero.

## Dry run

Invoked directly without `--write`, `migrateYaml.py` performs a dry run: it prints the full report and
changes nothing. `make migrate` passes `--write`.

## Conversion phases

| Phase | Action |
| --- | --- |
| Eval Python to SystemVerilog | Rewrites Python-syntax `eval` strings into the frozen SystemVerilog subset, for example `($X-1).bit_length()` becomes `$clog2($X)` and `//` becomes `/` |
| Address control to per-block | Emits `addressBlock:` on each resolved router, moves the policy sections to `project.yaml`, normalizes `postProcess:`, removes the `addressControl:` pointer, and deletes the legacy `addressControl.yaml` once clean |
| Variant schema | Rewrites each `parameters:` block from the retired per-row list into the nested mapping form. Instance `variant:` selectors are never touched. Lossless and produces no manual items |
| Includes to modules | Removes a legacy `include` file map override so the project inherits the base `cppm` module-interface definition, and deletes the orphaned generated `<context>Includes.{h,cpp}` files. Firmware `<context>IncludesFW.{h,cpp}` files remain header mode by design |
| Module header restructure | Restructures every block module `.cppm` into the three-section form: a global-module-fragment header region, a `moduleExport` region owning `export module` and the imports, and two seeded user slots |

While manual items remain, the legacy `addressControl.yaml` is kept as reference and the report says so.
The next run removes it automatically once the pointer is gone. **Never delete it by hand.**

# Composed builds

`make migrate` migrates exactly **one** project: the one the project makefile names. A composed build is
several projects, each with its own project file, its own `include/make/shared.mk`, and its own `rundir`.
It therefore takes one `make migrate` per project, run from that project's own `rundir`.

The top-level run does not migrate the children. It reports each unmigrated child and refuses to stamp
until every child carries the sentinel. Migrate the children first, from their own run directories, then
re-run at the top.

# Reading the report

The report lists each conversion outcome and each item that requires manual work. The blocking manual
items are summarized below. The full table, with a remediation section for each kind, is in the
`migrate-project` skill in the repository.

| Marker | Phase | Meaning |
| --- | --- | --- |
| `NEEDS_MANUAL` | eval phase | An expression outside the grammar, for example a real-valued expression. Never rewritten automatically |
| `TODO_ROUTER_RESOLUTION` | address phase | A legacy address group's router cannot be resolved |
| `TODO_INTERFACE_SCOPE` | address phase | A router has no address-bus interface in its load-time scope |
| `TODO_LEAF_REGISTER_PORTS` | address phase | A routed leaf needs `registerPorts:` |
| `TODO_UNMIGRATED_SUBPROJECT` | composition check | A child project named in `projectFiles:` does not carry `yamlFormat: 2` |
| `TODO_USER_IMPORT`, `TODO_USER_INCLUDE` | includes phase, sweep | Hand-written code includes a migrated or deleted generated context header |
| `TODO_MODULE_IMPORT` | module header phase | A hand-added `import` line sits in the global-module-fragment zone, where imports are illegal |
| `TODO_PORT` | sweep | An old-form user `.cpp` and `.h` pair for a block that is now emitted as a single `.cppm`. Never deleted automatically |
| `TODO_UNGENERATED_FILE` | sweep | A file with no generated-code marker that matches a delete target or sits in a wholesale-cleared segment. Skipped and reported, never deleted |
| `TODO_UNMANIFESTED_SRC_DIR` | sweep | A directory of compile units that the build manifest does not compile |
| `TODO_MISSING_PARAM_LINE` | param phase | A generated artifact carries a generated-code marker but no `GENERATED_CODE_PARAM` line to re-stamp |

# Manual work by category

## Real-valued and out-of-grammar expressions

Convert each by hand, normally to a literal `value:` entry or an equivalent integer expression. A
`valueType: real` constant cannot be expressed in the new grammar and must carry a literal `value:`.
See [Eval Expressions](8-Eval-Expressions).

## Address decode items

The address phase converts what it can resolve mechanically. Where it cannot, it reports the router or
leaf. Resolve each against the current model: a router is a block with `addressBlock:`, instanced in the
container of the leaves it serves; a reusable IP leaf declares `registerPorts:`; the primary router is
inferred by hierarchy walk, so `decoderInstance:` and `primaryDecode:` are simply dropped. See
[Address Space and Register Decode](5-Address-Space-And-Register-Decode) and the `address-migration`
skill in the repository.

## Include to import sites

Hand-written code that included a generated context header must now import the module:

```c++
// before
#include "myContextIncludes.h"

// after
import <owner>_myContext;
```

Firmware headers remain header mode, so `#include "<context>IncludesFW.h"` is unchanged.

## Stray module imports

A hand-added `import` line left in the global-module-fragment zone, before `export module`, is illegal in
C++20. Move each such line into the seeded `// user imports here` slot in the module preamble. The tool
reports these and never moves them.

## Porting a parameterized block to a single module unit

Where a block became parameterized, its old `.h` and `.cpp` pair is replaced by a single `.cppm`. The
tool reports the pair and never deletes it, because the user code must be transplanted. The recommended
order is:

1. templatize the user code in place, on the legacy files;
1. move the user regions into the single `.cppm`, which must already carry its generated regions, so run
   `make gen` first;
1. restore any body-only context imports;
1. build, then re-run `make migrate` to confirm the item is gone.

The `migrate-project` skill in the repository documents this port step by step, including the case where
a block pulls in a module-hostile library.

## Wiring user-hosted generated-region files

Files whose name and location are user-authored but into which Arch2code injects generated sections — the
address header and the encoder units — are not listed in the build manifest. Wire each onto
`EXTRA_SC_GEN_FILES` or `EXTRA_SV_GEN_FILES` in the project's `include/make/shared.mk`. Hand-written
source directories that the manifest does not compile go onto `EXTRA_PRJ_SRC_DIRS`. See
[Build and Make Targets](9-Build-And-Make-Targets).

# Deleting the copied template configuration files

The standalone `config/cppConfig.yaml`, `config/svConfig.yaml`, and `config/docConfig.yaml` files have
been deleted from the toolchain, and the `templates:` map is now unified into the base project
configuration. A project that copied those files must remove them, together with the `cppConfig:`,
`svConfig:`, and `docConfig:` keys from its project file.

# Optional: migrating to the hierarchical layout

Relocating a project from the functional layout to the hierarchical layout is a separate, opt-in step. It
moves files, and it presupposes that the project is already at `yamlFormat: 2`, so it runs only after
`make migrate`:

```text
make migrate-hierarchical
```

Attempting it on an unmigrated project reports that fact and moves nothing. See
[IP Reuse and Project Composition](7-IP-Reuse-And-Project-Composition).

# Step-by-step summary

1. Run `make migrate`.
1. Read the report.
1. Resolve every manual item.
1. Re-run `make migrate` until it stamps and exits zero.
1. Run `make clean && make gen`.
1. Build and run the simulation to confirm the port.

For a composed build, complete steps 1 to 4 in each child project's own run directory before running them
at the top level.
