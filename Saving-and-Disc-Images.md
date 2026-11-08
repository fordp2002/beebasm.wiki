# Saving and Disc Images

Nothing is written unless the source says so. This page covers the four directives that produce output, and the DFS disc image that BeebAsm builds.

## `SAVE`

```
SAVE ["filename",] start, end [, exec [, reload]]
```

Writes the assembled bytes from `start` up to but **not including** `end`.

| Argument | Meaning | Range |
|---|---|---|
| `filename` | name to save under (optional if `-o` is given) | string |
| `start` | first address | 0 to &FFFF |
| `end` | address after the last byte | 0 to &10000 (so `&FFFF` itself can be saved) |
| `exec` | execution address recorded in the catalogue; default `start` | 0 to &FFFFFF; may be a forward reference |
| `reload` | load address recorded in the catalogue; default `start` | 0 to &FFFFFF |

* **To a disc image** (with `-do`): the file is added to the image with the given name, load address (`reload`) and execution address (`exec`). Values above &FFFF set the high bits of the 32-bit address fields (useful for Tube or "I/O processor" addresses such as `&FFFF1900`).
* **To the host** (no `-do`): a plain binary file is written to the current directory. Load/exec addresses are not recorded.
* **Nameless** `SAVE start, end`: allowed only if `-o file` was given, and only once per project (*"Can only use SAVE without a filename once per project."*).
* A source file with no `SAVE` writes nothing and BeebAsm warns: `warning: no SAVE command in source file.`

The *reload* address lets you assemble code at its **native** address but have it load at a DFS-friendly address, ready to be relocated at run time:

```
base = &3000
SAVE start, end, base + end - start - 1, base        ; as used in the test suite
```

`exec` is allowed to refer to a label that is defined *later* in the file (the bundled `saveundefexec` test does this).

### DFS file names

* At most **7 characters** (longer gives *"Bad DFS filename."*).
* An optional single-character **directory** prefix: `"A.Code"` saves file `Code` in directory `A`. With no prefix the directory is `$`.
* Names are compared **case-insensitively** when checking for duplicates; saving a name that already exists in the same directory is an error (*"File already exists on DFS disc image."*).
* A disc holds at most **31 files** and 800 sectors (200 KB). Exceeding these gives *"Too many files on DFS disc image (max 31)."* or *"No room on DFS disc image full."* (the second message is worded oddly in the program, but means the disc is full).

## `PUTFILE`

```
PUTFILE <host filename>, [<beeb filename>,] <start addr> [, <exec addr>]
```

Copies a file from the host operating system straight into the output disc image, byte for byte. If no `beeb filename` is given the host name is used, so it must be 7 characters or fewer (and have no path). `start` is the load address and `exec` defaults to `start`. Both may be forward references.

```
PUTFILE "title.bin", "TITLE", &1900, &1900
PUTFILE "map.bin", &3000           ; beeb name defaults to "map.bin" (7 chars, OK)
```

**Only active when a disc image is being written** (`-do`). Without a disc image `PUTFILE` does nothing.

## `PUTTEXT`

Identical to `PUTFILE`, except the host file is treated as text and every line ending (CR, LF, CRLF or LFCR) is converted to a single CR, the BBC standard.

```
PUTTEXT "readme.txt", "ReadMe", &FFFF0E00
```

## `PUTBASIC`

```
PUTBASIC <host filename> [, <beeb filename>]
```

Reads a **plain-text BBC BASIC program**, tokenises it, and saves it as a native BASIC file in the disc image with load address `&FFFF1900` and execution address `&FFFF8023`. Line numbers are optional: if they are missing they are generated automatically; you may still supply them (needed for computed `RESTORE`/`GOTO`). The tokeniser (reimplemented in 1.11) understands keyword abbreviations and fixes many earlier tokenising bugs.

```
PUTBASIC "loader.bas", "Loader"
```

As with `PUTFILE`, the beeb name defaults to the host name and only takes effect with `-do`. A syntax problem in the BASIC program is reported as `file:line: message`. See `examples/autolinenumdemo.bas`:

```
REM Line numbers are now optional in BASIC programs used with the putbasic
REM command.
100PRINT "but you can give them if you want, so the change is backwards-";
110PRINT "compatible."
FOR I%=1 TO 10
...
```

## The disc image

`-do name.ssd` creates a **new single-sided DFS image**. Facts about what BeebAsm writes:

* The catalogue occupies sectors 0 and 1. File data follows from sector 2 onward, files allocated one after another.
* The image file is only as long as the data needed: it is **not padded to 200 KB**. A disc with one small file may be 1 KB. Most emulators accept this; if one does not, pad it yourself (`truncate -s 204800 disc.ssd` on Linux).
* New files are added at the front of the catalogue.
* Title (`-title`, max 12 chars), cycle number (`-cycle`) and boot option (`-opt` / `-boot`) are set at creation.
* With `-boot name`, BeebAsm saves a file `!Boot` containing `*BASIC` then `*RUN name` (each line ending in CR), with load address 0 and execution address `&FFFFFF`, and forces the boot option to 3.
* DFS double-sided (`.dsd`) output is not generated; the code builds the standard single-sided layout. The README mentions `.dsd` in passing, but the program only ever creates and edits single-sided images (this is my reading of the code; a `.dsd` template was not tested).

### Using a template: `-di`

```
beebasm -i game.asm -di loader.ssd -do game.ssd
```

copies `loader.ssd` to `game.ssd` and adds the assembled files. Typical uses: a BASIC loader, a title screen, or a `!Boot` already on the template. The template's title, cycle and boot option are preserved (the command-line settings for those are ignored). Files you add go in addition to the ones present, subject to the 31-file and 800-sector limits. An undersized template (shorter than its catalogue says) is rejected with a diagnostic such as *"Disc image is too small. Expected at least N bytes, but file is M bytes."*

### Building several discs

BeebAsm builds exactly one disc per run. Run it twice with different `-D` switches or different source files for multiple discs.

## Example: a complete build

```
\ build.asm
ORG &1900
.start
   ...
.end
SAVE "Game", start, end, start

PUTBASIC "loader.bas", "Loader"
PUTFILE  "screen.bin", "Screen", &3000
PUTTEXT  "help.txt", "Help", &FFFF0E00
```

```
beebasm -i build.asm -do game.ssd -boot Loader -title "My Game"
```

Next: [Conditionals and Loops](Conditionals-and-Loops).
