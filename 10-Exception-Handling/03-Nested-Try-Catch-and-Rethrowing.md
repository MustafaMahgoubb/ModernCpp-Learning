---
tags: [cpp, cpp/exceptions]
aliases: [Nested try-catch, Rethrowing exceptions, empty throw, throw vs throw ex]
course: "10 - Exception Handling"
videos: "4. Exception Handling - Part IV (Nested Exceptions)"
---

# Nested Try-Catch & Rethrowing

> [!TIP]
> **TL;DR**: An inner `try`/`catch` lets a function recover locally from recoverable errors (e.g., skipping a bad record inside a loop) without aborting the entire operation. When the inner handler decides it cannot continue, **`throw;`** (with no operand) re-throws the **active exception object** to an outer `catch` while preserving its exact dynamic type. Never write `throw ex;` unless you intentionally want to copy and potentially slice `ex`.

**Contents**
1. The problem: one bad record aborts the whole batch
2. Nested `try`/`catch` for local recovery
3. Re-throwing with `throw;` vs. `throw ex;`
4. Modifying or enriching a re-thrown exception

---

## Part 1: The problem — all-or-nothing error handling

Inside `ProcessRecords(int count)`, we loop over `count` records and simulate intermittent read failures using `<random>` (`std::default_random_engine` + `std::bernoulli_distribution`):

```cpp
for (int i = 0; i < count; ++i) {
    std::cout << "Processing record # : " << i << " ";
    if (!dist(eng)) {
        throw std::runtime_error("Could not process the record"); // exits ENTIRE loop & function!
    }
    std::cout << '\n';
}
```

With only an outer `try`/`catch` in `main()`:
- If record `#1` fails, control jumps straight out of `ProcessRecords()` to `main()`.
- Records `#2` through `#9` are **never processed**, even though a single corrupted record was tolerable.
- Conversely, if we catch and ignore *every* error inside the loop, a completely broken data source (e.g., 100% failure) would silently keep churning instead of alerting the caller.

---

## Part 2: Nested `try`/`catch` for local recovery

### What it is
Placing an inner `try`/`catch` inside the loop lets `ProcessRecords` handle transient failures locally, count how many errors occurred, and escalate to the outer `catch` in `main()` only if failures exceed a threshold (`errors > 4`).

### Example (course `ProcessRecords`)

```cpp
#include <iostream>
#include <random>
#include <stdexcept>
#include <vector>

void ProcessRecords(int count) {
    if (count < 10)
        throw std::out_of_range("Count should be greater than 10");

    std::default_random_engine eng;
    std::bernoulli_distribution dist;
    int errors{};

    for (int i = 0; i < count; ++i) {
        try {
            std::cout << "Processing record # : " << i << " ";
            if (!dist(eng)) {
                ++errors;
                throw std::runtime_error("Could not process the record");
            }
            std::cout << '\n';
        }
        catch (std::runtime_error& ex) {
            std::cout << "[ERROR " << ex.what() << "]\n";
            if (errors > 4) {
                std::runtime_error err("Too many errors. Abandoning operation");
                ex = err;      // modifies the active exception object via reference
                throw;         // re-throws the SAME active exception object
            }
        }
    }
}
```

### Control-flow diagram

```
  main()
    └── outer try { ProcessRecords(10); } ◄──────────────────────────┐
          │                                                          │ errors > 4:
          ▼                                                          │ empty `throw;`
  ProcessRecords(10)                                                 │ escalates out
    └── for (i = 0 .. 9)                                             │
          └── inner try                                              │
                ├── dist(eng) == true  ──► record processed          │
                └── dist(eng) == false ──► ++errors; throw ──► inner catch
                                                                 ├── errors <= 4 → log & continue loop
                                                                 └── errors >  4 → enrich & `throw;` ──┘
```

### Step-by-step trace (sample run)

| Record `i` | `dist(eng)` | `errors` | What happens |
|---|---|---|---|
| 0 | `false` | 1 | Inner `catch` prints `[ERROR Could not process the record]`, loop continues |
| 1 | `true` | 1 | Processed normally |
| 2 | `false` | 2 | Inner `catch` logs, loop continues |
| … | … | … | … |
| 7 | `false` | 5 | `errors > 4` → `ex = err; throw;` exits loop & `ProcessRecords`, unwinds stack to `main()`'s `catch` |
| — | — | — | `main()`'s `catch` prints `Too many errors. Abandoning operation` |

---

## Part 3: Re-throwing with `throw;` vs. `throw ex;`

This is one of the most important subtleties in C++ exception handling:

| Statement | What happens underneath | Dynamic type preserved? |
|---|---|---|
| **`throw;`** (empty) | Re-activates the **currently handled exception object** in runtime storage | **Yes** (no copy, no slicing) |
| **`throw ex;`** | Constructs a **brand-new exception object** copied from `ex` using `ex`'s **static** type | **No** (slices derived classes!) |

### Why `throw ex;` slices

```cpp
class DiskReadError : public std::runtime_error {
public:
    using std::runtime_error::runtime_error;
};

void middle() {
    try {
        throw DiskReadError("Sector 42 unreadable");
    }
    catch (const std::runtime_error& ex) {
        // throw ex;   // ❌ slices to std::runtime_error — outer catch(DiskReadError&) MISSES!
        throw;         // ✅ re-throws original DiskReadError — outer catch(DiskReadError&) HITS!
    }
}
```

```
  throw DiskReadError(...)
         │
         ▼
  catch (const std::runtime_error& ex)
    │
    ├── throw;     ──► re-throws original [DiskReadError] object  ──► matches catch(DiskReadError&) ✅
    └── throw ex;  ──► copies static type [std::runtime_error]    ──► MISSES  catch(DiskReadError&) ❌
```

### Rule on empty `throw;`
Calling `throw;` when **no exception is currently being handled** immediately calls `std::terminate()`. (A helper function *called from inside* a `catch` block can legally execute `throw;` because an exception is still active on that thread.)

---

## Part 4: Modifying or enriching a re-thrown exception

In the course example, `ProcessRecords` catches by **non-const reference** (`catch (std::runtime_error& ex)`), overwrites `ex = err;`, and executes `throw;`:
- Because `ex` is a reference to the live exception object, assigning `ex = err` mutates that object in place, so the outer `catch` receives `"Too many errors. Abandoning operation"`.
- If you had caught by value (`catch (std::runtime_error ex)`), mutating `ex` would only change the local copy; `throw;` would still re-throw the **unmodified** original exception!

> [!NOTE]
> In modern C++, mutating a caught exception via `ex = err;` is fragile: if the real thrown object were a *derived* subclass of `std::runtime_error`, assigning `std::runtime_error` to `ex` only overwrites the base subobject (partial assignment / slicing). Instead, prefer catching by **`const&`** and either:
> 1. Throwing a **new** exception (`throw std::runtime_error("Too many errors...");`), or
> 2. Using **`std::throw_with_nested(...)`** (C++11, `<exception>`) to wrap the original exception inside a higher-level exception without losing the original cause.

<details><summary><b>Extra: C++11 <code>std::throw_with_nested</code> vs. nested <code>try</code>/<code>catch</code></b></summary>

The course uses the phrase "nested exceptions" to mean **nested `try`/`catch` blocks**. C++11 also has a standard library feature literally called **nested exceptions** (`std::nested_exception` / `std::throw_with_nested`), which chains a low-level exception inside a high-level one (similar to Java's `cause` chain):

```cpp
#include <exception>
#include <iostream>
#include <stdexcept>

void print_nested(const std::exception& e, int level = 0) {
    std::cerr << std::string(level * 2, ' ') << e.what() << '\n';
    try {
        std::rethrow_if_nested(e);
    } catch (const std::exception& nested) {
        print_nested(nested, level + 1);
    }
}
```

</details>

<details><summary><b>Real scenario: packet batch processor with retry limit</b></summary>

An automotive telemetry uploader sends a batch of 50 CAN log frames over cellular. An inner `try`/`catch` catches `PacketTimeoutError`, retries or skips individual frames, and increments a failure counter. Once 5 consecutive frames fail (indicating lost link rather than a single dropped packet), it re-throws (`throw;` or throws `LinkDownError`) so the outer session manager tears down and reconnects the modem.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Writing `throw ex;` instead of `throw;` when forwarding an exception | Always use empty `throw;` to preserve the original dynamic type and avoid slicing |
| Calling `throw;` outside an active `catch` context | Only use empty `throw;` while an exception is active; otherwise `std::terminate()` fires |
| Mutating `ex` when catching by value (`catch (std::runtime_error ex)`) then calling `throw;` | `throw;` re-throws the original exception, ignoring edits to a by-value copy — either throw a new exception or catch by reference |
| Overwriting a polymorphic base reference (`ex = err;`) when a derived exception might be active | Catch by `const&` and throw a new exception (or `std::throw_with_nested`) instead of mutating `ex` |

---

## Summary

- Inner `try`/`catch` blocks enable partial recovery (e.g., tolerating up to `N` bad records before aborting).
- **`throw;`** re-throws the exact active exception object without copying or slicing.
- **`throw ex;`** throws a copy sliced to `ex`'s static type — avoid it when forwarding.
- Prefer catching by `const&` and throwing a fresh (or `std::throw_with_nested`) exception when adding context, rather than mutating a non-const base reference.

---

## Check yourself

<details><summary>1. What is the difference between <code>throw;</code> and <code>throw ex;</code> inside <code>catch (std::exception&amp; ex)</code>?</summary>

`throw;` re-throws the original active exception object (keeping its real derived type, e.g., `std::out_of_range`). `throw ex;` creates a new `std::exception` copy, slicing off the derived class and its message.

</details>

<details><summary>2. What happens if you execute <code>throw;</code> in a normal function when no exception is currently being handled?</summary>

The C++ runtime immediately calls `std::terminate()`, aborting the program.

</details>

<details><summary>3. If you write <code>catch (std::runtime_error ex)</code> (by value), assign <code>ex = std::runtime_error("New");</code>, and then execute <code>throw;</code>, which message does the outer <code>catch</code> see?</summary>

The **original** message, not `"New"`. `ex` was a local copy; empty `throw;` re-throws the original exception object stored by the runtime.

</details>

---

## Interview questions

<details><summary>Why should you prefer <code>throw;</code> over <code>throw ex;</code> when re-throwing an exception?</summary>

`throw;` preserves the exact dynamic type and state of the active exception without making an extra copy. `throw ex;` constructs a new exception using `ex`'s static type, which causes object slicing if `ex` is a base-class reference (such as `std::exception&`) and loses derived class data and behavior.

</details>

<details><summary>Can a helper function called from inside a <code>catch</code> block execute <code>throw;</code>?</summary>

Yes. As long as an exception is currently active on that thread (the caller is inside a `catch` handler), `throw;` inside a helper function re-throws that active exception. This is a common idiom ("exception dispatcher function") to centralize translating multiple exception types into error codes at a C API boundary.

</details>

<details><summary>How do you attach higher-level context to a caught exception in modern C++ without losing the original error?</summary>

Use `std::throw_with_nested(HighLevelError("..."))` inside the `catch` block (C++11 `<exception>`). The outer handler can inspect the high-level error and recursively unwrap the original cause with `std::rethrow_if_nested`.

</details>

<details><summary>What is the danger of mutating a caught exception through a non-const base reference before calling <code>throw;</code>?</summary>

If the thrown object is actually a subclass of the caught reference type (e.g., a custom subclass of `std::runtime_error`), assigning `ex = newRuntimeError` only overwrites the `std::runtime_error` base slice while leaving derived fields stale — creating a half-mutated object.

</details>

---

## Related
- [Exception Handling Basics & Catch Matching](01-Exception-Handling-Basics-and-Catch-Matching.md)
- [Stack Unwinding & RAII](02-Stack-Unwinding-and-RAII.md)
- [Upcasting, Downcasting & Object Slicing](../09-Object-Oriented-Programming/08-Upcasting-Downcasting-and-Object-Slicing.md)
