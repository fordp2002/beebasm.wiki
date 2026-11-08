# Directives Overview

Directives are the keywords that control assembly. They are case-insensitive and may share a line with instructions, separated by colons. This page is the index; each group has its own page.

| Directive | Syntax | Page |
|---|---|---|
| `ORG` | `ORG <addr>` | [Memory](Memory-Directives) |
| `CPU` | `CPU <0 or 1>` | [Memory](Memory-Directives) |
| `SKIP` | `SKIP <bytes>` | [Memory](Memory-Directives) |
| `SKIPTO` | `SKIPTO <addr>` | [Memory](Memory-Directives) |
| `ALIGN` | `ALIGN <alignment>` | [Memory](Memory-Directives) |
| `GUARD` | `GUARD <addr>` | [Memory](Memory-Directives) |
| `CLEAR` | `CLEAR <start>, <end>` | [Memory](Memory-Directives) |
| `COPYBLOCK` | `COPYBLOCK <start>, <end>, <dest>` | [Memory](Memory-Directives) |
| `EQUB` | `EQUB a [, b, ...]` | [Data](Data-Directives) |
| `EQUW` | `EQUW a [, b, ...]` | [Data](Data-Directives) |
| `EQUD` | `EQUD a [, b, ...]` | [Data](Data-Directives) |
| `EQUS` | `EQUS "text" [, "text", byte, ...]` | [Data](Data-Directives) |
| `MAPCHAR` | `MAPCHAR <ascii>, <code>` / `MAPCHAR <first>, <last>, <code>` | [Data](Data-Directives) |
| `INCBIN` | `INCBIN "file"` | [Data](Data-Directives) |
| `SAVE` | `SAVE ["name",] start, end [, exec [, reload]]` | [Saving](Saving-and-Disc-Images) |
| `PUTFILE` | `PUTFILE host, [beeb,] start [, exec]` | [Saving](Saving-and-Disc-Images) |
| `PUTTEXT` | `PUTTEXT host, [beeb,] start [, exec]` | [Saving](Saving-and-Disc-Images) |
| `PUTBASIC` | `PUTBASIC host [, beeb]` | [Saving](Saving-and-Disc-Images) |
| `IF` / `ELIF` / `ELSE` / `ENDIF` | `IF expr ... ENDIF` | [Conditionals](Conditionals-and-Loops) |
| `FOR` / `NEXT` | `FOR var, start, end [, step] ... NEXT` | [Conditionals](Conditionals-and-Loops) |
| `MACRO` / `ENDMACRO` | `MACRO name [, params] ... ENDMACRO` | [Macros](Macros) |
| `INCLUDE` | `INCLUDE "file"` | [Including Files](Including-Files-and-Source-Control) |
| `ASM` | `ASM "instruction text"` | [Including Files](Including-Files-and-Source-Control) |
| `SOURCELINE` | `SOURCELINE <line> [, "file"]` | [Including Files](Including-Files-and-Source-Control) |
| `PRINT` | `PRINT item [, item ...]` | [Diagnostics](Diagnostics-and-Debugging) |
| `ASSERT` | `ASSERT expr [, expr ...]` | [Diagnostics](Diagnostics-and-Debugging) |
| `ERROR` | `ERROR "message"` | [Diagnostics](Diagnostics-and-Debugging) |
| `RANDOMIZE` | `RANDOMIZE <n>` | [Diagnostics](Diagnostics-and-Debugging) |
| `{` `}` | scope braces | [Variables, Labels and Scope](Variables-Labels-and-Scope) |
| `.label`, `.*label`, `.^label` | label definitions | [Variables, Labels and Scope](Variables-Labels-and-Scope) |
| `=`, `=?` | variable definition | [Variables, Labels and Scope](Variables-Labels-and-Scope) |

`\` and `;` introduce comments, and `:` separates statements.
