# User-Defined Types

- User-defined types let you bundle fixed categories (`enum class`) or mixed fields (`struct`) under one name instead of juggling loose variables.

## How it works

- **`enum class` (scoped categories):** Restricts a variable to named choices (backed by integers under the hood) so you write `Race::Turian` instead of guessing what magic number `2` means.
- **`struct` (plain-old-data):** Groups different types together in sequential memory. Order members from largest to smallest to avoid wasted padding, and read/write fields with `.` (`dune.pages = 704;`).
- **`union`:** Makes every member share the exact same memory slot—rarely needed and easy to misuse.

## What can go wrong

- **Unscoped integer magic:** Using raw `int` codes instead of `enum class` lets invalid numbers slip past the compiler.
- **Unions overwrite active data:** Reading the wrong union member interprets raw bits as the wrong type.
- **Uninitialized `struct` fields:** Declaring `Book dune;` without `{}` leaves unset fields like `year` or `hardcover` holding garbage until assigned.

## Referenced code

From `user-defined-types.cpp`:

```cpp
enum class Race { Human, Turian, Salarian, Krogan, Asari, Geth, Quarian };

struct Book {
    char name[256];
    int year;
    int pages;
    bool hardcover;
};

void favorite_book() {
    Book dune;
    dune.pages = 704;
    printf("Dune has %d pages in it.\n", dune.pages);
}
```

Evidence: [`user-defined-types.cpp`](user-defined-types.cpp), verified via `make verify` in `cabinets/cpp`. Related: [Classes](../classes/notes.md).
