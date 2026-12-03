---
tags: [cpp, cpp/move-semantics, moc]
aliases: [Section 5, Move Semantics]
course: "05 - Move Semantics"
---

# 05 · Move Semantics

C++11's biggest performance feature: telling temporaries apart from named objects, and **transferring** resources instead of copying them. Plus the rules for which special functions the compiler generates, and how compilers remove copies entirely.

[← Home](../README.md)

## Notes

| # | Note | In one line |
|---|---|---|
| 01 | [Lvalues, Rvalues & Rvalue References](01-Lvalues-Rvalues-and-Rvalue-References.md) | value categories, `T&&`, overloading to detect temporaries |
| 02 | [Move Semantics & the Move Constructor](02-Move-Semantics-and-Move-Constructor.md) | steal-and-null in memory, `noexcept` and `std::vector` |
| 03 | [Rule of 5 & Rule of 0](03-Rule-of-5-and-Rule-of-0.md) | which special functions are generated, deleted or missing (measured) |
| 04 | [Copy Elision](04-Copy-Elision.md) | RVO, NRVO, C++17 guaranteed elision (measured across standards) |
| 05 | [std::move](05-std-move.md) | just a cast; moved-from state; move-only types |

**Suggested order:** 01 → 02 → 05 → 03 → 04.

## Course videos → notes

<details>
<summary>Which video is covered where</summary>

| Video | Note |
|---|---|
| 1. L-values, R-values & R-value References | 01 |
| 2. Move Semantics – Basics | 02 |
| 3. Move Semantics – Implementation | 02 |
| 4. Rule of 5 & 0 | 03 |
| 5. Copy Elision | 04 |
| 6. std::move Function | 05 |

</details>

## The course example

```
 Integer (owns an int on the heap) — Rule of 5
 ├── int* m_pInt
 ├── Integer(const Integer&)        deep copy
 ├── Integer(Integer&&) noexcept    steal pointer, null the source
 ├── operator=(const Integer&)      release + deep copy
 ├── operator=(Integer&&) noexcept  release + steal
 └── ~Integer()                     delete m_pInt

 Number { Integer m_Value; }  — Rule of 0: generated functions call Integer's
```

## Quick revision

<details>
<summary>The whole section on one screen</summary>

- Lvalue = named, persists. Rvalue = temporary. `T&` ← lvalues, `const T&` ← both, `T&&` ← rvalues only.
- A named `T&&` variable is an lvalue.
- Move = copy the resource handle, null the source. Move ctor: `T(T&&) noexcept`.
- `noexcept` moves let `std::vector` move instead of copy when growing.
- Rule of 5: owner classes write destructor + 2 copies + 2 moves. Rule of 0: others write none.
- Declaring a destructor or copy op → implicit moves not declared (rvalues get copied). Declaring a move op → copies deleted.
- Copy elision builds objects in place. RVO guaranteed since C++17; NRVO optional but universal.
- `std::move` = cast to `T&&`. Moved-from = valid but unspecified. No effect on `const` or primitives.
- Never `return std::move(local);`.

</details>
