OpenNEC
=======

**Copyright © 2026 Maury Markowitz**

[![MIT license](https://img.shields.io/badge/license-MIT-blue.svg)](https://opensource.org/licenses/MIT)
![NEC-2](https://img.shields.io/badge/NEC2-engine-orange?style=flat-square)
![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)

This software is released under the MIT license. See [LICENSE](LICENSE) for details.

Introduction
------------
OpenNEC (onec) is an implementation of the NEC-2 code written in the C programming language. NEC-2 is used to simulate the reception and transmission patterns of radio frequency antennas. The antenna's physical design is stored on a series of "cards", and a collection of cards is known as a "deck". Decks are stored in text files with a `.nec` extension, or more rarely, `.deck`.

OpenNEC will read the design in the deck and can run a number of calculations to determine the antenna's performance. The output can be read directly, or exported to a text file, normally with an `.out` extension. It can also provide warnings about common design problems, and import and export decks to and from other common antenna file formats.

OpenNEC uses the latest features of modern computers and runs much faster than older implementations.

Why OpenNEC?
------------
There are many NEC-2 engines available, why should you use OpenNEC?

- it uses identical code and produces identical results on Windows, macOS and Linux.
- it uses the fast BLAS math code, which dramatically boosts performance.
- it also takes full advantage of multi-core/processor systems using OpenMP.
- it supports "somnec" ground internally.
- it includes fixes for all known NEC bugs and issues.
- it models are limited only by the system size, and scale to the 100,000 segment range.
- it supports extensions from 4nec2 and other systems, allowing these to be run on any platform.
- it can properly read practically any deck, even with weird formatting.
- it can read and write files from other antenna programs, like EZNEC and MMANA-GAL.
- it can produce reports in both nec2d and nec2c format, so it can be used in programs like 4nec2 and cocoaNEC.
- the internal calculation library can be compiled directly into your program.

Few of these additions are unique to OpenNEC, so why switch? Because OpenNEC has [all of these](docs/OpenNEC,%20NEC-2%20and%20nec2c.md).

Not *this* fix or *that* extension, *all of them* - in a single, [very fast](docs/OpenNEC%20performance.md), cross-platform, completely open-source program.

Installing OpenNEC
------------------
The latest source code and binaries can be found at:

https://github.com/maurymarkowitz/OpenNEC/releases

Binaries are available for macOS, Linux and Windows. The programs be installed by downloading the appropriate .zip file from the Releases page and unzipping into any convenient location. On Linux and Windows they are built in versions that use the original built-in math code, as well as versions using the much faster BLAS code. The macOS version always uses BLAS, using Apple's built-in Accelerate framework.

When first installed on macOS from a manual download, Gatekeeper will prevent the program from being run. To fix this, navigate to your install directory and issue this command in Terminal:

`xattr -d com.apple.quarantine onec`

On macOS and Linux, you can also use homebrew to install:

```
brew tap maurymarkowitz/tap https://github.com/maurymarkowitz/homebrew-tap
brew install maurymarkowitz/tap/onec
```

On Apple Silicon systems, the executable will be installed to `/opt/homebrew` instead of `/usr/local` in keeping with Homebrew standards.

On Windows, you can use scoop:

```
scoop bucket add maurymarkowitz https://github.com/maurymarkowitz/scoop-bucket
scoop install onec
```

Building OpenNEC
----------------
You can also build the project from source. It is a makefile project that does not require `autoconfig` or other steps. A simple `make` in the root directory should produce a working executable on practically any unix-like system, including all known Linux varieties and any modern macOS. For platform-specific build instructions and backend selection (Accelerate/OpenBLAS/MKL/BLAS), see [BUILD](docs/BUILD.md).

Windows compatibility is provided using MinGW, which needs to be installed manually. If you wish to use BLAS code (you do!), that also has to be installed manually. The same makefile is used for both Unix and Windows, and the `make` utility supplied with MinGW works perfectly. See [BUILD-WINDOWS](docs/BUILD-WINDOWS.md) for details.

Both platforms support `make install` which adds the documentation and example files to the proper locations, and `make uninstall` to cleanly remove all the parts.

Running OpenNEC
---------------
OpenNEC includes a command-line interace, `onec`, that can be used to parse decks from the shell. In common use, it takes two file names on the command line, reads from the first and writes to the second. If only one file name is provided, it uses that as the output file with the extension `.out`. If no file names are provided, `onec` will ask for the names interactively. 

For a fuller guide to the command-line interface and examples of the available flags, see the [OpenNEC User Manual](docs/OpenNEC%20user%20manual.md).

Command-line options include:

`-h`, `--help`: print usage notes (this list)  
`-v`, `--version`: print version info  
`-n`, `--no-run`: parse the deck but skip calculation/simulation  
`-t`, `--test-deck`: run deck sanity checks (often used with -n)  
`-i`, `--input-file` <file>: read the deck from a specific file (single input only)  
`-o`, `--output-file` <file>: write output to a specific file (single input only)  
`-w`, `--write-file` <file>: writes the deck out to the named file type (see below)  
`-e`, `--error-file` <path>: write errors/logs to a file instead of `stderr`  
`-g`, `--greens` <file>: write Greens function output to the given file (or default .ngf)  
`--batch`: process multiple files or directories<br>
`-r`, `--recursive`: process directories recursively in batch mode<br>
`-j` <N>, `--jobs` <N>: if multiple files are passed in, run them in parallel up to <N> at a time  
`-a`, `--add-rp`: automatically add a default RP if the deck ends without any output. Used with 4nec2 decks.  
`-f`, `--format`: select the format for the generated `.out` file. Valid values are `nec2c` or `original` (default on all platforms).  
`--line-ending`: override the line ending style for output files. Valid values are `lf` (default on Unix/macOS) or `crlf` (default on Windows).  
`--skip-large`: when running multiple decks, skip those with estimated complexity T >= 1e11  

Short options with no parameters can be ganged, for instance, `-nt` or `-nta`.

On Windows, `/?` is also supported as a help switch.

Use `onec --batch [options] input...` to process multiple files or directories. This can be used with "glob expressions" like `*.nec` to add multiple files.

Examples
--------
To run a single file:

```./onec example.nec```

In this case no output filename is specified, so it constructs one by replacing the input file's extension with `.out`, to produce `example.out`. You can also provide it explicitely:

```./onec example.nec report.out```
OpenNEC normally produces files in nec2d (original Fortran) format. You can change the output format using `-f`:

```./onec -f nec2c example.nec```

To run against a folder full of files, even in subdirectories:

```./onec --batch -r /example_files/```

When using the `-r` switch, the output will always be sent to `<file>.out`, and stderr is used for reporting the filenames as they are processed, along with end-of-batch information.

If you wish to use onec to simply check syntax or reformat a file, use the `-n` and `-t` switches:

```./onec -nt example.nec```

This will produce a series of warnings or errors detailing issues (if any) in the deck and then exit, without attempting to run the simulations.

OpenNEC concept
---------------
OpenNEC's code ultimately traces its history to the NEC-2 Fortran code released by Lawrence Livermore in the early 1980s. A port from Fortran to C using an automated conversion tool was made by Neoklis Kyriazis in the nec2c program which was first released on 2003 August 20. OpenNEC was originally forked from the 1.3 version of nec2c, which Kyriazis released in 2014.

The original difference between OpenNEC and nec2c was its form; nec2c is a command-line program, while most of the OpenNEC code is in the form of a static library. This allows OpenNEC to be embedded in any program written in a language that provides access to C libraries, like Rust, Java, or Swift. The optional `main.c` included in the project wraps the library to provide a command line tool similar to the original nec2c, but adds a number of new command line switches to provide finer control over execution and many new options.

Programs that wish to use OpenNEC as their calculation engine can directly access the various structures like the segment list and radiation patterns. They can also change the deck by adding or modifying cards, or by changing the simulation parameters and re-running the calculations. Using the segment list is particularly useful during the antenna layout and design stage; programs can use the code to turn their geometry into a segment structure which can then be sent to a 3D library for rendering.

OpenNEC has since been greatly expanded compared to nec2c. It improves many parts of the internal functionality, including multi-threading, parsing multiple files at once, adding support for 3rd party extensions to NEC, and supporting a number of common math libraries that dramatically increase performance. On large files, OpenNEC can be 7 to 10 times as fast as the original code. See [OpenNEC, NEC-2 and nec2c](docs/OpenNEC,%20NEC-2%20and%20nec2c.md) for details.

OpenNEC also adds many of the features found in the popular 4nec2 program on Windows. In particular, it supports the symbols (variables), formulas and calculations that make it easier to design complex antennas. These features are widely used and found in many of the real-world `.nec` decks found on the 'net. It also supports new variants of the `LD` and `EX` cards and other 4nec2 and EZNEC additions.

See also
--------
Steve Burns has written a Python wrapper for OpenNEC in the pyopennec project. This lets you call OpenNEC from within Python code, including his amazing AntennaKnobs program. You can find pyopennec here: https://github.com/stevenmburns/pyopennec

Sergey Sotnikov uses OpenNEC in his Android-based Antenna Calculator system. You can learn about and download Antenna Calculator here: https://antcalc.ssotnikov.pro/

Known limitations
-----------------
* NEC4 cards like CW and IS are not currently supported.

Acknowledgements
----------------
* 4nec2 compatibility would not have been possible without the tireless help of Greg Mew.
* OpenNEC's performance was greatly improved by Steve Burns.
* OpenNEC is a fork of nec2c by Neoklis Kyriazis.
* OpenNEC parses formulas using tinyexpr by Lewis Van Winkle, which is released under the zlib licence.
