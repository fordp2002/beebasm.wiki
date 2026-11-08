# Diagnostics and Debugging

## `PRINT`

```
PRINT item [, item ...]
```

Displays text and values during assembly (on pass two only). Items are strings or numeric expressions; prefix an expression with `~` for hex:

```
PRINT "Value of label 'start' =", ~start
PRINT "numdots =", numdots, "dottable size =", dotend-dotstart
PRINT "Free bytes:", &7C00 - P%
```

Numbers are followed by a space; strings are not. A `;` starts a comment, so use `+` to join strings rather than `;`. `FILELINE$` and `CALLSTACK$` can be printed to show where you are:

```
PRINT "Current location:", FILELINE$
PRINT "Current call stack:", CALLSTACK$, " (end)"
```

Typical output (from `examples/filelinecallstackdemo.6502`):

```
Current location:filelinecallstackdemo.6502:14
Current call stack:filelinecallstackdemo.6502:9
filelinecallstackdemo.6502:4
filelinecallstackdemo.6502:17 (end)
```

## `ASSERT`

```
ASSERT expr [, expr, ...]
```

Aborts assembly if any expression is false (zero). Use it to check assumptions about layout:

```
ASSERT (addr_offset + 3) <= 255
ASSERT 65==65, loop == start + 4          ; several at once
ASSERT start == &2000
ASSERT (P% MOD 256) = 0
```

The caret in the error output points at the failing expression:

```
x.asm:1: error: Assertion failed.

ASSERT 1=1, 2=3
            ^
```

## `ERROR`

```
ERROR "message"
```

Aborts assembly with your message, typically inside an `IF`:

```
.table
FOR n, 1, 32
  EQUB 255 / n
NEXT

IF HI(P%) <> HI(table)
    ERROR "Table crosses page boundary"
ENDIF
```

## `RANDOMIZE <n>`

Seeds the generator behind `RND()`. Without it, the generator is seeded from the clock, so every build of a program that uses `RND()` differs. With `RANDOMIZE 5`, output is repeatable (`RND(100)` twice gives `94 57` on 1.11). Since 1.10 the generator uses 32-bit integers, so sequences from older versions differ.

## Listings: `-v`

With `-v` (or `VERBOSE=1`) BeebAsm prints the assembled code with addresses:

```
.start
     2000   A9 16      LDA #&16
     2002   20 EE FF   JSR &FFEE
...
.mytext
     201F   48 65 6C ...
     202B   0D
.end
Saving file 'MyCode'
```

Long data runs are abbreviated (`48 65 6C ...`), macro expansions are bracketed by `Macro name:` and `End macro name`, `INCBIN` lists the file name, and `Processed file 'x' ok` is written to standard error when finished.

## Symbol dumps: `-d`, `-dd`, `-labels`

```
beebasm -i game.asm -do game.ssd -d -labels game.sym
```

writes the global labels sorted by address:

```
[{'start':8192L,'loop':8212L,'finished':8222L,'mytext':8223L,'end':8237L}]
```

Only labels are dumped (not variables set with `=`), and only after a successful assembly. See [Command-Line Options](Command-Line-Options).

## Reading error messages

```
bad.asm:3: error: Symbol not defined.

LDA undefinedlabel
    ^
```

The file name and line, the message, the line itself and a caret at the position. `-vc` changes the first line to `bad.asm(3): error: ...`. Errors stop assembly immediately (exit status 1); BeebAsm reports only the first error.

When the error happens inside a macro, or an included file, BeebAsm adds a **call stack**:

```
callstackdemo.6502:5: error: Immediate constants cannot be greater than 255.

adc #n
     ^

Call stack:
callstackdemo.6502:10
callstackdemo.6502:16
```

Use `SOURCELINE` to relocate error positions for generated files (see [Including Files and Source Control](Including-Files-and-Source-Control)).

## Error message reference

### Command-line and I/O

| Message | Cause |
|---|---|
| `No source file` | no `-i` option |
| `Bad parameter: X` / `Parameter error -` | unknown option, or an option missing its value |
| `Invalid -D expression: X` / `Invalid -S expression: X` | malformed symbol definition |
| `Disc title cannot be longer than 12 characters` | `-title` too long |
| `If a disc image file is provided as input, a different filename must be provided as output` | `-di` without `-do`, or same name |
| `Could not open source file for reading.` | bad `-i` or `INCLUDE` name or wrong working directory |
| `Could not open disc image for reading.` / `Problem reading from disc image.` | bad `-di` file |
| `Disc image is too small. Expected at least N bytes, but file is M bytes.` | truncated `-di` template |
| `Could not create new disc image.` / `Could not write to disc image.` | cannot write `-do` file |
| `Could not open object file for writing.` / `Problem writing to object file.` | plain-file `SAVE` failed |
| `Error opening file.` / `Error reading file.` | `PUTFILE`, `PUTTEXT`, `PUTBASIC`, `INCBIN` host file problem |

### Disc images

| Message | Cause |
|---|---|
| `Bad DFS filename.` | name longer than 7 characters |
| `File already exists on DFS disc image.` | duplicate (case-insensitive) name in the same directory |
| `Too many files on DFS disc image (max 31).` | catalogue full |
| `No room on DFS disc image full.` | no sectors left |
| `Can only use SAVE without a filename once per project.` | second nameless `SAVE` |
| `Cannot specify SAVE without a filename if no default output filename has been specified.` | nameless `SAVE` but no `-o` |

### Syntax and expressions

| Message | Cause |
|---|---|
| `Unrecognised token.` | unknown opcode, directive or macro (including 65C02 opcodes under `CPU 0`) |
| `Symbol not defined.` | undefined label/variable |
| `Symbol already defined.` | redefining a variable in the same scope |
| `Invalid symbol name; ...` | name must start with a letter or underscore |
| `Number too big.` / `Out of range.` / `Number out of range for a 32-bit integer.` | value does not fit |
| `Bad hex.` / `Bad binary expression.` / `Bad expression.` / `Missing value in expression.` / `Expression not found.` | malformed expression or literal |
| `Mismatched parentheses.` / `Mismatched braces.` | unbalanced brackets |
| `Type mismatch.` | string where number expected, or vice versa |
| `Division by zero.` | |
| `Unterminated string.` | missing closing `"` |
| `Missing comma.` / `Unexpected comma encountered.` | argument list problem |
| `Wrong number of parameters.` | directive or macro called with the wrong count |
| `TIME$() result too big.` | `strftime` format yields too long a string |
| `Operation attempted with invalid or out of range values.` | for example a bad function argument |
| `Expression too complex.` | too deeply nested |

### Instructions

| Message | Cause |
|---|---|
| `Immediate constants cannot be greater than 255.` / `Constant cannot be negative.` | |
| `Implied mode not allowed ...`, `Immediate mode ...`, `Indirect mode ...`, `Absolute addressing mode ...` | mode not available for the opcode |
| `X indexed mode does not exist ...` / `Y indexed mode does not exist ...` | |
| `Address is not in zero-page.` | zero-page-only mode with a larger value |
| `Incorrectly formed indirect instruction.` / `Syntax error in absolute instruction.` / `Syntax error in indexed instruction.` | |
| `Out of range address.` | |
| `Branch out of range. (Branch distance is N bytes; M more than the maximum 127.)` | |
| `JMP (addr) will not execute as intended due to the 6502 bug (addr = &xxFF).` | indirect jump through a page-end pointer |
| `Expected an assembly language instruction.` | |

### Directives and flow

| Message | Cause |
|---|---|
| `Guard point hit.` | assembling at a `GUARD`ed address |
| `Trying to assemble over existing code.` | writing over assembled bytes without `CLEAR` |
| `Attempted to skip backwards to an address.` | `SKIPTO` below the current address |
| `Bad alignment.` | `ALIGN` not a power of two |
| `Assertion failed.` | `ASSERT` |
| `Step value cannot be zero.` | `FOR` step of 0 |
| `FOR without NEXT.` / `NEXT without FOR.` / `Too many nested FORs or braces.` | |
| `IF without ENDIF.` / `ELSE without IF.` / `ELIF without IF.` / `ENDIF without IF.` / `Too many nested IFs.` | |
| `Cannot include a source file within a FOR loop or braced block.` | |
| `Symbol scope cannot promote outside current FOR loop.` / `... current macro.` | misuse of `.^label` |
| `Macro name already defined.` / `Cannot define one macro inside another.` / `Unterminated macro (ENDMACRO not found).` / `ENDMACRO encountered without a matching MACRO directive.` | |
| `Invalid macro name; ...` | |
| `Macro name cannot start with an assembler mnemonic. Use the -w command-line option to allow this.` | |
| `SOURCELINE must be the final statement on a line.` | |
| `Assembled object code has changed between 1st and 2nd pass. Has a zero-page symbol been forward-declared?` | forward reference to a zero-page value |
| `Fatal error: the second assembler pass has generated different code to the first.` | other pass inconsistency |
| `Out of memory.` | |

Next: [Techniques and Recipes](Techniques-and-Recipes).
