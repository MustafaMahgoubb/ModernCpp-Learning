---
tags: [cpp, cpp/templates, cpp/templates/variadic]
aliases: [parameter pack, template parameter pack, function parameter pack, sizeof...]
course: "12 - Templates"
videos: "7. Variadic Templates - Part I (C++11); 8. Variadic Templates - Part II (C++11)"
---
# Variadic Templates
> [!TIP]
> **TL;DR**: Variadic templates accept a variable number of template arguments. The compiler expands parameter packs, while recursive overloads can process one argument at a time. `sizeof...(pack)` reports the number of elements in a pack, and forwarding references plus `std::forward` preserve each argument's value category.

**Contents**
1. The problem — arbitrary heterogeneous arguments
2. Parameter packs
3. Recursive expansion and base case
4. `sizeof...` and forwarding

## Part 1: The problem — `initializer_list` is homogeneous

The course starts with a `Print` function intended to accept any number of values. An `std::initializer_list<T>` can hold a sequence of values of one deduced element type, but it cannot naturally represent a call such as `Print(1, 2.5, 3, "four")` because the arguments have different types. C-style `printf` accepts varying arguments but is not type-safe in the same way as a typed template interface.

## Part 2: Parameter packs

```cpp
template <typename... Params>
void Print(Params... args);
```

`Params` is a template parameter pack: a pack of types. `args` is a function parameter pack: a corresponding pack of function parameters. The ellipsis marks the pack expansion. A call can deduce a different type for each argument.

## Part 3: Process one argument recursively

A common C++11 approach is to consume the first argument and recursively pass the remaining pack:

```cpp
#include <iostream>

inline void Print() {
    std::cout << '\n';
}

template <typename T, typename... Params>
void Print(const T& first, const Params&... rest) {
    std::cout << first;
    if (sizeof...(rest) != 0) std::cout << ", ";
    Print(rest...);
}
```

Each recursive call has one fewer argument. The zero-argument overload is the base case. Without it, the final recursive call has no arguments and no matching overload exists (or an incorrectly designed overload set may recurse indefinitely).

### Call trace

For `Print(1, 2.5, 3, "four")`:

| Call | First argument consumed | Remaining pack |
|---|---|---|
| 1 | `1` (`int`) | `2.5, 3, "four"` |
| 2 | `2.5` (`double`) | `3, "four"` |
| 3 | `3` (`int`) | `"four"` |
| 4 | `"four"` (`const char*`) | empty |
| 5 | none | base case; stop |

## Part 4: `sizeof...` and perfect forwarding

The `sizeof...` operator returns the number of elements in a parameter pack. It is evaluated at compile time and is useful for deciding whether a separator is needed after the current argument.

For non-copyable or expensive user-defined arguments, pass by forwarding reference and forward each argument recursively:

```cpp
#include <iostream>
#include <utility>

inline void Print() { std::cout << '\\n'; }

template <typename T, typename... Params>
void Print(T&& first, Params&&... rest) {
    std::cout << std::forward<T>(first);
    if (sizeof...(rest) != 0) std::cout << ", ";
    Print(std::forward<Params>(rest)...);
}
```

The ellipsis after the `std::forward<Params>(rest)` expression expands the pack. Each element is forwarded using its corresponding deduced type.

> [!NOTE]
> Modern C++ also offers fold expressions (C++17), which can process packs without recursive overloads for many operations. This course section teaches the C++11 recursion technique; fold expressions are an additional modern tool, not a replacement for understanding packs.

## Pitfalls

| Pitfall | Fix |
|---|---|
| Trying to index a parameter pack like an array | Expand it or recurse/fold over it |
| Missing the zero-argument base case | Provide a base overload or another valid termination mechanism |
| Printing a separator after the final item | Test `sizeof...(rest)` before printing |
| Passing values by value unnecessarily | Use references or forwarding references according to ownership/semantics |
| Forgetting the expansion ellipsis after forwarding a pack | Write `std::forward<Params>(rest)...` |

## Summary

- A template parameter pack contains types; a function parameter pack contains function parameters.
- Packs are expanded with `...`.
- Recursive processing consumes arguments until the base case.
- `sizeof...(pack)` gives the pack length.
- Perfect forwarding can preserve each argument through recursive calls.

## Check yourself

<details><summary>Why is `initializer_list` insufficient for mixed argument types?</summary>

Its elements share one element type, while a variadic template can deduce a distinct type for each argument.

</details>

<details><summary>What does `sizeof...(rest)` return?</summary>

The number of arguments remaining in the function parameter pack, as a compile-time value.

</details>

<details><summary>Why is a base overload required in the recursive example?</summary>

After every argument is consumed, recursion reaches a zero-argument call. The base overload handles that final state and terminates recursion.

</details>

## Interview questions

<details><summary>Differentiate a template parameter pack and a function parameter pack.</summary>

A template parameter pack is a pack of template parameters, commonly types such as `typename... Ts`. A function parameter pack is the corresponding pack of function parameters, such as `Ts... args`.

</details>

<details><summary>How does recursive variadic processing work?</summary>

An overload accepts one leading argument and a remaining pack. It processes the leading argument, then calls itself with the remaining pack. A base case handles the empty pack.

</details>

<details><summary>What is the purpose of `sizeof...`?</summary>

It obtains the number of elements in a parameter pack at compile time. It is useful for compile-time branching, diagnostics, and formatting decisions.

</details>

<details><summary>How do you preserve move semantics through a variadic wrapper?</summary>

Use forwarding-reference parameters (`Ts&&...`) and expand `std::forward<Ts>(args)...` when passing the arguments onward.

</details>

## Related

- [Perfect Forwarding](04-Perfect-Forwarding.md)
- [Class Templates](06-Class-Templates.md)
