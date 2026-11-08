# Techniques and Recipes

Because BeebAsm treats memory as a canvas that can be painted, saved and repainted, certain kinds of program are easy to build.

## A program spanning main RAM and two sideways RAM banks

Labels persist across everything assembled in one run, so main RAM routines can page in a bank and call into it, and bank code can call main RAM routines:

```
\\ Declare origin of main RAM code
ORG &1100

\\ Put a guard at the start of screen
GUARD &5800

.mainstart
  LDA #2:STA &FE30   ; page in RAM bank 2
  JSR bank2routine
  ...
.mainroutine
  ...
.mainend

SAVE "Main", mainstart, mainend, mainentry     ; mainentry: your execution label


\\ Declare origin of bank 1 code
ORG &8000

\\ Put a guard after the RAM bank so we don't stray over our boundary
GUARD &C000

.bank1start
  ...
  JSR mainroutine
  ...
.bank1end

SAVE "Bank1", bank1start, bank1end


\\ Clear memory used by previous bank
CLEAR &8000, &C000

\\ Declare origin of bank 2 code
ORG &8000
GUARD &C000

.bank2start
  ...
.bank2routine
  RTS
  ...
.bank2end

SAVE "Bank2", bank2start, bank2end
```

Without the `CLEAR`, assembling bank 2 over bank 1's addresses would be rejected. Run with `-do` and each `SAVE` becomes a file on the disc.

For tidiness put each block in its own file and `INCLUDE` them:

```
INCLUDE "main.asm"
INCLUDE "bank1.asm"
INCLUDE "bank2.asm"
```

(`\\` is two backslashes: the first begins the comment and the second is just text.)

## Target-specific builds with `-D`

```
rom   =? FALSE
tube  =? FALSE

IF rom
    ORG &8000 : GUARD &C000
ELIF tube
    ORG &B800 : GUARD &F800
ELSE
    ORG &3C00 : GUARD &7C00
ENDIF
```

```
beebasm -i prog.asm -D rom -do rom.ssd
beebasm -i prog.asm -D tube -do tube.ssd
beebasm -i prog.asm -do main.ssd
```

## A jump table that never moves

When BASIC `CALL`s machine-code entry points, you want those addresses fixed no matter how the code grows. Put the table just *before* a page boundary at the end of the code:

```
._real_end              \ first location after the end of code

ALIGN &100              \ P% is now on a page boundary
GUARD P%                \ prevent assembling any more code after here
CLEAR _real_end, P%     \ the area from the real end of code up to here is free again
ORG P% - 9              \ wind back 3 bytes per jump table entry
                        \ (EDIT THIS TO SUIT YOUR CODE)

.wibble  JMP real_wibble
.blah    JMP real_blah
.sayXY   JMP real_sayXY

ASSERT ((P% MOD 256) = 0)       \ optional: error if the table fell short of the boundary
```

The listing then shows entry points like `.wibble 7BF7`, `.blah 7BFA`, `.sayXY 7BFD`, which stay fixed as the code in front of them grows. Adjust `HIMEM` in BASIC as the code grows. This recipe is `examples/jump_table_at_end.6502` in the repository.

## Self-relocating code with the reload address

Assemble code at its **native** (run) address, but save it so that it *loads* somewhere DFS-friendly, and have a small relocator at the end of the file move it into place when it runs.

`relocdemo.6502` (the sphere demo of `demo.6502`, rebuilt to run at a low address, &300) does this. Its structure:

1. `ORG NATIVE_ADDR` and assemble the program for the address it will really run at.
2. Put the **relocation code** at the very end of the executable. It is assembled so it runs at the load address; its loop copies the program from the load address to the native address, patching its own address bytes as it goes.
3. `SAVE "Code", START, RELOC_END, RELOC_START+OFFSET, RELOAD_ADDR`: `START` to `RELOC_END` are the assembled bytes, the **exec** address points at the relocator as loaded, and the **reload** address is where DFS puts the file.

Build and inspect it with: `beebasm -i relocdemo.6502 -do relocdemo.ssd -boot Code -v`. The relocation arithmetic is specific to that program, so read the source comments rather than copying it blindly.

You can also copy blocks inside the image with `COPYBLOCK` (see [Memory Directives](Memory-Directives)).

## Look-up tables

```
.sine
FOR n, 0, 255
    EQUB 128 + 127 * SIN(n * 2 * PI / 256)
NEXT

.reciprocal
FOR n, 1, 32
    EQUB 255 / n
NEXT

.fontmap
MAPCHAR 'A','Z', 1
EQUS "HELLO"
```

Check a table does not straddle a page when speed matters:

```
IF HI(P%) <> HI(sine) : ERROR "Table crosses page boundary" : ENDIF
```

## Structured, reusable code with scopes

```
.clear_buffer
{
    LDY #31
    LDA #0
.loop
    STA buffer,Y
    DEY
    BPL loop
    RTS
}
```

Any number of routines may reuse `.loop`. Use `.*name` to export an entry point and `.^name` to share a helper with a neighbouring sub-block (see [Variables, Labels and Scope](Variables-Labels-and-Scope)).

## Putting your BASIC loader on the disc

```
PUTBASIC "loader.bas", "Loader"
```

Write the BASIC program in plain text without line numbers; BeebAsm tokenises it and numbers the lines. Use `-boot Loader` to run it automatically.

## Reproducible builds

If your code uses `RND()` or `TIME$`, builds differ run to run. Use `RANDOMIZE <n>` for the random tables, and avoid embedding `TIME$` where byte-for-byte reproducibility matters (the bundled test suite compares output with known-good images).

## A build script

```
#!/bin/sh
set -e
beebasm -i main.asm -do build/game.ssd -boot Loader -title "GAME" \
        -d -labels build/game.sym -D RELEASE
```

and a `Makefile` rule:

```
game.ssd: main.asm $(wildcard *.asm)
	beebasm -i main.asm -do $@ -boot Loader
```

Next: [Examples and Demos](Examples-and-Demos).
