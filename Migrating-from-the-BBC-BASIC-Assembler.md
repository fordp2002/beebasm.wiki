# Migrating from the BBC BASIC Assembler

BeebAsm deliberately looks like the assembler inside BBC BASIC (`[ OPT n ... ]`), so most code assembles with small changes. This page lists what to change.

## What stays the same

* Labels are `.name`.
* Several instructions per line separated by colons.
* `ORG` is `P%=` (and `*` is `P%`).
* Expression operators `AND`, `OR`, `EOR`, `DIV`, `MOD`, and the numeric functions (`SIN`, `SQR`, `INT`, ...).
* `EQUB`, `EQUW`, `EQUD`, `EQUS`.
* The BBC BASIC habit of writing an opcode straight in front of a symbol (`STAaddr`) still works unless you use `-w`.
* Hex with `&`, character constants with `'A'`.
* `ASSERT`-like checks you would have done with `IF ... PRINT`.

## What changes

| BBC BASIC assembler | BeebAsm |
|---|---|
| `[` and `]` delimit assembly | no delimiters; the whole file is assembler |
| `OPT 0..3` controls listing and error handling | `-v` / `-q` / `VERBOSE`; errors always stop |
| `P%=&2000 : O%=...` (two passes by hand) | `ORG &2000`; BeebAsm does two passes itself |
| `\` and `;` comments **end at a colon** | comments run to the **end of the line** |
| `FOR I%=0 TO 7 ... NEXT` | `FOR n, 0, 7 ... NEXT` (with commas; loop is unrolled at assembly time) |
| `IF cond THEN ...` | `IF cond ... ENDIF` (always needs `ENDIF`) |
| forward references inside `FOR` break | they **work** |
| variables are assignable | variables **cannot be reassigned** in the same scope |
| `A% = ...` integer variable names | plain names (`a = 5`); names may contain only letters, digits and underscores (no `%` or `$` suffix) |
| `*SAVE "X" start end` after assembling | `SAVE "X", start, end` inside the source |
| `EQUS "abc"` only | `EQUB` takes strings too; lists of items are allowed in all EQU directives |
| `CALL`/`*RUN` from BASIC to test | emulate the disc image |
| `LDA #addr MOD 256` | same, or `LDA #LO(addr)` / `LDA #<addr` |
| (check old code that relies on it) | unary `-` binds tighter than `^` here, so `-2^2` is `4` |
| (not applicable) | `TIME$` is the date/time at which assembly started |

## Things BeebAsm adds

* Conditional assembly with `IF/ELIF/ELSE/ENDIF`.
* Macros with parameters.
* Local label scopes with `{ }`, plus `.*` and `.^`.
* `INCLUDE`, `INCBIN`, `PUTFILE`, `PUTTEXT`, `PUTBASIC`.
* `GUARD`, `CLEAR`, `COPYBLOCK`, `SKIPTO`, `ALIGN`.
* String variables and functions, `EVAL`, `ASM`.
* `-D`/`-S` and `=?` for configurable builds.
* Output straight into DFS images, templates, boot files.

## A conversion example

BBC BASIC:

```
10 FOR pass=0 TO 3 STEP 3
20 P%=&2000
30 [OPT pass
40 .start LDX #0
50 .loop LDA text,X:BEQ done:JSR &FFEE:INX:BNE loop
60 .done RTS
70 .text EQUS "Hello":EQUB 0
80 ]
90 NEXT
100 *SAVE Hello 2000 +100
```

BeebAsm:

```
ORG &2000
.start LDX #0
.loop  LDA text,X:BEQ done:JSR &FFEE:INX:BNE loop
.done  RTS
.text  EQUS "Hello":EQUB 0
.end
SAVE "Hello", start, end
```

```
beebasm -i hello.asm -do hello.ssd -boot Hello -v
```

## Common stumbling blocks

* A comment that used to be terminated by a colon now swallows the rest of the line, including any code after the colon.
* Reusing a variable name now fails: use new names or scopes.
* `IF` needs `ENDIF`.
* Zero-page symbols must be defined before use (see [How BeebAsm Works](How-BeebAsm-Works)).
* Macro names clashing with opcodes (see [Macros](Macros)).
* Indirect syntax that begins with `(` in an *expression* operand: use `[ ]` for grouping.

Next: [FAQ and Gotchas](FAQ-and-Gotchas).
