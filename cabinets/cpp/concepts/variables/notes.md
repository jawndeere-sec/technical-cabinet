# Variables, State, And Formatting

- C++ is strongly typed: every variable has a fixed type at compile time, and initializing it sets its starting state (like a light switch starting `on` or `off`).

## How it works

Use curly-brace **uniform initialization** (`int num{42};`) instead of `=` when declaring variables—it prevents accidental narrowing conversions (like silently chopping off decimals).

Conditionals (`if`, `while`) evaluate Boolean expressions (`==`, `!=`, `<`, `>`, `<=`, `>=`) to `true` or `false`.

Quick `printf` cheat sheet for 95% of cases:

```text
%d   signed int          %f / %g   float or double (float promotes to double)
%u   unsigned int        %c / %s   char / const char*
%ld  signed long         %p        pointer (void*)
%lld signed long long    %zu       size_t (from sizeof)
```

## What can go wrong

- **Uninitialized variables hold garbage:** `int num3;` without `{0}` leaves whatever random bits were already in memory.
- **Mismatched `printf` specifier:** Passing a `size_t` to `%d` instead of `%zu` produces compiler warnings or garbled output.

## Referenced code

From `variables.cpp`:

```cpp
int num2{42};
char ch2{'A'};
int num4{0};

void printsizeoftype() {
    printf("Size of int: %zu\n", sizeof(int));
    printf("Size of size_t: %zu\n", sizeof(size_t));
    printf("Size of void*: %zu\n", sizeof(void*));
}
```

Evidence: [`variables.cpp`](variables.cpp), verified via `make verify` in `cabinets/cpp`. Related: [Types](../types/notes.md).
