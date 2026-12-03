---
tags: [cpp, cpp/memory]
aliases: [Dynamic memory, Heap, Stack, malloc, calloc, realloc, free, new, delete, Memory leak, Dangling pointer]
course: "03 - Memory Management Part I"
videos: "1. Dynamic Memory Allocation I (malloc) · 2. Dynamic Memory Allocation II (new)"
---

# Dynamic Memory: Stack, Heap, `malloc` vs `new`

> [!TIP]
> **TL;DR**: A process has a **stack** (local variables, freed automatically), a **data section** (globals/statics) and a **heap** (memory you request at runtime and **must free yourself**). C uses `malloc`/`calloc`/`realloc` + `free`: raw bytes, size in bytes, `void*`, returns `NULL` on failure. C++ uses `new` + `delete`: size from the type, typed pointer, can initialize, **calls constructors/destructors**, throws `std::bad_alloc` on failure. Forgetting to free = **memory leak**; using memory after freeing = **dangling pointer**. In modern C++, smart pointers do the freeing for you ([Section 07](../07-Memory-Management-Part-II/README.md)).

**Contents**
1. The memory areas of a process
2. Dynamic memory in C: `malloc` family
3. Leaks and dangling pointers
4. Dynamic memory in C++: `new` and `delete`
5. `malloc` vs `new`

---

## Part 1: The memory areas of a process

When a program runs, the OS creates its **address space**:

```
 high addresses
┌──────────────────────────┐
│ Stack                    │  local variables, parameters, return addresses
│   ↓ grows down           │  allocated/freed AUTOMATICALLY on function entry/exit
├──────────────────────────┤
│        (free)            │
├──────────────────────────┤
│   ↑ grows up             │
│ Heap                     │  DYNAMIC memory: you ask (malloc/new), you free (free/delete)
├──────────────────────────┤
│ Data (.data / .bss)      │  globals and statics; live for the whole program
├──────────────────────────┤
│ Code (.text)             │  machine instructions (read-only)
└──────────────────────────┘
 low addresses
```

| Area | Who allocates/frees | Lifetime | Size |
|---|---|---|---|
| Stack | runtime, automatically | until the end of the scope | small (typically 8 MB on Linux, a few KB on an MCU) |
| Data | runtime, at program start | whole program | fixed at compile time |
| **Heap** | **the programmer** | until you free it | large, decided at runtime |

Use the heap when the size is only known at runtime, when data must outlive the function that creates it, or when it's too big for the stack.

---

## Part 2: Dynamic memory in C: `malloc` family

All in `<stdlib.h>` (`<cstdlib>` in C++):

| Function | Does | Initializes |
|---|---|---|
| `malloc(bytes)` | allocates raw memory | ❌ garbage |
| `calloc(count, sizeEach)` | allocates `count × size` bytes | ✅ all zero (only zero) |
| `realloc(ptr, newBytes)` | resizes an allocation (may move it) | new part ❌ |
| `free(ptr)` | releases it | — |

```c
int* p = malloc(sizeof(int));          // size in BYTES; use sizeof, never a literal 4
if (p == NULL) { /* allocation failed */ }
*p = 5;
printf("%d\n", *p);
free(p);
p = NULL;

int* arr = malloc(5 * sizeof(int));    // array of 5 ints
int* zeros = calloc(5, sizeof(int));   // array of 5 ints, all 0
```

```
 after malloc                    after *p = 5               after free(p)
 p ──► ┌──────────┐              p ──► ┌──────────┐         p ──► ┌──────────┐
       │ ?? ?? ?? │ garbage            │    5     │               │ (freed)  │ ← p still holds
       └──────────┘                    └──────────┘               └──────────┘   the address!
```

In C++, `malloc`'s `void*` must be cast explicitly (C converts implicitly):

```cpp
int* p = (int*)malloc(sizeof(int));                  // C-style cast
int* q = static_cast<int*>(malloc(sizeof(int)));     // C++ cast
```

**Always check for `NULL`** after `malloc`/`calloc`/`realloc`: they return `NULL` when they can't allocate.

---

## Part 3: Leaks and dangling pointers

### Memory leak: forgetting to free

```cpp
void Process() {
    int* p = (int*)malloc(1000 * sizeof(int));
    // ... no free
}   // p (on the stack) is destroyed; the 4000 bytes on the heap are UNREACHABLE forever
```

```
 stack                      heap
 ┌─────────┐               ┌──────────────┐
 │ (gone)  │      ✗        │ 4000 bytes   │ ← no pointer to it: can never be freed
 └─────────┘               └──────────────┘
```

Each call leaks more; long-running programs (servers, car ECUs running for hours) eventually run out of memory.

### Dangling pointer: using memory after freeing it

After `free(p)`, `p` still holds the old address. That memory may be reused for something else.

```cpp
free(p);
*p = 10;      // ❌ writes into memory that may now belong to someone else
free(p);      // ❌ double free: crashes (course) or corrupts the heap
```

**Fix:** set the pointer to `NULL`/`nullptr` right after freeing. `free(NULL)` and `delete nullptr` are guaranteed to do nothing.

```cpp
free(p);
p = nullptr;
free(p);      // ✅ harmless
```

(If the pointer variable goes out of scope right after, setting it to null isn't needed.)

---

## Part 4: Dynamic memory in C++: `new` and `delete`

```cpp
int* p = new int;        // uninitialized int on the heap
int* q = new int(5);     // initialized to 5
int* r = new int{};      // initialized to 0 (C++11)
*p = 6;

delete p;                // free; for objects: calls the destructor first
p = nullptr;
delete q;
delete r;
```

- **No size**: the compiler knows `sizeof(int)`.
- **Typed result**: returns `int*`, no cast.
- **Can initialize** in the same expression.
- **Calls constructors** for class types (and `delete` calls destructors). `malloc` can't, which is the main reason it can't create C++ objects:

```cpp
std::string* s1 = (std::string*)malloc(sizeof(std::string));  // ❌ raw bytes, constructor never ran:
                                                               //    using *s1 is undefined behavior
std::string* s2 = new std::string("hello");                    // ✅ memory + constructor
delete s2;                                                     // destructor + memory
```

What `new` does in two steps:

```
 new std::string("hello")
   1. operator new(sizeof(std::string))   → raw memory (like malloc)
   2. std::string constructor on it       → a real object
 delete s2
   1. ~string() destructor                → releases the string's own buffer
   2. operator delete(ptr)                → returns the memory (like free)
```

### When `new` fails
It **throws `std::bad_alloc`** instead of returning null (exceptions: Section 10). Checking `if (p == nullptr)` after a plain `new` is pointless. If you really want a null return:

```cpp
int* p = new (std::nothrow) int[1'000'000'000];
if (!p) { /* failed */ }
```

---

## Part 5: `malloc` vs `new`

| | `malloc` / `free` | `new` / `delete` |
|---|---|---|
| Kind | library **function** | **operator** |
| Size | you pass bytes | computed from the type |
| Return type | `void*` → cast needed in C++ | correctly typed pointer |
| Initialization | ❌ (`calloc`: zeros only) | ✅ any value / constructor arguments |
| Constructors / destructors | ❌ | ✅ |
| On failure | returns `NULL` | throws `std::bad_alloc` |
| Customizable | ❌ | ✅ (`operator new` can be overloaded) |
| Forms | `malloc`, `calloc`, `realloc` | `new`, `new[]` (arrays), placement `new` |

**In C++, use `new`** (and better still, `std::make_unique` / containers). Never mix them: memory from `malloc` must go to `free`, memory from `new` to `delete`, memory from `new[]` to `delete[]`.

<details>
<summary><b>Extra: finding leaks and dangling pointers</b></summary>

- **AddressSanitizer:** `g++ -g -fsanitize=address prog.cpp`, which reports use-after-free, double free, buffer overflows and (with LeakSanitizer) leaks, with stack traces.
- **Valgrind:** `valgrind --leak-check=full ./prog`.
- On embedded targets without these tools: avoid the heap after startup (allocate everything at init), or use fixed-size memory pools; many safety standards (MISRA, AUTOSAR) restrict dynamic allocation for this reason.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| `malloc(4)` instead of `malloc(sizeof(int))` | Always `sizeof` |
| No `NULL` check after `malloc` | Check every time |
| Forgetting `free`/`delete` → leak | Smart pointers / RAII |
| Using or freeing a pointer after freeing it | Set it to `nullptr` |
| `malloc` for C++ objects | `new` (constructors run) |
| `free` on `new`ed memory (or `delete` on `malloc`ed) | Always pair them correctly |

## Summary

- Stack: automatic. Data: globals/statics. Heap: manual, you must free.
- C: `malloc`/`calloc`/`realloc` + `free`; returns `NULL` on failure.
- C++: `new`/`delete`; typed, initializes, runs constructors/destructors, throws on failure.
- Leak = lost address. Dangling = freed but still used. Null the pointer after freeing.

---

## Check yourself

<details>
<summary>1. What's the difference between <code>malloc(5 * sizeof(int))</code> and <code>calloc(5, sizeof(int))</code>?</summary>

Same size; `calloc` also sets all bytes to zero, `malloc` leaves garbage.

</details>

<details>
<summary>2. Why can't <code>malloc</code> create a <code>std::string</code>?</summary>

It only allocates bytes; the string's constructor never runs, so its internal pointer/size are garbage. `new` allocates and then calls the constructor.

</details>

<details>
<summary>3. <code>int* p = new int(3); delete p; delete p;</code> What happens? How do you prevent it?</summary>

Double delete: undefined behavior (often a crash or heap corruption). Set `p = nullptr;` after the first delete (deleting null does nothing), or use a smart pointer.

</details>

## Interview questions

<details>
<summary>What's the difference between stack and heap memory?</summary>

The stack holds function-local data; allocation is automatic and very fast (moving the stack pointer), and memory is freed when the scope ends. Its size is limited. The heap is for dynamic memory requested at runtime; it's larger and flexible but slower to allocate, can fragment, and must be freed explicitly (or via RAII).

</details>

<details>
<summary>Compare <code>malloc</code> and <code>new</code>.</summary>

`malloc` is a C function that takes a byte count, returns `void*`, doesn't initialize or construct, and returns NULL on failure. `new` is an operator that computes the size from the type, returns a typed pointer, can initialize, calls constructors, throws `std::bad_alloc` on failure, and can be overloaded per class. `delete` calls destructors; `free` doesn't.

</details>

<details>
<summary>What is a memory leak? A dangling pointer?</summary>

A leak is heap memory that's no longer referenced by any pointer and so can never be freed. A dangling pointer points to memory that has already been freed (or to an object that no longer exists); using it is undefined behavior.

</details>

<details>
<summary>What happens if <code>new</code> fails?</summary>

It throws `std::bad_alloc` (after calling the new-handler, if one is installed). The `new (std::nothrow)` form returns `nullptr` instead.

</details>

<details>
<summary>What are the two steps of a <code>new</code> expression?</summary>

Call `operator new` (or `operator new[]`) to get raw memory of the right size, then construct the object in that memory. `delete` reverses it: destructor, then `operator delete`.

</details>

---

## Related
- [Dynamic Arrays: new[] and 2D Arrays](02-Dynamic-Arrays-and-2D-Arrays.md)
- [Pointers](../02-Basic-Language-Facilities/05-Pointers.md)
- [Section 07: Smart pointers](../07-Memory-Management-Part-II/README.md)
