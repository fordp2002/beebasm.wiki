# BeebAsm Manual

# This Manual is AI Generated, feel free to report issues

**BeebAsm** is a portable 6502 assembler with BBC Micro style syntax. It reads source code that looks very much like the assembler built into BBC BASIC, and can write its output straight into emulator-ready DFS disc images (`.ssd`).

This wiki is the user manual for **BeebAsm 1.11**.

## Where to start

| If you want to… | Read |
|---|---|
| Build or install BeebAsm | [Installation](Installation) |
| Assemble your first program in five minutes | [Quick Start](Quick-Start) |
| Understand the "memory is a canvas" model | [How BeebAsm Works](How-BeebAsm-Works) |
| Look up a command-line switch | [Command-Line Options](Command-Line-Options) |

## Language reference

| Page | Contents |
|---|---|
| [Source File Syntax](Source-File-Syntax) | Statements, comments, labels, number and string literals, addressing modes, 65C02 |
| [Expressions and Functions](Expressions-and-Functions) | Operators, precedence, numeric and string functions, constants |
| [Variables, Labels and Scope](Variables-Labels-and-Scope) | Variables, conditional assignment, `{ }` blocks, `.*label` and `.^label` |
| [Directives Overview](Directives-Overview) | One-page table of every directive |
| [Memory Directives](Memory-Directives) | `ORG`, `CPU`, `SKIP`, `SKIPTO`, `ALIGN`, `GUARD`, `CLEAR`, `COPYBLOCK` |
| [Data Directives](Data-Directives) | `EQUB`, `EQUW`, `EQUD`, `EQUS`, `MAPCHAR`, `INCBIN` |
| [Saving and Disc Images](Saving-and-Disc-Images) | `SAVE`, `PUTFILE`, `PUTTEXT`, `PUTBASIC`, DFS details, templates |
| [Conditionals and Loops](Conditionals-and-Loops) | `IF`/`ELIF`/`ELSE`/`ENDIF`, `FOR`/`NEXT` |
| [Macros](Macros) | `MACRO`/`ENDMACRO` |
| [Including Files and Source Control](Including-Files-and-Source-Control) | `INCLUDE`, `ASM`, `SOURCELINE` |
| [Diagnostics and Debugging](Diagnostics-and-Debugging) | `PRINT`, `ASSERT`, `ERROR`, listings, symbol dumps, error message reference |

## Guides

* [Techniques and Recipes](Techniques-and-Recipes), multi-block projects, sideways RAM, relocation, jump tables, lookup tables
* [Examples and Demos](Examples-and-Demos), a tour of the files shipped with BeebAsm
* [Migrating from the BBC BASIC Assembler](Migrating-from-the-BBC-BASIC-Assembler)
* [FAQ and Gotchas](FAQ-and-Gotchas)

## Project

* [Testing and Contributing](Testing-and-Contributing)
* [Version History](Version-History)
* [About and License](About-and-License)

> **A note on accuracy.** This manual was written from the 1.11 README, the source code, the bundled tests and examples, and by building and running BeebAsm 1.11. Where the behaviour of the program differs from what the original README says, the page says so explicitly (look for the **README discrepancy** notes).
