# JackCompiler (C++)

A C++ implementation of the Nand2Tetris **Jack → VM** compiler with CMake.

## Build

```bash
mkdir -p build && cd build
cmake ..
cmake --build . -j
```

This produces the `JackCompiler` executable in `build`.

## Usage

Compile a single `.jack` file:

```bash
./JackCompiler path/to/Foo.jack
# => writes path/to/Foo.vm
```

Compile a directory of `.jack` files:

```bash
./JackCompiler path/to/ProjectDir
# => writes VM files next to each .jack (e.g., ClassA.vm, ClassB.vm, …)
```

Optional XML debug outputs:

```bash
# Emit XML: FooT.xml
./JackCompiler --xml path/to/Foo.jack
```

## Notes

* Implements the full Jack language used in projects **10–11**:

  * class / subroutine declarations (constructor, function, method)
  * var/field/static/arg symbol scopes and indices
  * statements: `let/if/while/do/return`
  * expressions, unary/binary ops, string & keyword constants
  * arrays (`base + index` via `that` pointer)
* VM mapping follows N2T conventions:

  * `field` → `this`, `static` → `static`, `var` → `local`, `arg` → `argument`
  * methods set `pointer 0 = argument 0`; constructors `Memory.alloc(fieldCount)` then set `pointer 0`
  * `*` / `/` become `Math.multiply` / `Math.divide`
  * strings are built with `String.new` + `String.appendChar`
* Directory mode compiles **each** `.jack` to a **separate** `.vm` file (no single bundled output).
* Designed to work with the Nand2Tetris OS VM libraries (e.g., `Math`, `String`, `Memory`, etc.).
