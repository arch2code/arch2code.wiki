# Introduction

> **Use the make targets.** In normal project work, `arch2code.py` is never invoked directly: the make
> targets set the Python path, locate the builder, apply project-specific environment variables, track
> dependencies between YAML and generated code, and select the correct working directory. See
> [Build and Make Targets](9-Build-And-Make-Targets).
>
> This page documents the underlying command line for reference, for tool development, and for
> understanding what a make target does.

Arch2code runs in several modes:

1. New project creation
1. Database creation
1. File creation
1. File processing
1. Query and diagram modes

# Common options

## --yaml \<projectFile>

May be abbreviated to `-y`. Path to the input project YAML file, which is the basis of the project
definition. See [YAML Project File](1-Yaml-Project-File).

## --db \<dbfile>

Path to the SQLite database file, for either creation or use. It is recommended that the database file is
placed at the root of the workspace. If `--db` is given without `--yaml`, read-only mode is implied.

## --readonly

May be abbreviated to `-r`. Opens the database in read-only mode. This option should be used for all file
creation and file processing modes.

## --debug

May be abbreviated to `-d`; `--verbose` is an alias. Increases the verbosity of the debug output.

## --file \<filename>

The file to be operated on by the SystemC or SystemVerilog generators.

## --version

May be abbreviated to `-v`. Prints the tool version or revision. Combined with `--readonly`, prints the
bare version with no colouring, which is convenient for build scripts.

Note that the version reported here is the tool revision. The **authoring format** version is a separate
concept, declared as `yamlFormat: 2` in the project file.

Colour output is suppressed when the `NO_COLOR` environment variable is set to `1`, `true`, or `yes`.

# New project creation

## --newproject

Steps through the process of creating a new project, scaffolding the project file and the directory tree.
Run it at the root directory of the new project. It requires neither `--yaml` nor `--db`.

The scaffolded project file carries `yamlFormat: 2`. The build makefiles are copied from an existing
example and renamed for the project.

# Database creation

Database creation requires both `--yaml` and `--db`. This is what `make db` performs.

The step parses and validates the YAML, resolves expressions, runs the post-parse scripts, computes
derived facts, writes the schema tables and the configuration blobs, and emits the build manifest.

# File creation

File creation mode requires `--db` and `--readonly`.

## --newmodule

Creates the necessary file shells for the project. This is what `make newmodule` performs. It is
create-only: it writes only files that do not yet exist and never overwrites or deletes.

## --overwrite

Forces existing files to be overwritten. Use with care. Without this option, only missing files are
created.

# File processing

All file processing operations require `--db` and `--readonly`.

## --systemc

May be abbreviated to `-sc`. Runs the SystemC generator on the file given by `--file`.

## --systemVerilogGenerator

May be abbreviated to `-sv`. Runs the SystemVerilog generator on the file given by `--file`.

## --initialSystemVerilogPackagesGenerator

May be abbreviated to `-isvp`. Creates SystemVerilog packages automatically, one per context. A context at
`my.yaml` produces `myPackage.sv`; an included context at `a/a.yaml`, relative to the top context,
produces `a/aPackage.sv`.

## --instances \<instanceList>

A list of instances in the design to be used for generation with `--systemc` or
`--systemVerilogGenerator`. If omitted, all instances are used.

# Documentation generation

## --docgen

Runs the document generator.

### --docout \<file>

The document output file. Defaults to `arch.txt`.

### --instance \<instance>

The instance to document. If omitted, defaults to the top level.

### --depth \<n>

The depth to document. A depth of 1 documents the instance block definition and the contained instances,
but no details of those contained instances.

When `--docgen` is combined with `--file`, the document generator runs against that file and
`--diagramOutDirectory` must also be supplied.

## --regspec

Writes the register specification site source, an Antora component, into the folder given by
`--regspecOut`. Use it through `make regspec`. See [Register Specification](Register-Specification).

### --regspecOut \<dir\>

The output folder. Required with `--regspec`.

# Diagrams

## --diagram

Creates the instances diagram. With `--debug`, the diagram is opened for preview.

## --diagramNoConnections

Creates the instances diagram without connections, which helps when debugging connectivity issues.

## --drawStructure \<path>

Draws a structure. The path takes the form `context.structureName`.

## --diagramOutFilename \<name>

May be abbreviated to `-dof`. Sets the diagram output filename. Defaults to the project name.

## --diagramOutDirectory \<dir>

May be abbreviated to `-dod`. Sets the diagram output directory.

## --diagramDeleteGV

May be abbreviated to `-ddgv`. Removes the intermediate Graphviz `.gv` text file. When set, the output is
`filename.svg`; when unset, it is `filename.gv.svg`.

## --bgcolor \<colour>

Sets the background colour for diagrams, for example `transparent`, `white`, `black`, or `grey`.

## --colors \<colour> ...

Specifies the colour palette used for structure diagrams. `--colors white` disables per-bit colouring. A
list of more than one colour rotates through the list. The default restarts the colour scheme every eight
bits, so that byte boundaries are easy to see; four colours highlight nibbles.

## --flows

Creates all specified flows. This option is currently **not supported** and reports an error.

# Query options

## --instancesWithBlockType

May be abbreviated to `-ibt`. Prints the defined instances, the block type of each instance, and the
contexts in which each is defined.

## --blockContexts

May be abbreviated to `-bc`. Prints each instance together with all the contexts defined for it in the
design. This assists in building SystemVerilog packages.

# The migration tool

Project migration is performed by a separate script, `migrateYaml.py`, invoked through `make migrate`. It
is text-only in its first phase and never opens the database there, because an unmigrated project cannot
pass the format gate.

| Option | Action |
| --- | --- |
| *(no options)* | Dry run: prints the full report and changes nothing |
| `--write` | Applies the edits |
| `--sweep --db \<db>` | Orphan sweep and the database-backed re-stamp phases |
| `--port --db \<db>` | Transplants legacy block user code into the new module unit |
| `--to-hierarchical` | Opt-in relocation from the functional to the hierarchical layout |

See [Migrating to 2.0](10-Migrating-To-2.0).

# Removed options

The 1.x spellings `--newProject` and `--newModule` are now `--newproject` and `--newmodule`.
