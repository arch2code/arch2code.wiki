# Overview

Release 2.0 ships first-class support for AI coding assistants. The repository carries the rules and
task-scoped skill files, and make targets deploy them into the layout each tool expects.

The intent is that an assistant working on an Arch2code project follows the same rules a trained engineer
would: the YAML is the single source of truth, generated regions are never edited by hand, files are
scaffolded with `make newmodule`, and `arch2code.py` is never invoked directly.

# Installing the rules and skills

Run these from the project root.

| Target | Installs for |
| --- | --- |
| `make agents-setup` | Claude Code, Gemini CLI, OpenCode, and a cross-tool location |
| `make cursor-setup` | Cursor IDE |
| `make agent-dev-setup` | The Arch2code builder development skills, on all platforms including Cursor |
| `make agents-clean` | Removes the agent artifacts. `FORCE=1` also removes a modified `AGENTS.md` |
| `make cursor-clean` | Removes the Cursor artifacts |
| `make agent-dev-clean` | Removes the builder development skills |

## What agents-setup creates

| Artifact | Purpose |
| --- | --- |
| `AGENTS.md` | The project's agent rules, created from the template and then owned by the project |
| `CLAUDE.md` | Symlink to `AGENTS.md` |
| `GEMINI.md` | Symlink to `AGENTS.md` |
| `ARCH2CODE_AI_RULES.md` | Symlink to the toolchain's consolidated authoring rules |
| `.claude/skills/<name>/SKILL.md` | Skills for Claude Code |
| `.gemini/skills/<name>/SKILL.md` | Skills for Gemini CLI |
| `.opencode/skills/<name>/SKILL.md` | Skills for OpenCode |
| `.agents/skills/<name>/SKILL.md` | Cross-tool skill location |
| `.agents-setup.md5` | Checksum recorded so that `agents-clean` does not silently discard a modified `AGENTS.md` |

`AGENTS.md` is created only when absent, so a project may edit it freely thereafter. Where an extension
such as Arch2Code Pro supplies additional rules, its skill-routing fragment is appended during creation.

## What cursor-setup creates

| Artifact | Purpose |
| --- | --- |
| `.cursorrules` | Pointer to the installed rules |
| `.cursor/rules/*.mdc` | Auto-applied rules, carrying `globs` front matter |
| `.cursor/skills/<name>/SKILL.md` | On-demand skills |

# The rule and skill sources

Everything installed comes from the toolchain, so a project picks up updated guidance simply by updating
the toolchain and re-running the setup target.

| Source | Content |
| --- | --- |
| `AGENTS.md.template` | The agent rules template, including the skill routing table and the critical constraints |
| `rules/*.md` | Always-available rules, deployed to Cursor as auto-applied `.mdc` rules |
| `rules/skills/*.md` | Task-scoped user skills |
| `rules/dev-skills/*.md` | Skills for developing the Arch2code toolchain itself |
| `cursor-rules-templates/*.mdc` | Cursor-format rule templates |
| `ARCH2CODE_AI_RULES.md` | Consolidated authoring rules and worked patterns |
| `STRUCTURES_AND_DATA_TYPES_REFERENCE.md` | Definitive type and structure representation contract |
| `SYSTEMC_API_USER_REFERENCE.md` | User-facing SystemC API reference |

The always-available rules are:

| Rule file | Scope |
| --- | --- |
| `project-conventions.md` | Core conventions, naming rules, design checklist, critical constraints |
| `architecture-yaml.md` | Architecture YAML conventions and common pitfalls |
| `systemc-model.md` | SystemC model implementation |
| `systemc-shared.md` | Shared SystemC guidance |
| `systemc-testbench.md` | SystemC testbench guidance |
| `systemverilog-rtl.md` | SystemVerilog RTL guidance |

# Skill routing

The template instructs the assistant to load the skill matching the task **before** editing, rather than
treating skills as optional background reading.

| Intent | Skill |
| --- | --- |
| Project initialization and `project.yaml` | `setup-project` |
| Address map, decode, firmware headers | `manage-address-space` |
| Register and memory decode hierarchy | `design-register-decode` |
| Architecture YAML, blocks, interfaces, wiring | `design-architecture` |
| Constants, types, structures | `design-types-structures` |
| Parameterizable blocks, variants, `ipParameters` | `design-parameterizable-blocks` |
| YAML includes and multi-file management | `design-yaml-includes` |
| Register decode design | `design-register-decode` |
| Build, run, and file creation | `manage-build` |
| Project migration | `migrate-project` |
| Address control migration | `address-migration` |
| SystemC modules, threads, logging | `systemc-core` |
| SystemC locking, arbitration, events | `systemc-synchronization` |
| SystemC ports and channels | `systemc-interfaces` |
| SystemC design patterns | `systemc-patterns` |
| RTL modules, state machines, resets | `rtl-core` |
| RTL registers | `rtl-registers` |
| RTL arbitration | `rtl-arbitration` |
| RTL datapath | `rtl-datapath` |
| RTL interfaces | `rtl-interfaces` |
| RTL patterns | `rtl-patterns` |
| Model to RTL conversion | `systemc-to-rtl` |
| RTL to model conversion | `rtl-to-systemc` |
| Testbenches and scoreboards | `verify-testbench` |
| Regression tests | `run-regression-tests` |
| Co-simulation and Verilator wrappers | `verify-cosimulation` |
| RTL review | `review-rtl` |
| Model review | `review-model` |
| Debugging | `debug` |

The Pro extension adds further skills, for example tandem verification.

# The critical constraints

These are the rules the deployed guidance enforces, and they are worth stating for human contributors
too.

1. **Command execution.** Never run `arch2code.py` directly. Always use the make targets: `make gen`,
   `make db`, `make newmodule`, `make clean`, `make run`. RTL lint runs with `make lint` in the `rtl`
   directory.
1. **File creation.** Before creating any implementation file, or enabling a previously skipped artifact
   through `hasRtl`, `hasMdl`, `hasVl`, or `hasTb`, use `make newmodule`. This applies even when the block
   already exists. Direct file creation is reserved for genuinely user-owned files that Arch2code does not
   scaffold.
1. **Code editing.** Never edit between `GENERATED_CODE_BEGIN` and `GENERATED_CODE_END`. Edit only
   outside those regions; if the generated content is wrong, change the YAML, the view helper, or the
   template, and regenerate.
1. **File deletion.** Do not delete implementation files unless explicitly intended. Generation is
   in-place, so files are not recreated automatically.
1. **Single source of truth.** All implementation artifacts are generated from the YAML definitions.

# Developing the toolchain itself

`make agent-dev-setup` installs the development skills, which describe the internal contracts a change to
the toolchain must respect:

- `builder-base-development.md` — the generator, template, and project database contracts, including the
  strict split between database creation, database opening, and rendering;
- `review-python-code.md` — the Python review checklist.

The key internal contract is that the SQLite database is the only channel between the two execution steps:
project-wide truth derived from YAML is computed once during database creation; language-neutral view
helpers are created when the database is opened; and templates select fields, iterate, and emit text.
Template utilities must not create new semantic views, and generated regions must never be hand-edited.

# Keeping the guidance current

The rules and skills are versioned with the toolchain. After updating the toolchain, re-run
`make agents-setup` and `make cursor-setup` to refresh the deployed copies. `AGENTS.md` itself is not
overwritten once it exists, so review it against `AGENTS.md.template` after a toolchain update if the
project has customized it.
