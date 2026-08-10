# Overview

An `eval:` string computes a constant value from other constants. In release 2.0 the expression language
is a **frozen integer SystemVerilog constant-expression subset**. It is no longer Python.

The motivation is that every retained operator has one identical spelling in SystemVerilog, C++, and C,
so the parsed expression can be emitted symbolically into generated RTL, generated model code, and
firmware headers without translation. It also removes the arbitrary-code-execution surface of the former
approach, which substituted text and then called Python's `eval()`.

Expressions are parsed once, at database creation time, into a language-neutral intermediate
representation. The canonical serialization is persisted, so opening the database never re-parses or
re-evaluates an expression.

# Where eval is accepted

- `constants:` entries, in place of `value:`.
- `enum:` entries, in place of `value:`.

Other fields that reference a constant do so by bare name and are not expressions. For example a type's
`width:` names a constant directly, with no `$` prefix.

# Symbol references

| Form | Meaning |
| --- | --- |
| `$NAME` | Reference to a constant or enum value by bare name; resolved through the include chain of the referring file |
| `${name/context}` | Already-qualified reference. This is the canonical and reload form, needed because `/` is the division operator |

Authors write the `$NAME` form. The qualified form appears in persisted canonical strings.

An unresolved bare symbol is a parse-time error, so misspellings are caught during parsing rather than
producing a silent zero.

# Operators

Higher precedence binds more tightly. All binary operators are left-associative; the ternary conditional
is a separate right-associative layer that binds looser than every binary operator.

| Precedence | Operators |
| --- | --- |
| 8 | `*` `/` `%` |
| 7 | `+` `-` |
| 6 | `<<` `>>` |
| 5 | `<` `<=` `>` `>=` |
| 4 | `==` `!=` |
| 3 | `&` |
| 2 | `^` |
| 1 | `\|` |
| lowest | `cond ? then : otherwise` |

Prefix unary operators: `+`, `-`, `~`.

Parentheses may be used freely for grouping.

## Functions

`$clog2(...)` is the only function. It returns the ceiling of the base-two logarithm, that is the number
of bits required to represent the given number of distinct values.

## Evaluation semantics

Evaluation follows SystemVerilog and C++ integer semantics, not Python semantics.

- `/` truncates toward zero. It is **not** Python floor division. The two differ only for negative
  operands.
- `%` follows the truncated quotient.
- Division or modulo by zero is an error.
- A negative shift count is an error.
- `$clog2` of a value less than or equal to zero is an error.

# Literals

Integer literals are spelled in SystemVerilog form.

| Form | Example |
| --- | --- |
| Unsized decimal | `255`, `4_095` |
| Sized based literal | `8'hFF`, `12'd4095` |
| Unsized based literal | `'hFF`, `'b1010` |
| Signed based literal | `'shFF` |

Underscore separators are permitted. Bases are `b` (binary), `o` (octal), `d` (decimal), and `h`
(hexadecimal). Octal is normalized to hexadecimal internally, because C has no clean octal spelling. The
authored radix is recorded so that the value can be re-spelled in the generated output; the authored bit
width is not retained, because the intermediate representation models unbounded integers.

## Rejected at parse time

| Rejected | Reason |
| --- | --- |
| `0x1F`, `0b1010`, `0o17` | C-style prefixes; use the SystemVerilog form, for example `'h1F` |
| `1.5`, `1e6` | Real literals and scientific notation are not supported |
| `x`, `z`, `?` digits | Cannot be evaluated to an integer |
| bare `<` or `>` used as shift | Only `<<` and `>>` are shifts |
| `=` | Not an operator; `==` is probably intended |
| `!` alone | Not an operator; `!=` is probably intended |
| `**`, `~^`, `^~`, `$bits` | Out of grammar |
| `.bit_length()` and other method calls | Python syntax; use `$clog2(...)` |

# Examples

```yaml
constants:
  BUFFER_SIZE:       {value: 1024, desc: "Buffer size in words"}
  BUFFER_ADDR_WIDTH: {eval: "$clog2($BUFFER_SIZE)", desc: "Address width for the buffer"}
  TOTAL_SIZE:        {eval: "$BUFFER_SIZE * 2", desc: "Double buffer size"}
  ENTRIES_PER_LINE:  {eval: "$HORIZONTAL_SIZE / $PIXELS_PER_CLOCK", desc: "Entries per line"}
  DEBAYER_OFFSET:    {eval: "($DEBAYER_DIMENSION - 1) / 2", desc: "Half the window, truncated"}
  PIXEL_MAX:         {eval: "(1 << $BITS_PER_PIXEL_COLOR) - 1", desc: "Maximum pixel value"}
  BYTE_MASK:         {eval: "'hFF", desc: "Byte mask"}
```

# Migration from release 1.x Python expressions

`make migrate` converts legacy expressions automatically, and the conversion is idempotent and
minimal-diff: an expression that already parses under the new grammar is left byte-identical.

| Before, Python | After, SystemVerilog subset |
| --- | --- |
| `($VERTICAL_SIZE-1).bit_length()` | `$clog2($VERTICAL_SIZE)` |
| `e.bit_length()` (general form) | `$clog2(e + 1)` |
| `($DEBAYER_DIMENSION - 1) // 2` | `($DEBAYER_DIMENSION - 1) / 2` |
| `$HORIZONTAL_SIZE // $PIXELS_PER_CLOCK` | `$HORIZONTAL_SIZE / $PIXELS_PER_CLOCK` |
| `(1 << $BITS_PER_PIXEL_COLOR) - 1` | unchanged; already valid |

The following constructs are reported as requiring manual conversion, are never rewritten automatically,
and block the migration stamp until resolved:

- real-valued expressions, for example `$DWORD / 2.0`;
- exponentiation with `**`;
- Boolean literals and non-`bit_length` method calls.

Convert each by hand, normally to a literal `value:` entry or to an equivalent integer expression. Note
that a `valueType: real` constant cannot be expressed in this grammar and must carry a literal `value:`.

See [Migrating to 2.0](10-Migrating-To-2.0).

# Worst-case derivation

If an expression references a parameterizable constant, the constant is *derived parameterizable*: the
same expression tree is evaluated a second time, resolving each referenced symbol to its worst-case
`maxValue`, and the result is stored as this constant's `maxValue`. A derived constant must therefore
**not** carry a hand-written `maxValue`. See
[Parameterizable IP and Variants](6-Parameterizable-IP-And-Variants).
