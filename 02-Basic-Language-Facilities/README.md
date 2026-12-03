---
tags: [cpp, cpp/basics, moc]
aliases: [Section 2, Basic Language Facilities, C++ basics]
course: "02 - Basic Language Facilities"
---

# 02 · Basic Language Facilities

The foundation: how a program is built, types and variables, functions, pointers and references, `const`, and the first C++11 conveniences (uniform initialization, `auto`, range-for).

[← Home](../README.md)

## Notes

| # | Note | In one line |
|---|---|---|
| 01 | [C++ Overview & Build Process](01-Cpp-Overview-and-Build-Process.md) | standards, first program, preprocess → compile → link, debugging |
| 02 | [Primitive Types, Variables & Basic I/O](02-Primitive-Types-Variables-and-IO.md) | type sizes per platform, initialization, `cin`/`cout`/`getline` |
| 03 | [Uniform Initialization](03-Uniform-Initialization.md) | `{}` everywhere, no narrowing, most vexing parse |
| 04 | [Functions Basics](04-Functions-Basics.md) | stack frames, declaration vs definition, headers, default arguments |
| 05 | [Pointers](05-Pointers.md) | addresses, `&` and `*`, `void*`, `nullptr` |
| 06 | [References](06-References.md) | aliases, pass by value/address/reference, reference vs pointer |
| 07 | [The const Qualifier](07-const-Qualifier.md) | `const` vs macros, `const` with pointers and references |
| 08 | [auto](08-auto.md) | type deduction rules, what `auto` keeps and drops |
| 09 | [Range-Based for Loop](09-Range-Based-For-Loop.md) | syntax, and the `begin`/`end` loop it expands to |
| 10 | [Function Overloading & Name Mangling](10-Function-Overloading-and-Name-Mangling.md) | overload resolution, mangled names, `extern "C"` |
| 11 | [Inline Functions vs Macros](11-Inline-Functions-vs-Macros.md) | call overhead, macro bugs, what `inline` really means |
| 12 | [Function Pointers](12-Function-Pointers.md) | syntax, callbacks, `atexit` |
| 13 | [Namespaces](13-Namespaces.md) | avoiding clashes, `using`, unnamed namespaces |

**Suggested order:** as numbered. 05 → 06 → 07 is the core sequence (pointers, references, const).

## Course videos → notes

<details>
<summary>Which video is covered where</summary>

| Video | Note |
|---|---|
| 1. What is C++ | 01 |
| 2. First C++ Program | 01 |
| 3. The C++ Compilation Process | 01 |
| 4. Primitive Types & Variables | 02 |
| 5. Basic Input/Output | 02 |
| 6. Functions Basics – Part I | 04 |
| 7. Functions Basics – Part II | 04 |
| 8. Overview of Debugging in Visual Studio | 01 |
| 9. Uniform Initialization (C++11) | 03 |
| 10. Pointers | 05 |
| 11. Reference | 06 |
| 12. Reference Vs Pointer | 06 |
| 13. The const Qualifier | 07 |
| 14. const Qualifier & Compound Types | 07 |
| 15. Automatic Type Inference (C++11) | 08 |
| 16. Range-Based For Loop – I | 09 |
| 17. Range-Based For Loop – II | 09 |
| 18. Function Overloading | 10 |
| 19. Default Function Arguments | 04 |
| 20. Inline Functions | 11 |
| 21. Function Pointers | 12 |
| 22. Namespace | 13 |

</details>

## Quick revision

<details>
<summary>The whole section on one screen</summary>

- Build: **preprocess** (`#include`, macros) → **compile** each `.cpp` → **link**. Compiler errors have line numbers; linker errors are missing/duplicate definitions.
- Type sizes are platform-dependent (`long` is 4 on Windows, 8 on Linux). Use `<cstdint>` when size matters. Always initialize.
- `T x{};` → zero/default. Braces block narrowing and the most vexing parse; they prefer `initializer_list` constructors.
- Declare before use; define once. Headers = declarations, `.cpp` = definitions. Never include a `.cpp`.
- Default arguments: in the declaration, from the right.
- Pointer = address: `&x`, `*p`. Use `nullptr`; never dereference null.
- Reference = alias: must be initialized, never null, never re-bound. Pass `const T&` for read-only objects.
- `const int* p` → value read-only. `int* const p` → pointer fixed. Read right to left.
- `auto` deduces from the initializer, dropping top-level `const` and `&`. `auto x = {1};` → `initializer_list`.
- Range-for: `const auto&` to read, `auto&` to modify. Expands to a `begin`/`end` loop.
- Overloads differ in parameters (not return type); resolved at compile time; names are mangled. `extern "C"` disables mangling.
- `inline` is a hint; its guaranteed effect is allowing definitions in headers. Prefer it over function-like macros.
- Function pointer: `Ret (*p)(Args)`; used for callbacks.
- Namespaces prevent clashes; no `using namespace` in headers; unnamed namespace = file-private.

</details>
