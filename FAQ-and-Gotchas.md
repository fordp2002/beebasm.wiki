# FAQ and Gotchas

### BeebAsm says "warning: no SAVE command in source file." and I get no output.
Nothing is written unless the source has a `SAVE` (or `PUTFILE`/`PUTTEXT`/`PUTBASIC` with `-do`). Add `SAVE "name", start, end`, or use `-o file` and a nameless `SAVE start, end`.

### My `.ssd` is only a few KB. Is it broken?
No. BeebAsm writes only as many sectors as it needs; it does not pad to 200 KB. If your emulator insists on a full-size image, pad it (`truncate -s 204800 disc.ssd`).

### Does it make `.dsd` (double-sided) images?
No. It builds single-sided DFS images. See [Saving and Disc Images](Saving-and-Disc-Images).

### "Bad DFS filename."
DFS names are at most 7 characters (plus an optional `X.` directory prefix).

### "File already exists on DFS disc image."
Names are compared ignoring case, within a directory. `SAVE "T"` followed by `PUTFILE ..., "t", ...` clashes. With `-di`, also check the template's contents.

### "Assembled object code has changed between 1st and 2nd pass."
A zero-page variable is defined *after* the instruction that uses it. Move the definition above the first use.

### "Symbol already defined."
Variables cannot be reassigned in one scope. Use a different name, or put the second assignment in a new `{ }` scope or `FOR` iteration. If the symbol came from `-D`, define defaults with `=?`.

### Why is `-2^2` equal to 4?
Unary minus binds more tightly than `^`. Write `-(2^2)`.

### My macro called `stack_axy` is rejected.
Its name begins with a mnemonic (`sta`). Rename it, or use `-w` and make sure every mnemonic is followed by a space or colon.

### My comment swallowed a following instruction.
In BeebAsm, comments run to the end of the line. In BBC BASIC they stopped at a colon.

### `INCLUDE` cannot find my file.
The name is resolved relative to the **working directory** where you run `beebasm`, not the including file's directory. Run from the project root or use paths relative to it.

### Can I `INCLUDE` inside a loop or a block?
No: *"Cannot include a source file within a FOR loop or braced block."* Wrap the **contents** of the included file in braces instead.

### `-opt` doesn't seem to apply.
If you also give `-boot`, the boot option is forced to 3. Also, with `-di` the template's catalogue is used unchanged.

### My `-title` or `-boot` is ignored.
You are probably using `-di`. Title, cycle, option and boot file only configure a new blank disc.

### `PUTFILE`/`PUTBASIC` wrote nothing.
They only act when a disc image is being created (`-do`).

### Can `SAVE` write more than 64 KB?
No: addresses are 16-bit, `end` may be at most &10000. Use several `SAVE`s with `CLEAR`/`ORG` between them for bank-switched memory.

### Is the output deterministic?
Yes, except where you use `RND()` without `RANDOMIZE`, or embed `TIME$`.

### How do I see label addresses?
`PRINT ~label` while assembling, or `-d`/`-dd` (optionally `-labels file`) to dump them all. Variables are not included in the dump.

### How do I pass a build flag from a Makefile?
`beebasm -i main.asm -D RELEASE -D 'VERSION=3' -S NAME=Foo -do out.ssd`.

### What's the difference between `-q` and no option?
Both give no listing by default. `-q` additionally prevents the source's `VERBOSE=1` from turning the listing on; `-v` forces it on regardless of `VERBOSE`.

### Where do I report bugs?
See [About and License](About-and-License).
