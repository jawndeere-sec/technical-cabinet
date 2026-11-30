# Arrays, Strings, And Loops

- Fixed-size arrays store elements back-to-back in memory, and range-based `for` loops let you walk them without managing an index variable.

## How it works

Declare an array with a fixed length (`int arr[100];`) or let the compiler count the braced values (`int arr[] = {1, 2, 3, 4};`).

When walking an array, a **range-based `for` loop** is cleaner and less error-prone than a manual index loop:

```cpp
for (unsigned long value : values2) {
    if (value > maximum2) maximum2 = value;
}
```

**C-style strings** are just `char` arrays ending in a null byte (`\0`) so `printf("%s", ...)` knows where to stop. Adjacent string literals in source code (`"a " "second " "house"`) get glued into one string at compile time.

## What can go wrong

- **Off-by-one loops:** Hardcoding `i < 5` in a manual `for (size_t i = 0; i < 5; i++)` breaks silently if you resize the array later. Using `sizeof(arr) / sizeof(arr[0])` or a range-based `for` avoids the mismatch.
- **Missing null terminator:** A `char` array without `\0` makes `%s` read past the end of the array into adjacent memory.

## Referenced code

From `arrays-strings-loops.cpp`:

```cpp
void using_the_rangebased_for_loop() {
    unsigned long maximum2 = 0;
    unsigned long values2[] = {10, 50, 100, 60, 40};
    for (unsigned long value : values2) {
        if (value > maximum2) maximum2 = value;
    }
    printf("The maximum value of the values2 array is %lu.\n\n", maximum2);
}

void using_strings2() {
    char house2[] = "a " "second " "house " "of " "silver.";
    printf("A second book holds %s\n\n", house2);
}
```

Evidence: [`arrays-strings-loops.cpp`](arrays-strings-loops.cpp), verified via `make verify` in `cabinets/cpp`. Related: [Vectors and iterators](../vectors-iterators/notes.md).
