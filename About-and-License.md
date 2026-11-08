# About and License

## About

BeebAsm is "a portable 6502 assembler with BBC Micro style syntax". It was written by **Rich Talbot-Watkins** and is now maintained by members of the stardot community. Copyright (C) Rich Talbot-Watkins and the contributors 2007-2025.

Credits recorded in the project documentation include: Stephen Harris and Charles Reilly (`-D` and conditional assignment, string values and functions), Steven Flintham (`.*label` and `.^label`), Kevin Bracey (65C02 support, `ELIF`, `EQUD`), Thomas Harte (the original BASIC tokeniser used by `PUTBASIC`), Dave Lambley (CMake and the man page), tricky (`FILELINE$`, `CALLSTACK$`, `-cycle`, `-dd`, `-labels`), Cameron Crawley (CMake fixes), Robert Smallshire (better `-di` messages) and Homo-carbonis (`-w` change in 1.11). See [Version History](Version-History) for details.

## Reporting bugs and getting help

* Source repository: <https://github.com/stardot/beebasm>
* Questions and comments: the **Development tools** forum at stardot, <http://www.stardot.org.uk/forums/viewforum.php?f=55>

When you report a problem, include the BeebAsm version (`beebasm --help` prints it), the exact command line, and the smallest source file that shows the problem.

## License

BeebAsm is free software: you can redistribute it and/or modify it under the terms of the **GNU General Public License** as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

It is distributed in the hope that it will be useful, but **without any warranty**; without even the implied warranty of merchantability or fitness for a particular purpose. See the GNU General Public License for more details. The full text is in `COPYING.txt` in the repository, or at <http://www.gnu.org/licenses>.

Programs you assemble with BeebAsm are yours. The license applies to BeebAsm itself and its source code.

## About this manual

This manual was written for BeebAsm 1.11 from the README, the source code, the bundled examples and tests, and by building and running the program. It is intended for the project's GitHub wiki (or a fork's), and may be reused under the same terms as the project.
