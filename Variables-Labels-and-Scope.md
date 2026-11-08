# Variables, Labels and Scope

## Variables

Define a variable at any point with BASIC syntax:

```
addr   = &70
name   = "Bob"
width  = 40
height = width * 25 DIV 40
```

Both numbers and strings can be stored. A variable **cannot be reassigned** once defined in its scope; a second assignment is the error *"Symbol already defined."* This is different from BBC BASIC.

### Conditional assignment `=?`

```
LIVES =? 3
```

defines `LIVES` only if it is not already defined. Together with `-D` and `-S` on the command line (see [Command-Line Options](Command-Line-Options)) this provides overridable defaults:

```
beebasm -i game.asm -D LIVES=5      → LIVES is 5
beebasm -i game.asm                 → LIVES is 3
```

Because a symbol cannot be defined twice, you must **not** also assign it with a plain `=`; use `=?` for anything you might define from the command line. Checked: with `level =? 3`, `-D 'level=&10'` gives 16, `-D level` gives -1 and no option gives 3.

## Labels

`.name` defines a label with the current address. Labels and variables share one symbol table (labels are marked as labels, which matters only for the `-d` symbol dump).

## Scopes

Curly braces `{ ... }` open a scope. Symbols defined inside exist only inside the braces, so ordinary labels such as `.loop` or `.skip` can be reused in every routine without clashing. Scopes can nest. A symbol in an inner scope hides one of the same name in an outer scope (as in C).

```
.initialise
{
    LDY #31
    LDA #0
.loop                  ; visible only within the braces
    STA buffer,Y
    DEY
    BPL loop
    RTS
}

.copy
{
    LDY #31
.loop                  ; fine to define .loop again in a new block
    LDA source,Y
    STA dest,Y
    DEY
    BPL loop
    RTS
}
```

The following also open a scope of their own: each pass of a `FOR ... NEXT` loop, and each expansion of a macro.

### Exporting a label: `.*label`

A label written with an asterisk is **global**: visible everywhere, even though it is defined inside a scope.

```
.copy_10
{
    LDX #10
.*copy_x               ; global entry point
    DEX
.loop
    LDA from,X
    STA to,X
    DEX
    BPL loop
    RTS
}

JSR copy_10
LDX #20
JSR copy_x             ; works because it is global
```

### Promoting a label to the parent: `.^label`

A label written with a caret is visible in the **immediately enclosing** scope.

```
.contrived
{
    LDX #255
    {
        LDY #3
    .^loop
        DEX
        BEQ exit
        DEY
        BNE loop
    }
    LDY #7
    JMP loop           ; .loop *is* visible here
.exit
    RTS
}
JMP loop               ; error: .loop is NOT visible here
```

`.^label` cannot promote a symbol out of a `FOR` loop or macro (*"Symbol scope cannot promote outside current FOR loop."* / *"... current macro."*).

### A module pattern

Wrap a whole file in `{ }`, expose the entry points with `.*`, and share private helpers between sub-blocks with `.^`. `examples/scopejumpdemo2foo.6502` does exactly this: it is `INCLUDE`d by `scopejumpdemo2.6502`, exports `foo` and `bar`, and shares `ldy_3_and_rts` between them without letting the rest of the program see it.

```
{
    .*foo
    {
        LDA &70
        CMP #42
        BCC lt_42
        LDX #2
        JMP ldy_3_and_rts
    .lt_42
        LDX #4
    .^ldy_3_and_rts          ; visible to bar, hidden from the main program
        LDY #3
        RTS
    }
    ...
}
```

## The VERBOSE symbol

If neither `-v` nor `-q` is given, `VERBOSE = 1` or `VERBOSE = 0` in the source switches the listing on or off. It can be set only in a new scope (checked: `VERBOSE=1` at top level lists everything after it; inside braces it lists only that scope).

## Scopes and `INCLUDE`

An `INCLUDE` cannot be placed inside a `FOR` loop **or** a `{ }` block (checked: both give *"Cannot include a source file within a FOR loop or braced block."*), but the included file may contain its own braces. See [Including Files and Source Control](Including-Files-and-Source-Control).

Next: [Directives Overview](Directives-Overview).
