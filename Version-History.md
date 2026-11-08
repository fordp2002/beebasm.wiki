# Version History

Changes by release, newest first. This is copied from the project README (`README.md`), where it is maintained. The current version is **1.11**.

```
24/12/2025  1.11  (Potentially breaking) When using the -w option mnemonics must be followed by a space or colon (thanks Homo-carbonis).
                  (Potentially breaking) When not using the -w option macro names may not begin with an assembler mnemonic.
                  Various CMake fixes (thanks Cameron Crawley).
                  Significant performance improvements, especially for macro-heavy code.
                  New PUTBASIC implementation supports abbreviations and fixes many tokeniser bugs.
                  Added SOURCELINE.
                  Added INCBIN verbose output.
                  Version resource added (to show the beebasm version in Windows Explorer).
                  Improved error messages with -di option (thanks Robert Smallshire).
09/10/2022  1.10  (Potentially breaking) Random number generator now uses 32-bit ints.
                  Documented "$" and "%" as literal prefixes (thanks to cardboardguru76 for pointing this out).
                  Fixed silently treating label references starting with "."
                  as 0 (thanks to Charles Reilly for this fix).
                  Allowed "-h" and "-help" options to see help.
                  Fixed tokenisation of BASIC pseudo-variables in some cases. (Thanks to Richard Russell advice on this.)
                  Fixed incorrect line number for errors inside macros with
                  blank lines inside them.
                  Fixed incorrect line numbers from PUTBASIC in some cases.
                  Fixed crashes in PUTBASIC caused by edge cases in end-of-file handling.
                  Added FILELINE$ and CALLSTACK$ (thanks to tricky for this)
                  Added -cycle, -dd and -labels options (thanks to tricky for these)
                  Added CMake support and man page (thanks to Dave Lambley)
                  Added string values and VAL, EVAL, STR$, LEN, CHR$, ASC, MID$,
                  LEFT$, RIGHT$, STRING$, LOWER$, UPPER$, ASM. (Charles Reilly with
                  thanks to Steven Flintham.)
                  Support underscore separators in numeric literals. C++'s built-in
                  parsing was used previously so beebasm's numeric syntax varied
                  between compilers and platforms; this is fixed.
                  Improved literal exponent parsing.
                  Error on out of range integer conversions.
12/05/2018  1.09  Added ASSERT
                  Added CPU (as a constant)
                  Added PUTTEXT
                  Added RANDOMIZE
                  Added TIME$
                  Added command line options: -title, -vc, -w, -D
                  Added conditional assignment (=?)
                  Improved error handling in PUTFILE/PUTBASIC
                  Added optional automatic line numbering for PUTBASIC
                  Show a call stack when an error occurs inside a macro
                  Allow label scope-jumping using '.*label' and '.^label'
                  Allow high bits to be set on load/execution addresses
                  Show branch displacement when "Branch out of range" occurs
                  Fixed bugs in duplicate filename detection on disc image
                  Fixed spurious "Branch out of range" error in rare case
19/01/2012  1.08  Fixed makefile for GCC (MinGW) builds.
                  Added COPYBLOCK command to manage blocks of memory.
06/10/2011  1.07  Fixed mixed-case bug for keywords (so now oddities such as
                  INy are parsed correctly).
                  Now function keywords require an open bracket immediately
                  afterwards (which now means that symbol names such as
                  HIGHSCORE, which start with the keyword HI, are valid).
16/06/2011  1.06  Fixed bug in EQUD with unsigned int values.
                  Added ERROR directive.
25/04/2011  1.05  Added macros.
                  Added PUTFILE and PUTBASIC (to tokenise a plaintext BASIC
                  file, using code by Thomas Harte).
02/12/2009  1.04  Additions by Kevin Bracey:
                  Added 65C02 instruction set and CPU directive.
                  Added ELIF, EQUD.
                  SKIP now lists the current address.
27/07/2009  1.03  Bugfix: Corrected the unary < and > operators to
                  correspond to HI and LO as appropriate.
                  Added '$' as a valid hex literal prefix.
                  Added '%' as a binary literal prefix.
06/11/2008  1.02  Bugfix: now it's possible to save location &FFFF.
                  Added 'reload address' parameter to SAVE.
                  Properly integrated the GPL License text into the
                  distribution.
14/04/2008  1.01  Bugfixes: allow lower case index in abs,x or abs,y.
                  Fails if file already exists in output disc image.
                  Symbol names may now begin with assembler opcode names.
30/03/2008  1.00  First stable release.  Corrected a few C++ compliance
                  issues in the source code.
22/01/2008  0.06  Fixed bug with forward-referenced labels in indirect
                  instructions.
09/01/2008  0.05  Added MAPCHAR.  Fixed SKIPTO (see, told you I was doing
                  it quickly!).  Enforce '%' as an end-of-symbol
                  character.  Fixed bug in overlayed assembly.  Warns if
                  there is no SAVE command in the source file.
06/01/2008  0.04  Added braces for scoping labels.  Added INCBIN, SKIPTO.
                  Added some missing functions (NOT, LOG, LN, EXP).
                  Tightened up error checking on assembling out of range
                  addresses (negative, or greater than &FFFF).  Now
                  distinguishes internally between labels and other
                  symbols.
05/01/2008  0.03  Added symbol dump for use with Swift.
20/12/2007  0.02  Fixed small bug which withheld filename and line number
                  display in error messages.
16/12/2007  0.01  First released version.
```

## Notes on upgrading

* **1.11:** two potentially breaking changes. With `-w`, mnemonics must be followed by a space or colon; without `-w`, macro names may not begin with a mnemonic. `PUTBASIC` has a new tokeniser (abbreviations supported, many bugs fixed).
* **1.10:** the random number generator now uses 32-bit integers, so `RND()` sequences differ from earlier versions even with the same `RANDOMIZE` seed. String values and functions were added, and numeric literal parsing is now identical on every platform.
* **1.09:** `ASSERT`, `PUTTEXT`, `RANDOMIZE`, `TIME$`, `-D`, `=?` and the `.*`/`.^` label forms appeared.
