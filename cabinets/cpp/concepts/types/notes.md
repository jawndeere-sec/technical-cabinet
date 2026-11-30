# C++ Types

- C++ guarantees *minimum* bit widths for built-in types, not identical sizes across every OS—so pick `int` for general math, `long long` for guaranteed 64-bit, and `double` for decimals.

## How it works

- **Integers:** `short` (min 16-bit), `int` (typically 32-bit), `long` (32-bit on Windows, 64-bit on Linux/macOS), and `long long` (64-bit everywhere). Signed types allow negatives; `unsigned` doubles the positive range. You can use `1'000'000` for readability.
- **Floating-point (`float`, `double`):** Finite approximations of real numbers (you can't store infinite digits of Pi in finite RAM). Use `double` and `%g` by default.
- **Characters & bools:** `char` (standard), `wchar_t` (`L'Z'`), and `bool` (`true`/`false`, which prints as `1`/`0` with `%d`).
- **`size_t` and `void`:** `size_t` (`<cstddef>`) holds the byte size of any object (`sizeof()`). `void` means "no value" and is only used for things like functions that return nothing.
- **Operators:** Unary (`!x`), binary (`&&`, `||`, `==`), and ternary (`cond ? a : b`).

## What can go wrong

- **`long` portability trap:** Assuming `long` is 64-bit everywhere breaks on 64-bit Windows, where `long` is still 32 bits.
- **Float promotion in `printf`:** Passing a `float` to `printf` automatically promotes it to `double`.

## Referenced code

From `types.cpp`:

```cpp
unsigned short a = 0b10101010;           // binary: 170
int b = 0123;                            // octal: 83
unsigned long long c = 0xFFFFFFFFFFFFFFFF; // hex

double an = 6.0332409e23;
printf("Avogadro: %le, %lf, %lg\n", an, an, an);

bool b1 = true;
printf("true=%d\n", b1);
printf("ternary: %d\n", (5 > 3) ? 100 : 200);
```

Evidence: [`types.cpp`](types.cpp), verified via `make verify` in `cabinets/cpp`. Related: [Variables](../variables/notes.md).
