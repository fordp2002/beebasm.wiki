# Command-Line Options

```
beebasm [options] -i <source file>
```

`-i` is the only mandatory option. Options may appear in any order. An option that takes a value (such as `-do`) consumes the next argument; there is no `=` form except for the symbol options `-D` and `-S`, whose *value* contains one.

## Summary

| Option | Argument | Purpose |
|---|---|---|
| `-i` | `<file>` | Source file to assemble (**required**) |
| `-o` | `<file>` | Default output file for a `SAVE` with no filename |
| `-do` | `<file>` | Create a new DFS disc image and save into it |
| `-di` | `<file>` | Use an existing disc image as a template (needs `-do`) |
| `-boot` | `<DFS name>` | Add a `!Boot` that runs this file (new discs only) |
| `-opt` | `<n>` | `*OPT 4,n` boot option of the new disc |
| `-title` | `<text>` | Disc title (max 12 characters) |
| `-cycle` | `<n>` | Disc cycle number |
| `-v` | | Verbose: print a listing of assembled code |
| `-q` | | Quiet: no listing |
| `-vc` | | Visual C++ style error messages |
| `-d` | | Dump global labels after assembly |
| `-dd` | | Dump local labels after assembly |
| `-labels` | `<file>` | Write the `-d`/`-dd` dump to a file instead of the screen |
| `-w` | | Require whitespace between an opcode and what follows |
| `-D` | `<sym>[=<value>]` | Define a numeric symbol before assembly |
| `-S` | `<sym>=<string>` | Define a string symbol before assembly |
| `-h`, `-help`, `--help` | | Show the option list |

## Input and output

### `-i <filename>`

The source file to process. Without it BeebAsm stops with `No source file`.

### `-o <filename>`

Makes `SAVE` usable **without** a filename; that one save goes to this file. This lets you use BeebAsm like a conventional assembler:

```
beebasm -i prog.asm -o prog.bin
```

with `SAVE start, end` in the source. Only one nameless `SAVE` is allowed per project. A `SAVE` with a name still saves under that name, whether or not `-o` is given.

### `-do <filename>`

Name of a **new** disc image. All `SAVE`, `PUTFILE`, `PUTTEXT` and `PUTBASIC` output goes into it. An existing file of that name is overwritten. See [Saving and Disc Images](Saving-and-Disc-Images).

### `-di <filename>`

Use an existing disc image as the starting point. Its contents are copied to the output image and your files are added. Typical use: a template that already holds a BASIC loader. Rules:

* it requires `-do`, and the two names must differ (otherwise: *"If a disc image file is provided as input, a different filename must be provided as output"*);
* the template's catalogue is kept as-is, so **`-title`, `-cycle`, `-opt` and `-boot` have no effect** on the result (they only configure a freshly created blank disc);
* a file in your source with the same DFS name as one already on the template is an error (*"File already exists on DFS disc image"*).

### `-boot <DFS filename>`

On a new blank disc, creates a `!Boot` file containing

```
*BASIC
*RUN <DFS filename>
```

and sets the disc to `*OPT 4,3` so that Shift+Break runs it.

> **README discrepancy.** The README says `-opt` overrides `-boot`. In BeebAsm 1.11 it is the other way round: when `-boot` is given the boot option is forced to 3, and a simultaneous `-opt 2` is ignored (checked by building a disc with `-boot MyCode -opt 2` and inspecting the catalogue). Use `-opt` on its own if you want another value.

### `-opt <value>`

Sets the `*OPT 4,n` value of a new blank disc: 0 = none, 1 = `*LOAD`, 2 = `*RUN`, 3 = `*EXEC !Boot`. Only the low two bits are stored. The test suite uses it with a file called `!BOOT` saved by `SAVE`.

### `-title <title>`

Disc title. More than 12 characters is rejected with `Disc title cannot be longer than 12 characters`. Quote it if it contains spaces: `-title "Hello there"`.

### `-cycle <n>`

The cycle number shown next to the title in the catalogue (stored as one byte).

## Console output

### `-v` and `-q`

`-v` prints every assembled instruction with its address and bytes, label names, and `Saving file '...'` messages. `-q` suppresses this. If neither is given, the source can decide with the `VERBOSE` symbol: `VERBOSE=1` turns the listing on, `VERBOSE=0` off, and the value can be changed only inside a new scope (see [Variables, Labels and Scope](Variables-Labels-and-Scope)). When `-v` or `-q` is on the command line, the `VERBOSE` symbol is ignored.

### `-vc`

Formats errors like Visual C++: `file(line): error: message` instead of the default `file:line: error: message`. Useful when BeebAsm is run from an IDE that parses compiler output.

### `-d`, `-dd`, `-labels <file>`

After a **successful** assembly, print the symbol table in a format suitable for the Swift tool and debuggers/emulators that can read it:

```
[{'start':8192L,'loop':8212L,'finished':8222L,'mytext':8223L,'end':8237L}]
```

* `-d` dumps **global** (top-level) labels, sorted by address. String-valued symbols are skipped.
* `-dd` dumps **local** labels, those defined inside `{ }` blocks, macros and loops (in the observed output each name carries a leading `.`).
* `-labels <file>` writes the dump to a file rather than standard output.

Values are decimal addresses with an `L` suffix. The format is documented in the README as "used internally by Swift, and just documented for completeness".

### `-h`, `-help`, `--help`

Prints the version and option list and exits with status 0. Unknown options print `Bad parameter: ...` and exit with status 1.

## Assembler behaviour

### `-w`

Requires **whitespace** (or a colon) between an opcode and what follows, to allow macro names that start with an opcode name. Without `-w`, BBC BASIC style is allowed: a variable `ck_axy = &70` followed by `stack_axy` would be read as `STA &70`. With `-w`, a macro called `stack_axy` is fine. From 1.11:

* with `-w`, mnemonics must be followed by a space or colon;
* without `-w`, a macro name may **not** begin with a mnemonic (error: *"Macro name cannot start with an assembler mnemonic. Use the -w command-line option to allow this."*).

See [Macros](Macros).

### `-D <symbol>` / `-D <symbol>=<value>`

Defines a numeric symbol before assembly starts. Note the **space** after `-D`. Without `=value` the symbol is `-1` (`TRUE`). The value can be decimal, hex (`&`, `$` or `0x` prefix) or binary (`%`) and may be negative.

```
beebasm -i game.asm -D debug -D 'LIVES=5' -D 'SCREEN=&7C00'
```

(Quote values containing `&` or `$` in Unix shells.)

### `-S <symbol>=<string>`

Defines a string symbol; the string may be quoted.

```
beebasm -i game.asm -S NAME=Bob
```

### Defaults with `=?`

A variable cannot be assigned twice, so a symbol defined with `-D` cannot also be defined with an ordinary `=`. Use **conditional assignment** `=?` in the source for defaults that the command line may override:

```
LIVES =? 3          ; 3 unless -D LIVES=n was given
debug =? FALSE
```

## Exit status

| Status | Meaning |
|---|---|
| 0 | Success (a missing `SAVE` is only a warning) |
| 1 | Bad command line, I/O error, or assembly error |

Next: [Source File Syntax](Source-File-Syntax).
