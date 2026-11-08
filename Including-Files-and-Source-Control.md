# Including Files and Source Control

## `INCLUDE "filename"`

Includes another source file at this point, as if its text had been pasted in. Use it to split a project into modules:

```
INCLUDE "main.asm"
INCLUDE "bank1.asm"
INCLUDE "bank2.asm"
```

Rules (verified against 1.11):

* The name is resolved relative to the **current working directory** of the BeebAsm process, not the directory of the file doing the including. Run BeebAsm from the project root and write paths from there; a path such as `inc/sub.asm` fails when you run from another directory.
* `INCLUDE` is **not allowed inside a `FOR` loop or a `{ }` block** (*"Cannot include a source file within a FOR loop or braced block."*).
* An included file may contain its own `{ }` block, which is how to make a module with private labels: see [Variables, Labels and Scope](Variables-Labels-and-Scope).
* Variables, labels and macros defined in an included file are visible afterwards, subject to the scope rules.
* Include files conventionally use extensions such as `.inc.6502` (the test runner skips `.inc.6502` files).

## `ASM "string"`

Assembles an instruction held in a string expression. Mainly useful in loops and macros:

```
ASM "LDA #&41"

FOR i, 0, 1
    ASM "LDA #" + STR$(i)
NEXT
```

(Checked: the loop assembles `LDA #&00` and `LDA #&01`.)

## `SOURCELINE <line>[, "<file>"]`

Makes error messages behave as if the following lines started at the given line number, in the given file. It is the equivalent of `#line` in C and is intended for **generated source** (for example output from a preprocessor), so errors point back to the original.

```
SOURCELINE 100, "other.asm"
ERROR "hi"            ; reports other.asm:100: error: hi
```

`SOURCELINE` must be the final statement on its line (*"SOURCELINE must be the final statement on a line."*).

## `FILELINE$` and `CALLSTACK$`

Pseudo-variables that give the current location, handy in `PRINT` statements inside macros:

```
macro foo n
    bar n-1
endmacro

macro bar n
    lda #n
    print "Current call stack:", CALLSTACK$, " (end)"
endmacro

.start
    ldy #42
    print "Current location:", FILELINE$
    foo 25
```

See [Diagnostics and Debugging](Diagnostics-and-Debugging).

Next: [Diagnostics and Debugging](Diagnostics-and-Debugging).
