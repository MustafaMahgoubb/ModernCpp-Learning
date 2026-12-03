---
tags: [cpp, cpp/goodies, cpp/cpp11]
aliases: [constexpr, Constant expressions, Compile-time evaluation, const vs constexpr, Literal types]
course: "08 - More C++ Goodies"
videos: "7. Constant Expressions – constexpr (C++11)"
---

# `constexpr` (C++11)

> [!TIP]
> **TL;DR**: `constexpr` marks something that **can be evaluated at compile time**. A `constexpr` **variable** must be initialized with a compile-time constant and is guaranteed to be one (usable as an array size, template argument, in `static_assert`). A `constexpr` **function** is computed by the compiler when called with constant arguments in a constant context, and runs like a normal function otherwise. `const` only means "read-only" and may be initialized at runtime. C++11 restricted `constexpr` functions to a single `return` statement; C++14 allows loops and `if`.

| | `const` | `constexpr` |
|---|---|---|
| Meaning | can't be modified | value known at compile time (and read-only) |
| Initializer | anything, even a runtime call | must be a constant expression |
| Usable as array size / template argument | only if initialized with a constant | always |
| On functions | (member functions: don't modify `*this`) | may be evaluated at compile time |

**Contents**
1. The problem: `const` isn't always a compile-time constant
2. `constexpr` variables
3. `constexpr` functions
4. Rules and limits (C++11 vs C++14)
5. `const` or `constexpr`?

---

## Part 1: The problem: `const` isn't always a compile-time constant

```cpp
const int i = 10;
int arr1[i];                // ✅ i is initialized with a literal → known at compile time

int GetNumber() { return 42; }
const int j = GetNumber();  // ✅ allowed: but initialized at RUNTIME
int arr2[j];                // ❌ not a compile-time constant
```

`j` is read-only, but its value comes from a function call, so the compiler can't use it where a compile-time constant is required.

> [!NOTE]
> GCC accepts `int arr2[j];` as a **variable-length array extension** (a C99 feature), so it may compile silently. With `-pedantic` it warns: *ISO C++ forbids variable length array*. MSVC (as in the course) rejects it. It isn't standard C++.

---

## Part 2: `constexpr` variables

```cpp
constexpr int i = 10;              // ✅ guaranteed compile-time constant
int arr[i];                        // ✅

int GetNumber() { return 42; }
constexpr int k = GetNumber();     // ❌ error: call to non-'constexpr' function 'int GetNumber()'
```

A `constexpr` variable can **only** be initialized from a constant expression. That's the guarantee: if it compiles, the value exists at compile time.

---

## Part 3: `constexpr` functions

Mark the function `constexpr` and the compiler may compute its result:

```cpp
constexpr int GetNumber() { return 42; }
constexpr int Add(int x, int y) { return x + y; }

constexpr int i = GetNumber();     // ✅ computed by the compiler
int arr[i];                        // ✅
constexpr int sum = Add(3, 5);     // ✅ 8, computed at compile time: no instructions at runtime

int x = 5;
int r = Add(x, 2);                 // ✅ ALSO allowed: x isn't constant → normal runtime call
constexpr int bad = Add(x, 2);     // ❌ error: x isn't a constant expression
```

A `constexpr` function has **two modes**:

```
                       ┌─ constant arguments + constant context ─► evaluated by the COMPILER
 constexpr function ───┤      (constexpr variable, array size, template arg, static_assert)
                       └─ otherwise ─────────────────────────────► ordinary runtime call
```

You can prove compile-time evaluation with `static_assert`, which only accepts constant expressions:

```cpp
static_assert(Add(3, 5) == 8);    // checked while compiling (C++17 form without a message)
```

`constexpr` functions are **implicitly `inline`**, so define them in headers (like [inline functions](../02-Basic-Language-Facilities/11-Inline-Functions-vs-Macros.md)).

---

## Part 4: Rules and limits (C++11 vs C++14)

### Literal types only
Parameters and return types must be **literal types**: types usable in constant expressions: `void`, scalar types (`int`, `float`, `char`, pointers, enums), references, arrays of literal types, and classes with a `constexpr` constructor (and trivial destructor, before C++20).

### C++11: one `return` statement
```cpp
constexpr int Max(int x, int y) { return x > y ? x : y; }    // ✅ C++11: one return

constexpr int Max(int x, int y) {                            // ❌ C++11
    if (x > y) return x;
    return y;
}
// error: body of 'constexpr' function 'constexpr int Max(int, int)' not a return-statement
```

### C++14: almost normal functions
Local variables, `if`, `switch`, loops and multiple returns are allowed (still no `goto`, no non-literal locals, no `try` before C++20, no side effects on objects outside the evaluation). The second `Max` compiles with `-std=c++14`. (The course switches from Visual Studio 2015 to 2017 for this.)

<details>
<summary><b>Real scenario: compile-time lookup tables (embedded)</b></summary>

A CRC-8 table computed entirely by the compiler (C++17: `std::array` operations are `constexpr`):

```cpp
constexpr std::array<std::uint8_t, 256> MakeCrc8Table() {
    std::array<std::uint8_t, 256> t{};
    for (int i = 0; i < 256; ++i) {
        std::uint8_t c = static_cast<std::uint8_t>(i);
        for (int b = 0; b < 8; ++b)
            c = (c & 0x80) ? static_cast<std::uint8_t>((c << 1) ^ 0x07)
                           : static_cast<std::uint8_t>(c << 1);
        t[i] = c;
    }
    return t;
}
constexpr auto kCrcTable = MakeCrc8Table();   // computed at build time, placed in flash
static_assert(kCrcTable[1] == 0x07);          // verified while compiling
```

No startup cost, no RAM used for building the table, and the values are checked by the compiler.

</details>

---

## Part 5: `const` or `constexpr`?

- Every `constexpr` variable is `const`; not every `const` is a compile-time constant.
- Use **`constexpr`** for values and functions that should (or must) be known at compile time: array sizes, configuration constants, lookup tables, math helpers.
- Use **`const`** for values that just must not change but come from runtime (`const int size = ReadConfig();`), for parameters (`const T&`), and for member functions (`void Show() const`).

> [!TIP]
> C++20 adds `consteval` (the function **must** run at compile time) and `constinit` (a static variable must be initialized at compile time, but may change later).

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Expecting `const x = f();` to be compile-time | `constexpr` (and make `f` constexpr) |
| `constexpr` variable initialized from a runtime value | Only constant expressions allowed |
| Multi-statement `constexpr` function with `-std=c++11` | C++14 or a single `return` |
| `constexpr` function defined in a `.cpp` and used elsewhere | Define in a header (implicitly inline) |
| Assuming a `constexpr` function call is always compile-time | Only in constant contexts; check with `static_assert` |

## Summary

- `constexpr` variable: guaranteed compile-time constant.
- `constexpr` function: compile-time with constant args in a constant context, runtime otherwise.
- Literal types only; C++11 one `return`, C++14 relaxed.
- Implicitly inline → headers.
- `const` = read-only; `constexpr` = known at compile time.

---

## Check yourself

<details>
<summary>1. <code>const int n = std::rand(); int a[n];</code>: standard C++?</summary>

No. `n` is const but initialized at runtime, so it's not a constant expression (GCC may accept it as a VLA extension).

</details>

<details>
<summary>2. Can a <code>constexpr</code> function be called with runtime arguments?</summary>

Yes; it then executes at runtime like a normal function. It just can't be used to initialize a `constexpr` variable in that case.

</details>

<details>
<summary>3. How can you verify that something is computed at compile time?</summary>

Use it where a constant expression is required: `static_assert`, a `constexpr` variable initializer, an array bound or a template argument. If it compiles, it was evaluated at compile time.

</details>

## Interview questions

<details>
<summary>What's the difference between <code>const</code> and <code>constexpr</code>?</summary>

`const` means the object can't be modified after initialization; the initializer can be a runtime value. `constexpr` means the value is a constant expression computed at compile time, so it can be used in contexts requiring compile-time constants. A `constexpr` variable is implicitly `const`.

</details>

<details>
<summary>What are the requirements for a <code>constexpr</code> function?</summary>

Literal parameter and return types, and a body that can be evaluated at compile time: in C++11 a single return statement; since C++14 local variables, branches and loops are allowed, but no undefined behavior, no non-literal variables, no calls to non-constexpr functions during constant evaluation (and further restrictions that loosen with each standard).

</details>

<details>
<summary>What's the difference between <code>constexpr</code>, <code>consteval</code> and <code>constinit</code>?</summary>

`constexpr` functions may run at compile time or runtime; `consteval` (C++20) functions must be evaluated at compile time; `constinit` (C++20) requires a static/thread-local variable to be initialized at compile time but doesn't make it const.

</details>

---

## Related
- [The const Qualifier](../02-Basic-Language-Facilities/07-const-Qualifier.md)
- [Inline Functions vs Macros](../02-Basic-Language-Facilities/11-Inline-Functions-vs-Macros.md)
- [User-Defined Literals](04-User-Defined-Literals.md)
