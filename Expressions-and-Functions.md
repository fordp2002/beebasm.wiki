# Expressions and Functions

BeebAsm accepts complex expressions wherever a value is needed: operands, directive arguments, variable definitions. All BBC BASIC numeric functions are available, which makes it easy to build sine tables and other lookup data directly in the source.

Numbers are held internally as double-precision reals and converted to integers where an integer is needed. Strings are a separate type; mixing them wrongly gives *"Type mismatch."*

## Operators

### Binary operators, highest precedence first

| Precedence | Operators | Meaning |
|---|---|---|
| 7 | `^` | raise to a power |
| 6 | `*`  `/`  `DIV`  `MOD`  `%`  `<<`  `>>` | multiply, divide, integer divide, remainder, shift left, shift right |
| 5 | `+`  `-` | add, subtract |
| 4 | `=` `==`  `<>` `!=`  `<`  `>`  `<=`  `>=` | comparisons (return `-1` for true, `0` for false) |
| 3 | `AND` | bitwise AND |
| 2 | `OR`  `EOR` | bitwise OR, exclusive OR |

Operators of equal precedence are evaluated left to right, so `2^3^2` is `(2^3)^2 = 64`.

### Unary operators

| Operator | Meaning |
|---|---|
| `-x`, `+x` | negate / no-op (precedence 8, **higher than `^`**, so `-2^2` is `(-2)^2 = 4`) |
| `<x` | low byte, same as `LO(x)` |
| `>x` | high byte, same as `HI(x)` |

(Checked on 1.11: `PRINT -2^2` prints `4`. If you want BBC BASIC's usual `-(2^2)`, write it with brackets.)

Round brackets `( )` and square brackets `[ ]` both group. Use `[ ]` for operand expressions that start with a bracket, to avoid confusion with 6502 indirect syntax: `LDA [addr+1]*2`.

`DIV` and `MOD` are integer operations (`7 DIV 2` is 3, `17 MOD 5` is 2). `<<` and `>>` are arithmetic shifts and share precedence with `*` and `/`, so `1<<3+1` is `(1<<3)+1 = 9`.

## Numeric functions

| Function | Result |
|---|---|
| `LO(v)` | low byte; like `v MOD 256` |
| `HI(v)` | high byte; like `v DIV 256` |
| `SQR(v)` | square root |
| `SIN(v)`, `COS(v)`, `TAN(v)` | trigonometric functions (radians) |
| `ASN(v)`, `ACS(v)`, `ATN(v)` | arc-sine, arc-cosine, arc-tangent |
| `RAD(v)` | degrees to radians |
| `DEG(v)` | radians to degrees |
| `INT(v)` | truncate towards zero |
| `ABS(v)` | absolute value |
| `SGN(v)` | `-1`, `0` or `1` |
| `RND(v)` | `RND(1)` is a random real in the range 0 to 1; `RND(n)` is an integer from 0 to n-1 |
| `NOT(v)` | bitwise one's complement |
| `LOG(v)` | base-10 logarithm |
| `LN(v)` | natural logarithm |
| `EXP(v)` | e to the power of v |

A function name only counts as a function when its opening bracket follows **immediately** (`HI(x)`, not `HI (x)`). This is why names like `HIGHSCORE` and `LOGO` are legal variables.

## String functions

| Function | Result |
|---|---|
| `VAL(s)` | value of the decimal number in a string |
| `EVAL(s)` | value of an expression in a string |
| `STR$(v)` | number to decimal string |
| `STR$~(v)` | number to hexadecimal string |
| `LEN(s)` | length |
| `CHR$(v)` | one-character string with that ASCII code |
| `ASC(s)` | ASCII code of the first character |
| `MID$(s, i, n)` | `n` characters starting at one-based index `i` |
| `LEFT$(s, n)`, `RIGHT$(s, n)` | first or last `n` characters |
| `STRING$(n, s)` | `s` repeated `n` times |
| `LOWER$(s)`, `UPPER$(s)` | case conversion |
| `TIME$` | assembly date and time, `"Day,DD Mon Year.HH:MM:SS"` |
| `TIME$("fmt")` | assembly date and time formatted with a C `strftime` format |

`+` concatenates strings; `=`, `<>` etc. compare them. The assembly time is captured once at start-up, so every use of `TIME$` in a run returns the same value.

```
foo = "Foo"
ASSERT foo + " " + "Bar" = "Foo Bar"
ASSERT MID$("Bar", 2, 1) = "a"
ASSERT STR$~(27.3) = "1B"
ASSERT STRING$(3, "ab") = "ababab"
stamp = TIME$("%Y-%m-%d")
EQUS "Built " + stamp, 13
```

`examples/stringfunctions.6502` in the repository exercises every string function.

## Constants and special symbols

| Symbol | Value |
|---|---|
| `PI` | 3.14159265… |
| `TRUE` | `-1` |
| `FALSE` | `0` |
| `*` or `P%` | the address currently being assembled |
| `CPU` | the value set by the `CPU` directive (0 or 1) |
| `VERBOSE` | may be set by the source to turn the listing on/off (see [Command-Line Options](Command-Line-Options)) |
| `FILELINE$` | `"file:line"` of the current statement |
| `CALLSTACK$` | the chain of file/line locations through macros and includes |

Because comparisons return `-1`/`0`, conditions can be combined with bitwise operators: `IF (a>3) AND (b<2)`.

## Using expressions with PRINT

`PRINT` takes a comma-separated list. Prefix a value with `~` to print it in hex:

```
PRINT "start =", ~start, "size =", end-start
```

Numbers are followed by a space in the output, strings are not. A `;` starts a comment, so `PRINT "a"; "b"` prints only `a`.

## Common surprises

* `-2^2` is `4`, not `-4` (see above).
* `=` is both assignment (at the start of a statement) and equality test (inside an expression): `a = 3` defines `a`, but `ASSERT a = 3` tests it.
* Integer conversion errors are real errors: `LDA #300` fails with *"Immediate constants cannot be greater than 255."*; use `LDA #LO(300)` if you mean it.
* `RND()` is re-seeded identically on each assembly pass, so the table you get is consistent between passes. Use `RANDOMIZE n` for repeatable builds (see [Diagnostics and Debugging](Diagnostics-and-Debugging) and [Directives Overview](Directives-Overview)).

Next: [Variables, Labels and Scope](Variables-Labels-and-Scope).
