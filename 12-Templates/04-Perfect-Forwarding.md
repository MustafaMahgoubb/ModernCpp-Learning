---
tags: [cpp, cpp/templates, cpp/templates/perfect-forwarding]
aliases: [forwarding reference, universal reference, reference collapsing]
course: "12 - Templates"
videos: "5. Perfect Forwarding - Part I (C++11); 6. Perfect Forwarding - Part II (C++11)"
---
# Perfect Forwarding
> [!TIP]
> **TL;DR**: A forwarding-reference parameter deduces whether the caller supplied an lvalue or rvalue. The parameter itself is a named variable and therefore an lvalue expression, even when its declared type is an rvalue reference. `std::forward<T>` restores the caller's original value category when passing it onward.

**Contents**
1. The problem — constructor overload explosion
2. Forwarding references and deduction
3. Reference collapsing
4. `std::forward` and the call trace

## Part 1: The problem — preserving caller intent

The course's `Employee` owns a `std::string` name and an `Integer` ID. Separate constructors for lvalue/lvalue, lvalue/rvalue, rvalue/lvalue, and rvalue/rvalue combinations quickly become repetitive. A templated constructor can accept all combinations, but it must preserve each argument's value category so that member initialization chooses copy or move construction correctly.

## Part 2: Forwarding-reference deduction

```cpp
template <typename T>
void relay(T&& value);
```

When `T` is deduced and the parameter is exactly `T&&`, it is a forwarding reference (the older course term is “universal reference”). If an lvalue is passed, deduction makes `T` an lvalue-reference type. If an rvalue is passed, `T` is deduced as a non-reference type.

```cpp
int x = 10;
relay(x);  // T = int&, parameter collapses to int&
relay(10); // T = int,  parameter is int&&
```

This special deduction behavior does not apply to every `T&&`. For example, `std::vector<T>::iterator&&` is not a forwarding reference because the parameter is not a cv-unqualified deduced template parameter in the required form. A forwarding reference also does not arise when the type is not being deduced in the relevant way.

## Part 3: Reference collapsing

When references are combined through substitution, C++ collapses them according to this rule:

| Form | Result |
|---|---|
| `&` with `&` | `&` |
| `&` with `&&` | `&` |
| `&&` with `&` | `&` |
| `&&` with `&&` | `&&` |

The practical shortcut: if either reference is an lvalue reference, the result is an lvalue reference; only `&&` combined with `&&` remains `&&`.

## Part 4: Why `std::forward` is needed

A named variable is an lvalue expression. Therefore, inside `relay`, the expression `value` is an lvalue regardless of whether its declared type is `T&` or `T&&`.

```cpp
#include <utility>

template <typename T>
void relay(T&& value) {
    consume(std::forward<T>(value));
}
```

`std::forward<T>(value)` conditionally casts back to the value category represented by the deduced `T`. It preserves lvalues as lvalues and rvalues as rvalues. `std::move`, by contrast, unconditionally casts to an rvalue; it does not preserve the caller's category.

### Employee constructor example

```cpp
class Employee {
    std::string name_;
    Integer id_;
public:
    template <typename T1, typename T2>
    Employee(T1&& name, T2&& id)
      : name_(std::forward<T1>(name)),
        id_(std::forward<T2>(id)) {}
};
```

The two arguments are deduced independently. If `name` is a temporary string and `id` is an lvalue `Integer`, the string is forwarded as an rvalue (enabling a move) while the ID is forwarded as an lvalue (requiring a copy if the target constructor takes a copyable lvalue).

| Caller argument | Deduced `T` | Parameter after collapse | Forwarded expression |
|---|---|---|---|
| lvalue `Integer x` | `Integer&` | `Integer&` | lvalue |
| temporary `Integer{}` | `Integer` | `Integer&&` | rvalue |

## Pitfalls

| Pitfall | Fix |
|---|---|
| Forwarding a named `T&&` directly | Use `std::forward<T>(value)` |
| Using `std::move` when category should be preserved | Use `std::forward`; reserve `std::move` for intentional move treatment |
| Calling every `T&&` a forwarding reference | Check that `T` is deduced and the parameter has the required form |
| Forgetting to forward every argument | Forward each independently with its own deduced type |

## Summary

- Forwarding references preserve whether the original argument was an lvalue or rvalue through deduction.
- Named parameters are lvalue expressions.
- Reference collapsing determines the final parameter reference type.
- `std::forward<T>` restores the original value category; `std::move` does not.

## Check yourself

<details><summary>Why is a named `T&&` parameter an lvalue expression?</summary>

Every named variable is an lvalue expression. The declared type and the expression's value category are separate concepts.

</details>

<details><summary>What happens when an lvalue is passed to `T&&`?</summary>

For a deduced forwarding reference, `T` is deduced as an lvalue-reference type, and reference collapsing makes the parameter an lvalue reference.

</details>

<details><summary>Why not use `std::move` in a forwarding function?</summary>

`std::move` always casts to an rvalue. It would turn caller lvalues into rvalues and could cause unintended moves. `std::forward<T>` preserves the original category.

</details>

## Interview questions

<details><summary>Define perfect forwarding.</summary>

Perfect forwarding is the technique of accepting arguments through forwarding references and forwarding them onward with `std::forward`, preserving their original value categories and cv-qualification as represented by deduction.

</details>

<details><summary>Explain reference collapsing.</summary>

When reference types are combined during template substitution, any combination containing an lvalue reference collapses to an lvalue reference. Only rvalue-reference plus rvalue-reference remains an rvalue reference.

</details>

<details><summary>What is the difference between `std::move` and `std::forward`?</summary>

`std::move` unconditionally produces an rvalue expression. `std::forward<T>` conditionally produces an lvalue or rvalue based on the deduced template argument `T`.

</details>

<details><summary>Where is perfect forwarding useful in embedded or driver code?</summary>

It is useful in generic factories, wrapper APIs, callback registration, and container/emplacement helpers where an argument should reach the final constructor without adding copies or changing whether it is treated as an lvalue or rvalue.

</details>

## Related

- [Variadic Templates](05-Variadic-Templates.md)
- [Class Templates](06-Class-Templates.md)
- [Type Traits & static_assert](10-Type-Traits-and-static-assert.md)
