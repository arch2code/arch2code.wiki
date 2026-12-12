# Overview

`make regspec` writes a register specification site for a design: an overview page with the address map,
a register index of every register and memory in address order, and one page per block. Every value on
the site comes from the project database, and the site makes no network request when it is opened.

# Make targets

Run both targets from the project directory, the one that holds the project `Makefile`.

| Target | Action |
| --- | --- |
| `make regspec` | Write the site source, an Antora component, into `REGSPEC_DIR` |
| `make regspec-site` | Run `regspec`, then build the site with Antora into `REGSPEC_DIR/site` |

`make regspec` runs:

```bash
arch2code.py --db <project>.db -r --regspec --regspecOut $(REGSPEC_DIR) $(EXTRA_GEN_OPTS)
```

`regspec-site` needs `antora` on `PATH`. Antora reads a local content source only from a folder with a
`.git` directory, so the target runs `git init` and one empty commit in `REGSPEC_DIR` the first time. It
stops with an error if `REGSPEC_DIR/.git` exists and is not a directory. Antora runs with
`--log-failure-level=warn`, so a warning fails the build. The target prints the path of `site/index.html`.

| Variable | Meaning |
| --- | --- |
| `REGSPEC_DIR` | Output folder. The default is `.gen/regspec`. `make clean` removes `.gen`, and with it a `REGSPEC_DIR` inside `.gen`; a folder outside `.gen` is left in place |
| `EXTRA_GEN_OPTS` | Extra `arch2code.py` options, passed to `regspec` as to `db`, `gen` and `newmodule` |

# Output folder

`--regspec` writes a `.a2c-regspec` marker file into the output folder. It refuses a folder that holds
files but no marker, so it never writes over a folder it did not create. It also refuses an output path
that is a file, and a `docs/` or `supplemental-ui/` that is a link or a file. On a later run it deletes
and rewrites only `docs/` and `supplemental-ui/`. The playbook sets `output.clean: true`, so Antora
replaces `site/` on each build.

| Path | Content |
| --- | --- |
| `.a2c-regspec` | Marker file |
| `antora-playbook.yml` | Antora playbook |
| `docs/` | Antora component: `antora.yml`, `modules/ROOT/nav.adoc`, `pages/index.adoc`, `pages/register-index.adoc`, `pages/blocks/<block>.adoc` |
| `supplemental-ui/` | Styles, scripts and partials, copied from `templates/doc/regspec/supplemental-ui` in the builder |
| `site/` | The built site, written by `regspec-site` |

# What the site shows

## Address map

The address map is the design tree under the instance named by `topInstance` in the project file. A
definitions-only project has no `topInstance`, so `--regspec` stops with an error. Each register and
memory lists its absolute address in every instance, with the firmware header expression for it.

## Access types

The site shows each register's `regType` as written, as a badge on the register page, in the block's
register summary and in the register index. The overview legend explains each access type the design
uses. The badges fall into four color families: write-only, write side effects, read side effects and
write-once. The access types themselves are listed in
[Medium Level Arch](3-Yaml-Medium-Level-Arch#regtype-values).

## Bit diagram and field table

Each register shows its fields as a bit diagram and a table. A register wider than 32 bits gets one
diagram row per 32-bit word, labeled with the word offset (`+0x0`, `+0x4`, and so on).

- The table has the columns Bits, Field, Type, Reset and Description. A register wider than 32 bits adds
  a Word column before Bits.
- The Bits cell gives the bit range, and for a field wider than one bit its width in muted text, for
  example `[3:2] 2b`. The row for unused bits above the register's width shows its width the same way.
- Type names the field's type from the structure.
- A reserved field, declared in the structure or added by `align` padding (`reserved0`, `reserved1`,
  ...), keeps its name, reset and description. Its box is hatched with a muted label, like the unused
  bits above the register's width, and its table row is muted with the name in italics and an empty Type
  cell.
- In the diagram, a field box shows the field name when it fits, and the width under the name for a field
  wider than one bit. A name that does not fit is drawn outside the box with a leader line and no width.
  A field split across two words shows only its name in each box.
- The diagram shows no reset value. The Reset column and the tooltip of each box give it.

## Enumerated fields

A field whose type has enumerated values shows its type name in violet. Its description holds a Values
box that lists each value with its name and description, and tags the value the field resets to. A later
field of the same type in the same table says "Same values as" and names the first field and its own
reset value, for example "Same values as `m0`; resets to `MODE_HIGH`". When no enumerated value matches
the reset, it gives the reset in hex.

## Parameterizable blocks

A parameterizable block gets one diagram and field table per distinct layout, labeled with the instances
that have it and their parameter values. Memories show rows and row width per layout. Addresses and
decode ranges are the worst case over all variants, as the firmware header gives them.

# Example pages

The images come from the `apbDecode` and `ip_test` examples, and from a copy of `uvmRegs` with one
register per access type. The `apbDecode` site is built by the top-level `make doc-build`. The
generated site is not checked in.

The overview page shows the design counts, the access legend and the address map:

![Overview page of the apbDecode register specification](images/regspec-overview.png)

A 48-bit register gets two 32-bit diagram rows. Field `fb` spans both words, so its boxes show only its
name, while `fa` and `fc` show their width:

![The rwUn0A register of apbDecode](images/regspec-wide-register.png)

A parameterizable block gets one diagram and field table per variant:

![The ipCfg register of ip_test at two parameter variants](images/regspec-variants.png)

The `mode` field of `ipCfg` has enumerated values. The Values box tags `IP_MODE_OFF`, the reset value:

![The mode field of ip_test ipCfg with its enumerated values](images/regspec-enum-field.png)

The access legend and a block's register summary, from the `uvmRegs` copy with every access type:

![Access type legend and register summary](images/regspec-access-types.png)

The register index lists every register and memory in address order. The filter keeps the rows that
contain every word typed:

![Register index of apbDecode filtered by roA](images/regspec-register-index.png)
