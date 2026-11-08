# Conditionals and Loops

## `IF ... ELIF ... ELSE ... ENDIF`

Assembles code conditionally. The condition is any expression; zero is false and anything else (including `-1`/`TRUE`) is true.

```
IF rom
    ORG &8000
    GUARD &C000
ELIF tube
    ORG &B800
    GUARD &F800
ELSE
    ORG &3C00
    GUARD &7C00
ENDIF
```

Like everything in BeebAsm, these can be placed on one line separated by colons, but **`ENDIF` is always required**, even on a single line (unlike BBC BASIC):

```
IF debugraster:LDA #3:STA &FE21:ENDIF

IF a=1:PRINT "one":ELIF a=2:PRINT "two":ELSE:PRINT "other":ENDIF
```

`IF` blocks can be nested. Errors you may meet: *"ELIF without IF."*, *"ELSE without IF."*, *"ENDIF without IF."*, *"IF without ENDIF."*, *"Too many nested IFs."*

Conditional assembly combines naturally with `-D` (see [Command-Line Options](Command-Line-Options)):

```
debug =? FALSE
IF debug
    ... diagnostic code ...
ENDIF
```

```
beebasm -i prog.asm -D debug -do test.ssd
```

## `FOR var, start, end [, step] ... NEXT`

A loop that is **unrolled at assembly time**: the body is assembled once per iteration. It works like BASIC's `FOR...NEXT`, but the syntax uses commas:

```
FOR n, 0, 10, 2          ; n = 0, 2, 4, 6, 8, 10
    PRINT n
    LDA #0:STA &900+n
    LDA #n:STA &901+n
NEXT
```

* `start`, `end` and `step` are expressions and may be real numbers. Steps can be negative (`FOR n,10,0,-5` gives 10, 5, 0) or fractional (`FOR n,0,1,0.5`). The step defaults to 1; a step of 0 is an error (*"Step value cannot be zero."*). The end value is **inclusive**.
* The loop variable exists only inside the loop.
* Any labels or variables defined inside the body are also local to the loop.
* Unlike BBC BASIC, **forward references to labels inside the loop work**, so this multiply routine is valid:

```
.multiply
\ multiplies A*X, puts result in product/product+1
CPX #0:BEQ zero
DEX:STX product+1
LSR A:STA product:LDA #0
FOR n, 0, 7
  BCC skip:ADC product+1:.skip     \ would break BBC BASIC!
  ROR A:ROR product
NEXT
STA product+1:RTS
.zero
STX product:STX product+1:RTS
```

* A loop cannot contain an `INCLUDE`. Errors: *"FOR without NEXT."*, *"NEXT without FOR."*, *"Too many nested FORs or braces."*, and *"Symbol already defined."* if the variable name is already in use.

### Table generation

```
.table
FOR n, 1, 32
  EQUB 255 / n
NEXT

IF HI(P%) <> HI(table)
    ERROR "Table crosses page boundary"
ENDIF
```

```
\ build a rather strange table
FOR n, 0, 9
  IF (n AND 1) = 0
    a = n*n
  ELSE
    a = -n*n
  ENDIF
  EQUB a
NEXT
```

Note `a` is local to each iteration of the loop, so it may be assigned again on every pass without a "Symbol already defined" error.

Next: [Macros](Macros).
