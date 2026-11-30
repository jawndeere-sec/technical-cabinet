# Classes And RAII

- A class bundles data with the functions that guard it, and RAII ties resource cleanup (files, memory, locks) to the object's scope so cleanup happens automatically.

## How it works

Mechanically, `struct` and `class` are nearly identical—`struct` defaults to `public:` members, while `class` defaults to `private:`. Use `class` when the object needs rules to protect its internal state.

- **Constructors & Member Initializer Lists (MIL):** Constructors run automatically when an object is created. Use an MIL (`: hour{h}, minute{m}`) so members are *born* with their values before the constructor body runs—mandatory for `const` and reference members.
- **Destructors (`~ClassName()`):** Run automatically when an object leaves scope.
- **RAII (Resource Acquisition Is Initialization):** Grab the resource in the constructor, release it in the destructor. When the object goes out of scope (normal exit, early `return`, or exception), cleanup runs automatically.

```cpp
{
    FileOwner file{"raii-example.txt"};
    file.write("owned by scope\n");
} // ~FileOwner() closes the handle here automatically
```

## What can go wrong

- **Assigning `const` or `&` inside the constructor body:** By the time `{ ... }` runs, members already exist—`const` and reference members must be bound in the MIL.
- **Copying an owning handle:** If two `FileOwner` objects point to the same raw `FILE*`, both destructors try to `fclose()` it. Delete copy operations (`FileOwner(const FileOwner&) = delete;`) so one resource has one owner.
- **EOF ≠ file closed:** Reaching end-of-file only stops `std::ifstream` reads; the OS descriptor closes when the stream object is destroyed (verified in the syscall lab via `bpftrace` catching `close(3)` at `main()` exit).

## Referenced code

From `classes.cpp` and `raii-file.cpp`:

```cpp
class Clock {
public:
    Clock(int startingHour, int startingMinute)
        : hour{startingHour}, minute{startingMinute} {}
private:
    int hour;
    int minute;
};
```

```cpp
class FileOwner {
public:
    explicit FileOwner(const char* path);
    ~FileOwner();
    FileOwner(const FileOwner&) = delete;
    FileOwner& operator=(const FileOwner&) = delete;
};
```

Evidence: [`classes.cpp`](classes.cpp), [`raii-file.cpp`](raii-file.cpp), and [`raii-file.expected.txt`](raii-file.expected.txt), verified via `make verify` in `cabinets/cpp`, plus the syscall-lab `bpftrace` `close(3)` observation. Related: [References and pointers](../references-pointers/notes.md) and [File input](../file-input/notes.md).
