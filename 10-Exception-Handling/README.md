---
tags: [cpp, cpp/exceptions, moc]
aliases: [Section 10, Exception Handling]
course: "10 - Exception Handling"
---

# 10 · Exception Handling

How C++ propagates and handles runtime errors cleanly (`try`/`throw`/`catch`), how stack unwinding interacts with stack vs. heap memory, why RAII is mandatory for exception safety, how constructors and destructors behave when exceptions fly, and how `noexcept` enables compiler and container optimizations.

[← Home](../README.md)

## Notes

| # | Note | In one line |
|---|---|---|
| 01 | [Exception Handling Basics & Catch Matching](01-Exception-Handling-Basics-and-Catch-Matching.md) | why return codes fail, `try`/`throw`/`catch`, `std::exception` hierarchy, catch ordering |
| 02 | [Stack Unwinding & RAII](02-Stack-Unwinding-and-RAII.md) | automatic local destruction vs. raw heap leaks, fixing with `unique_ptr` and `vector` |
| 03 | [Nested Try-Catch & Rethrowing](03-Nested-Try-Catch-and-Rethrowing.md) | local recovery inside loops, empty `throw;` vs. `throw ex;` slicing |
| 04 | [Exceptions in Constructors & Destructors](04-Exceptions-in-Constructors-and-Destructors.md) | partial construction rollback (skipping `~Class()`), why destructors must not throw |
| 05 | [`noexcept` Specifier & Operator](05-noexcept-Specifier-and-Operator.md) | `noexcept(true/false)`, unevaluated `noexcept(expr)`, implicit destructor `noexcept`, `vector` moves |

**Suggested order:** 01 → 02 → 03 → 04 → 05. Note 02 (Stack Unwinding & RAII) is the foundation for Notes 04 and 05.

## Course videos → notes

<details><summary>Which video is covered where</summary>

| Video | Note(s) |
|---|---|
| 1. Exception Handling - Part I (Basics) | 01 |
| 2. Exception Handling - Part II (Multiple Catch Blocks) | 01 |
| 3. Exception Handling - Part III (Stack Unwinding) | 02 |
| 4. Exception Handling - Part IV (Nested Exceptions) | 03 |
| 5. Exception Handling - Part V (Constructor & Destructor) | 04 |
| 6. Exception Handling - Part VI - (`noexcept` keyword in C++11) | 05 |

</details>

## Running examples in this section

```
  ProcessRecords(count)
    ├── count < 10             ──► throws std::out_of_range
    ├── vector::reserve(count) ──► throws std::bad_alloc / std::bad_array_new_length
    ├── std::unique_ptr<Test>  ──► RAII survives stack unwinding
    └── per-record loop        ──► inner try/catch counts errors; errors > 4 → empty `throw;`

  Test (with members pA, b, pInt, str, arr)
    ├── throws in Test()       ──► ~Test() skipped; RAII members destroyed in reverse order
    └── throws in ~Test()      ──► std::terminate() (implicitly noexcept + double exception)

  Sum(x, y) noexcept(noexcept(Test(x)))
    └── conditional noexcept propagation & std::vector reallocation moves
```

## Quick revision

<details><summary>The whole section on one screen</summary>

- **Throw by value, catch by `const` reference** (`catch (const std::exception& ex)`) to avoid copies and object slicing.
- Catch blocks are matched **top to bottom** with no implicit numeric conversions — order **most-derived → base → `catch (...)`**.
- **Stack unwinding** destroys local stack objects in reverse construction order; raw heap pointers leak unless owned by **RAII** (`unique_ptr`, `vector`).
- **`throw;`** re-throws the active exception preserving its dynamic type; **`throw ex;`** copies and slices to `ex`'s static type.
- If a **constructor** throws, `~Class()` does **not** run, but completed bases and members are destroyed in reverse order → store resources in RAII members.
- **Destructors** are implicitly `noexcept(true)` in C++11 and may execute during stack unwinding → never let an exception escape a destructor.
- **`noexcept` specifier** promises no exception leaves a function (violation → `std::terminate()`); **`noexcept(expr)` operator** checks this at compile time without evaluating `expr`.
- Always mark **move constructors, move assignment operators, and `swap`** as `noexcept` so `std::vector` moves instead of copying on reallocation.

</details>
