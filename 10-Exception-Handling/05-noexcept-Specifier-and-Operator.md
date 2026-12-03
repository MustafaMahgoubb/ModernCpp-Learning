---
tags: [cpp, cpp/exceptions, cpp/cpp11]
aliases: [noexcept, noexcept specifier, noexcept operator, move_if_noexcept]
course: "10 - Exception Handling"
videos: "6. Exception Handling - Part VI - (noexcept keyword in C++11)"
---

# `noexcept` Specifier & Operator

> [!TIP]
> **TL;DR**: `noexcept` (C++11) plays two roles: as a **specifier** on a function signature (`void f() noexcept`), it promises the function will never emit an exception (letting the compiler optimize and letting containers like `std::vector` move instead of copy); as a **compile-time operator** (`noexcept(expr)`), it returns `true` or `false` without evaluating `expr`. If a `noexcept` function ever throws, `std::terminate()` fires immediately. Always mark **move constructors, move assignment operators, and `swap`** as `noexcept` when they cannot throw; leave everything else exception-neutral.

| Syntax | Role | Meaning |
|---|---|---|
| `void f() noexcept` | Specifier | Same as `noexcept(true)` — promises not to throw |
| `void f() noexcept(false)` | Specifier | May throw (same as omitting `noexcept` on normal functions) |
| `void f() noexcept(cond)` | Conditional specifier | Non-throwing iff compile-time boolean `cond` is `true` |
| `noexcept(expr)` | Compile-time operator | Returns `bool` (`true` if `expr` is declared not to throw; `expr` is **not** evaluated) |

**Contents**
1. The problem: why compilers and containers care whether a function throws
2. The `noexcept` specifier and what happens on violation
3. The `noexcept(expr)` operator and conditional `noexcept`
4. Where to use `noexcept` (destructors, move operations, `std::vector`)

---

## Part 1: The problem — why knowing "cannot throw" matters

Without a compile-time guarantee that a function cannot throw:
1. **Compiler optimization:** The compiler must keep stack-unwinding metadata and preserve register/stack state across calls in case an exception unwinds through the function.
2. **Container reallocation (`std::vector`):** When `std::vector<T>` grows its buffer, it wants to preserve the **strong exception guarantee** (if moving element #3 throws halfway through, the old buffer would already be half-gutted and unrecoverable!). Unless `T`'s move constructor is marked `noexcept`, `std::vector` **falls back to copying every element** instead of moving them.

---

## Part 2: The `noexcept` specifier

### What it is
Applied to both the **declaration and definition** of a function, `noexcept` (equivalent to `noexcept(true)`) declares that no exception will leave the function. Normal functions without `noexcept` are implicitly `noexcept(false)` (exception-neutral: they *may* throw).

### Example (course `Sum` / `Test`)

```cpp
#include <iostream>

void Test(int x) noexcept(false) {    // may throw (same as omitting noexcept)
    std::cout << x << '\n';
    throw x;
}

int Sum(int x, int y) noexcept {      // promises NOT to throw
    Test(x);                          // calls a throwing function!
    return x + y;
}
```

### What happens if a `noexcept` function throws?

```
  try { Sum(3, 5); }
    └── Sum() [marked noexcept]
          └── Test(3) throws 3
                │
                ▼ exception hits Sum()'s noexcept boundary!
          std::terminate() ──► abort()  (main's catch NEVER runs!)
```

- **Compilers do NOT reject this at compile time!** A `noexcept` function is legally allowed to call throwing functions (for example, if it catches all exceptions internally, or calls a function whose input preconditions prevent throwing). Some compilers emit a warning if a `throw` appears *directly* inside a `noexcept` body, but usually cannot warn across separate function calls.
- When an exception violates `noexcept`, `std::terminate()` is called immediately — and the standard leaves it **implementation-defined / unspecified** whether the stack is unwound first!

---

## Part 3: The `noexcept(expr)` operator and conditional `noexcept`

### What it is
`noexcept(expr)` is a **compile-time operator** returning `bool`. Like `sizeof` and `decltype`, it **does not evaluate `expr`** at runtime — it only inspects the `noexcept` specifications of the operations inside `expr`.

### Example: propagating `noexcept` conditionally

```cpp
#include <iostream>

void Test(int x) noexcept(false) {
    std::cout << x << '\n';
}

// Outer noexcept(...) = specifier; inner noexcept(Test(x)) = compile-time operator!
int Sum(int x, int y) noexcept(noexcept(Test(x))) {
    Test(x);
    return x + y;
}

int main() {
    std::cout << std::boolalpha;
    std::cout << "Test noexcept? " << noexcept(Test(3)) << '\n'; // false (Test NOT called!)
    std::cout << "Sum  noexcept? " << noexcept(Sum(3, 5)) << '\n'; // false (Sum NOT called!)
}
```

Look closely at `noexcept(noexcept(Test(x)))`:
- The **inner** `noexcept(Test(x))` is the **operator**: it evaluates at compile time to `true` or `false` based solely on `Test`'s declaration.
- The **outer** `noexcept(...)` is the **specifier**: it sets `Sum`'s exception specification to match `Test`'s.

This idiom is heavily used in generic templates (e.g., forwarding wrappers and container operations) where whether `f<T>` can throw depends on whether `T`'s operations can throw.

> [!WARNING]
> `noexcept(expr)` only checks the **declared** specification — it does **not** analyze the function body! If a function does `return a + b;` (cannot possibly throw) but was NOT declared `noexcept`, `noexcept(add(1, 2))` still returns **`false`**.

---

## Part 4: Where to use `noexcept` (and where NOT to)

### 1. Destructors — implicitly `noexcept(true)` in C++11
Since C++11, every destructor (and `operator delete` / `operator delete[]`) is **implicitly `noexcept(true)`** unless a base or member destructor is explicitly `noexcept(false)`:

```cpp
class A {
public:
    ~A() { /* implicitly noexcept(true) */ }
};

A a;
std::cout << std::boolalpha << noexcept(a.~A()) << '\n'; // prints: true
```

### 2. Move constructors & move assignment — critical for `std::vector`

When `std::vector<T>` reallocates to a larger buffer, it uses `std::move_if_noexcept`:

```
  std::vector<T> needs to grow (old buffer → new buffer)
  ┌──────────────────────────────────────────────────────────┐
  │ Is T's move constructor marked `noexcept`?               │
  │   ├── YES ──► MOVE every element (fast, O(1) ptr steal)  │
  │   └── NO  ──► COPY every element (slow, preserves strong │
  │               guarantee if an element throws mid-copy!)  │
  └──────────────────────────────────────────────────────────┘
```

Verified output (MSVC 64-bit, `/std:c++17`) pushing 2 elements into `std::vector`:

```cpp
struct MoveNoNoexcept {
    MoveNoNoexcept() = default;
    MoveNoNoexcept(const MoveNoNoexcept&) { std::cout << "  Copy\n"; }
    MoveNoNoexcept(MoveNoNoexcept&&)      { std::cout << "  Move\n"; } // missing noexcept!
};

struct MoveWithNoexcept {
    MoveWithNoexcept() = default;
    MoveWithNoexcept(const MoveWithNoexcept&)     { std::cout << "  Copy\n"; }
    MoveWithNoexcept(MoveWithNoexcept&&) noexcept { std::cout << "  Move\n"; } // ✅ noexcept
};
```

When pushing a 2nd temporary triggers reallocation:
- `MoveNoNoexcept`: prints `Move` (new element) + **`Copy`** (existing element copied during reallocation ❌)
- `MoveWithNoexcept`: prints `Move` (new element) + **`Move`** (existing element moved during reallocation ✅)

### 3. When NOT to use `noexcept` (exception-neutral functions)
Do **not** mark a function `noexcept` if it calls library functions (`std::cout`, `std::string` allocation, `std::vector::push_back`) or user callbacks that might throw. Keep such functions **exception-neutral** (no `noexcept` specifier) so errors can propagate cleanly instead of crashing via `std::terminate()`.

> [!NOTE]
> **Modern C++ evolution (C++17):**
> 1. In C++17, `noexcept` became **part of a function's type** — `void(*)() noexcept` and `void(*)()` are distinct types (a `noexcept` function pointer converts implicitly to a non-`noexcept` one, but not vice versa).
> 2. Old C++98 dynamic exception specifications (`void f() throw(int, std::bad_alloc)`) were deprecated in C++11 and **removed in C++17** (`throw()` was kept deprecated in C++17 and removed in C++20). Always use `noexcept`.

<details><summary><b>Real scenario: telemetry ring buffer & <code>std::vector&lt;Frame&gt;</code></b></summary>

An automotive data logger stores `CanFrame` objects (each holding a `std::unique_ptr` or heap payload) in a `std::vector<CanFrame>`. If `CanFrame`'s custom move constructor omits `noexcept`, every vector growth copies every buffered payload on the heap instead of stealing pointers — causing sudden latency spikes during logging bursts. Adding `noexcept` to the move constructor and move assignment operator eliminates those heap copies completely.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Writing `noexcept` on a custom move constructor's declaration but forgetting it on the out-of-line definition | Put `noexcept` on **both** declaration and definition (compiler error otherwise) |
| Forgetting `noexcept` on user-defined move constructor / move assignment | Always mark non-throwing move operations (and `swap`) `noexcept` so `std::vector` moves instead of copying |
| Marking a function `noexcept` when it calls `std::cout`, `new`, or `std::vector::push_back` | Only mark `noexcept` when you can guarantee no exception will escape; leave library-calling functions exception-neutral |
| Assuming `noexcept(f())` inspects `f`'s implementation body | Remember `noexcept(expr)` checks only the declared exception specification, not the body |
| Thinking `noexcept` gives a compile-time error if the function throws | Violation is a **runtime** `std::terminate()`, not a compile error |

---

## Summary

- **`noexcept` specifier** (`noexcept` / `noexcept(true)` / `noexcept(false)` / `noexcept(cond)`): promises no exception leaves the function; violation calls `std::terminate()` immediately.
- **`noexcept(expr)` operator**: compile-time boolean check on an unevaluated expression; combine as `noexcept(noexcept(expr))` in generic code.
- **Destructors** are implicitly `noexcept(true)` since C++11.
- Always mark **move constructors, move assignment operators, and `swap`** `noexcept` (when they cannot throw) so STL containers like `std::vector` move instead of copy during reallocation.

---

## Check yourself

<details><summary>1. Does <code>bool b = noexcept(ExpensiveFunction());</code> actually call <code>ExpensiveFunction()</code> at runtime?</summary>

No. The `noexcept` operator has an **unevaluated operand** (just like `sizeof`). It evaluates at compile time solely from `ExpensiveFunction`'s declared signature.

</details>

<details><summary>2. What is the value of <code>noexcept(add(1, 2))</code> for <code>int add(int a, int b) { return a + b; }</code>?</summary>

`false`! Even though `a + b` cannot throw, `add` was not declared `noexcept`, so its exception specification is implicitly `noexcept(false)`.

</details>

<details><summary>3. Why does <code>std::vector&lt;T&gt;::push_back</code> copy elements instead of moving them during reallocation if <code>T(T&amp;&amp;)</code> is not marked <code>noexcept</code>?</summary>

To preserve the **strong exception guarantee**: if a potentially throwing move constructor failed halfway through transferring elements to the new buffer, the old buffer would already be partially moved-from and could not be restored. Copying leaves the old buffer intact until every copy succeeds.

</details>

---

## Interview questions

<details><summary>What are the two meanings of <code>noexcept</code> in C++?</summary>

1. **Specifier** (on a function signature): `void f() noexcept;` or `void f() noexcept(cond);` declares whether the function may emit exceptions.
2. **Operator** (in an expression): `noexcept(expr)` returns a compile-time `bool` indicating whether `expr` is declared non-throwing, without evaluating `expr`.

</details>

<details><summary>Why is marking a move constructor <code>noexcept</code> critical for performance in C++?</summary>

Standard containers like `std::vector` must provide the strong exception guarantee during buffer reallocation. Using `std::move_if_noexcept`, `std::vector` only calls `T`'s move constructor if it is `noexcept` (or if `T` is non-copyable). Without `noexcept`, `std::vector` silently falls back to the copy constructor, turning cheap pointer transfers into expensive deep copies.

</details>

<details><summary>What happens when a function marked <code>noexcept</code> throws an exception anyway?</summary>

The C++ runtime immediately invokes `std::terminate()` (which calls `std::abort()` by default). Furthermore, the standard makes it implementation-defined whether the stack is unwound before `std::terminate()` runs — so local destructors are not guaranteed to execute.

</details>

<details><summary>What is the difference between <code>noexcept</code> (C++11) and <code>throw()</code> (C++98)?</summary>

When violated, C++98's `throw()` required unwinding the stack up to the function boundary and calling `std::unexpected()`, preventing the compiler from omitting unwind tables. C++11's `noexcept` immediately calls `std::terminate()` with optional unwinding, enabling better optimization and supporting conditional `noexcept(bool-expr)`. `throw()` was deprecated in C++17 and removed in C++20.

</details>

<details><summary>Should you put <code>noexcept</code> on every function that doesn't contain a <code>throw</code> statement?</summary>

No. Putting `noexcept` on a public API function is a permanent contract: if a future implementation needs to allocate memory or call a throwing library function, removing `noexcept` is a breaking change (especially since C++17 made `noexcept` part of the function type). Use `noexcept` on destructors (implicit), move operations, `swap`, simple leaf accessors, and C-ABI functions; keep other functions exception-neutral.

</details>

---

## Related
- [Exceptions in Constructors & Destructors](04-Exceptions-in-Constructors-and-Destructors.md)
- [Stack Unwinding & RAII](02-Stack-Unwinding-and-RAII.md)
- [Move Semantics & Move Constructor](../05-Move-Semantics/02-Move-Semantics-and-Move-Constructor.md)
- [Rule of 5 & Rule of 0](../05-Move-Semantics/03-Rule-of-5-and-Rule-of-0.md)
- [std::vector Basics](../08-More-Cpp-Goodies/07-std-vector-Basics.md)
