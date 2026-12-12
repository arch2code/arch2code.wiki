# Overview

Arch2code projects are driven entirely through `make`. The make targets set the Python path, locate the
builder, apply project-specific environment variables, track dependencies between YAML and generated
code, and select the correct working directory.

> **Never invoke `arch2code.py` directly.** Direct invocation bypasses the project configuration and
> dependency management. The documented exception is the migration tool, which is invoked through
> `make migrate`. The individual command-line options are documented in
> [Command Line Options](Command-Line-Options) for reference and for tool development, not as the normal
> user interface.

# Two-step generation flow

Generation is a two-step flow, and the SQLite database is the only channel between the steps.

1. **Database creation** parses the YAML, validates it, resolves expressions, runs the post-parse
   scripts, computes derived facts, and writes the database and the build manifest. This is `make db`.
1. **File generation** opens the database read-only, and for each target file re-renders only the
   regions between the generated-code markers. This is `make gen`.

Use `make clean` to force a database rebuild. Use `make -j` for parallel generation.

# Project-level targets

Run these from the project root, or from the run directory.

| Target | Action |
| --- | --- |
| `make db` | Parse the YAML and create or update the project database. Use this to validate YAML changes without generating files |
| `make gen` | Generate SystemC and SystemVerilog files from the project database |
| `make newmodule` | Create the scaffold files for new blocks and for blocks that have gained a previously skipped artifact |
| `make migrate` | Bring an existing project to the current authoring format. See [Migrating to 2.0](10-Migrating-To-2.0) |
| `make migrate-hierarchical` | Opt-in relocation from the functional layout to the hierarchical layout; run only after `make migrate` |
| `make clean` | Remove generated build artifacts and the project database |
| `make regspec` | Write the register specification site source into `REGSPEC_DIR` (default `.gen/regspec`). See [Register Specification](Register-Specification) |
| `make regspec-site` | Run `regspec` and build the site with Antora into `REGSPEC_DIR/site`; needs `antora` on `PATH` |
| `make help` | List the available targets |

# Build and simulation targets

Run these from the project's `rundir`.

| Target | Action |
| --- | --- |
| `make` or `make all` | Build the model |
| `make VL_DUT=1` | Build the model together with the Verilated RTL device under test |
| `make run` | Run the compiled simulation |
| `make run-vl` | Where a project defines it, clean, rebuild with `VL_DUT=1`, and run the co-simulation |
| `make compdb` | Generate `compile_commands.json` for clangd. Also refreshed on a best-effort basis by `make newmodule` |
| `make clangd` | Generate the `.clangd` IDE configuration, depending on `compdb`. Reload the IDE afterwards |

The model binary is produced at `rundir/build/run`, and the whole-design Verilator build lands under
`rundir/build/vl`.

RTL lint runs from the `rtl` directory with `make lint`.

Projects may add their own verification targets, for example `regr` for regressions. Check the project's
own Makefile.

# AI assistant setup targets

| Target | Action |
| --- | --- |
| `make agents-setup` | Install rules and skills for Claude Code, Gemini CLI, and OpenCode |
| `make cursor-setup` | Install rules and skills for the Cursor IDE |
| `make agent-dev-setup` | Install the Arch2code builder development skills on all platforms |
| `make agents-clean`, `make cursor-clean`, `make agent-dev-clean` | Remove the corresponding artifacts |

See [AI Agent Support](11-AI-Agent-Support).

# Docker targets

| Target | Action |
| --- | --- |
| `make -f docker/Makefile dockerImage` | Create or update the local user image from the generic `a2c-dev` image, with the current user credentials |
| `make -f docker/Makefile dockerRun` | Start the container from the local user image |

# Standard workflow

1. Edit the YAML under `arch/yaml/`, or the project's equivalent authored YAML directory.
1. Run `make db` to validate the schema and references.
1. Run `make newmodule` if new blocks were added, or if an existing block gained an artifact.
1. Run `make gen` to fill the generated regions.
1. Implement behaviour in the user-owned regions of the model or RTL files.
1. Run `make run` from the `rundir` to build and simulate.

# make newmodule

`make newmodule` is **create-only**. It writes only files that do not yet exist, and never overwrites or
deletes. Filling the generated regions of an existing file is the job of `make gen`.

Use it before creating any implementation file that Arch2code scaffolds, which includes:

- a new block's model, RTL, base class, wrapper, or testbench files;
- an existing block that is gaining a previously skipped artifact, for example a block changing from
  `hasRtl: false` to `hasRtl: true`.

Do not create these files with a direct file write. Edit only the user-owned body regions after
`make newmodule` and `make gen` have produced the file.

The model scaffold is a single C++20 module interface unit, `model/<block>.cppm`, produced by the
`blockModule` file map entry. The release 1.x `.h` and `.cpp` pair no longer exists.

Because a scaffolded module interface unit is empty until `make gen` fills it, the best-effort
`compdb` refresh at the end of `make newmodule` may fail silently. This is by design and never aborts the
target.

`make newmodule` also writes the create-once, user-owned build makefiles listed under
`fileGeneration.scaffold` in the base configuration — the top Makefile, `include/make/shared.mk`,
`rundir/Makefile`, and `rtl/Makefile` — but only when they are absent. Thereafter the user owns them, so
repeating the command on a project that already has them is a silent no-op.

# Manifest-driven builds

Source discovery is manifest-driven. During database creation, `config/createBuildManifest.py` records the
layout's source and include directories and the generated-file set in the database, and emits them to
`.gen/build.mk`. No Makefile edits are needed as blocks or subdirectories are added.

## The EXTRA generation seam

The manifest lists only the files that Arch2code scaffolds whole through the file map. A **user-hosted
generated-region file** is different: its name and location are user-authored, and Arch2code injects only
its generated sections. Examples are the address header produced by the `includes` template, typically
`model/regAddresses.h`, and the encoder units produced by the encoder templates, for example
`model/<project>Encoders.h` and `rtl/<project>Encoder_package.sv`.

These files carry generated-code markers, yet `make newmodule` never creates them, so the manifest does
not list them. Each must be wired onto the matching seam in the project's `include/make/shared.mk`, above
the line that includes `a2c-common.mk`:

```make
# User-hosted generated-region files: arch2code injects generated sections into
# these user-authored hosts. They are not fileMap-scaffolded, so they ride the
# EXTRA generation seam.
EXTRA_SC_GEN_FILES = $(REPO_ROOT)/model/regAddresses.h $(REPO_ROOT)/model/mixedEncoders.h
EXTRA_SV_GEN_FILES = $(REPO_ROOT)/rtl/mixedEncoder_package.sv
```

Split by host language: SystemC and C++ hosts (`.h`, `.cpp`, `.cppm`) on `EXTRA_SC_GEN_FILES`, and
SystemVerilog hosts (`.sv`, `.svh`) on `EXTRA_SV_GEN_FILES`. The seams are empty by default. Leaving one
unwired silently drops the file from **both** generation and compilation.

# Project build configuration

Each project owns two small files.

`include/make/shared.mk` sets the project identity and includes the common rules:

```make
A2C_ROOT = $(shell git rev-parse --show-toplevel)
REPO_ROOT = $(A2C_ROOT)/examples/helloWorld

PROJECTNAME = helloWorld
TB_TOP_MODULE = helloWorld_tb
HDL_TOP_MODULE = helloWorld

-include $(A2C_ROOT)/pro/include/make/a2cPro.mk
include $(A2C_ROOT)/include/make/a2c-common.mk
```

The `-include` of the Pro makefile is unconditional in the file but conditional at make time, because of
the leading dash, so a base-only project silently skips the missing file.

`rundir/Makefile` includes `shared.mk`, adds any external dependencies, and then includes the SystemC
rules:

```make
REPO_ROOT = $(shell git rev-parse --show-toplevel)/examples/helloWorld
include $(REPO_ROOT)/include/make/shared.mk

EXTRA_CPP_SRC      =
EXTRA_CPP_INCLUDES =
EXTRA_LD_FLAGS     =
EXTRA_O3_CPP_SRC   = $(filter %Includes.cpp %IncludesFW.cpp, $(SC_GEN_FILES))

include $(A2C_ROOT)/include/make/a2c-systemc.mk

run: $(BIN_DIR)/$(BIN)
ifndef VL_DUT
	$(BIN_DIR)/$(BIN) $(PROJECTNAME)
else
	$(BIN_DIR)/$(BIN) $(PROJECTNAME) --vlInst $(HDL_TOP_MODULE)
endif
```

Useful additional variables include `EXTRA_PRJ_SRC_DIRS` for project source directories,
`EXTRA_A2C_SRC_DIRS` to opt in to Arch2code-supplied source such as the firmware board support package
stubs, and `SKIP_GEN=1` to suppress generation during a build.

Under project composition, every child project has its own `shared.mk` and `rundir/Makefile`, and can be
built and run independently. See
[IP Reuse and Project Composition](7-IP-Reuse-And-Project-Composition).

# Constraints

- Do not run `arch2code.py` directly; use the make targets.
- Do not edit between the generated-code markers. Change the YAML, the view helper, or the template, and
  then re-run the normal target. See [Generator Control](Generator-Control).
- Do not delete implementation files unless that is genuinely intended. Files are not recreated
  automatically, because the system uses in-place generation.
