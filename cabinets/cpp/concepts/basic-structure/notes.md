# Basic Structure

- You write C++ in source files, and a compiler pipeline turns those files into an executable your OS can run—one translation unit at a time.

## How it works

Every C++ program starts at `main()` and returns an integer exit code to the OS (`0` means success). Standard headers like `#include <cstdio>` give you ready-made tools like `printf` so you don't reinvent console I/O.

Building a program happens in four stages:
1. **Preprocessor:** Expands `#include` and `#define`, strips comments, and turns one source file into a single giant **translation unit**.
2. **Compiler:** Type-checks that translation unit and turns it into assembly, then an **object file** (`.o`).
3. **Linker:** Stitches object files together and connects external libraries (like `cstdio` or Raylib) to produce the final executable.

**One Definition Rule (ODR):** You can *declare* a function signature in as many files as you want (it generates no machine code), but you can only *define* its body once—otherwise the linker hits a duplicate symbol conflict.

## What can go wrong

- **Undefined symbol error:** You declared or called a function, but the linker can't find its compiled body or library (for example, forgetting to point the linker at Raylib).
- **Duplicate definition:** Defining the same non-inline function in two `.cpp` files breaks ODR at link time.

## Referenced code

From `hello-world.cpp`:

```cpp
#include <cstdio>

int main() {
    printf("Hello, World!");
    return 0;
}
```

Evidence: [`hello-world.cpp`](hello-world.cpp), verified via `make verify` in `cabinets/cpp`.
