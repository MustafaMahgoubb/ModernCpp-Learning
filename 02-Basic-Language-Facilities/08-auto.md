---
tags: [cpp, cpp/basics, cpp/cpp11]
aliases: [auto, Automatic type inference, Type deduction, auto keyword]
course: "02 - Basic Language Facilities"
videos: "15. Automatic Type Inference (C++11)"
---

# `auto` (C++11)

> [!TIP]
> **TL;DR**: `auto x = expr;` lets the compiler **deduce the type from the initializer**, so an initializer is required. Deduction happens at compile time; `x` is as statically typed as if you'd written the type. By value, `auto` **drops top-level `const` and references**; write `const auto`, `auto&`, `const auto&` to keep them. With `= {...}` it deduces `std::initializer_list`. It's most useful for long or unknowable types: iterators, lambdas, template code.

**Contents**
1. From storage class to type inference
2. How the type is deduced
3. `auto` with `const`, references and pointers
4. `auto` with braces
5. When to use it

---

## Part 1: From storage class to type inference

Before C++11, `auto` meant "automatic storage" (a normal local variable). It came from the B language via C and was almost never written, since local variables are automatic anyway. C++11 reused the keyword with a new meaning: **"compiler, figure out the type."**

```cpp
auto i = 10;           // int
auto d = 3.5;          // double
auto f = 3.5f;         // float
auto s = "hello";      // const char*
auto x;                // ❌ error: declaration of 'auto x' has no initializer
```

`auto` doesn't make C++ dynamically typed: `i` is an `int` forever, decided at compile time. In an IDE, hover the variable to see the deduced type.

---

## Part 2: How the type is deduced

The type is the type of the **initializer expression**:

```cpp
int Sum(int a, int b);

auto i = 10, j = 5;
auto sum = i + 4.3f;       // float: int + float → float
auto result = Sum(i, j);   // int: the function's return type
char c = 'a'; short s = 1;
auto cs = c + s;           // int (!): small integer types are promoted to int in arithmetic
```

> [!NOTE]
> The course says the type of a mixed expression is "the largest type in the expression". The real rule is the **usual arithmetic conversions**: integer types smaller than `int` are first promoted to `int`, then the operands are converted to a common type (`int + float → float`, `int + double → double`, `int + long → long`). That's why `char + short` gives `int`.

---

## Part 3: `auto` with `const`, references and pointers

All results below verified with `static_assert(std::is_same_v<...>)`:

```cpp
const int x = 10;

auto var = x;            // int              ← const DROPPED (it's a new copy)
const auto var2 = x;     // const int        ← add it back explicitly
auto& var1 = x;          // const int&       ← reference: const KEPT
auto ptr = &x;           // const int*       ← pointer to const: const KEPT
auto* ptr2 = &x;         // const int*       ← same; * is optional

int* const cp = nullptr;
auto cp2 = cp;           // int*             ← the pointer's own const is dropped
```

The rule behind it:
- **Top-level `const`** (on the variable itself: `const int x`, `int* const cp`) is dropped when copying, because the copy is a new, independent object.
- **Low-level `const`** (on what a pointer/reference refers to) is kept, because dropping it would let you modify a constant through the new variable.

| You want | Write |
|---|---|
| a copy | `auto` |
| a read-only copy | `const auto` |
| to modify the original | `auto&` |
| to read without copying | `const auto&` |

> [!TIP]
> The course suggests avoiding `auto` for references and pointers because it can confuse. A more common modern guideline: use `auto` freely, but **always write the `&` / `*` / `const` you mean** (`const auto&`, `auto*`), so the reader sees them.

---

## Part 4: `auto` with braces

```cpp
auto list = {1, 2, 3};     // std::initializer_list<int>   (needs #include <initializer_list>)
auto one  = {1};           // std::initializer_list<int>   (!)
auto a{1};                 // int  (C++17 rule)
auto b{1, 2};              // ❌ error: direct-list-initialization of 'auto' requires exactly one element
```

- With **`=`** and braces → always `std::initializer_list`.
- **Without `=`** → exactly one element, deduces that element's type.

> [!NOTE]
> Before C++17, `auto a{1};` also deduced `std::initializer_list<int>`. C++17 changed it to `int`.

---

## Part 5: When to use it

In the course's examples (`auto i = 10;`) there's no real gain. `auto` shines when the type is **long, redundant or impossible to write**:

```cpp
std::map<std::string, std::vector<int>> table;

std::map<std::string, std::vector<int>>::iterator it = table.begin();   // before
auto it = table.begin();                                                // after

auto sp = std::make_unique<Sensor>(1);    // type already visible on the right
auto add = [](int a, int b) { return a + b; };   // a lambda's type has no name: auto is required

for (const auto& [name, values] : table) { }      // C++17 structured bindings need auto
```

It also prevents silent conversions:

```cpp
std::vector<int> v;
int n = v.size();        // size_t → int: possible narrowing on huge vectors
auto n = v.size();       // exactly std::size_t
```

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| `auto x = constVar;` expecting `const` | `const auto x` |
| `for (auto x : bigVector)` copies every element | `const auto&` |
| `auto x = {5};` expecting `int` | `auto x = 5;` or `auto x{5};` |
| `auto` hiding a type the reader needs to know | Spell the type out when it adds clarity |

## Summary

- `auto` deduces the type from the initializer at compile time; an initializer is required.
- By value it drops top-level `const`/references; add `const`, `&`, `*` explicitly.
- `= {..}` → `initializer_list`; `{x}` → `x`'s type (C++17).
- Best for iterators, lambdas, templates, `make_*` results.

---

## Check yourself

<details>
<summary>1. <code>const double d = 1.0; auto a = d; auto& b = d;</code> Types of <code>a</code> and <code>b</code>?</summary>

`a` is `double`, `b` is `const double&`.

</details>

<details>
<summary>2. Type of <code>auto x = 'a' + 1;</code>?</summary>

`int` (`char` is promoted to `int`).

</details>

<details>
<summary>3. Why is <code>auto</code> required for storing a lambda in a variable?</summary>

Each lambda has a unique, unnamed compiler-generated type that can't be written in source code (alternatively, `std::function` can hold it, with some overhead).

</details>

## Interview questions

<details>
<summary>How does <code>auto</code> deduce types?</summary>

Using the same rules as template argument deduction: `auto x = expr;` deduces like `template<class T> void f(T)` called with `expr`, so references and top-level cv-qualifiers are dropped. `auto&` and `const auto&` deduce like `f(T&)`/`f(const T&)`, keeping const. The special case is braced initialization, which produces `std::initializer_list`.

</details>

<details>
<summary>Is a variable declared with <code>auto</code> dynamically typed?</summary>

No. The type is fixed at compile time; the generated code is identical to spelling the type out.

</details>

<details>
<summary>What's the difference between <code>auto</code> and <code>decltype</code>?</summary>

`auto` deduces from an initializer using template rules (dropping references and top-level const). `decltype(expr)` gives the exact declared type of an expression, including references and const, without evaluating it. `decltype(auto)` (C++14) deduces with `decltype` rules.

</details>

<details>
<summary>What are the pros and cons of using <code>auto</code> everywhere?</summary>

Pros: less redundancy, forces initialization, avoids accidental conversions, required for lambdas, easier refactoring. Cons: the type may be less visible to readers, and deduction surprises (dropped const/references, `initializer_list`, proxy types like `vector<bool>::reference`).

</details>

---

## Related
- [Uniform Initialization](03-Uniform-Initialization.md)
- [The const Qualifier](07-const-Qualifier.md)
- [Range-based for loop](09-Range-Based-For-Loop.md)
