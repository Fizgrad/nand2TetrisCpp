# HackAssembler (C++)

A C++ implementation of the Nand2Tetris **Hack ASM → machine code** assembler with CMake.

## Build

```bash
mkdir -p build && cd build
cmake ..
cmake --build . -j
```

This produces the `HackAssembler` executable in `build`.

## Usage

Assemble a single `.asm` file:

```bash
./HackAssembler path/to/Prog.asm
# => writes path/to/Prog.hack
```

Assemble a directory of `.asm` files (non-recursive):

```bash
./HackAssembler path/to/AsmDir
# => writes .hack next to each .asm (e.g., Add.asm -> Add.hack)
```

## Features

* **Two-pass assembler** (Project 6 compliant):

  * Pass 1: resolves `(LABEL)` symbols to ROM addresses.
  * Pass 2: translates A/C instructions to 16-bit Hack machine code.
* **Predefined symbols**: `SP, LCL, ARG, THIS, THAT, R0..R15, SCREEN, KBD`.
* **Variables**: first seen `@Symbol` assigned from RAM address **16** upward.
* **C-instruction encoding**: `111 a c1..c6 d1..d3 j1..j3` (N2T truth table).
* **Comments & whitespace**:

  * `// line comments`
  * `/* block comments */` (supported)
  * leading/trailing whitespace ignored.
* **Output**: text `.hack` file with one 16-bit binary line per instruction.
