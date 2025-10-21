# VMTranslator (C++)

A C++ implementation of the Nand2Tetris VM Translator with CMake.

## Build

```bash
mkdir -p build && cd build
cmake ..
cmake --build . -j
```

This produces the `vmtranslator` executable in `build`.

## Usage

Translate a single file:

```bash
./vmtranslator path/to/Prog.vm
# => writes path/to/Prog.asm
```

Translate a directory of `.vm` files (bootstrap included):

```bash
./vmtranslator path/to/ProjectDir
# => writes path/to/ProjectDir/ProjectDir.asm
```

## Notes

- Supports all VM commands from projects 7–8 (`push/pop`, arithmetic/logic, program flow, function calling convention, `return`).
- For directory translation, bootstrap code sets `SP=256` and calls `Sys.init`.
- `static` variables are named as `<Module>.<index>` following N2T spec.
