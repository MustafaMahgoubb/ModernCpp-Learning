---
tags: [cpp, cpp/basics, cpp/memory]
aliases: [References, Reference, Alias, Reference vs pointer, Pass by reference, Pass by value, Pass by address]
course: "02 - Basic Language Facilities"
videos: "11. Reference · 12. Reference Vs Pointer"
---

# References (and Reference vs Pointer)

> [!TIP]
> **TL;DR**: A reference is **another name (alias)** for an existing variable: `int& ref = x;`. It must be initialized, can never be null, and stays bound to the same variable forever. Use references to let a function modify the caller's variables (**pass by reference**) with normal syntax and no null checks. Use pointers when "no object" is a valid value or when you need to re-point.

**Contents**
1. What a reference is, in memory
2. Rules
3. Passing arguments: by value, by address, by reference
4. Why references are safer: no null
5. Reference vs pointer: when to use which

---

## Part 1: What a reference is, in memory

```cpp
int x = 10;
int& ref = x;       // ref is another name for x;  x is the "referent"
```

```
 identifiers        memory
   x   ──┐       ┌──────────┐
         ├─────► │   10     │  0x1000
   ref ──┘       └──────────┘
 two names, ONE memory location
```

```cpp
x = 20;     std::cout << ref;   // 20
ref = 30;   std::cout << x;     // 30
std::cout << &x << " " << &ref; // same address
```

Unlike a pointer, a reference isn't a separate object you can inspect: it has no address of its own and no `*` is needed to use it.

> [!NOTE]
> "A reference takes no memory" is the language-level view. When a reference is stored inside a struct or passed to a non-inlined function, the compiler usually implements it **as a pointer** under the hood. You just can't see or change that pointer.

---

## Part 2: Rules

**1. Must be initialized:**

```cpp
int& r;              // ❌ error: 'r' declared as reference but not initialized
```

**2. The initializer must be a variable (an lvalue), not a literal:**

```cpp
int& r = 10;         // ❌ error (except for const references, see the const note)
```

**3. Bound forever: assigning to it assigns to the referent:**

```cpp
int x = 10, y = 50;
int& ref = x;
ref = y;             // does NOT re-bind ref to y: copies y's value into x
std::cout << x;      // 50
```

**4. Never null.** There's no "reference to nothing".

---

## Part 3: Passing arguments: by value, by address, by reference

The course's swap example:

### Pass by value: doesn't work

```cpp
void Swap(int x, int y) {
    int temp = x; x = y; y = temp;     // swaps the COPIES
}
int a = 5, b = 6;
Swap(a, b);           // a = 5, b = 6: unchanged
```

```
 main: a = 5, b = 6            Swap: x = 5 → 6, y = 6 → 5    (copies, discarded on return)
```

### Pass by address: works, with pointer syntax

```cpp
void Swap(int* x, int* y) {
    int temp = *x; *x = *y; *y = temp;
}
Swap(&a, &b);         // a = 6, b = 5 ✅
```

### Pass by reference: works, with normal syntax

```cpp
void Swap(int& x, int& y) {
    int temp = x; x = y; y = temp;     // x IS a, y IS b
}
Swap(a, b);           // a = 6, b = 5 ✅
```

```
 main: a ◄── x (alias)          Swap modifies a and b directly
       b ◄── y (alias)
```

| | By value | By address | By reference |
|---|---|---|---|
| Parameter | `int x` | `int* x` | `int& x` |
| Call | `Swap(a, b)` | `Swap(&a, &b)` | `Swap(a, b)` |
| Inside | `x` | `*x` | `x` |
| Can modify caller's variable | ❌ | ✅ | ✅ |
| Copies the object | ✅ (costly for big objects) | ❌ (copies an address) | ❌ |
| Can receive "nothing" | — | ✅ `nullptr` | ❌ |

---

## Part 4: Why references are safer: no null

**With a pointer, the function must check for null:**

```cpp
void Print(int* ptr) {
    std::cout << *ptr << "\n";    // crashes if the caller passes nullptr
}
Print(nullptr);                   // compiles, crashes at runtime

void Print(int* ptr) {
    if (ptr != nullptr)           // every pointer function needs this
        std::cout << *ptr << "\n";
}
```

**With a reference, null is impossible, so no check is needed:**

```cpp
void Print(int& ref) {
    std::cout << ref << "\n";     // always valid
}
Print(nullptr);                   // ❌ compile error: can't bind a reference to nullptr
```

Problems move from **runtime crashes** to **compile errors**, and the function body stays simpler.

---

## Part 5: Reference vs pointer

| | Reference | Pointer |
|---|---|---|
| Initialization | **required** | optional (but do it) |
| Initializer | must be an lvalue (variable) | any address, `nullptr`, even a computed value |
| Can be null | ❌ never | ✅ |
| Re-binding | ❌ bound for life | ✅ can point elsewhere |
| Own storage / address | ❌ (same address as referent) | ✅ (it's a variable) |
| Access the value | `ref` | `*ptr` |
| Arithmetic | ❌ | ✅ `ptr + 1` |

**Use a reference when:**
- the function needs an object that **must exist** (most parameters: `const T&` for input, `T&` for output),
- you want normal syntax, e.g. operator overloading and range-for loops.

**Use a pointer when:**
- "no object" is a valid case (optional parameter → `nullptr`),
- it must be **re-pointed** (walking a linked list, iterating an array),
- you work with dynamic memory, C APIs, or hardware addresses.

> [!TIP]
> Most read-only parameters of non-trivial types should be `const T&`: no copy, no modification, and literals and temporaries are accepted. See [const with references](07-const-Qualifier.md).

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| `ref = y;` expecting ref to now refer to `y` | References can't be re-bound; use a pointer |
| Returning a reference to a local variable | Return by value |
| Passing large objects by value | `const T&` |
| Pointer parameter without a null check | Check, or use a reference if null isn't valid |

## Summary

- A reference is an alias: same object, another name, no `*` needed.
- Must be initialized with a variable; never null; never re-bound.
- Pass by reference to modify the caller's variables or avoid copies.
- References for "must exist"; pointers for "may be absent" or "may change target".

---

## Check yourself

<details>
<summary>1. <code>int a = 1, b = 2; int& r = a; r = b; r = 3;</code> What are <code>a</code> and <code>b</code>?</summary>

`a = 3`, `b = 2`. `r` always refers to `a`; `r = b` copied 2 into `a`, then `r = 3` set `a` to 3.

</details>

<details>
<summary>2. Why doesn't a function taking <code>int&</code> need a null check?</summary>

A reference can't be null; the compiler refuses to bind it to `nullptr`, so it always refers to a valid object (unless created from an already-invalid pointer, which is itself undefined behavior).

</details>

<details>
<summary>3. Can you have an array of references or a reference to a reference?</summary>

No. References aren't objects, so arrays of them, pointers to them and references to references aren't allowed (`std::reference_wrapper` exists for storing references in containers).

</details>

## Interview questions

<details>
<summary>What are the differences between a pointer and a reference?</summary>

A reference must be initialized, can't be null, can't be re-seated, has no address of its own and is used without dereferencing. A pointer is an object holding an address: it can be uninitialized, null, re-pointed, used in arithmetic, and must be dereferenced with `*`.

</details>

<details>
<summary>When would you choose a pointer over a reference?</summary>

When the absence of an object is meaningful (optional argument → `nullptr`), when the target must change (iterating, linked structures), for dynamically allocated memory ownership (preferably smart pointers), C interop and memory-mapped hardware.

</details>

<details>
<summary>How are references implemented?</summary>

The standard doesn't say. Typically a reference that needs storage (member, parameter of a non-inlined function) is compiled as a pointer that's automatically dereferenced; a local reference is often optimized away completely.

</details>

<details>
<summary>What is a dangling reference?</summary>

A reference whose referent has been destroyed, e.g. returning `int&` to a local variable, or a reference to an element of a vector that later reallocated. Using it is undefined behavior.

</details>

---

## Related
- [Pointers](05-Pointers.md)
- [The const Qualifier](07-const-Qualifier.md)
- [Functions Basics](04-Functions-Basics.md)
