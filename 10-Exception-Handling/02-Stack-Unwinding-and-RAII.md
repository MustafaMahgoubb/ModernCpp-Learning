---
tags: [cpp, cpp/exceptions, cpp/raii]
aliases: [Stack unwinding, Exception safety, RAII with exceptions]
course: "10 - Exception Handling"
videos: "3. Exception Handling - Part III (Stack Unwinding)"
---

# Stack Unwinding & RAII

> [!TIP]
> **TL;DR**: When an exception leaves a function, C++ performs **stack unwinding**: it destroys every local (stack-allocated) object in reverse order of construction on its way to the matching `catch`. Raw heap allocations (`new`, `malloc`) are **not** freed automatically and leak if `delete`/`free` sits after the throwing line. Bind every resource to a local RAII object (`std::unique_ptr`, `std::vector`, lock guards) so stack unwinding cleans up automatically.

**Contents**
1. The problem: raw pointers leak when an exception is thrown
2. How stack unwinding works in memory
3. The fix: RAII with `std::unique_ptr` and `std::vector`
4. Exception-safety guarantees

---

## Part 1: The problem — raw pointers leak on throw

Compare a stack-allocated `Test` object against a heap-allocated `Test*` inside `ProcessRecords`:

```cpp
#include <cstdlib>
#include <iostream>
#include <stdexcept>

class Test {
public:
    Test()  { std::cout << "Test(): Acquire resources\n"; }
    ~Test() { std::cout << "~Test(): Release resources\n"; }
};

void ProcessRecordsOld(int count) {
    Test* t = new Test;                                      // heap allocation #1
    if (count < 10)
        throw std::out_of_range("Count should be greater than 10");

    int* p = new int[count];                                 // heap allocation #2
    int* pArray = static_cast<int*>(std::malloc(count * sizeof(int)));
    if (pArray == nullptr) {
        throw std::runtime_error("Failed to allocate memory"); // leaks t AND p!
    }

    for (int i = 0; i < count; ++i) {
        pArray[i] = i;
    }

    // UNREACHABLE whenever any throw above executes!
    std::free(pArray);
    delete[] p;
    delete t;
}
```

When `ProcessRecordsOld(5)` runs:
- `Test(): Acquire resources` prints.
- `throw std::out_of_range(...)` jumps straight out to `main()`'s `catch`.
- `delete t;` **never executes** — `~Test()` never runs and the `Test` object on the heap leaks permanently.
- Even if `count >= 10` and `malloc` fails later, both `t` and `p` leak!

---

## Part 2: How stack unwinding works in memory

### What it is
**Stack unwinding** is the automatic destruction of all live automatic (stack) objects in every exited scope between the `throw` site and the matching `catch` block, in exact **reverse order of construction**.

### In memory: stack vs. heap during unwinding

Suppose `main()` calls `f1()`, which calls `ProcessRecordsOld(5)`:

```
  CALL STACK (unwound automatically)              HEAP (NOT touched by unwinding)
  ┌────────────────────────────────┐
  │ ProcessRecordsOld(5)           │
  │  ├── Test localObj  ──► ~Test()│  ✅ destroyed automatically
  │  └── Test* t = 0x5000 ──► ptr  │──────────┐
  │      popped (just 8 bytes!)    │          │
  ├────────────────────────────────┤          ▼
  │ f1()                           │     ┌─────────────────────────┐
  │  └── Logger log     ──► ~Logger│  ✅  │ 0x5000: Test object     │ ❌ ORPHANED!
  ├────────────────────────────────┤     │  ~Test() NEVER called   │    (memory leak)
  │ main()                         │     └─────────────────────────┘
  │  └── catch (std::exception&) ◄─┼── unwinding stops here
  └────────────────────────────────┘
```

The pointer variable `t` itself lives on the stack and is popped, **but a raw pointer has no destructor** — popping an address does not free the heap memory it points to.

### Step-by-step trace (local object vs. raw pointer)

| Step | Local `Test t;` | Raw `Test* t = new Test;` |
|---|---|---|
| 1. Enter `ProcessRecords(5)` | `Test()` runs on stack | `operator new` allocates heap; `Test()` runs |
| 2. `count < 10` → `throw` | Stack unwinding begins | Stack unwinding begins |
| 3. Leave `ProcessRecords` | `~Test()` runs automatically | `t` (8-byte pointer) popped; heap object leaked |
| 4. Enter `catch` in `main` | Resources cleanly released | Resources leaked; `~Test()` never ran |

---

## Part 3: The fix — RAII with `std::unique_ptr` and `std::vector`

**RAII (Resource Acquisition Is Initialization)** binds every heap allocation, file handle, or lock to a **local stack object**. Because stack unwinding guarantees that local objects are destroyed, cleanup runs on *both* normal return and exception exit.

```cpp
#include <iostream>
#include <memory>
#include <stdexcept>
#include <vector>

void ProcessRecords(int count) {
    std::unique_ptr<Test> t = std::make_unique<Test>();   // stack owner → owns heap Test
    if (count < 10)
        throw std::out_of_range("Count should be greater than 10");

    std::vector<int> p;
    p.reserve(count);                                     // throws std::bad_alloc on failure

    std::vector<int> records;
    records.reserve(count);
    for (int i = 0; i < count; ++i) {
        records.push_back(i);
    }
    // No manual free / delete[] / delete needed!
}
```

Now trace `ProcessRecords(5)` in memory:

```
  ProcessRecords(5) stack frame
  ┌──────────────────────────────────┐
  │ std::unique_ptr<Test> t (0x5000) │────► Heap: Test object
  └──────────────────────────────────┘
            │
            │ throw std::out_of_range(...)
            ▼
  Stack unwinding calls ~unique_ptr<Test>()
            │
            ▼
  ~unique_ptr calls delete 0x5000 ──► ~Test() runs ──► heap freed ✅
```

Output when calling `ProcessRecords(5)` inside `try`/`catch`:
```text
Test(): Acquire resources
~Test(): Release resources
Count should be greater than 10
```

Look how much shorter and safer `ProcessRecords` became compared to `ProcessRecordsOld`: zero manual `delete`/`free` calls, zero leak paths, and `std::vector::reserve()` even handles allocation failure via `std::bad_alloc`.

---

## Part 4: Exception-safety guarantees

When designing functions that can throw, C++ classifies exception safety into four levels:

| Guarantee | Meaning if an exception is thrown | Example |
|---|---|---|
| **No-throw (`noexcept`)** | Operation never emits an exception | Destructors, `swap`, `int` arithmetic |
| **Strong (commit-or-rollback)** | Program state rolls back to exactly what it was before the call | Copy-and-swap assignment, `std::vector::push_back` (with `noexcept` move) |
| **Basic** | No resource leaks; all objects remain in valid (destructible) states, though state may have changed | `ProcessRecords` with `unique_ptr` and `vector` |
| **None** | Leaks or corrupted invariants | `ProcessRecordsOld` with raw `new`/`malloc` |

<details><summary><b>Deep dive: zero-cost exception handling tables</b></summary>

Modern 64-bit compilers (GCC/Clang Itanium ABI, x64 MSVC) implement **table-driven ("zero-cost") unwinding**. On the normal (non-throwing) path, entering a `try` block executes **zero extra instructions** — instead, the compiler emits read-only `.eh_frame` / `.pdata` metadata tables mapping every program counter (`RIP`) range to which stack objects are currently alive and where their destructors/catch pads live. When a `throw` actually happens, the runtime binary-searches these tables to destroy live objects in reverse order. That is why exceptions have near-zero overhead when *not* thrown, but significant cost (microseconds + table binary size) when thrown.

</details>

<details><summary><b>Real scenario: SPI bus lock & DMA buffer in a sensor driver</b></summary>

A calibration routine acquires an SPI bus mutex (`std::lock_guard<std::mutex>`) and allocates a temporary DMA transfer buffer (wrapped in a custom RAII handle). Halfway through, a CRC check fails and throws `SensorCalibrationError`. Stack unwinding automatically frees the DMA buffer first and unlocks the SPI mutex second (reverse construction order), preventing a bus deadlock on the next sensor read.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Manual `delete`/`free` at the bottom of a function that can throw | Replace raw owning pointers with `std::unique_ptr`, `std::vector`, or RAII wrappers |
| Calling `std::unique_ptr<Test> t(new Test);` in a multi-argument function call (pre-C++17) | Prefer `std::make_unique<Test>()` (C++14) — exception-safe and avoids raw `new` |
| Assuming stack unwinding runs on an *uncaught* exception | Catch at `main()` if destructors (like flushing logs or releasing hardware locks) **must** run before exit |
| Using `try`/`catch` solely to run cleanup (`delete p; throw;`) | Use RAII instead of manual cleanup `catch` blocks — simpler, faster, and impossible to miss on early `return`s |

---

## Summary

- **Stack unwinding** destroys all live stack objects in reverse construction order from `throw` up to the matching `catch`.
- Raw pointers live on the stack, so popping them does **not** free the heap objects they point to.
- Using **RAII** (`std::unique_ptr`, `std::vector`, `std::lock_guard`, `std::fstream`) guarantees leak-free cleanup across every normal return and exception path.

---

## Check yourself

<details><summary>1. Inside a function, local objects <code>a</code>, <code>b</code>, and <code>c</code> are constructed in that order. An exception is thrown after <code>b</code> is constructed, before <code>c</code> is reached. Which destructors run and in what order?</summary>

`~b()` runs first, then `~a()`. `c` was never constructed, so `~c()` does not run.

</details>

<details><summary>2. Why didn't <code>std::unique_ptr&lt;Test&gt; t</code> leak when <code>ProcessRecords(5)</code> threw <code>std::out_of_range</code>?</summary>

`t` is a local stack object, so stack unwinding invokes `~unique_ptr<Test>()`, which executes `delete` on the managed `Test*`, running `~Test()` and freeing the heap memory.

</details>

<details><summary>3. Does stack unwinding happen when a function exits via a normal <code>return</code> statement?</summary>

The same reverse-order destruction of local objects in that function happens on normal `return`, but "stack unwinding" specifically refers to walking and destroying *multiple* nested stack frames all the way up to a matching `catch` handler.

</details>

---

## Interview questions

<details><summary>What is stack unwinding in C++?</summary>

Stack unwinding is the process performed when an exception is thrown: the runtime exits the current block and walks up the call stack frame by frame until it finds a matching `catch` handler, destroying every completely constructed local (automatic) object in each exited scope in reverse order of construction.

</details>

<details><summary>Why is RAII essential in exception-safe C++ code?</summary>

Because exceptions introduce invisible exit paths at almost any expression or function call. Relying on manual cleanup (`delete`, `free`, `unlock`, `close`) at the end of a function leaks resources whenever an exception skips those lines. RAII ties resource lifetime to a stack object's destructor, so stack unwinding guarantees deterministic cleanup automatically.

</details>

<details><summary>Why is C++ exception handling often called "zero-cost", and what is the hidden cost?</summary>

"Zero-cost" refers to the happy path (no exception thrown): table-driven unwinding executes no runtime checks on normal function entry/exit. The real costs are larger binary size (unwind metadata tables in `.eh_frame`/`.pdata`), slower execution on the *throwing* path (table lookup + unwinding), and potential inhibition of certain compiler optimizations across throwing calls.

</details>

<details><summary>What are the four levels of exception safety?</summary>

1. **No-throw (`noexcept`)**: guaranteed not to throw.
2. **Strong**: if an exception occurs, program state is unchanged (transactional rollback).
3. **Basic**: no leaks and all invariants hold, though objects may be in a different valid state.
4. **No guarantee**: leaks or broken invariants may occur.

</details>

---

## Related
- [Exception Handling Basics & Catch Matching](01-Exception-Handling-Basics-and-Catch-Matching.md)
- [Exceptions in Constructors & Destructors](04-Exceptions-in-Constructors-and-Destructors.md)
- [RAII & Smart Pointer Basics](../06-Operator-Overloading/04-RAII-and-Smart-Pointer-Basics.md)
- [std::unique_ptr](../07-Memory-Management-Part-II/01-unique_ptr.md)
- [make_unique & make_shared](../07-Memory-Management-Part-II/05-make_unique-and-make_shared.md)
- [std::vector Basics](../08-More-Cpp-Goodies/07-std-vector-Basics.md)
