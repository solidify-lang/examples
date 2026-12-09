# Solidify examples

Showcase programs and a 100-program tour for [Solidify](https://github.com/solidify-lang/solidify), a systems language with its own x86-64 assembler, Mach-O linker, source modules, and standard library.

Every program is self-checking: `main` returns `42` when its assertions hold and a small diagnostic value otherwise. The compiler turns each file into a native macOS x86-64 executable.

## Hello, world

```solidify
export func main() -> int {
    $write(1, "Hello, world!\n", 14);
    return 0;
}
```

## Build one

The compiler lives in the [main repository](https://github.com/solidify-lang/solidify). From the directory that contains this `examples` folder, clone the compiler, install the toolchain once, then point the build at this repository:

```powershell
git clone https://github.com/solidify-lang/solidify
cd solidify
powershell -NoProfile -File tools/install-foundry.ps1
powershell -NoProfile -File tools/build-aot.ps1 -NoCache -Files ../examples/hello_world.sld
python tools/run-macho.py out/hello_world.out
```

Output:

```
Hello, world!
hello_world.out    exit=0
```

On macOS, `out/hello_world.out` is directly executable.

## Showcase

| File | What it shows |
|---|---|
| [`hello_world.sld`](hello_world.sld) | the smallest runnable program |
| [`hello.sld`](hello.sld) | the intended `std/io` hello |
| [`hello_std.sld`](hello_std.sld) | importing `std/io` and printing a line |
| [`library_tour.sld`](library_tour.sld) | modules, sort, math, strings and `require` |
| [`fizzbuzz.sld`](fizzbuzz.sld) | loops, branches and a helper |
| [`shapes.sld`](shapes.sld) | interfaces, `impl` blocks and static dispatch |
| [`enums.sld`](enums.sld) | tagged enums, payloads and `match` |
| [`errors.sld`](errors.sld) | error sets, `raise`, `rescue`, `after` |
| [`macros.sld`](macros.sld) | hygienic `quote` / `unquote` macros |
| [`arena.sld`](arena.sld) | a bump arena over arrays, structs and classes |

`library_tour.sld` imports `std/assert`, `std/io`, `std/math`, `std/sort` and
`std/str`, sorts an array, checks the invariants, and prints the result.

## The tour

[`tour/`](tour/) contains 100 numbered programs, one feature each, grouped into basics, control flow, functions, structs, classes, arrays, memory/I/O, and algorithms. See [`tour/README.md`](tour/README.md) for the annotated index.

```powershell
# From the compiler repository, with this repo checked out next to it:
powershell -NoProfile -File tools/build-aot.ps1 -NoCache -Files ../examples/tour/001_hello.sld
python tools/run-macho.py out/001_hello.out --expect 42
```

## License

MIT. See the [main repository](https://github.com/solidify-lang/solidify) for the language specification and compiler source.
