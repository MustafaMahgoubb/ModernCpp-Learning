---
tags: [cpp, cpp/basics]
aliases: [Namespaces, namespace, using namespace, using declaration, Unnamed namespace, Anonymous namespace, std]
course: "02 - Basic Language Facilities"
videos: "22. Namespace"
---

# Namespaces

> [!TIP]
> **TL;DR**: A namespace is a **named scope** for functions, classes and variables. It prevents **name clashes** (two `Calculate` functions can coexist in `Avg` and `Basic`) and groups related code (`Sort::Comparison::Less`). Access members with the qualified name `Avg::Calculate`, a using-declaration `using Avg::Calculate;`, or a using-directive `using namespace Avg;` (opens everything: convenient but can cause ambiguity; never put it in a header). An **unnamed namespace** makes names private to one `.cpp` file.

**Contents**
1. The problem: name clashes
2. Creating namespaces
3. Three ways to access members
4. Organizing code: nested namespaces
5. Unnamed namespaces
6. How it works for the linker

---

## Part 1: The problem: name clashes

In a large project two programmers write:

```cpp
float Calculate(float x, float y) { return (x + y) / 2; }   // average
float Calculate(float x, float y) { return x + y; }         // sum
// ❌ error: redefinition of 'float Calculate(float, float)'
```

Renaming isn't ideal: the name describes the behavior. Third-party libraries make this worse: two libraries might both define `Log` or `Timer`.

---

## Part 2: Creating namespaces

```cpp
namespace Avg {
    float Calculate(float x, float y) { return (x + y) / 2; }
}

namespace Basic {
    float Calculate(float x, float y) { return x + y; }
}
```

- A namespace can contain any declaration: functions, classes, structs, variables, other namespaces.
- Names inside aren't visible outside without qualification.
- A namespace can be **reopened** in other files to add more members; the standard library's `std` is spread across hundreds of headers this way.

---

## Part 3: Three ways to access members

```cpp
// 1. Fully qualified name: always clear, never ambiguous
Avg::Calculate(3, 4);

// 2. using-declaration: open ONE name
using Avg::Calculate;
Calculate(3, 4);

// 3. using-directive: open the WHOLE namespace
using namespace Avg;
Calculate(3, 4);
```

A `using` statement applies only to the **scope it's written in**: inside a function it affects only that function, not the functions it calls.

### Why opening whole namespaces is risky

```cpp
using namespace Avg;
using namespace Basic;
Calculate(3, 4);          // ❌ error: call of overloaded 'Calculate(int, int)' is ambiguous

Basic::Calculate(3, 4);   // ✅ qualify to say which one
```

`using namespace std;` makes hundreds of names visible (`count`, `distance`, `max`, `size`...), which can collide with your own names or change which overload is chosen.

> [!WARNING]
> **Never write `using namespace ...;` in a header file.** Every file that includes the header gets the namespace opened, without asking. In `.cpp` files and small programs it's acceptable; using-declarations (`using std::cout;`) are a good middle ground.

---

## Part 4: Organizing code: nested namespaces

Namespaces also show **structure**: functions working on one concept live together.

```cpp
namespace Sort {
    void QuickSort();
    void InsertionSort();
    void MergeSort();

    namespace Comparison {        // helpers used by the sort algorithms
        bool Less(int a, int b);
        bool Greater(int a, int b);
    }
}

Sort::QuickSort();
Sort::Comparison::Less(1, 2);

namespace Sort::Comparison {      // C++17 short form for nested namespaces
    bool Equal(int a, int b);
}

namespace cmp = Sort::Comparison; // namespace alias for long names
cmp::Less(1, 2);
```

---

## Part 5: Unnamed namespaces

```cpp
// Source.cpp
namespace {                        // no name
    void InternalHelper() { }      // visible ONLY in Source.cpp
}

void PublicFunction() {
    InternalHelper();              // used directly, no qualification
}
```

Names in an unnamed namespace have **internal linkage**: other `.cpp` files can't see or call them, and another file can have its own `InternalHelper` without a clash. It's the C++ replacement for C's `static` on file-level functions and variables.

---

## Part 6: How it works for the linker

The namespace becomes part of the [mangled name](10-Function-Overloading-and-Name-Mangling.md), so the two functions get different symbols (real GCC output):

```
 Avg::Calculate(float, float)    →  _ZN3Avg9CalculateEff
 Basic::Calculate(float, float)  →  _ZN5Basic9CalculateEff
                                      │ └─┬──┘└───┬────┘└┬┘
                                      │  Avg  Calculate  float, float
                                      └ N...E = nested name
```

Namespaces cost nothing at runtime: they only change names at compile and link time.

<details>
<summary><b>Real scenario</b></summary>

Embedded projects often mix a vendor SDK, an RTOS and your own code, each with names like `Init`, `Delay`, `Timer`. Wrapping your code in a project namespace (`namespace hypernova::can { class Bus; }`) keeps it from clashing with C APIs that live in the global namespace, and makes ownership of each module obvious.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| `using namespace` in a header | Qualify names in headers |
| Two opened namespaces with the same name → ambiguity | Qualify the call |
| `static` file-local helpers in C++ | Unnamed namespace (both work) |
| Very long qualified names | Namespace alias |

## Summary

- Namespaces are named scopes: they prevent clashes and show structure.
- Access: `NS::name`, `using NS::name;`, `using namespace NS;` (widest, riskiest).
- Nested namespaces group sub-concepts; C++17 allows `namespace A::B {}`.
- Unnamed namespaces make names private to a file.
- Zero runtime cost: part of the mangled name.

---

## Check yourself

<details>
<summary>1. A function calls <code>using namespace Avg;</code> then calls another function <code>Helper()</code>. Is <code>Avg</code> open inside <code>Helper</code>?</summary>

No. A using-directive affects only the scope where it's written.

</details>

<details>
<summary>2. Two <code>.cpp</code> files each define <code>void Log()</code> inside an unnamed namespace. Linker error?</summary>

No. Each has internal linkage, so they're two different functions.

</details>

<details>
<summary>3. Why is <code>using namespace std;</code> in a header bad?</summary>

It silently opens `std` in every file that includes the header, causing possible name collisions and ambiguous calls the includer never asked for.

</details>

## Interview questions

<details>
<summary>What is a namespace and why use it?</summary>

A declarative region that scopes names. It prevents collisions between libraries or modules and groups related code. It has no runtime cost; the namespace becomes part of the symbol's mangled name.

</details>

<details>
<summary>Difference between a using-declaration and a using-directive?</summary>

A using-declaration (`using std::cout;`) introduces one specific name into the current scope. A using-directive (`using namespace std;`) makes all names of the namespace visible for lookup in the current scope, which is broader and more prone to ambiguity.

</details>

<details>
<summary>What is an anonymous (unnamed) namespace used for?</summary>

To give names internal linkage, so they're only visible in that translation unit: the C++ way of making file-private helpers instead of `static`.

</details>

<details>
<summary>What is argument-dependent lookup (ADL)?</summary>

When calling an unqualified function, the compiler also searches the namespaces of the arguments' types. That's why `std::cout << x` finds `std::operator<<` without writing `std::`, and why `swap(a, b)` can find a custom `swap` in the type's namespace.

</details>

---

## Related
- [C++ Overview & Build Process](01-Cpp-Overview-and-Build-Process.md)
- [Function Overloading & Name Mangling](10-Function-Overloading-and-Name-Mangling.md)
- [Functions Basics](04-Functions-Basics.md)
