# Macros

```
MACRO <name> [, <parameter list ...>]
    ... body ...
ENDMACRO
```

A macro is a named block of source that is assembled each time it is used. It is best explained by an example:

```
MACRO ADDI8 addr, val
  IF val=1
    INC addr
  ELIF val>1
    CLC
    LDA addr
    ADC #val
    STA addr
  ENDIF
ENDMACRO
```

This defines `ADDI8` ("add immediate, 8-bit"): add a constant to a memory location. It takes two parameters. Use it like an instruction:

```
ADDI8 &900, 1            ; increment address &900 by 1
ADDI8 bonus, 10          ; add 10 to the memory location 'bonus'
ADDI8 pills, pill_add    ; pills += pill_add
```

Parameters are expressions evaluated at assembly time; the body can use them anywhere an expression is allowed, including in `IF` conditions, so a macro can choose the most efficient code.

## Calling macros from macros

```
MACRO ADDI16 addr, val
  IF val=0
      ; do nothing
  ELIF val=1
    INC addr
    BNE skip1
    INC addr+1
    .skip1
  ELIF HI(val)=0
    ADDI8 addr, val
    BCC skip2
    INC addr+1
    .skip2
  ELSE
    CLC
    LDA addr
    ADC #LO(val)
    STA addr
    LDA addr+1
    ADC #HI(val)
    STA addr+1
  ENDIF
ENDMACRO
```

Macros can call other macros. The bundled `examples/callstackdemo.6502` defines `add` and `add_twice`, where `add_twice` calls `add`:

```
macro add n
	clc
	adc #n
endmacro

macro add_twice n
	add n
	add n*2
endmacro
```

> **Be careful with hidden effects.** The code a macro assembles is not visible at the call site. In `ADDI16` above the `C` flag ends up differently depending on the inputs (unchanged for `val` of 0 or 1, and wrong if `val<256`). Document what flags a macro preserves.

## Rules

* A macro must be **defined before it is used** (using `foo` before `MACRO foo` gives *"Unrecognised token."*).
* Macros cannot be defined inside other macros (*"Cannot define one macro inside another."*), and a name can only be defined once (*"Macro name already defined."*).
* Each expansion is its own scope, so labels such as `.skip1` do not clash between uses (checked: expanding a macro with `.l` twice works). Symbols in a macro cannot be promoted out of it with `.^`.
* Using the wrong number of parameters is an error (the observed message for too few arguments in 1.11 is *"Bad expression."*; the text *"Wrong number of parameters."* also exists in the source).
* A macro with no parameters is called by name: `sig` or `sig:sig`.
* In a `-v` listing, an expansion is bracketed by `Macro name:` and `End macro name`.
* When an error occurs inside a macro BeebAsm prints a **call stack** showing the chain of macro calls and the `FILE:LINE` of each. See [Diagnostics and Debugging](Diagnostics-and-Debugging).

## Macro names and mnemonics (`-w`)

From 1.11 a macro name may not **begin** with an assembler mnemonic unless you use `-w`:

```
MACRO stack_axy          ; error without -w: starts with "sta"
    PHA:TXA:PHA:TYA:PHA
ENDMACRO
```

```
beebasm -w -i prog.asm ...      ← allowed; but every mnemonic then needs a space/colon after it
```

Without `-w` BeebAsm follows the BBC BASIC assembler's rule that an opcode can be followed immediately by a symbol (checked: with `foo=&70`, the line `STAfoo` assembles as `STA &70`), so a macro called `stack_axy` would be ambiguous. The test `test/3-directives/macro/opcodemacro.6502` uses a macro `DEC16` with `-w`.

Next: [Including Files and Source Control](Including-Files-and-Source-Control).
