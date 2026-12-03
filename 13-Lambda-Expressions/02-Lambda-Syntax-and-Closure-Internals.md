---
tags: [cpp, cpp/lambdas, cpp/cpp11, cpp/cpp14]
aliases: [Lambda expression, Closure type, Generic lambda, Trailing return type]
course: "13 - Lambda Expressions (C++11)"
videos: "3. Lambda Expressions; 4. Lambda Expressions - Internals"
---

# Lambda Syntax & Closure Internals

> [!TIP]
> **TL;DR**: A **lambda expression** is syntactic sugar for an **anonymous function object** (closure): the compiler synthesizes a unique, unnamed class with a `const` `operator()` containing the lambda body. Store a lambda in an `auto` variable (its compiler-generated type is unnameable), omit the return type when all `return` statements have the same type (or add `-> ReturnType` when they differ), and use `auto` parameters (C++14) for **generic lambdas** whose `operator()` is a member function template.

| Part | Syntax | Optional? | Purpose |
|---|---|---|---|
| Lambda introducer / capture | `[capture]` | **Required** | Starts the lambda; lists captured local variables |
| Parameters | `(params)` | Optional (if empty and no `mutable`/`noexcept`/`->`) | Arguments passed to `operator()` |
| Specifiers | `mutable` / `noexcept` | Optional | Removes `const` from `operator()` / marks non-throwing |
| Trailing return type | `-> ReturnType` | Optional | Required if multiple `return`s deduce different types |
| Body | `{ statements }` | **Required** | Body of synthesized `operator()` |

**Contents**
1. The problem: boilerplate structs for one-off callbacks
2. Full lambda syntax, invocation, and `auto`
3. Return type deduction and trailing return types
4. Under the hood: the compiler-generated closure class & C++14 generic lambdas

---

## Part 1: The problem — functor boilerplate pollutes your code

Writing a separate `struct Comp2 { bool operator()(int x, int y) const { return x > y; } };` every time you call `Sort()` or an STL algorithm has two downsides:
1. It scatters a 1-line comparison far away from the call site (forcing readers to scroll up and down).
2. It pollutes the surrounding namespace with single-use helper names.

C++11 **lambda expressions** let the compiler synthesize that functor class right at the call site.

---

## Part 2: Lambda syntax, invocation, and `auto`

### Full syntax

```
  [ capture ] ( parameters ) mutable noexcept -> ReturnType { body }
  ▲           ▲              ▲       ▲        ▲             ▲
  introducer  optional       opt.    opt.     optional      required
```

### Example: immediate invocation vs. naming with `auto`

```cpp
#include <iostream>
#include <typeinfo>

int main() {
    // 1. Define and immediately invoke (IIFE):
    []() {
        std::cout << "Welcome to Lambda expressions\n";
    }();

    // 2. Give the anonymous closure a name using `auto`:
    auto fn = []() {
        std::cout << "Welcome to Lambda expressions\n";
    };
    fn();                                        // invokes fn.operator()()
    std::cout << typeid(fn).name() << '\n';
}
```

Verified output (MSVC 64-bit, `/std:c++17`):
```text
Welcome to Lambda expressions
Welcome to Lambda expressions
class <lambda_ad0384d4add8b2227347a5fb451eb11d>
```

Notice `typeid(fn).name()` prints **`class <lambda_...>`**! Every lambda expression in your source file creates its own **distinct, unique, unnamed closure class** — even two lexically identical lambdas `[](){}` and `[](){}` have **different** types! That is why you must use `auto` (or a template parameter) to hold a lambda directly.

---

## Part 3: Return type deduction and trailing return types

### Deduction rules
- No `return` statement (or `return;`) → deduced as `void`.
- One `return` statement, or multiple `return` statements **all producing the exact same type** → return type deduced automatically.
- Multiple `return` statements producing **different types** (e.g., `double` and `int`) → **compile error**! You must specify a trailing return type `-> double`:

```cpp
// ❌ COMPILE ERROR: deduced return types conflict (double vs int)
// auto sum = [](int x, int y) {
//     if (true) return 5.5;
//     return x + y;
// };

// ✅ Explicit trailing return type resolves the conflict
auto sum = [](int x, int y) -> double {
    if (x == 0) return 5.5;
    return x + y;                        // int converts to double
};
```

---

## Part 4: Under the hood — the synthesized closure class

When you write:
```cpp
auto sum = [](int x, int y) noexcept {
    return x + y;
};
```

The compiler synthesizes an unnamed `struct` equivalent to:

```cpp
struct __Lambda_sum {
    // 1. const by default!
    int operator()(int x, int y) const noexcept {
        return x + y;
    }

    // 2. ONLY for captureless [] lambdas: conversion to function pointer!
    using FnPtr = int(*)(int, int) noexcept;
    operator FnPtr() const noexcept {
        return &__invoke;
    }
private:
    static int __invoke(int x, int y) noexcept {
        return __Lambda_sum{}(x, y);
    }
};
```

### In memory (verified MSVC 64-bit, `/std:c++17`)
A captureless lambda has **no data members**, so like any empty class in C++, **`sizeof(fn) == 1`** byte!

```
  Captureless lambda `auto fn = []() {};`
  ┌──────────┐
  │ 1 byte   │  sizeof(fn) == 1  (empty class: zero captured members!)
  └──────────┘
  Code lives in .text (just a normal member function — fully inlineable!)
```

### C++14 Generic (Polymorphic) Lambdas

Putting `auto` in the parameter list (introduced in **C++14**) creates a **generic lambda** that works on any type supporting the body's operations:

```cpp
auto sum = [](auto x, auto y) noexcept(false) {
    return x + y;
};

std::cout << sum(5, 2)     << '\n';   // 7    (int, int)
std::cout << sum(5.5f, 2.2f) << '\n'; // 7.7  (float, float)
std::cout << sum(5, 2.2)   << '\n';   // 7.2  (int, double!) ✅
```

> [!NOTE]
> **Course clarification (how generic lambdas actually expand):** In Video 4, the instructor illustrates a generic lambda as a **class template** `template<typename T> struct Unnamed { T operator()(T x, T y) const; };`. In actual C++14, a generic lambda is a **non-template closure class** whose **`operator()` is a member function template** with an **independent template parameter for each `auto` parameter**:
> ```cpp
> struct __Lambda_sum {
>     template<typename T1, typename T2>
>     auto operator()(T1 x, T2 y) const {
>         return x + y;
>     }
> };
> ```
> That is why you can call the **same** `sum` object with `(int, int)`, `(float, float)`, AND mixed types `(int, double)` (`sum(5, 2.2)` → `7.2`, verified on MSVC 64-bit) without instantiating a new object for each type!

<details><summary><b>Real scenario: generic comparator / formatter for telemetry fields</b></summary>

A diagnostic logger writes a one-line generic lambda `auto clamp = [](auto val, auto lo, auto hi) { return val < lo ? lo : (val > hi ? hi : val); };` and reuses that single closure object for `int16_t` ADC counts, `float` temperatures, and `uint32_t` RPM counters — each call instantiates and inlines the exact typed `operator()` with zero runtime dispatch.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Returning different types from two branches without a trailing return type | Add `-> TargetType` (e.g., `-> double`) explicitly |
| Trying to assign a second lambda to the same `auto` variable (`auto f = [](){}; f = [](){};`) | Every lambda has a **unique** type — use `std::function` (or function pointer if captureless) if you need to reassign different lambdas |
| Writing `noexcept` without empty `()` (e.g., `[] noexcept {}` in C++11/17) | Include empty `()` before specifiers (`[]() noexcept {}`) in C++11–C++20 (optional `()` before `noexcept`/`mutable` was only relaxed in C++23) |
| Assuming `[](auto x, auto y)` forces `x` and `y` to have the *same* type | Each `auto` deduces independently (`T1`, `T2`); in C++20 use template lambdas `[]<typename T>(T x, T y)` when both must share one type `T` |

---

## Summary

- A lambda expression defines a **unique, unnamed closure class** with a **`const` `operator()`** by default.
- Captureless lambdas occupy `sizeof == 1` byte, inline just like functors, and also synthesize a conversion operator to a function pointer.
- Trailing return type (`-> Type`) is optional unless multiple `return` statements deduce different types.
- C++14 **generic lambdas** (`[](auto x, auto y)`) generate a non-template class with a **templated `operator()`** (one template parameter per `auto`).

---

## Check yourself

<details><summary>1. Do <code>auto a = [](){ return 1; };</code> and <code>auto b = [](){ return 1; };</code> have the same type? Can you write <code>a = b;</code>?</summary>

**No!** Every lambda expression generates its own unique closure type, so `decltype(a)` and `decltype(b)` are completely distinct types and `a = b;` will not compile.

</details>

<details><summary>2. Why does <code>auto f = [](bool b) { if (b) return 1; return 2.5; };</code> fail to compile?</summary>

The first `return` deduces `int` while the second deduces `double`. Lambda return type deduction requires all `return` statements to deduce the **exact same type** unless you specify a trailing return type (`-> double`).

</details>

<details><summary>3. Is a captureless lambda's <code>operator()</code> <code>const</code> or non-<code>const</code> by default?</summary>

**`const`** by default (`operator()(...) const`).

</details>

---

## Interview questions

<details><summary>What does the compiler generate when you write a lambda expression?</summary>

It generates an unnamed closure class (a functor) containing: (1) private data members for each captured variable, (2) a constructor initializing those members from the enclosing scope, (3) a `public` `operator()` (marked `const` unless `mutable` is specified) containing the lambda body, and (4) if the capture list is empty, a conversion operator to a matching function pointer.

</details>

<details><summary>How is a C++14 generic lambda implemented internally?</summary>

The closure class itself is **not** a class template; instead, its `operator()` is a **member function template**, with a separate template type parameter for every `auto` parameter (`template<typename T1, typename T2> auto operator()(T1 x, T2 y) const`).

</details>

<details><summary>Can two identical lambdas be stored in the same <code>std::vector</code>?</summary>

Not directly by closure type (each lambda has a unique type). You must store them as function pointers (if captureless and identical signature) or wrap them in `std::function<Sig>` (which type-erases any callable with that signature, at the cost of indirect call / possible heap allocation).

</details>

<details><summary>Why must you use <code>auto</code> (or a template parameter) instead of spelling out a lambda's type directly?</summary>

The C++ standard specifies that every lambda's closure type is **unique and unnamed** — no syntax exists in C++ to write its type name directly (other than deducing it via `auto`, template argument deduction, or `decltype`).

</details>

---

## Related
- [Callbacks: Function Pointers vs. Function Objects](01-Callbacks-Function-Pointers-vs-Function-Objects.md)
- [Capture By Value & mutable](03-Capture-By-Value-and-mutable.md)
- [Capturing this, Nested Lambdas & Function Pointer Decay](05-Capturing-this-Nested-Lambdas-and-Function-Pointer-Decay.md)
- [auto Type Inference](../02-Basic-Language-Facilities/08-auto.md)
- [noexcept Specifier & Operator](../10-Exception-Handling/05-noexcept-Specifier-and-Operator.md)
