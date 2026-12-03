---
tags: [cpp, cpp/exceptions]
aliases: [Exception handling basics, try throw catch, std::exception, multiple catch blocks]
course: "10 - Exception Handling"
videos: "1. Exception Handling - Part I (Basics); 2. Exception Handling - Part II (Multiple Catch Blocks)"
---

# Exception Handling Basics & Catch Matching

> [!TIP]
> **TL;DR**: Exceptions separate error handling from normal control flow and **cannot be silently ignored** like C return codes. `throw` constructs an exception object and jumps straight to the first matching `catch` handler up the call stack; if none matches, `std::terminate()` aborts the program. Always catch standard exceptions by `const` reference (`const std::exception&`), ordered from most-derived to base, with `catch (...)` only as a last resort.

| Mechanism | Can caller ignore? | Carries rich context? | Works in constructors? |
|---|---|---|---|
| Return code (`-1` / `NULL`) | Yes (silent bug) | Limited (integer code) | No |
| C++ exception (`throw`) | No (terminates if unhandled) | Yes (any object / message) | Yes |

**Contents**
1. The problem: return codes can be ignored
2. `try`, `throw`, and `catch`
3. Multiple catch blocks and the `std::exception` hierarchy
4. Catch matching rules and `catch (...)`

---

## Part 1: The problem — return codes can be ignored

In the course's `ProcessRecords(int count)` example, the function allocates a buffer for `count` integers using `malloc` (which returns `nullptr` on failure rather than throwing):

```cpp
#include <cstdlib>
#include <iostream>
#include <limits>

int ProcessRecords(int count) {
    int* pArray = static_cast<int*>(std::malloc(count * sizeof(int)));
    if (pArray == nullptr) {
        std::cout << "Failed to allocate memory\n";
        return -1;                       // error code
    }
    for (int i = 0; i < count; ++i) {
        pArray[i] = i;
    }
    std::free(pArray);
    return 0;
}

int main() {
    ProcessRecords(std::numeric_limits<int>::max()); // return value silently ignored!
    return 0;
}
```

Why C-style error handling breaks down:
1. If you forget the `nullptr` check, writing `pArray[0] = 0` immediately dereferences null and crashes.
2. Printing a message inside `ProcessRecords` does not notify the caller.
3. Returning `-1` notifies the caller **only if the caller remembers to check it** — nothing forces `main()` to inspect the return value.
4. Constructors and overloaded operators have no return channel for error codes at all.

> [!NOTE]
> C++17 added `[[nodiscard]]` so the compiler warns if a caller ignores a return value, and C++23 added `std::expected<T, E>`. In hard real-time or safety-critical embedded firmware compiled with `-fno-exceptions`, return codes / `std::expected` are standard; in general C++, exceptions enforce error propagation automatically.

---

## Part 2: `try`, `throw`, and `catch`

### What it is
Exception handling uses three keywords:
- **`try { ... }`** — defines a guarded scope whose statements or called functions may throw.
- **`throw expr;`** — constructs an exception object from `expr` and immediately exits the current function, searching up the call stack for a matching handler. Control **never returns** to the statement after `throw`.
- **`catch (Type& ex) { ... }`** — appears immediately after `try` (or another `catch`) and handles matching exception types.

### Example

```cpp
#include <cstdlib>
#include <iostream>
#include <limits>
#include <stdexcept>

void ProcessRecords(int count) {
    int* pArray = static_cast<int*>(std::malloc(count * sizeof(int)));
    if (pArray == nullptr) {
        throw std::runtime_error("Failed to allocate memory");
        // unreachable: control never comes back here
    }
    for (int i = 0; i < count; ++i) {
        pArray[i] = i;
    }
    std::free(pArray);
}

int main() {
    try {
        ProcessRecords(std::numeric_limits<int>::max());
    }
    catch (const std::runtime_error& ex) {
        std::cout << ex.what() << '\n';
    }
    return 0;
}
```

### How it works underneath

When `throw` executes, the runtime does **not** store the exception object on the dying function's stack frame (that frame is about to be destroyed). Instead, the C++ runtime allocates the exception object in an implementation-managed exception area and walks up the call stack frame by frame looking for a matching `catch`:

```
  main()
    └── try { ProcessRecords(INT_MAX); } ◄───────────────┐
          │                                              │ jump directly to
          ▼                                              │ matching catch
  ProcessRecords(count)                                  │
    ├── malloc(...) returns nullptr                      │
    └── throw std::runtime_error("Failed...") ───────────┘
          │
          ▼ (never reached)
        for (...) / free(...)

  Exception object lives in runtime exception storage (not on ProcessRecords's stack)
  until the matching catch block finishes.
```

If no `catch` handler anywhere in the call stack matches the thrown type, the runtime calls `std::terminate()`, which calls `std::abort()` by default.

### Rules
- **Throw by value, catch by `const` reference** (`catch (const std::runtime_error& ex)`). Catching by value copies the exception object and **slices** derived exception types if caught through a base class.
- Every standard exception inherits from `std::exception`, which declares `virtual const char* what() const noexcept`.

---

## Part 3: Multiple catch blocks and the `std::exception` hierarchy

A single `try` block can fail in several distinct ways. In `ProcessRecords`:
- `count < 10` throws `std::out_of_range`
- `new int[count]` failing throws `std::bad_alloc` (or its subclass `std::bad_array_new_length` when the array size overflows)
- `malloc` returning `nullptr` throws `std::runtime_error`

```cpp
void ProcessRecords(int count) {
    if (count < 10)
        throw std::out_of_range("Count should be greater than 10");

    int* p = new int[count];          // throws std::bad_alloc / std::bad_array_new_length
    int* pArray = static_cast<int*>(std::malloc(count * sizeof(int)));
    if (pArray == nullptr) {
        delete[] p;
        throw std::runtime_error("Failed to allocate memory");
    }
    // ...
    std::free(pArray);
    delete[] p;
}
```

Standard library exceptions form a polymorphic hierarchy rooted at `std::exception`:

```
                      ┌────────────────────────┐
                      │     std::exception     │  virtual const char* what() const noexcept
                      └───────────┬────────────┘
            ┌─────────────────────┼─────────────────────┐
            ▼                     ▼                     ▼
  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
  │ std::logic_error │  │std::runtime_error│  │  std::bad_alloc  │
  └────────┬─────────┘  └────────┬─────────┘  └────────┬─────────┘
           │                     │                     │
           ▼                     ▼                     ▼
   std::out_of_range      std::overflow_error   std::bad_array_new_length
   std::invalid_argument  std::underflow_error
   std::domain_error      std::system_error
```

Because `what()` is virtual, catching `const std::exception&` catches **any** standard exception and dynamically dispatches `ex.what()` to the real thrown type:

```cpp
try {
    ProcessRecords(5);
}
catch (const std::out_of_range& ex) {
    std::cout << "Range error: " << ex.what() << '\n';
}
catch (const std::bad_alloc& ex) {
    std::cout << "Allocation error: " << ex.what() << '\n';
}
catch (const std::runtime_error& ex) {
    std::cout << "Runtime error: " << ex.what() << '\n';
}
catch (const std::exception& ex) {        // catches all other std::exception subclasses
    std::cout << "Other std::exception: " << ex.what() << '\n';
}
catch (...) {                             // catch-all: MUST be last
    std::cout << "Unknown exception\n";
}
```

> [!NOTE]
> In the course video (32-bit MSVC), calling `new int[std::numeric_limits<int>::max()]` prints `"bad array new length"` inside `catch (std::bad_alloc& ex)`. That works because `std::bad_array_new_length` (C++11) publicly inherits from `std::bad_alloc`, and on 32-bit targets `INT_MAX * sizeof(int)` overflows 32-bit `size_t`. On 64-bit targets (verified on MSVC 64-bit), `INT_MAX * 4` (~8 GiB) does not overflow `size_t` and may even succeed via virtual memory; passing `std::numeric_limits<std::size_t>::max()` reliably triggers `std::bad_array_new_length` on 64-bit too.

---

## Part 4: Catch matching rules and `catch (...)`

Handlers are tested **strictly in source order**, top to bottom. The first match wins.

### Allowed conversions during catch matching
Unlike normal function calls, **almost no implicit conversions are performed** when matching a `throw` to a `catch`:
- Throwing `int` will **not** match `catch (double)` or `catch (long)`.
- Allowed matches:
  1. Exact type match (ignoring top-level `const`/`volatile`).
  2. Derived-to-public-base conversion (by reference or pointer) — e.g. throwing `std::out_of_range` matches `catch (const std::exception&)`.
  3. Non-const pointer/reference to `const` pointer/reference, or pointer to `const void*`.
  4. `catch (...)` matches **anything** (including non-`std::exception` throws like `throw 42;` or third-party types).

### Ordering rule: most-derived first

```
  WRONG ORDER                           RIGHT ORDER
  ───────────                           ───────────
  catch (const std::exception& ex)      catch (const std::out_of_range& ex)  ← specific
  catch (const std::out_of_range& ex)   catch (const std::exception& ex)     ← base
        ▲                               catch (...)                          ← catch-all
        └── DEAD CODE (unreachable!)
```

### When to use `catch (...)`
- Avoid `catch (...)` in normal business logic because it gives you **no exception object** and no diagnostic message.
- Valid uses: top-level boundary (e.g., `main()`, thread entry point, or an `extern "C"` DLL/driver boundary where letting a C++ exception escape across C code is undefined behavior), or cleaning up and immediately re-throwing with `throw;`.

<details><summary><b>Real scenario: CAN frame parser & C-API boundary</b></summary>

In an automotive diagnostics tool written in C++ that exposes a C-callable plugin API (`extern "C" int parse_frame(...)`), C callers cannot unwind C++ exceptions. At the `extern "C"` boundary, wrapping the C++ implementation in `try { ... } catch (const std::exception& e) { log(e.what()); return ERR_PARSE; } catch (...) { return ERR_UNKNOWN; }` prevents undefined behavior while letting internal C++ layers use clean exception propagation.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Putting `catch (const std::exception&)` before `catch (const std::runtime_error&)` | Always order `catch` blocks from **most-derived to base**, with `catch (...)` last |
| Catching by value (`catch (std::exception ex)`) | Catch by `const` reference (`catch (const std::exception& ex)`) to avoid copying and object slicing |
| Expecting `throw 5;` to match `catch (double)` | Match exact types or inherit from `std::exception`; numeric promotions do not apply in `catch` |
| Swallowing errors silently with an empty `catch (...) {}` | Log/handle specifically, translate to an error code at an API boundary, or re-throw with `throw;` |
| Assuming `count * sizeof(int)` is safe in `malloc` | Signed `int` multiplication (`INT_MAX * 4`) is **undefined behavior** (signed overflow); use `size_t` or `std::vector` |

---

## Summary

- Exceptions propagate errors automatically up the call stack; unhandled exceptions invoke `std::terminate()`.
- Throw by value (`throw std::runtime_error("...")`), catch by `const` reference (`catch (const std::exception& ex)`).
- Catch blocks are checked top to bottom with no implicit numeric conversions — only exact matches, public base classes, and `catch (...)`.
- Order handlers from most-derived → base → `catch (...)`, and reserve `catch (...)` for boundaries or cleanup-and-rethrow.

---

## Check yourself

<details><summary>1. What happens if <code>throw std::out_of_range("bad index");</code> executes inside a <code>try</code> block whose handlers are <code>catch (const std::exception&amp;)</code> followed by <code>catch (const std::out_of_range&amp;)</code>?</summary>

The first handler (`catch (const std::exception&)`) catches it because `std::out_of_range` publicly inherits from `std::exception` and handlers are checked strictly top to bottom. The second handler is unreachable dead code (most compilers emit a warning).

</details>

<details><summary>2. Why does <code>catch (std::exception ex)</code> (by value) often print a useless message like <code>"std::exception"</code> instead of your custom message?</summary>

Catching by value copies only the `std::exception` base subobject — **object slicing** strips the derived `std::runtime_error` (and its stored message string), so `ex.what()` calls `std::exception::what()`.

</details>

<details><summary>3. If a function executes <code>throw 42;</code>, will <code>catch (long x)</code> catch it?</summary>

No. Arithmetic conversions (`int` → `long`, `int` → `double`) are **not** performed during exception matching. Only `catch (int)` (or `const int&`) or `catch (...)` will match; otherwise `std::terminate()` is called.

</details>

---

## Interview questions

<details><summary>Why should you throw by value and catch by <code>const</code> reference in C++?</summary>

Throwing by value lets the C++ runtime manage the exception object's lifetime cleanly (throwing a pointer raises ownership/leak questions — who calls `delete`?). Catching by `const` reference avoids an unnecessary copy of the exception object, prevents object slicing when catching a derived exception through a base class like `std::exception`, preserves polymorphic `what()` dispatch, and prevents accidental mutation.

</details>

<details><summary>What happens when an exception is thrown and no matching <code>catch</code> handler exists?</summary>

The runtime calls `std::terminate()`, which by default invokes `std::abort()` to end the process immediately. Notably, the C++ standard states it is **implementation-defined** whether the stack is unwound when an exception is uncaught — so local destructors are **not** guaranteed to run for uncaught exceptions.

</details>

<details><summary>How is catching <code>std::exception&amp;</code> different from <code>catch (...)</code>?</summary>

`catch (const std::exception& ex)` catches only types derived from `std::exception` and gives access to `ex.what()` for logging or diagnostics. `catch (...)` catches *every* C++ exception (including primitives like `throw 1;` or custom classes not inheriting from `std::exception`), but provides no handle to the exception object (unless inspected via `std::current_exception()` + `std::rethrow_exception()`).

</details>

<details><summary>When would you prefer return codes / <code>std::expected</code> over exceptions?</summary>

When failure is part of normal expected control flow (e.g., parsing optional user input or cache misses), across C ABI boundaries, or in hard real-time / safety-critical embedded systems (e.g., automotive MCUs, kernel drivers) where deterministic worst-case latency, minimal binary size (no unwind tables), or `-fno-exceptions` policies apply.

</details>

---

## Related
- [Stack Unwinding & RAII](02-Stack-Unwinding-and-RAII.md)
- [Nested Try-Catch & Rethrowing](03-Nested-Try-Catch-and-Rethrowing.md)
- [Virtual Functions & Polymorphism](../09-Object-Oriented-Programming/04-Virtual-Functions-and-Polymorphism.md)
- [Upcasting, Downcasting & Object Slicing](../09-Object-Oriented-Programming/08-Upcasting-Downcasting-and-Object-Slicing.md)
- [Dynamic Memory: malloc vs new](../03-Memory-Management-Part-I/01-Dynamic-Memory-malloc-vs-new.md)
