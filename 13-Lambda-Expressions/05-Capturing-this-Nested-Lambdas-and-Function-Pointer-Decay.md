---
tags: [cpp, cpp/lambdas, cpp/cpp11, cpp/cpp17]
aliases: [Capture this, [*this], Nested lambdas, Lambda to function pointer, atexit lambda]
course: "13 - Lambda Expressions (C++11)"
videos: "7. Lambda Expressions Capture List - Part III"
---

# Capturing `this`, Nested Lambdas & Function-Pointer Decay

> [!TIP]
> **TL;DR**: Only **non-static local variables** belong in a capture list — globals and `static` variables are directly accessible without capturing. Inside a member function, capturing **`[this]`** copies the `this` pointer into the closure so the lambda can read and modify all class members (C++17 adds **`[*this]`** to capture a safe by-value copy of the object). Lambdas can be nested inside other lambdas, and any **captureless (`[]`) lambda** implicitly converts to a regular C function pointer (e.g., for `std::atexit` or C callbacks).

| Feature | Syntax | Works with captures? |
|---|---|---|
| Access globals / `static`s | `[]() { ++g_count; }` | Not captured at all (direct access) |
| Access members via pointer | `[this]() { price += 10; }` | Captures `this` pointer (`sizeof == 8` on x64) |
| Access members via object copy (C++17) | `[*this]() { return price; }` | Copies `*this` into closure (no dangling `this`!) |
| Decay to C function pointer | `std::atexit([]() { ... });` | **Captureless `[]` ONLY!** |

**Contents**
1. Globals and `static` variables are NOT captured
2. Capturing `this` inside member functions (`Product` example) and C++17 `[*this]`
3. Nested lambdas
4. Captureless lambda decay to C function pointers (`atexit`)

---

## Part 1: Globals and `static` variables

Only **local automatic variables** (variables on the stack of the enclosing function) can be captured in `[...]`. Global variables and `static` local/class variables have static storage duration — their addresses are fixed for the entire program lifetime, so a lambda accesses them directly even with an empty `[]` capture list!

> [!NOTE]
> **Course clarification:** In Video 7, the instructor says "global and static variables are automatically captured." Technically, they are **not captured at all** — they are **never copied** into the closure object! Even if you write `[=]` and read a `static int count`, the closure does **not** hold a snapshot copy of `count`; it accesses the live `static` variable directly (and attempting to write `[count]` for a static/global variable is a warning or error).

---

## Part 2: Capturing `this` inside member functions

### The problem: you cannot write `[price]` directly in C++11

In the course's `Product` class, `AssignFinalPrice()` applies an array of percentage taxes to `price`:

```cpp
#include <iostream>
#include <string>

template<typename T, int size, typename Callback>
void ForEach(T(&arr)[size], Callback operation) {
    for (int i = 0; i < size; ++i) {      // fixed from course's `size - 1`
        operation(arr[i]);
    }
}

class Product {
    std::string name;
    float price;
public:
    Product(const std::string& n, float p) : name(n), price(p) {}

    void AssignFinalPrice() {
        float taxes[]{ 12, 5, 5 };
        float basePrice{ price };

        // Capture local `basePrice` by value, and `this` to access member `price`:
        ForEach(taxes, [basePrice, this](float tax) {
            float taxedPrice = basePrice * tax / 100.0f;
            price += taxedPrice;          // actually: this->price += taxedPrice
        });
    }

    float GetPrice() const { return price; }
};
```

For `Product p{ "Watch", 500 }; p.AssignFinalPrice();`:
- With the fixed `i < size` loop: `500 + 60 + 25 + 25 = 610`.
- *(Note: With the course source's `i < size - 1` off-by-one bug, the third tax `5%` was skipped, printing `585` instead of `610`.)*

### How `[this]` works in memory

```
  Product p (in caller)                    Closure object inside ForEach
  ┌─────────────────────────┐              ┌──────────────────────────────┐
  │ std::string name="Watch"│ ◄────────────│ Product* this (8 bytes)      │
  │ float price = 500 → 610 │              │ float basePrice = 500 (4 B)  │
  └─────────────────────────┘              └──────────────────────────────┘
```

Because `this` is a **pointer** (`Product*`), capturing `[this]` allows modifying `this->price` **without `mutable`** (just like capturing by reference — `operator()` is `const`, so `this` itself is a `Product* const`, meaning the pointer can't be reassigned, but `*this` IS mutable!).

> [!NOTE]
> **Modern C++ updates (C++14 / C++17 / C++20):**
> 1. **Capturing a single member (C++14):** While C++11 cannot write `[price]`, C++14 generalized capture **can** capture an individual member by value (`[p = price]`) or by reference (`[&p = price]`).
> 2. **Capturing `*this` by value (C++17):** `[this]` (and even `[=]` in C++11–17!) captures the raw `this` **pointer** — if the lambda runs asynchronously after the `Product` object is destroyed, `this->price` is a dangling pointer! C++17 introduced **`[*this]`** to copy the entire `*this` object safely into the closure.
> 3. **C++20 deprecation:** Implicitly capturing `this` via `[=]` was deprecated in C++20; always write `[=, this]` or `[=, *this]` explicitly.

---

## Part 3: Nested lambdas

Because a lambda expression is just an ordinary expression, you can define and invoke a lambda **inside** another lambda:

```cpp
[](int x) {
    x *= 2;
    [](int y) {
        std::cout << y << '\n';   // prints: 10
    }(x);
}(5);
```

Trace:
1. Outer lambda receives `x = 5`, doubles it to `10`.
2. Inner lambda is defined and immediately invoked with `y = 10`, printing `10`.
3. Note that an inner lambda can also capture local variables (or parameters) from its enclosing outer lambda!

---

## Part 4: Captureless lambda decay to C function pointers

### The problem: C APIs only accept raw function pointers

C library and OS APIs (`std::atexit`, `qsort`, `signal`, POSIX `pthread_create`, Windows `CreateThread`, embedded HAL ISR callbacks) expect a plain **function pointer** like `void(*)()`, not a C++ functor object.

### How captureless lambdas solve it

Every **captureless (`[]`) lambda** automatically gets a compiler-synthesized **conversion operator** to a matching function pointer:

```cpp
#include <cstdlib>
#include <iostream>

int main() {
    // std::atexit expects: void (*func)()
    std::atexit([]() {
        std::cout << "Program is exiting...\n";
    });
    return 0;
}
```

### Under the hood: why `[]` converts, and `[x]` CANNOT

```
  1) Captureless lambda `[]() { ... }`
     ┌──────────────────────────────────────────────────────────┐
     │ struct __Lambda {                                        │
     │   void operator()() const { ... }                        │
     │   static void __trampoline() { __Lambda{}(); }           │
     │   operator void(*)() const noexcept { return &__tramp; } │
     │ };                                                       │
     └──────────────────────────────────────────────────────────┘
     Static function needs NO `this` pointer → valid C function pointer! ✅

  2) Capturing lambda `[x]() { ... }`
     ┌──────────────────────────────────────────────────────────┐
     │ struct __Lambda {                                        │
     │   int x;                      ◄── state requires `this`! │
     │   void operator()() const { ... }                        │
     │   // NO conversion operator to void(*)()!                │
     │ };                                                       │
     └──────────────────────────────────────────────────────────┘
     A plain void(*)() carries NO data pointer for `x` → COMPILE ERROR! ❌
```

That's why passing a capturing lambda `[x]() { ... }` to `std::atexit` fails to compile: a plain C function pointer is just a single code address with nowhere to pass the captured `x`!

> [!TIP]
> **Unary `+` trick:** Writing `auto fp = +[](int a, int b) { return a + b; };` forces a captureless lambda to immediately decay to its function pointer type `int(*)(int, int)`!

<details><summary><b>Real scenario: registering C driver / RTOS / OS callbacks</b></summary>

When interfacing with a C HAL or OS API like `std::atexit`, `std::signal`, or a C library `register_callback(void(*cb)(void* ctx), void* ctx)`:
- For stateless callbacks, pass a captureless lambda directly (`register_exit([]() { flush_logs(); })`).
- When state is needed with a C `void* user_data` callback, pass a captureless trampoline lambda as the function pointer and `this` as `user_data`:
  ```cpp
  register_callback([](void* ctx) {
      static_cast<CanDriver*>(ctx)->on_rx();
  }, this);
  ```

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Thinking `[=]` inside a member function copies the object's member variables | `[=]` captures the `this` **pointer** (not member copies!) — use C++17 `[*this]` or C++14 `[p = price]` for a safe copy |
| Capturing `[this]` in an async/callback lambda that may run after the object is destroyed | Capture `[*this]` (C++17) or a `std::shared_ptr` via `shared_from_this()` |
| Trying to pass a capturing lambda (`[x]() {}`) to a C API expecting a function pointer (`atexit`, `qsort`) | Only captureless `[]` lambdas convert to function pointers; use the C API's `void* user_data` trampoline pattern if state is needed |
| Expecting `[=]` to snapshot a `static` or global variable | Globals and `static`s are never captured — copy them explicitly via C++14 init-capture `[snap = g_val]` if you want a snapshot |

---

## Summary

- Globals and `static` variables are accessed directly without being captured.
- Inside member functions, `[this]` captures the `this` pointer (enabling member read/write without `mutable`); use C++17 `[*this]` or C++14 `[m = member]` when a safe by-value copy is needed.
- Lambdas can be freely nested inside other lambdas.
- Captureless (`[]`) lambdas implicitly convert to plain C function pointers via a compiler-generated conversion operator returning a `static` trampoline; capturing lambdas cannot.

---

## Check yourself

<details><summary>1. Inside a member function, does <code>[=]() { return price; }</code> store a copy of <code>float price</code> or a copy of the <code>this</code> pointer?</summary>

It stores a copy of the **`this` pointer** (`Product*`), NOT a copy of `price`! If the `Product` object is modified or destroyed before the lambda runs, the lambda reads the modified (or dangling!) object. (Use `[*this]` in C++17 or `[price = price]` in C++14 to copy the value.)

</details>

<details><summary>2. Why does <code>std::atexit([x]() { std::cout &lt;&lt; x; });</code> fail to compile, while <code>std::atexit([]() { std::cout &lt;&lt; "bye"; });</code> compiles?</summary>

`std::atexit` takes a raw C function pointer `void(*)()`, which is only a code address and has no room to store captured state `x`. Only captureless lambdas synthesize an implicit conversion operator to a function pointer.

</details>

<details><summary>3. Why did <code>price += taxedPrice;</code> inside <code>[basePrice, this](float tax)</code> compile without <code>mutable</code>?</summary>

Because `this` is a `Product*` pointer captured by value. Inside the `const` `operator()`, the pointer `this` cannot be reassigned, but modifying `*this` (`this->price`) through a non-const pointer is legal.

</details>

---

## Interview questions

<details><summary>How can a captureless C++ lambda be passed to a C function expecting a function pointer, and why can't a capturing lambda do the same?</summary>

For a captureless lambda (`[]`), the compiler synthesizes an implicit conversion operator returning a pointer to an internal `static` member function that invokes the lambda body. Because a `static` function needs no `this` pointer, it has the exact calling convention of a plain C function pointer. A capturing lambda stores per-instance state inside its closure object and therefore requires a `this` pointer, which cannot fit into a single C function pointer.

</details>

<details><summary>What is the difference between capturing <code>[this]</code> and <code>[*this]</code> (C++17) inside a member function?</summary>

`[this]` captures the object's pointer (`Class*`), so member accesses refer to the live object (zero copy cost, allows mutation, but risks a dangling pointer if the lambda outlives the object). `[*this]` copies the entire object by value into the closure (safe for async/multi-threaded callbacks, read-only unless `mutable`).

</details>

<details><summary>Why was implicit capture of <code>this</code> via <code>[=]</code> deprecated in C++20?</summary>

Because `[=]` looks like "capture everything safely by value," yet inside a member function it actually captured `this` **by pointer** (reference semantics!), causing frequent dangling-pointer bugs in asynchronous code. Writing `[=, this]` or `[=, *this]` makes pointer vs. copy ownership explicit.

</details>

<details><summary>How do you pass a stateful C++ object callback into a C API taking <code>void(*cb)(void* ctx)</code> and <code>void* ctx</code>?</summary>

Pass a **captureless** lambda as `cb` that `static_cast`s `ctx` back to the object pointer and invokes the member function, while passing `this` (or the object's address) as `ctx`.

</details>

---

## Related
- [Lambda Syntax & Closure Internals](02-Lambda-Syntax-and-Closure-Internals.md)
- [Capture By Reference & Default Captures](04-Capture-By-Reference-and-Default-Captures.md)
- [Generalized Lambda Capture](06-Generalized-Lambda-Capture.md)
- [Function Pointers](../02-Basic-Language-Facilities/12-Function-Pointers.md)
- [Type Conversions](../06-Operator-Overloading/06-Type-Conversions.md)
- [Static Members](../04-Classes-and-Objects/04-Static-Members.md)
