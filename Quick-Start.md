# Quick Start

This page takes you from nothing to a bootable disc image in a few minutes.

## 1. Write a source file

Create `simple.asm`:

```
\ Simple example illustrating use of BeebAsm

oswrch = &FFEE
osasci = &FFE3
addr = &70

ORG &2000         ; code origin (like P%=&2000)

.start
    LDA #22:JSR oswrch
    LDA #7:JSR oswrch
    LDA #mytext MOD 256:STA addr
    LDA #mytext DIV 256:STA addr+1
    LDY #0
.loop
    LDA (addr),Y
    BEQ finished
    JSR osasci
    INY
    BNE loop
.finished
    RTS

.mytext EQUS "Hello world!", 13, 0
.end

SAVE "MyCode", start, end
```

What the interesting lines do:

* `\` and `;` start comments that run to the end of the line.
* `oswrch = &FFEE` defines a variable. Hex literals start with `&` (or `$`).
* `ORG &2000` sets the assembly address, exactly like `P%=&2000` in BBC BASIC.
* `.start` defines a label. A label is introduced by a full stop.
* `LDA #22:JSR oswrch` shows that several instructions can share a line, separated by colons.
* `SAVE "MyCode", start, end` tells BeebAsm which block of assembled memory to write out, and under what name.

## 2. Assemble it

```
beebasm -i simple.asm -do test.ssd -boot MyCode -v
```

The switches mean:

| Switch | Effect |
|---|---|
| `-i simple.asm` | the source file to assemble |
| `-do test.ssd` | create a new disc image called `test.ssd` and save into it |
| `-boot MyCode` | add a `!Boot` file that runs `MyCode`, and make the disc auto-boot |
| `-v` | print a listing of the assembled code |

Output (the listing, abridged):

```
.start
     2000   A9 16      LDA #&16
     2002   20 EE FF   JSR &FFEE
...
.loop
     2014   B1 70      LDA (&70),Y
...
.mytext
     201F   48 65 6C ...
     202B   0D
     202C   00
.end
Saving file 'MyCode'
```

## 3. Run it

Open `test.ssd` in an emulator and hold **Shift** while pressing **Break** (or type `*RUN MyCode`). The program clears the screen, sounds a bell and prints `Hello world!`.

(`!Boot` contains `*BASIC` followed by `*RUN MyCode`, and the disc's boot option is set to `*OPT 4,3`, which means Shift+Break executes `!Boot`.)

## 4. Things you can try next

* Leave out `-do` and `-boot`: BeebAsm then writes `MyCode` as a plain file in the current directory.
* Use `-o out.bin` and write `SAVE start, end` with no filename to behave like a conventional assembler.
* Add `PRINT ~start` to show the address of a label in hex while assembling.
* Break something deliberately (use an undefined label) and read the error message: see [Diagnostics and Debugging](Diagnostics-and-Debugging).

Next: [How BeebAsm Works](How-BeebAsm-Works) explains why `SAVE` is in the source file.
