---
tags: [cpp, cpp/lambdas, moc]
aliases: [Section 13, Lambda Expressions, Closures, Functors]
course: "13 - Lambda Expressions (C++11)"
---

# 13 · Lambda Expressions (C++11)

From function pointers and stateful function objects (functors) to C++11/14/17 lambda expressions: how the compiler synthesizes closure classes under the hood, capture modes (`[x]`, `[&x]`, `[=]`, `[&]`, `[this]`, `[*this]`), `mutable`, C function-pointer decay, and C++14 generalized (move) captures.

[← Home](../README.md)

## Notes

| # | Note | In one line |
|---|---|---|
| 01 | [Callbacks: Function Pointers vs. Function Objects](01-Callbacks-Function-Pointers-vs-Function-Objects.md) | `Sort()` predicates, why functors inline and hold state while function pointers don't |
| 02 | [Lambda Syntax & Closure Internals](02-Lambda-Syntax-and-Closure-Internals.md) | anonymous closure class, `auto`, trailing return types, C++14 generic lambdas |
| 03 | [Capture By Value & `mutable`](03-Capture-By-Value-and-mutable.md) | `ForEach()`, snapshot copies `[offset]`, why `operator()` is `const`, `mutable` |
| 04 | [Capture By Reference & Default Captures](04-Capture-By-Reference-and-Default-Captures.md) | `[&sum]`, `[=]`/`[&]`, mixed captures, dangling-reference traps |
| 05 | [Capturing `this`, Nested Lambdas & Function-Pointer Decay](05-Capturing-this-Nested-Lambdas-and-Function-Pointer-Decay.md) | `Product` `[this]` / C++17 `[*this]`, globals/statics, nested lambdas, `atexit` decay |
| 06 | [Generalized Lambda Capture (C++14)](06-Generalized-Lambda-Capture.md) | init-capture `[out = std::move(out)]`, capturing `unique_ptr`/`ofstream` |

**Suggested order:** 01 → 02 → 03 → 04 → 05 → 06. Note 02 explains the closure class model that makes Notes 03–06 click immediately.

## Course videos → notes

<details><summary>Which video is covered where</summary>

| Video | Note(s) |
|---|---|
| 1. Callbacks Revisited - Function Pointers | 01 |
| 2. Callbacks - Function Objects | 01 |
| 3. Lambda Expressions | 02 |
| 4. Lambda Expressions - Internals | 02 |
| 5. Lambda Expressions Capture List - Part I | 03 |
| 6. Lambda Expressions Capture List - Part II | 04 |
| 7. Lambda Expressions Capture List - Part III | 05 |
| 8. Generalized Lambda Capture | 06 |

</details>

## Running examples in this section

```
  Callbacks evolution
    ├── Sort(arr, Comp)       ──► function pointer (indirect call, stateless)
    ├── Sort(arr, Comp2{})    ──► functor struct   (inlined, can hold state)
    └── Sort(arr, [](...){})  ──► lambda closure   (inline anonymous functor)

  ForEach(arr, callback)
    ├── [offset](auto& x)          ──► by-value capture (const operator())
    ├── [offset](auto& x) mutable  ──► mutates closure's private copy
    ├── [&sum](auto x)             ──► by-reference capture (updates caller)
    └── [=, &sum] / [&, offset]    ──► default + mixed captures

  Product::AssignFinalPrice()      ──► [basePrice, this](float tax)
  std::atexit([]() { ... })        ──► captureless [] decays to void(*)()
  [out = std::move(out)](int x)    ──► C++14 move-capture for non-copyable types
```

## Quick revision

<details><summary>The whole section on one screen</summary>

- **Function pointers** are dynamic but indirect (hard to inline) and stateless; **functors** (`operator()`) inline at compile time and hold per-instance state.
- A **lambda** compiles into a unique, unnamed **closure class** with a **`const` `operator()`** by default (`sizeof == 1` when captureless).
- Omit the return type when all `return` statements match; add `-> Type` when branches return different types.
- **C++14 generic lambdas** (`[](auto x, auto y)`) generate a non-template class with a **templated `operator()`** (independent `T1`, `T2`).
- **`[x]`** copies `x` when the lambda is created; add **`mutable`** to remove `const` from `operator()` and mutate the closure's copy.
- **`[&x]`** stores a reference (no `mutable` needed) — never let `[&]` outlive the enclosing stack frame!
- **`[=]`** / **`[&]`** capture only locals declared *before* and *used inside* the lambda; mix with `[=, &x]` / `[&, x]` (default always first).
- Globals and `static`s are **not captured** (accessed directly). Inside a member function, `[this]` captures the `this` pointer; C++17 `[*this]` copies the object.
- **Captureless `[]` lambdas** implicitly convert to C function pointers (`std::atexit`); capturing lambdas cannot.
- **C++14 generalized capture** (`[p = std::move(ptr)]`) moves move-only types (`unique_ptr`, `ofstream`) into a closure (making the closure move-only — incompatible with `std::function`).

</details>
