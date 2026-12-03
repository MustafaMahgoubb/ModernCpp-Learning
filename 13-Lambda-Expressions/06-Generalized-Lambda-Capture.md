---
tags: [cpp, cpp/lambdas, cpp/cpp14, cpp/move-semantics]
aliases: [Generalized lambda capture, Init capture, Move capture, Capturing unique_ptr in lambda]
course: "13 - Lambda Expressions (C++11)"
videos: "8. Generalized Lambda Capture"
---

# Generalized Lambda Capture (C++14)

> [!TIP]
> **TL;DR**: **Generalized lambda capture** (also called **init-capture**, introduced in C++14) lets you declare and initialize brand-new member variables right inside the capture list: `[var = expr]` (by value) or `[&var = expr]` (by reference). Its killer use case is **moving move-only types** (`std::unique_ptr`, `std::ofstream`) into a lambda (`[out = std::move(out)](int x) mutable { ... }`), transferring exclusive ownership directly into the closure so the outer scope can no longer misuse it.

| C++11 limitation | C++14 generalized capture solution |
|---|---|
| Cannot move `std::unique_ptr` or `std::ofstream` into a lambda | `[p = std::move(ptr)]` / `[out = std::move(out)]` |
| Cannot create a computed/renamed capture | `[y = x * 2]` |
| Cannot capture a single class member by value | `[p = price]` |
| Cannot capture a `const` reference to a non-`const` local | `[&r = std::as_const(vec)]` (C++17) |

**Contents**
1. The problem: C++11 cannot capture move-only types by value
2. Init-capture syntax (`[var = expr]` and `[&var = expr]`)
3. Moving `std::ofstream` and `std::unique_ptr` into a lambda (in memory)
4. Other practical uses & rules

---

## Part 1: The problem — move-only types & leaked outer scope

Suppose you want a lambda to write numbers to a file using `std::ofstream`:

```cpp
std::ofstream out{ "file.txt" };

// ❌ Attempt 1: capture by value — COMPILE ERROR! std::ofstream is non-copyable!
// auto write = [out](int x) { out << x; };

// ⚠️ Attempt 2: capture by reference — compiles, BUT:
auto write = [&out](int x) {
    out << x << '\n';
};
write(200);
// Problem 1: `out` leaks into the surrounding scope (caller might accidentally write/close it)
// Problem 2: `write` CANNOT be returned or passed to another thread (dangling reference to `out`!)
```

The exact same wall hits **`std::unique_ptr<T>`**, `std::thread`, and `std::promise` — C++11 capture lists only supported **copying** (`[x]`) or **referencing** (`[&x]`), with no way to **move** a resource into a closure!

---

## Part 2: Init-capture syntax (C++14)

### What it is
Generalized lambda capture lets you write `identifier = expression` (or `&identifier = expression`) inside `[...]`.
- The compiler deduces the new closure member's type from `expression` (using `auto` deduction rules).
- The new name can be the **same** as an outer variable (`[x = x]` or `[out = std::move(out)]`) or **different** (`[y = x]`).
- Every init-capture **must** have an initializer.

### Simple example

```cpp
#include <iostream>

int main() {
    int x{ 5 };

    // Creates a brand-new member `y` inside the closure initialized from `x`
    auto f = [y = x](int arg) {
        return y + arg;
    };
    std::cout << f(5) << '\n';      // prints: 10

    // Reference init-capture (aliases `x` under a new name `ref`):
    auto inc = [&ref = x](int delta) {
        ref += delta;
    };
    inc(3);
    std::cout << x << '\n';         // prints: 8
}
```

---

## Part 3: Moving `std::ofstream` and `std::unique_ptr` into a lambda

### Example (course `std::ofstream` move-capture)

```cpp
#include <fstream>
#include <utility>

int main() {
    std::ofstream out{ "file.txt" };

    // Transfer ownership of `out` into the lambda; `mutable` needed because `out << x` mutates `out`!
    auto write = [out = std::move(out)](int x) mutable {
        out << x << '\n';
    };

    write(200);
    // `out` in main() is now moved-from; ownership lives exclusively inside `write`!
    // Even better: construct directly inside the capture list so no outer `out` exists at all:
    auto write2 = [out = std::ofstream{ "file2.txt" }](int x) mutable {
        out << x << '\n';
    };
    write2(300);
}
```

### What happens in memory (closure class)

```
  Before move-capture:                       After `[out = std::move(out)]`:
  main(): out ──► [OS file handle #3]        main(): out ──► [empty / moved-from]
                                             write:  out ──► [OS file handle #3]
                                                     ▲
                                                     └── owned by closure; closed when ~write() runs!
```

The compiler synthesizes roughly:

```cpp
struct __Lambda_write {
    std::ofstream out;                                            // non-copyable, movable member
    explicit __Lambda_write(std::ofstream&& o) : out(std::move(o)) {}

    void operator()(int x) {                                      // non-const because of `mutable`!
        out << x << '\n';
    }
};
```

Look closely at **two crucial consequences**:
1. **Why `mutable` is required here:** `out << x` calls a **non-`const`** member function on `out`. Without `mutable`, `operator()` is `const`, so `out` would be `const std::ofstream` and `out << x` fails to compile!
2. **The closure itself becomes move-only:** Because the closure class contains a `std::ofstream` (or `std::unique_ptr`) data member, its copy constructor is implicitly deleted — the lambda can be moved, not copied!

### Capturing `std::unique_ptr` (the classic async/worker pattern)

```cpp
#include <iostream>
#include <memory>
#include <utility>

int main() {
    auto ptr = std::make_unique<int>(42);

    // Note: dereferencing `*ptr` does NOT modify the unique_ptr itself, so `mutable` is optional here!
    auto task = [p = std::move(ptr)]() {
        std::cout << *p << '\n';
    };
    task();   // prints: 42  (and `p` automatically deletes the int when `task` is destroyed!)
}
```

---

## Part 4: Other practical uses of init-capture

| Use case | Code |
|---|---|
| Move-only resource ownership | `[buf = std::make_unique<uint8_t[]>(1024)]() { ... }` |
| Direct construction inside capture (no outer variable!) | `[out = std::ofstream{"log.txt"}](int x) mutable { out << x; }` |
| Pre-computing a value once instead of every call | `[threshold = base * 1.15](double v) { return v > threshold; }` |
| Capturing a single class member by value | `[p = this->price](float tax) { return p * tax; }` |
| Capturing a snapshot of a `static` / global variable | `[snap = g_counter]() { return snap; }` |

> [!WARNING]
> **`std::function` requires copyable callables!** A lambda that moves in a `std::unique_ptr` or `std::ofstream` is **move-only**, so it **cannot** be stored in `std::function<void()>` (compile error!). Keep it in `auto`, pass it to a template parameter (like `std::thread`), use `std::shared_ptr`, or use C++23's **`std::move_only_function`**.

<details><summary><b>Real scenario: passing a DMA / packet buffer to a worker thread</b></summary>

A network/CAN receiver allocates a `std::unique_ptr<Packet>` for an incoming frame and hands processing off to a worker thread:
```cpp
std::thread worker([pkt = std::move(packet)]() {
    decode_and_store(*pkt);
});
```
Zero copies, zero dangling pointers, and deterministic deallocation the moment the worker finishes — impossible in C++11 without awkward `std::bind` or `std::shared_ptr` workarounds.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Writing `[out = std::move(out)](int x) { out << x; }` without `mutable` | Add `mutable` whenever the lambda calls non-`const` methods on a value/moved capture (`ofstream::operator<<`, `vector::push_back`, etc.) |
| Storing a move-only lambda (`[p = std::move(uptr)]`) inside `std::function` | `std::function` requires copyable targets — use `auto`, templates, `std::shared_ptr`, or C++23 `std::move_only_function` |
| Using the outer `out` or `ptr` variable after moving it into `[out = std::move(out)]` | Treat moved-from variables as empty; better yet, construct the resource directly inside the capture (`[out = std::ofstream{"file.txt"}]`) |
| Writing `[&r = x + 1]` (binding non-const reference to a temporary) | Reference init-capture `&r` must bind to an lvalue; use value capture `[r = x + 1]` for expressions/temporaries |

---

## Summary

- **Generalized lambda capture (C++14)** introduces `[name = expr]` and `[&name = expr]` with automatic type deduction.
- It solves C++11's inability to **move** non-copyable types (`std::unique_ptr`, `std::ofstream`) into a lambda closure.
- Add **`mutable`** if the lambda calls non-`const` operations (like `out << x`) on a moved-in member.
- A lambda with a move-only member becomes move-only itself (incompatible with `std::function`; works with `auto`, templates, `std::thread`, and C++23 `std::move_only_function`).

---

## Check yourself

<details><summary>1. Why did <code>[out = std::move(out)](int x) { out &lt;&lt; x; }</code> require the <code>mutable</code> keyword, whereas <code>[p = std::move(ptr)]() { std::cout &lt;&lt; *p; }</code> did not?</summary>

`out << x` mutates the `std::ofstream` object (non-`const` member call), which is forbidden inside the lambda's default `const` `operator()`. Dereferencing a `const std::unique_ptr<int>` with `*p` is a `const` operation (it doesn't modify the pointer itself), so `mutable` isn't needed unless you mutate `p` (e.g., `p.reset()`).

</details>

<details><summary>2. What happens if you try to assign <code>std::function&lt;void()&gt; fn = [p = std::make_unique&lt;int&gt;(5)]() {};</code>?</summary>

**Compile error!** Because the closure stores a `std::unique_ptr`, the closure is move-only (non-copyable), while `std::function` requires its stored callable to be CopyConstructible.

</details>

<details><summary>3. How can you make a lambda own an <code>std::ofstream</code> without even leaving a moved-from <code>out</code> variable in the outer scope?</summary>

Construct it directly inside the init-capture: `auto write = [out = std::ofstream{"file.txt"}](int x) mutable { out << x; };`.

</details>

---

## Interview questions

<details><summary>What problem does C++14 generalized lambda capture (init-capture) solve?</summary>

In C++11, capture lists could only copy or take references to existing local variables — there was no way to **move** a move-only object (like `std::unique_ptr` or `std::ofstream`) into a lambda, nor to initialize a closure member from an arbitrary expression. C++14 init-capture (`[p = std::move(ptr)]`, `[val = compute()]`) lets you construct or move-initialize closure members directly.

</details>

<details><summary>In <code>[out = std::move(out)]</code>, which <code>out</code> is on the left and which is on the right?</summary>

The **left-hand `out`** declares a new data member inside the **closure class's scope**. The **right-hand `out`** is looked up in the **enclosing scope** (the local variable being moved from).

</details>

<details><summary>Why can't a lambda that move-captures a <code>std::unique_ptr</code> be stored in <code>std::function</code>, and what are the alternatives?</summary>

`std::function` itself is copyable, so it requires any target callable stored inside it to be copy-constructible — a closure owning a `std::unique_ptr` has a deleted copy constructor. Alternatives: keep the lambda in `auto` or pass to a template parameter, wrap the resource in `std::shared_ptr`, or use C++23's `std::move_only_function`.

</details>

<details><summary>How can C++14 init-capture help avoid accidentally modifying a captured-by-reference variable inside a lambda?</summary>

You can capture a `const` reference using `[&r = std::as_const(obj)]` (C++17) or `[&r = static_cast<const T&>(obj)]` (C++14), giving zero-copy reference access while preventing accidental writes to `obj`.

</details>

---

## Related
- [Capture By Value & mutable](03-Capture-By-Value-and-mutable.md)
- [Capture By Reference & Default Captures](04-Capture-By-Reference-and-Default-Captures.md)
- [Capturing this, Nested Lambdas & Function Pointer Decay](05-Capturing-this-Nested-Lambdas-and-Function-Pointer-Decay.md)
- [std::move](../05-Move-Semantics/05-std-move.md)
- [std::unique_ptr](../07-Memory-Management-Part-II/01-unique_ptr.md)
- [File I/O Basics & Stream Hierarchy](../11-File-Input-and-Output/03-File-IO-Basics-and-Stream-Hierarchy.md)
