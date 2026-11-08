# Examples and Demos

BeebAsm ships with a demo and several small example sources. All commands below are run from the repository root and were checked against 1.11.

## The demos

### `demo.6502`: spinning sphere

```
beebasm -i demo.6502 -do demo.ssd -boot Code -v
```

A flicker-free animation of a spinning globe of dots, updating at 50 Hz. It demonstrates:

* defining constants and zero-page locations (`numdots`, `radius`, `ORG 0` for zero page layout);
* building **lookup tables** with `FOR` loops and the maths functions (`SIN`, `ABS`, `PI`);
* conditional assembly: set `debugrasters = FALSE` to `TRUE` (near the top of the file) to colour the screen border for each processing stage (red while plotting, magenta while waiting for the vsync, blue while erasing);
* `GUARD`, `SAVE "Code", start, end`.

Controls: **Z** and **X** change rotation speed, **Esc** quits. The built `demo.ssd` in the repository is a prebuilt copy. In testing, building from the source produced an identical image.

### `relocdemo.6502`: self-relocating code

```
beebasm -i relocdemo.6502 -do relocdemo.ssd -boot Code -v
```

The same demo, running at a low address (&300) using the *reload address* parameter of `SAVE`. See [Techniques and Recipes](Techniques-and-Recipes).

## The examples directory

| File | What it shows | Notes |
|---|---|---|
| `assertdemo.6502` | multiple `ASSERT`s with forward-referenced values | **Fails on purpose** (`assert 1+2==3, 2+2 == 5`), showing the error format |
| `callstackdemo.6502` | macro calling a macro, error inside nested macros | **Fails on purpose**, showing the "Call stack" output |
| `filelinecallstackdemo.6502` | `FILELINE$` and `CALLSTACK$` in `PRINT` | builds successfully |
| `jump_table_at_end.6502` / `.md` | a jump table aligned to end just below a page boundary | see [Techniques and Recipes](Techniques-and-Recipes) |
| `scopejumpdemo1.6502` | `.*label` and `.^label` | |
| `scopejumpdemo2.6502` + `scopejumpdemo2foo.6502` | an `INCLUDE`d module with private labels | |
| `stringfunctions.6502` | every string function, as `ASSERT`s | |
| `autolinenumdemo.6502` + `.bas` | `PUTBASIC` with and without line numbers | |

### A tour of `assertdemo.6502`

```
org &2000

.start
	assert (addr_offset + 3) <= 255

	\ You can assert multiple things if you wish:
	assert 65==65, loop == start + 4
	assert 1+2==3, 2+2 == 5          ; fails: 2+2 is not 5

	assert start == &2000
	...
org &9000
.some_object
for i, 0, 253
	equb 0
next
.addr
	equd 0
addr_offset = addr - some_object
```

Note that `addr_offset` is used before it is defined (a forward reference), which is fine because the first pass has worked it out by the time the second pass assembles the code.

### A tour of `callstackdemo.6502`

```
macro add n
	clc
	adc #n
endmacro

macro add_twice n
	add n
	add n*2
endmacro

.start
	lda &70
	add_twice 4
	add_twice 200        ; 200*2 = 400: too large for an immediate
```

The error output shows the offending line (`adc #n`, line 5) and the chain `callstackdemo.6502:10` (inside `add_twice`) then `:16` (the call site).

### `stringfunctions.6502`

Demonstrates, among others, that variables are case sensitive (`foo`, `Foo`), and the identity `TIME$ = TIME$("%a,%d %b %Y.%H:%M:%S")`.

## The test suite as a source of examples

The `test/` directory contains hundreds of tiny programs, organised by feature: `1-values`, `2-expressions`, `3-directives`, `4-assembler`, `5-errors`, `6-projects`. Files ending `.fail.6502` are *expected* to fail. They are a good place to see exactly what is, and is not, legal. See [Testing and Contributing](Testing-and-Contributing).

Next: [Migrating from the BBC BASIC Assembler](Migrating-from-the-BBC-BASIC-Assembler).
