# Testing and Contributing

## Running the test suite

The tests need **Python 3** and a built `beebasm` in the repository root. From the repository root:

```
python3 test/testrunner.py            # quiet
python3 test/testrunner.py -v         # verbose
```

or, via the build systems:

```
make test CTEST_OUTPUT_ON_FAILURE=TRUE     # CMake build
make -C src test                           # plain Makefile build
```

GitHub Actions runs the suite on Ubuntu and macOS (GCC and Clang, with `-Wextra -Werror`) and on Windows (MSBuild).

## How the tests work

The runner scans `test/` and its sub-directories (in alphabetical order) for `.6502` files:

| Test name | Meaning |
|---|---|
| `name.6502` | must assemble successfully |
| `name.fail.6502` | must **fail** to assemble |
| `name.inc.6502` | include file, not run directly |
| `name.gold.ssd` | known-good disc image; the output must be byte-identical (the runner adds `-do test.ssd`) |
| `name.gold.txt` | text that the program's console output must contain |

The first line of a test may be a comment containing extra command-line options, for example:

```
\ beebasm -do test.ssd
```

The runner always passes `-v` and `-i`. For instance `test/3-directives/cmdline/boot.6502` starts with `\ beebasm -boot code`.

Test directories:

| Directory | Covers |
|---|---|
| `1-values` | number literals, `-D` definitions, bad literals |
| `2-expressions` | operators, string functions, scoping of symbols |
| `3-directives` | each directive: `CLEAR`, `COPYBLOCK`, `INCBIN`, `MAPCHAR`, `PUTBASIC`, `PUTFILE`/`PUTTEXT`, `SAVE`, `SKIP`, `SKIPTO`, `SOURCELINE`, command-line options, `-di` templates |
| `4-assembler` | complete instruction sets (6502 and 65C02), indirect addressing parsing, local forward branches, scope jumps |
| `5-errors` | error message format, line numbers, call stacks |
| `6-projects` | assembling the whole demo and comparing to a gold image |

## Adding a test

1. Put a new `.6502` file in the most relevant directory.
2. For an expected failure name it `something.fail.6502`.
3. To check output bytes, assemble it with `-do test.ssd`, inspect the result carefully, and copy it to `something.gold.ssd`.
4. To check messages, capture the output and save the relevant lines in `something.gold.txt`.
5. Run the runner and make sure everything passes.

## Source code map

All the code is in `src/`:

| File | Role |
|---|---|
| `main.cpp` | command-line parsing, the two-pass driver |
| `sourcefile.cpp`, `sourcecode.cpp` | reading source, `FOR`/`IF`/macro bookkeeping |
| `lineparser.cpp` | parses lines and labels |
| `commands.cpp` | the directive handlers (`SAVE`, `ORG`, `PUTFILE`, ...) |
| `expression.cpp` | expression evaluator, all operators and functions |
| `assemble.cpp` | the 6502/65C02 instruction encoder |
| `symboltable.cpp`, `scopedsymbolname.h` | symbols and scopes |
| `macro.cpp` | macro table |
| `objectcode.cpp` | the 64 KB assembly image, guards, overlap checks |
| `discimage.cpp` | DFS catalogue and `.ssd` writer |
| `basic_tokenize.cpp`, `basic_keywords.cpp` | `PUTBASIC` tokeniser |
| `asmexception.h` | every error message |
| `globaldata.cpp` | global options |
| `random.cpp`, `stringutils.cpp`, `literals.cpp`, `value.h` | helpers |

Source is C++11 and the project compiles with strict warnings (`-Wall -W -Wcast-qual -Wshadow -Wcast-align -Wold-style-cast -Woverloaded-virtual`), so keep contributions warning-free. The repository includes an `.editorconfig`.

## Contributing

BeebAsm is maintained by the stardot community. Fork <https://github.com/stardot/beebasm>, make your change with a test, and open a pull request. Discuss ideas and bugs on the stardot forum (see [About and License](About-and-License)). Update the version history in `README.md` for user-visible changes, and if you change behaviour, update this wiki.

## Publishing this manual

The pages in this wiki are plain Markdown files with names such as `Quick-Start.md`; links are written in the form `[text](Quick-Start)`, which GitHub wikis resolve automatically. To publish them: enable the wiki on your repository, clone `https://github.com/<you>/beebasm.wiki.git`, copy the `.md` files in (including `_Sidebar.md` and `_Footer.md`), commit and push.
