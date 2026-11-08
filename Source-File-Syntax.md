# Source File Syntax

BeebAsm source is plain text. Line endings may be LF, CR or CRLF.

## Statements and lines

* Write one instruction per line, or several separated by colons: `LDA #1:STA &70:RTS`.
* A label need not be followed by a colon: `.loop LDA (ptr),Y`.
* Blank lines are ignored.
* Instruction mnemonics and directive keywords are **not case sensitive** (`lda`, `LDA` and `Lda` are equal). Symbol names (labels, variables, macros' parameters) **are** case sensitive: `foo` and `Foo` are different. (Index registers may be lower-case too: `LDA table,x`.)

## Comments

A comment starts with a semicolon `;` or a backslash `\` and runs to the **end of the line**. Unlike the BBC BASIC assembler, a colon does *not* end a comment.

```
\ whole-line comment
LDA #0      ; trailing comment
```

## Labels

A label is defined by a full stop followed by a name: `.loop`. It takes the value of the current assembly address. Labels can be referenced before they are defined (forward references), with the caveat about zero-page symbols in [How BeebAsm Works](How-BeebAsm-Works).

Symbol names begin with a letter or underscore and continue with letters, digits and underscores. A name may begin with the name of an opcode (`ldaVal`, `HIGHSCORE`); function keywords are only recognised when immediately followed by `(`, so `HIGHSCORE` is not read as `HI(`.

Labels can be **scoped**; see [Variables, Labels and Scope](Variables-Labels-and-Scope).

## Numbers

| Form | Example | Notes |
|---|---|---|
| decimal | `42`, `3.14`, `1.2E10`, `1e-7` | integers or reals; scientific notation allowed |
| hex | `&FFEE`, `$FFEE` | |
| binary | `%10110001` | |
| separators | `1_000_000`, `$1_0000` | underscores improve readability |
| character | `'A'` | the ASCII code (use `'''` for a quote) |

Values must convert to the range required where they are used (for example a byte, a 16-bit address). Out of range integers give an error rather than silently wrapping.

## Strings

Double-quoted. A quote inside a string is doubled: `"a""b"` is `a"b`. Strings can be stored in variables, compared, concatenated with `+` and passed to the string functions: see [Expressions and Functions](Expressions-and-Functions). `EQUS` writes them into the object code.

## Variables

`name = expression` defines a variable (numeric or string). It cannot be redefined in the same scope. `name =? expression` defines it only if it is not already defined. Details in [Variables, Labels and Scope](Variables-Labels-and-Scope).

## Instructions and addressing modes

BeebAsm uses the standard 6502 syntax, as accepted by the BBC BASIC assembler.

| Mode | Syntax |
|---|---|
| implied | `RTS`, `INX` |
| accumulator | `ASL A` |
| immediate | `LDA #expr` |
| zero page / absolute | `LDA expr` (zero-page form chosen automatically when the value is below 256) |
| indexed | `LDA expr,X`, `LDA expr,Y` |
| indirect | `JMP (expr)` |
| indexed indirect | `LDA (expr,X)` |
| indirect indexed | `LDA (expr),Y` |
| relative | `BNE label` (range checked; error shows the displacement) |

The choice between zero page and absolute is automatic. An address expression such as `[addr+1]*2` can be wrapped in square brackets: a leading `(` would otherwise be read as an indirect instruction. Square brackets and round brackets are interchangeable in expressions, and the brackets-to-avoid-confusion habit is the whole reason `[ ]` exists.

Branches out of range report the distance, for example: *"Branch out of range. (Branch distance is 200 bytes; 73 more than the maximum 127.)"*

Instruction-specific errors include *"Immediate mode not allowed for this instruction"*, *"Indirect mode not allowed for this instruction"*, *"X indexed mode does not exist for this instruction"*, *"Address is not in zero-page."*, and *"Immediate constants cannot be greater than 255."* The full list is in [Diagnostics and Debugging](Diagnostics-and-Debugging).

### Spacing around opcodes

By default BeebAsm accepts an opcode immediately followed by a symbol (a BBC BASIC quirk). With `-w` there must be a space or colon after the mnemonic. See [Command-Line Options](Command-Line-Options).

## The instruction set

The default is the original NMOS **6502**, documented opcodes only. `CPU 1` additionally enables the **65C02** instructions: `PHX`, `PLX`, `PHY`, `PLY`, `STZ`, `TRB`, `TSB`, `BRA`, plus the extra addressing modes `INC A`, `DEC A`, `BIT #imm`, `JMP (abs,X)` and zero-page indirect `LDA (zp)`. The Rockwell additions (`BBR`, `BBS`, `RMB`, `SMB`) and the WDC `WAI`/`STP` are **not** supported; they give *"Unrecognised token."* (checked against 1.11). Using a 65C02 opcode under `CPU 0` gives the same error. See [Memory Directives](Memory-Directives).

## Current address

`*` or `P%` evaluates to the address currently being assembled. `.label *` is another way of writing a label; `PRINT ~*` shows it in hex.

## Directives

Directive names (ORG, EQUB, MACRO, ...) are also case-insensitive and may share a line with instructions using colons. They are listed in [Directives Overview](Directives-Overview).

Next: [Expressions and Functions](Expressions-and-Functions).
