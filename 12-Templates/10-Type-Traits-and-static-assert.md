---
tags: [cpp, cpp/templates, cpp/templates/type-traits]
aliases: [type traits, compile-time type inspection, static_assert]
course: "12 - Templates"
videos: "14. Type Traits (C++11); 15. static_assert (C++11)"
---
# Type Traits & static_assert
> [!TIP]
> **TL;DR**: Type traits let templates inspect or transform types at compile time. Boolean traits expose a `value`; transformation traits expose a nested `type`. `static_assert` turns a compile-time condition into a required diagnostic, preventing invalid template uses from compiling instead of merely detecting a problem at runtime.

**Contents**
1. The problem — templates need type-aware behavior
2. Inspecting types
3. Transforming types
4. Enforcing requirements with static_assert

## Part 1: The problem — generic code needs type information

A generic `Divide<T>` may accept integers and floating-point types, but integer division has different semantics from floating-point division. A runtime check can print an error, but it still allows an invalid instantiation to compile. Type traits let the compiler inspect `T` during compilation.

## Part 2: Inspecting a type

```cpp
#include <type_traits>

static_assert(std::is_integral<int>::value,
              "int must be integral");
static_assert(std::is_floating_point<double>::value,
              "double must be floating point");
```

Traits such as `std::is_integral<T>` and `std::is_floating_point<T>` are class templates. Boolean traits expose a compile-time constant named `value`. In modern C++, the `_v` variable-template shorthand is also available, for example `std::is_integral_v<int>` (C++17).

## Part 3: Transforming a type

Some traits produce a type rather than a boolean:

```cpp
#include <type_traits>

template <typename T>
void Check(T&& value) {
    using Raw = typename std::remove_reference<T>::type;
    static_assert(!std::is_reference<Raw>::value,
                  "Raw should not be a reference");
}
```

`std::remove_reference<T>` exposes the transformed type as its nested member `type`. The `typename` keyword tells the parser that this dependent qualified name denotes a type. The course demonstrates `is_reference` and `remove_reference`; related traits are used internally by utilities such as `std::move` and `std::forward`.

## Part 4: Enforce requirements with `static_assert`

```cpp
template <typename T>
T Divide(T numerator, T denominator) {
    static_assert(std::is_floating_point<T>::value,
                  "Only floating point types are supported");
    return numerator / denominator;
}
```

If `T` is integral, the condition is false and compilation of that specialization fails with the supplied diagnostic message. This is different from `assert`, which checks a condition at runtime and typically terminates the program if it fails.

The course also checks pointer size to demonstrate a platform constraint:

```cpp
static_assert(sizeof(void*) == 4,
              "This build requires 32-bit pointers");
```

> [!WARNING]
> A 32-bit pointer requirement is toolchain/platform-specific, not a general property of C++. On a 64-bit target, the assertion intentionally fails. Do not copy this assertion into portable code unless the target really requires a 32-bit ABI.

> [!NOTE]
> Since C++17, `if constexpr` can discard an invalid compile-time branch, and since C++20 concepts/requires can express template constraints more directly. The course teaches the C++11-era trait plus `static_assert` approach, which remains useful for diagnostics and compatibility.

## Pitfalls

| Pitfall | Fix |
|---|---|
| Reading `.value` from a transformation trait | Use its nested `::type` |
| Forgetting `typename` for a dependent nested type | Write `typename Trait<T>::type` |
| Using runtime `assert` for a compile-time requirement | Use `static_assert` |
| Assuming `static_assert` checks at runtime | It is evaluated during compilation |
| Hard-coding 32-bit pointer assumptions | Make platform requirements explicit and intentional |

## Summary

- Type traits inspect or transform types at compile time.
- Boolean traits expose `value`; transformation traits expose `type`.
- `typename` disambiguates dependent nested types.
- `static_assert` rejects a specialization when a compile-time condition is false.
- Runtime `assert` and compile-time `static_assert` solve different problems.

## Check yourself

<details><summary>What is the difference between `is_integral` and `remove_reference`?</summary>

`is_integral` is a predicate trait that exposes a boolean `value`. `remove_reference` is a transformation trait that exposes a resulting type through `type`.

</details>

<details><summary>Why is `typename` needed before `remove_reference<T>::type`?</summary>

Because it is a dependent qualified name; `typename` tells the compiler that the member denotes a type.

</details>

<details><summary>Why is `static_assert` better than a runtime branch for a forbidden type?</summary>

It makes the invalid instantiation fail during compilation, preventing an executable from being produced with that unsupported use.

</details>

## Interview questions

<details><summary>What are type traits?</summary>

Type traits are compile-time utilities, commonly implemented as class templates, that query properties of types or produce transformed types. They are foundational tools for generic programming and template metaprogramming.

</details>

<details><summary>Differentiate predicate traits and transformation traits.</summary>

Predicate traits expose a compile-time boolean, commonly through `value`. Transformation traits expose a resulting type through a nested member named `type`.

</details>

<details><summary>What does `static_assert` do?</summary>

It evaluates a constant expression during compilation. If the expression is false, the program is ill-formed and the compiler reports the supplied diagnostic message.

</details>

<details><summary>How do `assert` and `static_assert` differ?</summary>

`assert` checks a condition at runtime and may terminate the running program. `static_assert` checks a compile-time constant expression and prevents compilation when the condition is false.

</details>

<details><summary>How can type traits help enforce embedded-platform assumptions?</summary>

They can validate type properties such as integral/floating-point categories, while `static_assert` can check compile-time sizes, alignments, or configuration constants. Platform-specific assumptions should be explicit and tested against the actual target ABI.

</details>

## Related

- [Non-Type Template Arguments](03-Non-Type-Template-Arguments.md)
- [Perfect Forwarding](04-Perfect-Forwarding.md)
- [Type Aliases & Alias Templates](09-Type-Aliases-and-Alias-Templates.md)
