---
tags: [cpp, cpp/lambdas, cpp/callbacks]
aliases: [Function objects, Functors, Callbacks, Function pointers vs functors, operator()]
course: "13 - Lambda Expressions (C++11)"
videos: "1. Callbacks Revisited - Function Pointers; 2. Callbacks - Function Objects"
---

# Callbacks: Function Pointers vs. Function Objects

> [!TIP]
> **TL;DR**: Passing a comparison **callback** (predicate) lets a single `Sort()` algorithm sort ascending, descending, or custom types like C-strings. **Function pointers** work dynamically at runtime, but force an indirect call through an address (blocking inlining) and cannot carry per-instance state. **Function objects (functors)** — structs overloading `operator()` passed as a template parameter — give the compiler the exact callee type at compile time so the call **inlines to zero overhead**, and can hold arbitrary per-instance state as member variables.

| Dimension | Function pointer (`bool(*)(int, int)`) | Function object / functor (`struct Comp2`) |
|---|---|---|
| How invoked | Indirect call through function address | Direct call to `comp.operator()(a, b)` |
| Binding time | Dynamic (can be swapped at runtime) | Static (type known at compile time via template) |
| Compiler inlining | Hard / usually blocked (`call [reg]`) | Trivially inlined (often **zero** call overhead) |
| Per-instance state | No (global/static state only → shared, unsafe) | Yes (member variables — each object has its own state) |
| Typical implementation | Free / static function | `struct` overloading `operator()` |

**Contents**
1. The problem: hardcoded comparison inside `Sort()`
2. Stage 1 — Callbacks with function pointers (and their two limits)
3. Stage 2 — Callbacks with function objects (functors)
4. How the compiler optimizes functors vs. function pointers

---

## Part 1: The problem — hardcoded ordering inside `Sort()`

Start from the course's array-sorting template:

```cpp
#include <utility>

template<typename T, int size>
void Sort(T(&arr)[size]) {
    for (int i = 0; i < size - 1; ++i) {
        for (int j = 0; j < size - 1; ++j) {
            if (arr[j] > arr[j + 1]) {             // hardcoded ascending >
                T temp = std::move(arr[j]);        // move instead of copy for UDTs
                arr[j] = std::move(arr[j + 1]);
                arr[j + 1] = std::move(temp);
            }
        }
    }
}
```

Two immediate limitations:
1. **Only sorts ascending:** You cannot sort descending without duplicating `Sort()`.
2. **Broken for C-strings (`const char*[]`):** `arr[j] > arr[j + 1]` compares pointer addresses instead of calling `std::strcmp`. Explicitly specializing the entire `Sort` algorithm just to swap one comparison operator violates DRY.

---

## Part 2: Stage 1 — Callbacks with function pointers

### What it is
Extract the comparison into a **predicate** (a callable returning `bool`) passed as a function pointer parameter:

```cpp
using Comparator = bool(*)(int, int);

template<typename T, int size>
void Sort(T(&arr)[size], Comparator comp) {
    for (int i = 0; i < size - 1; ++i) {
        for (int j = 0; j < size - 1; ++j) {
            if (comp(arr[j], arr[j + 1])) {
                T temp = std::move(arr[j]);
                arr[j] = std::move(arr[j + 1]);
                arr[j + 1] = std::move(temp);
            }
        }
    }
}

bool Comp(int x, int y)  { return x > y; }   // ascending
bool Comp1(int x, int y) { return x < y; }   // descending
```

Calling `Sort(arr, Comp)` sorts ascending (`0 1 4 6 8`), and `Sort(arr, Comp1)` sorts descending (`8 6 4 1 0`).

### Why function pointers fall short
1. **Cannot easily be inlined:** Inside `Sort<int, 5>`, the parameter `comp` has type `bool(*)(int, int)` — **both** `Sort(arr, Comp)` and `Sort(arr, Comp1)` share the exact same instantiated machine code! Because `comp` could point to *any* function at runtime, the CPU executes an **indirect `call` instruction** on every single comparison inside the tight inner loop.
2. **Stateless:** Suppose you want to count how many comparisons `Sort` performed. A free function has no instance data — storing a counter in a global or `static` variable shares state across all callers and breaks concurrency / re-entrancy.

---

## Part 3: Stage 2 — Callbacks with function objects (functors)

### What it is
A **function object** (often called a **functor**) is an instance of a `struct` or `class` that overloads the function-call operator `operator()`.

```cpp
struct Comp2 {
    bool operator()(int x, int y) const {
        return x > y;
    }
};
```

Calling `comp(3, 5)` is syntactic sugar for `comp.operator()(3, 5)` — identical call syntax to a free function!

To accept **either** a function pointer **or** a function object (or a lambda), make the comparator type a template parameter:

```cpp
template<typename T, int size, typename Comparator>
void Sort(T(&arr)[size], Comparator comp) {
    for (int i = 0; i < size - 1; ++i) {
        for (int j = 0; j < size - 1; ++j) {
            if (comp(arr[j], arr[j + 1])) {
                T temp = std::move(arr[j]);
                arr[j] = std::move(arr[j + 1]);
                arr[j + 1] = std::move(temp);
            }
        }
    }
}

int main() {
    int arr[]{ 1, 6, 8, 4, 0 };
    Sort(arr, Comp1);   // Comparator deduced as bool(*)(int, int) — still works!
    Comp2 comp;
    Sort(arr, comp);    // Comparator deduced as Comp2 — can be inlined!
}
```

### Carrying per-instance state
Because a functor is a real object, it can store state as data members without any globals:

```cpp
struct CountingComp {
    int count{ 0 };
    bool operator()(int x, int y) {
        ++count;
        return x > y;
    }
};
```

*(Note: to observe `count` after `Sort` returns, pass `comp` by reference `Comparator&` or return it, since `Sort` above takes `Comparator` by value!)*

---

## Part 4: Under the hood — inlining functors vs. function pointers

Compare the machine code generated by the compiler for `if (comp(arr[j], arr[j + 1]))`:

```
  1) Sort(arr, Comp1)  ──► Comparator = bool(*)(int, int)
     ┌──────────────────────────────────────────────────────────┐
     │ mov  edx, arr[j+1]                                       │
     │ mov  ecx, arr[j]                                         │
     │ call qword ptr [comp]    ◄── INDIRECT CALL (unknown addr)│
     │ test al, al                                              │
     └──────────────────────────────────────────────────────────┘
     Same instantiation serves ALL bool(*)(int, int) pointers → no inlining!

  2) Sort(arr, Comp2{}) ──► Comparator = Comp2 (unique type!)
     ┌──────────────────────────────────────────────────────────┐
     │ mov  eax, arr[j]                                         │
     │ cmp  eax, arr[j+1]       ◄── INLINED DIRECTLY (0 calls!) │
     │ jle  skip_swap                                           │
     └──────────────────────────────────────────────────────────┘
     Compiler knows the exact function Comp2::operator() at compile time!
```

This is why `std::sort` in C++ is routinely **2x–3x faster** than C's `qsort`: `qsort` takes a function pointer (`int(*)(const void*, const void*)`) and makes an indirect call on every comparison, while `std::sort` takes a templated comparator (functor or lambda) and inlines the comparison straight into the loop!

> [!NOTE]
> The course's bubble sort uses `for (int j = 0; j < size - 1; ++j)` on every pass (which works, though `size - 1 - i` avoids re-checking already-sorted tail elements). Also note `std::swap(arr[j], arr[j + 1])` already performs the 3-step move swap cleanly.

<details><summary><b>Real scenario: DSP filter or sensor pipeline in an embedded controller</b></summary>

An embedded signal-processing library provides a templated `ApplyWindow(samples, callback)` routine running inside a 10 kHz control loop. Passing a C function pointer adds an indirect branch on every sample and prevents vectorization (SIMD/NEON). Passing a small stateful functor (e.g., carrying calibration offset and gain) lets the compiler inline the callback directly into the loop and auto-vectorize it.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Hardcoding `using Comparator = bool(*)(int, int);` in generic algorithms | Template the callable (`template<typename Comparator>`) so function pointers, functors, and lambdas all work |
| Mutating state inside a functor passed **by value** to an algorithm and reading the original object afterward | Remember pass-by-value copies the functor; pass by reference (`std::ref(comp)` or `Comparator&`) or return the functor (like `std::for_each` does) |
| Forgetting `const` on a stateless functor's `operator()` | Mark non-mutating `operator()` as `const` so `const` functor instances can be called |
| Assuming functors can be swapped at runtime inside the same `Sort` call | Functors bind statically at compile time; if you need runtime selection, use a function pointer, virtual interface, or `std::function` |

---

## Summary

- A **predicate** is a callable returning `bool` used to customize algorithms like `Sort`.
- **Function pointers** are dynamic (selectable at runtime) but stateless and generally cannot be inlined.
- **Function objects (functors)** overload `operator()`, can hold per-instance state, and are **inlined by the compiler** when passed as a template parameter.
- In C++11+, **lambda expressions** are syntactic sugar that ask the compiler to write these functors for you inline.

---

## Check yourself

<details><summary>1. Why can the compiler inline <code>Comp2::operator()</code> inside <code>Sort(arr, Comp2{})</code>, but usually cannot inline <code>Comp1</code> inside <code>Sort(arr, Comp1)</code>?</summary>

With `Comp2`, the template instantiates `Sort<int, 5, Comp2>`, so the callee is statically fixed as `Comp2::operator()`. With `Comp1`, the template instantiates `Sort<int, 5, bool(*)(int, int)>`, which can be called with *any* `bool(*)(int, int)` pointer at runtime — forcing an indirect call through the pointer address.

</details>

<details><summary>2. What does the compiler rewrite <code>comp(3, 5)</code> into when <code>comp</code> is an instance of <code>struct Comp2</code>?</summary>

`comp.operator()(3, 5)`.

</details>

<details><summary>3. If you want to choose between ascending and descending sorting based on a runtime user click without writing two separate <code>Sort</code> calls, which callback mechanism supports runtime switching directly?</summary>

A function pointer (or `std::function`), because its target is determined dynamically at runtime. (Though in performance-critical loops, branching once outside `Sort` — `if (asc) Sort(arr, Asc{}); else Sort(arr, Desc{});` — still gives you full inlining!)

</details>

---

## Interview questions

<details><summary>Why is C++'s <code>std::sort</code> typically much faster than C's <code>qsort</code>?</summary>

`qsort` accepts a function pointer `int(*)(const void*, const void*)`, forcing an indirect function call (and `void*` dereferencing) on every single element comparison. `std::sort` is a template parameterized on the comparator type (functor or lambda), so the compiler knows the exact comparison function at compile time and inlines it directly into the sorting loop.

</details>

<details><summary>What is a function object (functor), and what are its two main advantages over a function pointer?</summary>

A functor is an object of a class or struct that overloads `operator()`. Its two key advantages over a function pointer are: (1) **inlining/performance** — when passed as a template argument, the compiler resolves and inlines `operator()` statically; and (2) **state** — each functor instance can store its own member variables without using shared global/static state.

</details>

<details><summary>What is a predicate in C++ / STL terminology?</summary>

A callable (function, function pointer, functor, or lambda) that returns a `bool` (or a value contextually convertible to `bool`). Unary predicates take one argument (e.g., for `std::find_if`); binary predicates take two arguments (e.g., comparators for `std::sort`).

</details>

<details><summary>Why are function objects usually written as <code>struct</code> instead of <code>class</code>?</summary>

Purely for convenience: `struct` defaults to `public` member access, so `operator()` (and any simple config fields) are public without needing to write `public:`.

</details>

---

## Related
- [Lambda Syntax & Closure Internals](02-Lambda-Syntax-and-Closure-Internals.md)
- [Function Pointers](../02-Basic-Language-Facilities/12-Function-Pointers.md)
- [Inline Functions vs Macros](../02-Basic-Language-Facilities/11-Inline-Functions-vs-Macros.md)
- [Operator Overloading Basics](../06-Operator-Overloading/01-Operator-Overloading-Basics.md)
- [Function Templates & Instantiation](../12-Templates/01-Function-Templates-and-Instantiation.md)
