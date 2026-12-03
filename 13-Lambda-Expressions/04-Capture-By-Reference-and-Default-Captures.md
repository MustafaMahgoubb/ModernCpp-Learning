---
tags: [cpp, cpp/lambdas, cpp/cpp11]
aliases: [Lambda capture by reference, Default capture, [=], [&], Dangling reference capture]
course: "13 - Lambda Expressions (C++11)"
videos: "6. Lambda Expressions Capture List - Part II"
---

# Capture By Reference & Default Captures

> [!TIP]
> **TL;DR**: Prefix a variable with `&` (`[&sum]`) to capture it **by reference** — the closure stores a reference/pointer to the original local variable, so changes inside the lambda update the caller's variable directly (**no `mutable` needed**). Default captures **`[=]`** (all used locals by value) and **`[&]`** (all used locals by reference) can be combined with explicit overrides (`[=, &sum]`, `[&, offset]`). Never let a lambda holding `[&]` outlive the local variables it refers to — that creates a **dangling reference**.

| Capture syntax | Meaning |
|---|---|
| `[var]` | Capture `var` by **value** (copy) |
| `[&var]` | Capture `var` by **reference** |
| `[=]` | Default-capture **all used** local variables by **value** |
| `[&]` | Default-capture **all used** local variables by **reference** |
| `[=, &var]` | Default by value, except `var` by reference |
| `[&, var]` | Default by reference, except `var` by value |
| `[this]` | Capture enclosing object's `this` pointer (see [Note 05](05-Capturing-this-Nested-Lambdas-and-Function-Pointer-Decay.md)) |

**Contents**
1. The problem: accumulating a result back into a caller's variable
2. Capturing by reference (`[&sum]`) and how it works in memory
3. Default captures (`[=]`, `[&]`) and mixed overrides
4. Scoping rules and the dangling-reference danger

---

## Part 1: The problem — by-value capture cannot update outer state

Suppose we want `ForEach` to compute the sum of all elements in `arr` into a local variable `int sum{};`:

```cpp
int arr[]{ 1, 6, 8, 4, 0 };
int sum{};

ForEach(arr, [sum](auto x) mutable {
    sum += x;                      // updates only the closure's private copy!
});
std::cout << "Sum: " << sum << '\n'; // prints: Sum: 0 ❌
```

Because `sum` was captured by value, `main()`'s `sum` is never touched.

---

## Part 2: Capturing by reference (`[&sum]`)

### What it is
Writing `[&sum]` tells the compiler to store a **reference (`int&`)** inside the closure object pointing back to `main()`'s `sum`.

### Example

```cpp
int arr[]{ 1, 6, 8, 4, 0 };
int sum{};

ForEach(arr, [&sum](auto x) {      // no `mutable` required!
    sum += x;
});
std::cout << "Sum: " << sum << '\n'; // prints: Sum: 19 ✅
```

### Why `mutable` is NOT needed for by-reference captures (in memory)

Inside the compiler-generated closure class, `[&sum]` becomes a **reference member `int& sum;`** (implemented as an 8-byte pointer on 64-bit platforms — verified `sizeof([&offset](int x){ return x + offset; }) == 8` on MSVC 64-bit!):

```
  struct __Lambda_sum {
      int& sum;                          // 8-byte pointer to main()'s `sum`
      explicit __Lambda_sum(int& s) : sum(s) {}

      template<typename T>
      void operator()(T x) const {       // operator() is STILL const!
          sum += x;                      // modifying the REFERENT is legal in a const method!
      }
  };

  main() stack frame                   Closure object (sizeof == 8 bytes on x64)
  ┌────────────────────┐               ┌────────────────────────┐
  │ int sum = 0 → 19   │ ◄─────────────│ int& sum (addr of sum) │
  └────────────────────┘               └────────────────────────┘
```

In a `const` member function, the reference/pointer *itself* cannot be rebound — but mutating the external `int` it refers to is completely allowed! That is why `[&sum]` modifies `sum` **without** `mutable`.

---

## Part 3: Default captures (`[=]`, `[&]`) and mixed captures

Instead of listing every local variable individually, you can specify a **capture-default** as the **first** item in the capture list:

```cpp
int sum{};
int offset = 5;

// Capture all used locals by reference:
ForEach(arr, [&](auto& x) {
    sum += x + offset;
});

// Capture all used locals by value:
ForEach(arr, [=](auto& x) {
    x += offset;
});

// Mixed: default by value, EXCEPT `sum` by reference:
ForEach(arr, [=, &sum](auto x) {
    sum += x + offset;
});

// Mixed: default by reference, EXCEPT `offset` by value:
ForEach(arr, [&, offset](auto& x) {
    sum += x + offset;
});
```

### Important mechanics of `[=]` and `[&]`
1. **Only variables actually *referenced* inside the lambda body are captured!** Writing `[=]` in a function with 20 local variables when the lambda uses only `offset` captures **only `offset`** (`sizeof` is 4 bytes, not all 20 variables).
2. **Only variables declared *before* the lambda expression** can be captured (never variables declared later in the function).
3. **Syntax rules for mixed captures:**
   - The default (`=` or `&`) **must come first** (`[=, &sum]` ✅; `[&sum, =]` ❌).
   - You cannot redundantly repeat the default mode (`[=, offset]` ❌; `[&, &sum]` ❌).

---

## Part 4: The #1 danger — dangling references

Capturing by reference is safe for **synchronous** callbacks (like `ForEach` or `std::sort`, which finish before the enclosing function returns). It becomes a **use-after-free (undefined behavior)** bug whenever the lambda **escapes** the scope (returned from a function, stored in a `std::function` member, posted to another thread, or registered as an async callback):

```cpp
auto make_adder() {
    int local = 42;
    return [&local](int x) { return x + local; }; // ❌ DANGLING REFERENCE!
}                                                 // `local` destroyed here!

int main() {
    auto fn = make_adder();
    int y = fn(10);                               // ❌ UNDEFINED BEHAVIOR (reads dead stack!)
}
```

```
  make_adder() returns ──► stack frame popped (int local = 42 is GONE!)
                                  ▲
                                  │ dangling pointer!
  main(): fn ──► ┌────────────────┴───────┐
                 │ int& local (0x7FF...)  │ ──► reads garbage / crashes!
                 └────────────────────────┘
```

### Best practice (Effective Modern C++ — Item 31)
- **Avoid `[&]` and `[=]` in lambdas that outlive the current statement** (async callbacks, threads, stored handlers).
- Explicit captures (`[offset, &sum]`) make lifetimes, copies, and reference dependencies immediately obvious during code review!
- Note that `[=]` inside a **member function** also silently captures **`this` by pointer** (not the member values!), which can still dangle if the object is destroyed (see [Note 05](05-Capturing-this-Nested-Lambdas-and-Function-Pointer-Decay.md)).

<details><summary><b>Real scenario: async timer / ISR callback capturing a stack variable by reference</b></summary>

In an automotive middleware service, a setup function registers a periodic watchdog callback on an event loop: `timer.on_tick([&]() { check_heartbeat(timeout_ms); });`. Because `timeout_ms` was a local variable inside `init_watchdog()`, as soon as `init_watchdog()` returns, the next timer tick reads corrupted stack memory and triggers false ECU resets. Changing the capture to explicit by-value `[timeout_ms]` completely eliminates the bug.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Returning or storing a lambda that captures locals with `[&]` or `[&var]` | Capture by value (`[var]`) or shared ownership (`std::shared_ptr`) whenever a lambda outlives the current scope |
| Putting the default capture second (`[&sum, =]`) | Always place `=` or `&` **first** (`[=, &sum]`) |
| Writing redundant capture modes (`[=, offset]` or `[&, &sum]`) | Only list **exceptions** to the default (`[=, &sum]` or `[&, offset]`) |
| Trying to capture a local variable declared *after* the lambda | Declare the variable **before** the lambda expression |
| Assuming `[=]` copies all local variables in the function even if unused | Only ODR-used locals inside the body are captured; still prefer explicit captures for clarity |

---

## Summary

- `[&var]` stores a reference (pointer-sized on x64) to the outer variable; mutations update the caller directly and do **not** require `mutable`.
- `[=]` (default by value) and `[&]` (default by reference) capture only locals **declared before** and **used inside** the lambda.
- Mix defaults with exceptions (`[=, &sum]`, `[&, offset]`), always placing the default first.
- Use `[&]` only when the lambda executes synchronously within the local variables' lifetime; prefer explicit captures for long-lived/async lambdas.

---

## Check yourself

<details><summary>1. Why does <code>[&amp;sum](int x) { sum += x; }</code> compile without <code>mutable</code>, whereas <code>[sum](int x) { sum += x; }</code> does not?</summary>

In `[&sum]`, the closure stores `int& sum`. Inside the `const` `operator()`, modifying the referenced external `int` is legal (you aren't rebinding the reference). In `[sum]`, the closure owns an `int sum` data member, which is `const` inside a `const` `operator()`.

</details>

<details><summary>2. A function has 10 local <code>int</code> variables, and defines <code>auto f = [=]() { return a; };</code> which uses only <code>a</code>. What is <code>sizeof(f)</code>?</summary>

**4 bytes** (only `a` is captured — `[=]` captures only the local variables actually used inside the lambda body).

</details>

<details><summary>3. Which of these capture lists is a compile error: <code>[=, &amp;sum]</code>, <code>[&amp;, offset]</code>, or <code>[&amp;, &amp;sum]</code>?</summary>

**`[&, &sum]`** is a compile error because `&` is already the default — explicitly specifying `&sum` is redundant and disallowed.

</details>

---

## Interview questions

<details><summary>Why does Effective Modern C++ advise avoiding default capture modes (<code>[&amp;]</code> and <code>[=]</code>) for non-trivial or long-lived lambdas?</summary>

`[&]` risks **dangling references** whenever a lambda outlives the enclosing scope (threads, async callbacks, stored functors). `[=]` gives a false sense of self-containment: it can silently copy expensive objects, silently capture raw pointers (or `this` inside member functions!) that still dangle, and makes dependencies on static/global variables look like snapshots when they aren't captured at all.

</details>

<details><summary>What is the difference in memory size between <code>[x]() { return x; }</code> and <code>[&amp;x]() { return x; }</code> when <code>x</code> is an <code>int</code> on 64-bit platforms?</summary>

`[x]` stores an `int` member (`4` bytes). `[&x]` stores a reference (typically an 8-byte pointer on 64-bit architectures, so `sizeof` is `8` bytes).

</details>

<details><summary>Can a lambda capture a variable declared later in the same function if it uses <code>[&amp;]</code>?</summary>

No. Capture lists (including `[=]` and `[&]`) can only capture automatic local variables that are already in scope and declared **before** the lambda expression.

</details>

<details><summary>When is <code>[&amp;]</code> completely safe and idiomatic?</summary>

For short, **synchronous** lambdas invoked immediately within the same scope — such as passing a callback to `std::sort`, `std::find_if`, `ForEach`, or an immediately-invoked lambda expression (IIFE) — where the closure cannot possibly outlive the referenced local variables.

</details>

---

## Related
- [Capture By Value & mutable](03-Capture-By-Value-and-mutable.md)
- [Capturing this, Nested Lambdas & Function Pointer Decay](05-Capturing-this-Nested-Lambdas-and-Function-Pointer-Decay.md)
- [Generalized Lambda Capture](06-Generalized-Lambda-Capture.md)
- [References](../02-Basic-Language-Facilities/06-References.md)
