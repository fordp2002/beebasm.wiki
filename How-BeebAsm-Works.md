# How BeebAsm Works

BeebAsm is not like most modern assemblers. It does not simply turn one source file into one object file. Instead it behaves much like assembling inside BBC BASIC on a real BBC Micro, where *you* decide what to save, and under what name.

## Memory is a canvas

While assembling, BeebAsm keeps a 64 KB image of the 6502 address space. `ORG` puts the "pen" at an address, and each instruction or data directive writes bytes there and advances the pen. At any point the source can:

* move the pen somewhere else with `ORG`, `SKIP`, `SKIPTO` or `ALIGN`;
* **save** any range of the canvas to a file with `SAVE`;
* wipe a range with `CLEAR` and paint over it again.

Because everything is assembled in one session, **labels and variables persist across all the blocks of code**. A routine in main RAM can call one in sideways RAM and vice versa, even though they are saved as separate files. See [Techniques and Recipes](Techniques-and-Recipes).

## Saving: files or disc images

What `SAVE` does depends on the command line:

| Command line | `SAVE "name", ...` writes |
|---|---|
| neither `-do` nor `-o` | a host file called `name` in the current directory |
| `-do disc.ssd` | a file called `name` **inside** the new DFS disc image |
| `-o file` | allows `SAVE` with no name, which writes to `file` (once only) |

A source file with no `SAVE` at all produces no output, and BeebAsm prints `warning: no SAVE command in source file.` if it assembled any code.

## Two passes

BeebAsm reads the source twice. Pass one works out the values of labels, so that **forward references** work everywhere: you can branch to, or load the address of, a label defined further down the file. Pass two generates the real code and does the saving and listing.

Consequences you will occasionally notice:

* A forward reference is assumed to be a 16-bit (absolute) address on pass one. If on pass two the symbol turns out to be a **zero-page** value, the instruction would assemble shorter, so the code differs between the passes. BeebAsm detects this and stops with *"Assembled object code has changed between 1st and 2nd pass. Has a zero-page symbol been forward-declared?"*. The fix is to define zero-page variables **before** the code that uses them (this is verified: defining `zp = &70` after `LDA zp` fails, even if the definition is before the `SAVE`). Forward references to labels in main code are fine.
* `PRINT` output and the `-v` listing appear once, during pass two.
* Disc image writing, `PUTFILE`, `PUTTEXT` and `PUTBASIC` only take effect on pass two.
* `RND()` and `TIME$` are held constant between the two passes (the random generator is re-seeded identically each pass, and the assembly time is captured once at start-up).

## The life of one run

1. Parse the command line. `-D`/`-S` symbols are defined first.
2. If a disc image is being written, create it (copying the template first if `-di` was given).
3. Pass one over the source (following any `INCLUDE`s).
4. Pass two over the source, saving files as `SAVE`, `PUTFILE`, `PUTTEXT` and `PUTBASIC` are met.
5. If `-d`/`-dd` was given and there were no errors, dump the symbols.
6. Exit with status `0` on success or `1` on any error.

On an error BeebAsm prints the file name, line number, a message, the offending line and a caret, and stops immediately.

Next: [Command-Line Options](Command-Line-Options).
