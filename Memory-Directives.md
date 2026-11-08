# Memory Directives

These directives control where code is assembled and how the 64 KB assembly image is managed. (Background: [How BeebAsm Works](How-BeebAsm-Works).)

## `ORG <addr>`

Sets the address to assemble at. Exactly equivalent to `P%=<addr>` in BBC BASIC. It may be used any number of times, for example to assemble two blocks at different addresses while sharing labels between them.

```
ORG &2000
```

Valid range: 0 to &FFFF.

Assembling over bytes that were already assembled at the same address, without a `CLEAR` in between, is an error: *"Trying to assemble over existing code."* The remedy is `CLEAR` (below). Overlaying is a deliberate-only act.

## `CPU <n>`

Selects the instruction set: `0` is the original NMOS 6502 (the default), `1` is the 65C02. The current value can be read back through the constant `CPU`.

```
CPU 1
STZ &70
PHX
```

See [Source File Syntax](Source-File-Syntax) for what the 65C02 mode does and does not cover. `CPU` can be switched part-way through a file.

## `SKIP <bytes>`

Advances the address by the given number of bytes, leaving them as zero. Use it to reserve a fixed-size space. A negative count gives *"Constant cannot be negative."* The `-v` listing shows the address reached.

## `SKIPTO <addr>`

Advances the address to `addr`, padding with zero bytes. It is an error to skip backwards (*"Attempted to skip backwards to an address."*). Range 0 to &10000.

```
SKIPTO &2100     ; pad out to the next page, wherever we were
```

## `ALIGN <alignment>`

Advances the address to the next multiple of `alignment`. The alignment must be a power of two (checked: `ALIGN 3` gives *"Bad alignment."*).

```
ALIGN &100       ; next page boundary
```

Typical use: place a table on a page boundary so indexed accesses never cross a page and pay the extra cycle.

## `GUARD <addr>`

Puts a guard on an address. Assembling a byte at a guarded address stops with *"Guard point hit."* Guards are how you enforce memory limits:

```
ORG &1100
GUARD &5800     ; start of screen RAM; code must not reach it
```

A guard is checked as bytes are assembled, so it triggers when the assembly pointer lands on the guarded address. Several guards can be active at once.

## `CLEAR <start>, <end>`

Clears all guards between `start` and `end` **and** forgets that those addresses have been assembled, so you may reassemble over them. Range: start 0 to &FFFF, end 0 to &10000 (`end` is exclusive).

```
CLEAR &8000, &C000      ; finished with sideways bank 1; reuse the area for bank 2
ORG &8000
GUARD &C000
```

Without the `CLEAR`, assembling bank 2 at the same addresses would be rejected. (Checked: after `GUARD &2002`, a `CLEAR &2000,&2010` lets three NOPs assemble.)

## `COPYBLOCK <start>, <end>, <dest>`

Copies bytes of already-assembled memory from `start` up to **but not including** `end`, to `dest`. All three arguments are in the range 0 to &FFFF. The copied bytes overwrite whatever is at the destination, so the usual pattern is to reserve the destination first with `SKIP` (which assembles zeros there) and then `COPYBLOCK` into it. After the copy the destination counts as assembled code: assembling more instructions there is an error unless you `CLEAR` it first. Likewise the *source* stays assembled; use `CLEAR` on it if you want to reuse that address range (see the bundled `copyblockreuse` test). The copy cannot run past &FFFF.

```
.start
   LDY #0
.loop
   LDA (&70),Y
   STA (&72),Y
   DEY
   BNE loop
.loopend

SKIP loopend-start           ; reserve space for the copy
COPYBLOCK start, loopend, loopend
.end
SAVE "test", start, end
```

This is the building block for **relocatable code**: assemble a routine at the address where it will *run*, copy it into the data area of a loader, and have the loader copy it into place at run time. See [Techniques and Recipes](Techniques-and-Recipes) and the `SAVE` reload address in [Saving and Disc Images](Saving-and-Disc-Images).

## Choosing between them

| You want to… | Use |
|---|---|
| start a new block at a known address | `ORG` |
| leave a gap of N bytes | `SKIP N` |
| pad up to a known address | `SKIPTO addr` |
| pad to the next page/boundary | `ALIGN n` |
| stop code spilling into screen RAM, ROM, etc. | `GUARD addr` |
| reuse an address range for different code | `CLEAR start, end` then `ORG` |
| copy assembled bytes elsewhere in the image | `COPYBLOCK` |

Next: [Data Directives](Data-Directives).
