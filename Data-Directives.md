# Data Directives

## `EQUB a [, b, c, ...]`

Inserts one or more **bytes**. Unlike BBC BASIC, a comma-separated list is allowed. Values up to 255 are accepted and `256` or more gives *"Number too big."*. Fractions are truncated towards zero (`EQUB 1.7` stores 1), and negative numbers are stored as their low byte (`EQUB -1` is `&FF`); check negative values carefully, since `-129` is also accepted (as `&7F`). `EQUB` also accepts strings, so it is interchangeable with `EQUS`.

```
EQUB 0, 1, 2, &FF, 'A'
```

## `EQUW a [, b, ...]`

Inserts 16-bit **words**, low byte first. A list is allowed. `EQUW 65536` gives *"Number too big."*

```
.vectors
EQUW start, loop, finish
```

## `EQUD a [, b, ...]`

Inserts 32-bit **double words**, low byte first. (EQUD was added in 1.04, and a bug with large unsigned values fixed in 1.06.)

## `EQUS "string" [, "string", byte, ...]`

Inserts the characters of a string, as their ASCII codes (or codes remapped by `MAPCHAR`). It takes a comma-separated list that may mix strings and bytes, so zero or CR terminators are easy:

```
EQUS "My string", 0            ; zero-terminated
.mytext EQUS "Hello world!", 13, 0
EQUS name, 13                  ; string variables work too
```

String expressions work: `EQUS "Built " + TIME$("%Y-%m-%d"), 13`.

## `MAPCHAR`

```
MAPCHAR <ascii code>, <remapped code>
MAPCHAR <first ascii>, <last ascii>, <remapped code of first>
```

Changes the byte that each character produces in later `EQUS` strings. This suits games with custom fonts where character codes do not match ASCII. The ASCII code must be in the range &20–&7E; the remapped value 0–255.

Example font order: space, `A`–`Z`, digits, then `.,!?-'`:

```
MAPCHAR ' ', 0
MAPCHAR 'A','Z', 1
MAPCHAR '0','9', 27
MAPCHAR '.', 37
MAPCHAR ',', 38
MAPCHAR '!', 39
MAPCHAR '?', 40
MAPCHAR '-', 41
MAPCHAR ''', 42
```

Check: with `MAPCHAR 65,90,1`, `EQUS "ABC"` assembles to `01 02 03`.

## `INCBIN "filename"`

Includes the raw bytes of a host file at the current address. The file name is resolved relative to the **current working directory**, not to the source file. The address advances by the file's length, and over-running &FFFF fails. With `-v`, the listing shows the file name instead of dumping every byte. `INCBIN` takes only the file name (no offset or length arguments).

```
ORG &3000
.sprites
INCBIN "sprites.bin"
.sprites_end
SAVE "Sprites", sprites, sprites_end
```

## Generating tables

Because the full expression language is available inside `FOR` loops, tables are easy:

```
.sinetable
FOR n, 0, 255
    EQUB 128 + 127 * SIN(n * 2 * PI / 256)    ; fraction is truncated
NEXT

.squares
FOR n, 0, 15
    EQUB n * n
NEXT
```

Fractional values are truncated towards zero when stored (checked: `EQUB 128 + 127*SIN(1)` stores `&EA`), and you get *"Number too big."* if an element is 256 or more. See [Conditionals and Loops](Conditionals-and-Loops).

Next: [Saving and Disc Images](Saving-and-Disc-Images).
