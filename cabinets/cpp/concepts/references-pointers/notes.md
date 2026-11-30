# References, Pointers, And Ownership

- A reference is a permanent nickname for an existing object; a pointer is a variable holding a memory address that can be reassigned or `nullptr`; `std::unique_ptr` makes dynamic ownership automatic.

## How it works

Passing by value copies the object, so edits inside a helper don't stick. References and pointers let you reach the original object instead:

- **Reference (`T&` / `const T&`):** Must bind at initialization, can never be `nullptr`, and can never be rebound (`ref = armor;` copies `armor`'s value into `health`, it doesn't switch `ref`). Add `const` when the helper should only read (`const std::string&` also lets string literals like `"Enemy"` bind as temporaries).
- **Raw pointer (`T*`):** Stores an address (`&enemy`), can be reseated (`selected = &player;`), and can be `nullptr`. Access members with `selected->member` (shorthand for `(*selected).member`). A raw pointer does **not** own the object it points to.
- **Unique ownership (`std::unique_ptr`):** Wraps `new` via `std::make_unique<Combatant>("Hydra", 40)` so leaving scope automatically calls `delete`. Copying is blocked at compile time; transfer ownership explicitly with `std::move()`.

```cpp
if (selected != nullptr) {
    selected->applyDamage(5);
}

auto summoned = std::make_unique<Combatant>("Hydra", 40);
auto secondOwner = std::move(summoned); // summoned is now empty
```

## What can go wrong

- **`&` means alias, not read-only:** `Combatant&` mutates the caller's object; `const Combatant&` blocks mutation through that name.
- **Dangling pointers after `delete`:** `delete summoned;` frees the object, but `summoned` still holds the old non-null address until you set `summoned = nullptr;`. Reversing those two lines leaks the object.
- **Compiler warnings miss lifetime bugs:** A warning-clean build didn't catch a `delete`-then-dereference bug in Terminal Velocity; **AddressSanitizer** (`-fsanitize=address`) caught the `heap-use-after-free` immediately.
- **Log messages outside the `if` guard:** Printing `"Damage applied!"` after an `if (selected != nullptr)` block fires even when `selected` was null.

## Referenced code

From `references-pointers.cpp` and `unique-ownership.cpp`:

```cpp
void applyDamage(Combatant& target, int damage) {
    target.health -= damage;
}

Combatant* selected = &enemy;
selected->applyDamage(5);
selected = &player;
```

```cpp
std::unique_ptr<Combatant> summoned =
    std::make_unique<Combatant>("Hydra", 40);
std::unique_ptr<Combatant> secondOwner = std::move(summoned);
```

Evidence: [`references-pointers.cpp`](references-pointers.cpp), [`references-pointers.expected.txt`](references-pointers.expected.txt), [`unique-ownership.cpp`](unique-ownership.cpp), and [`unique-ownership.expected.txt`](unique-ownership.expected.txt), verified via `make verify` in `cabinets/cpp`, plus the Terminal Velocity ASan `-fsanitize=address` run. Related: [Classes and RAII](../classes/notes.md) and [Vectors and iterators](../vectors-iterators/notes.md).
