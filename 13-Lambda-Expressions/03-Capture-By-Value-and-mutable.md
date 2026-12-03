---
tags: [cpp, cpp/lambdas, cpp/cpp11]
aliases: [Lambda capture by value, mutable lambda, ForEach callback]
course: "13 - Lambda Expressions (C++11)"
videos: "5. Lambda Expressions Capture List - Part I"
---

# Capture By Value & `mutable`

> [!TIP]
> **TL;DR**: Local variables from the enclosing scope are **not** visible inside a lambda unless listed in its **capture list** (`[offset]`). Listing a variable by name captures it **by value** — copying it into a private data member of the closure object when the lambda is **created**. Because a lambda's `operator()` is **`const` by default**, by-value captures are read-only unless you add the **`mutable`** keyword (which removes `const` from `operator()` and mutates only the lambda's *internal copy*, never the original variable).

**Contents**
1. The problem: passing extra local state into `ForEach()`
2. Capturing local variables by value (`[offset]`)
3. Why by-value captures are read-only — and how `mutable` works in memory
4. Rules and closure size

---

## Part 1: The problem — local variables aren't visible inside a lambda

Consider the course's generic `ForEach` algorithm:

```cpp
template<typename T, int size, typename Callback>
void ForEach(T(&arr)[size], Callback operation) {
    for (int i = 0; i < size; ++i) {
        operation(arr[i]);
    }
}
```

> [!NOTE]
> **Course bug fix:** In `CaptureList/Source.cpp` (and Video 5), `ForEach` has `for (int i = 0; i < size - 1; ++i)` (accidentally copied from `Sort`), which **skips the last element** of `arr`! It should be **`i < size`**.

Printing every element needs no outside variables:
```cpp
int arr[]{ 1, 6, 8, 4, 0 };
ForEach(arr, [](auto x) { std::cout << x << ' '; }); // 1 6 8 4 0
```

Now suppose we want to add a local variable `int offset = 5;` to every element:
```cpp
int offset = 5;
ForEach(arr, [](auto& x) {
    x += offset;   // ❌ COMPILE ERROR: 'offset' cannot be implicitly captured!
});
```

Because the lambda compiles into a **separate closure class** outside `main()`, it has no automatic access to `main()`'s local stack variables.

---

## Part 2: Capturing by value (`[offset]`)

### What it is
Writing `[offset]` in the capture list instructs the compiler to add a member variable `int offset` inside the closure class and initialize it with a **copy** of `main()`'s `offset` at the exact moment the lambda object is constructed.

### Example

```cpp
int arr[]{ 1, 6, 8, 4, 0 };
int offset = 5;

ForEach(arr, [offset](auto& x) {
    x += offset;               // reads the closure's copied `offset` (5)
});
// arr is now: 6, 11, 13, 9, 5
```

### Timing rule: snapshot at lambda creation, NOT at invocation!

```cpp
int offset = 5;
auto addOffset = [offset](int x) { return x + offset; }; // snapshot taken HERE (5)!
offset = 100;
std::cout << addOffset(10) << '\n';                      // prints 15, NOT 110!
```

---

## Part 3: Why by-value captures are read-only — and how `mutable` fixes it

Now suppose we want to add an **increasing** offset (`0, 1, 2, 3, 4`) to each element of `arr`:

```cpp
int offset = 0;
ForEach(arr, [offset](auto& x) {
    x += offset;
    ++offset;      // ❌ COMPILE ERROR: cannot modify by-value capture in a non-mutable lambda!
});
```

### Why the compiler rejects `++offset;` (under the hood)

Look at the closure class the compiler generates by default:

```cpp
struct __Unnamed {
    int offset;                                    // captured copy (4 bytes)
    explicit __Unnamed(int off) : offset(off) {}

    template<typename T>
    void operator()(T& x) const {                  // ◄── CONST member function!
        x += offset;
        ++offset;                                  // ❌ ERROR: `this` is `const __Unnamed*`!
    }
};
```

Because `operator()` is marked **`const`** by default, modifying any data member (`offset`) inside `operator()` is forbidden!

### The fix: add `mutable`

Adding `mutable` after the parameter list **removes `const`** from the synthesized `operator()`:

```cpp
int offset = 0;
ForEach(arr, [offset](auto& x) mutable {
    x += offset;
    ++offset;      // ✅ modifies the closure's OWN member `offset`!
});
// arr becomes: 1+0, 6+1, 8+2, 4+3, 0+4  →  1, 7, 10, 7, 4
// main()'s `offset` is STILL 0!
```

### In memory (verified MSVC 64-bit, `/std:c++17`)

```
  main() stack frame                  Closure object (inside ForEach)
  ┌────────────────────┐              ┌────────────────────┐
  │ int offset = 0     │ ──copy──►    │ int offset = 0     │  sizeof(closure) == 4 bytes
  │ (NEVER modified!)  │  on create   │ (incremented: 0→1→ │
  └────────────────────┘              │  2→3→4→5 per call) │
                                      └────────────────────┘
```

### Step-by-step trace of `ForEach(arr, [offset](auto& x) mutable { x += offset; ++offset; })`

| Iteration | `arr[i]` before | Closure's `offset` before | `arr[i]` after | Closure's `offset` after | `main`'s `offset` |
|---|---|---|---|---|---|
| `i = 0` | `1` | `0` | `1` | `1` | `0` |
| `i = 1` | `6` | `1` | `7` | `2` | `0` |
| `i = 2` | `8` | `2` | `10` | `3` | `0` |
| `i = 3` | `4` | `3` | `7` | `4` | `0` |
| `i = 4` | `0` | `4` | `4` | `5` | `0` |

> [!WARNING]
> **Subtle trap with `mutable` lambdas passed by value:** `ForEach` accepts `Callback operation` **by value**. If you store a `mutable` lambda in a named variable `auto f = [offset](auto& x) mutable { ... };` and pass `f` to `ForEach(arr, f)`, `ForEach` mutates its **own copy** of `f` — `f`'s internal `offset` in `main()` remains `0` after `ForEach` returns! (Use `std::ref(f)` or capture by reference if you want mutations to persist outside the call.)

---

## Part 4: Rules for by-value captures

- Capturing an object by value invokes its **copy constructor** (fails to compile for move-only types like `std::unique_ptr` or `std::ofstream` — see [Generalized Lambda Capture](06-Generalized-Lambda-Capture.md)).
- Each captured variable adds its own member (plus normal struct alignment padding) to `sizeof(closure)`:
  - `[]() {}` → `1` byte
  - `[offset](int x) { ... }` (`int`) → `4` bytes
  - `[offset, factor](int x) { ... }` (`int` + `double`) → **`16` bytes** (4 + 4 padding + 8, verified MSVC 64-bit)
- A `mutable` lambda's `operator()` is non-`const`, so a `const auto lam = [x]() mutable {};` **cannot be called**!

<details><summary><b>Real scenario: packet sequence-number generator in a protocol test harness</b></summary>

A CAN/UDP test harness creates a stateful sequence counter lambda: `auto next_seq = [seq = uint16_t{0}]() mutable { return seq++; };`. Each test case gets its own independent `next_seq` closure without polluting global state or needing a one-off `SequenceGenerator` struct.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Trying to modify a `[x]` capture without `mutable` | Add `mutable` (if you want to mutate the closure's private copy) or capture by reference `[&x]` (if you want to mutate the caller's variable) |
| Expecting `mutable` to modify the outer local variable | `mutable` only modifies the closure's copy — use `[&x]` to modify the original variable |
| Passing a named `mutable` lambda by value into an algorithm and expecting its state to advance in the caller | Pass via `std::ref(lam)` or capture the counter by reference |
| Capturing a large object (`std::vector`, big struct) by value unintentionally | Capture by `const` reference (or reference `[&vec]`) when lifetime is guaranteed, or move it in with C++14 init-capture |
| Calling `const auto f = [x]() mutable { return ++x; }; f();` | Do not declare a `mutable` lambda object `const` — its `operator()` is non-`const` |

---

## Summary

- Local variables must be explicitly captured (`[offset]`); by-value capture copies them into data members of the closure at lambda creation time.
- A lambda's `operator()` is `const` by default, making by-value captures read-only.
- Adding `mutable` removes `const` from `operator()`, letting the lambda modify its own internal copy (leaving the outer variable untouched).
- Every captured variable increases `sizeof(closure)` just like a normal struct member (including alignment padding).

---

## Check yourself

<details><summary>1. In <code>int n = 10; auto f = [n]() mutable { return ++n; };</code>, what do two calls <code>f()</code> and <code>f()</code> return, and what is <code>n</code> in <code>main()</code> afterward?</summary>

First call returns **`11`**, second call returns **`12`**, and `n` in `main()` is still **`10`** (only the closure's internal copy was incremented).

</details>

<details><summary>2. Why does <code>[offset](int&amp; x) { ++offset; }</code> fail to compile without <code>mutable</code>, even though <code>offset</code> is a non-<code>const</code> <code>int</code> in the enclosing function?</summary>

Because the compiler-generated closure class marks `operator()` as a **`const` member function** by default, so all data members (including the copied `int offset`) are treated as `const` inside `operator()`.

</details>

<details><summary>3. What is <code>sizeof</code> of <code>[a, b]() { return a + b; }</code> where <code>int a; double b;</code> on a 64-bit platform?</summary>

**16 bytes** (`int` = 4 bytes + 4 bytes alignment padding + `double` = 8 bytes), matching an ordinary `struct { int a; double b; };`.

</details>

---

## Interview questions

<details><summary>What does the <code>mutable</code> keyword do on a lambda expression?</summary>

By default, the compiler synthesizes a lambda's `operator()` as a `const` member function, which prevents modifying any variable captured by value. Adding `mutable` removes the `const` qualifier from `operator()`, allowing the lambda to mutate its own by-value captured copies across invocations while leaving the original variables in the enclosing scope unchanged.

</details>

<details><summary>When is a by-value captured variable copied: when the lambda is defined, or when the lambda is called?</summary>

When the lambda object is **defined (constructed)** — not when it is called. Later mutations to the original variable in the enclosing scope do not affect the value stored inside the closure.

</details>

<details><summary>Why can a <code>mutable</code> lambda cause subtle bugs when passed to STL algorithms like <code>std::for_each</code> or <code>std::remove_if</code>?</summary>

STL algorithms take predicates and function objects **by value** (and may even copy them internally, as `std::remove_if` or `std::partition` are allowed to do). Copying a `mutable` lambda duplicates its internal state, causing split/lost updates — predicates passed to STL algorithms should be stateless or pure.

</details>

<details><summary>Why didn't <code>mutable</code> need to be placed on the <code>offset</code> member variable itself?</summary>

The C++ standard specifies that `mutable` on a lambda simply omits the `const` qualifier from `operator()` (making `operator()` a non-`const` member function), rather than marking individual members `mutable`. As a consequence, a `const`-qualified variable holding a `mutable` lambda cannot be invoked.

</details>

---

## Related
- [Lambda Syntax & Closure Internals](02-Lambda-Syntax-and-Closure-Internals.md)
- [Capture By Reference & Default Captures](04-Capture-By-Reference-and-Default-Captures.md)
- [Generalized Lambda Capture](06-Generalized-Lambda-Capture.md)
- [this Pointer & const Member Functions](../04-Classes-and-Objects/03-this-Pointer-and-const-Member-Functions.md)
