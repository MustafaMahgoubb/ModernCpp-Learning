# 12 — Templates

## Notes

| Video | Topic note |
|---|---|
| 1–2 | [01 — Function Templates & Instantiation](01-Function-Templates-and-Instantiation.md) |
| 3 | [02 — Explicit Specialization](02-Explicit-Specialization.md) |
| 4 | [03 — Non-Type Template Arguments](03-Non-Type-Template-Arguments.md) |
| 5–6 | [04 — Perfect Forwarding](04-Perfect-Forwarding.md) |
| 7–8 | [05 — Variadic Templates](05-Variadic-Templates.md) |
| 9 | [06 — Class Templates](06-Class-Templates.md) |
| 10–11 | [07 — Class Template Explicit Specialization](07-Class-Template-Explicit-Specialization.md) |
| 12 | [08 — Class Template Partial Specialization](08-Class-Template-Partial-Specialization.md) |
| 13 | [09 — Type Aliases & Alias Templates](09-Type-Aliases-and-Alias-Templates.md) |
| 14–15 | [10 — Type Traits & static_assert](10-Type-Traits-and-static-assert.md) |

<details><summary>Video → note map</summary>

1. Introduction to Templates → 01
2. Template Argument Deduction & Instantiation → 01
3. Explicit Specialization → 02
4. Non-type Template Arguments → 03
5. Perfect Forwarding - Part I (C++11) → 04
6. Perfect Forwarding - Part II (C++11) → 04
7. Variadic Templates - Part I (C++11) → 05
8. Variadic Templates - Part II (C++11) → 05
9. Class Templates → 06
10. Class Template Explicit Specialization - Part I → 07
11. Class Template Explicit Specialization - Part II → 07
12. Class Template Partial Specialization → 08
13. Typedef, Type Alias & Alias Templates (C++11) → 09
14. Type Traits (C++11) → 10
15. static_assert (C++11) → 10

</details>

<details><summary>Project / concept map</summary>

```text
Function templates
  ├── deduction and instantiation
  ├── explicit specialization
  └── non-type template arguments

Generic forwarding
  ├── forwarding references
  ├── reference collapsing
  ├── std::forward
  └── variadic parameter packs

Class templates
  ├── Stack<T, Size>
  ├── full specialization
  └── partial specialization
       └── SmartPointer<T[]>

Compile-time type programming
  ├── typedef / using / alias templates
  ├── type traits
  └── static_assert
```

</details>

<details><summary>One-screen quick revision</summary>

- Template = compile-time pattern; specialization = concrete argument set.
- Deduction conflicts fail; explicit arguments can guide deduction.
- Explicit specialization supplies custom behavior for exact arguments.
- NTTPs are compile-time values; `constexpr` values can be passed as NTTPs.
- Forwarding reference + `std::forward<T>` preserves value category.
- Variadic packs are expanded with `...`; `sizeof...(pack)` counts elements.
- Class template arguments are part of the resulting type.
- Partial specialization matches a subset/pattern of class-template arguments.
- `using` supports alias templates; aliases do not create new types.
- Type traits inspect/transform types; `static_assert` enforces compile-time conditions.

</details>
