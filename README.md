# c2pancake

transpiles C to [Pancake](https://cakeml.org/), a low-level language in the CakeML ecosystem. the transpiler uses libclang to parse C, builds a typed IR, then emits Pancake source. a python script handles the rest of the pipelines.

## build

requires LLVM/Clang dev libs, CMake 3.10+, C++17, Python 3.10+.

on macOS: `brew install llvm cmake`

```bash
cd build
cmake -DLLVM_DIR=/opt/homebrew/opt/llvm/lib/cmake/llvm ..
make
cd ..
```

## usage

transpile only:

```bash
./build/c2pancake input.c                 # to stdout
./build/c2pancake input.c output.pancake  # to file
```

full pipeline (transpile, generate scaffolding, compile, link, run):

```bash
python3 c2pancake.py input.c --ffi my_ffi.c --compile --run
```

the pipeline generates a `.pancake` file, a C scaffold, FFI stubs, and a Makefile in the output directory. pass `-o dir/` to control where they go.

## FFI

C functions not available in Pancake (like `printf`) are replaced via annotations:

```c
// @ffi: print_hello
printf("hello\n");  // replaced with @print_hello(0,0,0,0)
```

supply implementations in a separate C file:

```c
void ffiprint_hello(unsigned char *c, long clen, unsigned char *a, long alen) {
    printf("hello from pancake!\n");
}
```

without `--ffi`, stub implementations are generated.

## tests

```bash
./test.sh              # build + transpile + compile + run verification
./test.sh --no-build   # skip rebuild
```

test files live in `tests/`. the suite transpiles each file, compiles through cake, then runs `verify.c` end-to-end checking correctness of all supported features via FFI.

## what it handles

arithmetic, comparisons, logical/bitwise ops, compound assignment (`+=` etc), increment/decrement, if/else, while, for (converted to while), do-while, switch (converted to nested if/else), break/continue, ternary (expanded to if/else), structs (as tuples), enums (as `#define`), global and local arrays (via `@base` memory), FFI annotations.

## cake version

developed and tested on macOS (ARM64) with CakeML commit `b76a67db` (built oct 29 2025), which is included in the repo.

## limitations

too many to list.
