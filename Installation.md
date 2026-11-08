# Installation

BeebAsm is a single command-line program written in C++11 with no third-party dependencies apart from the C++ standard library and the maths library. It builds on Linux, macOS and Windows.

## Prebuilt binaries

The repository's release workflow (`create-release.yml`) builds a **Windows x86** package, `beebasm-win32.zip`, whenever a `v*` tag is pushed and attaches it to a GitHub release. On Windows, download that zip from the project's **Releases** page, unpack it, and put `beebasm.exe` somewhere on your `PATH`. On Linux and macOS, or if no release suits you, build from source (below), or use your distribution's package if it has one. Run `beebasm --help` to check it works.

### Windows runtime

The Windows build is compiled with Microsoft Visual Studio and needs the Visual C++ runtime (for example `MSVCP140.dll`). Most machines already have it. If you get a missing-DLL error, install the *Visual Studio 2015, 2017, 2019 and 2022 Redistributable Package for x86* from <https://aka.ms/vs/17/release/vc_redist.x86.exe>.

## Building from source

Get the source with `git clone https://github.com/stardot/beebasm.git` or by downloading the zip of the master branch. There are three supported build systems.

### CMake (recommended on Linux and macOS)

```
cd beebasm
cmake .
make
```

This produces `./beebasm`. The CMake build requires CMake 3.10 or later and a C++11 compiler. It finds all `src/*.cpp` files automatically.

To install the binary and the man page:

```
sudo make install      # installs bin/beebasm and share/man/man1/beebasm.1
```

To run the test suite (needs Python 3):

```
make test CTEST_OUTPUT_ON_FAILURE=TRUE
```

### Plain Makefile

```
cd beebasm/src
make code        # build only; produces ../beebasm
make all         # build, run the demo, run the tests
make help        # list the available targets
```

The Makefile compiles with `-O3 -pedantic` and treats warnings as errors (`-Werror`), so a very new compiler that adds warnings may stop the build. If that happens, use the CMake build or remove `-Werror` from `WARNFLAGS` in `src/Makefile`.

`make clean` removes the objects.

### Visual Studio (Windows)

Open `src/VS2010/BeebAsm.sln` in Visual Studio, or run `src\VS2010\build.cmd` from a Visual Studio developer command prompt. The project's continuous-integration job builds it with `msbuild` and then runs the Python test suite.

### Old MinGW/Cygwin route

The original README describes building on Windows with MinGW plus a minimal Cygwin (for `rm`, `mkdir` and so on): put both on your `PATH`, change into the directory containing the `Makefile` and run `make code`. The Visual Studio route above is the one the project now tests.

## Checking the install

```
beebasm --help
```

prints `beebasm 1.11` followed by the list of options (`-h` and `-help` work too). Then build the bundled demo:

```
beebasm -i demo.6502 -do demo.ssd -boot Code -v
```

and load `demo.ssd` in any BBC Micro emulator.

## Man page

`beebasm.1` in the repository root is a Unix man page. Note that it is older than the program: it is dated June 2021, mentions version 1.09 and omits the `-cycle`, `-dd`, `-labels`, `-q` and `-S` options. This wiki, and `beebasm --help`, are the authoritative references.

Next: [Quick Start](Quick-Start).
