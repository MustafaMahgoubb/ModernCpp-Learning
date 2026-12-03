---
tags: [cpp, cpp/basics]
aliases: [const, const qualifier, Pointer to const, Const pointer, const reference, Magic numbers]
course: "02 - Basic Language Facilities"
videos: "13. The const Qualifier · 14. const Qualifier & Compound Types"
---

# The `const` Qualifier

> [!TIP]
> **TL;DR**: `const` makes a variable read-only; it must be initialized, and the compiler rejects any modification. It replaces C `#define` constants (typed, scoped, debuggable). With pointers, **read right to left**: `const int* p` = pointer to a const int (can't modify `*p`), `int* const p` = const pointer (can't re-point). A **`const T&` parameter** is the standard way to pass objects you only read: no copy, no modification, and it even accepts literals.

**Contents**
1. The problem: magic numbers and macros
2. `const` variables
3. `const` with pointers
4. `const` with references
5. `const` in function parameters

---

## Part 1: The problem: magic numbers and macros

```cpp
float area = 3.141f * radius * radius;
float circumference = 2 * 3.141f * radius;
```

- `3.141` is a **magic number**: a literal whose meaning a reader must guess.
- It's **repeated**; changing it means finding every copy, and missing one causes bugs.

A plain variable fixes readability but anyone can change it by accident:

```cpp
float PI = 3.141f;
PI = 3;           // compiles: accidental bug
```

The C solution, `#define PI 3.141f`, has its own problems: no type, no scope (visible everywhere after the `#define`), and it's text substitution invisible to the debugger.

---

## Part 2: `const` variables

```cpp
const float PI = 3.141f;
float area = PI * radius * radius;
PI = 3;           // ❌ error: assignment of read-only variable 'PI'
const int MAX;    // ❌ error: uninitialized 'const MAX'
```

| | `#define PI 3.141f` | `const float PI = 3.141f;` |
|---|---|---|
| Type-checked | ❌ text | ✅ `float` |
| Scope | none: from `#define` to end of file | normal: block, namespace, class |
| Visible in debugger | ❌ | ✅ |
| Can be modified | — | ❌ compile error |

Convention (from the course): UPPERCASE names for constants. Many modern style guides use `kPi` or plain names instead; pick one and be consistent.

> [!TIP]
> For values known at compile time, C++11 [`constexpr`](../08-More-Cpp-Goodies/README.md) is even stronger: guaranteed to be computed by the compiler.

---

## Part 3: `const` with pointers

### Rule 1: a pointer to a `const` variable must be a pointer to const

```cpp
const int CHUNK = 512;
int* p = &CHUNK;          // ❌ error: would allow *p = 0, modifying a constant
const int* p = &CHUNK;    // ✅
*p = 0;                   // ❌ error: assignment of read-only location
```

### Read declarations right to left

```
 const int* p        →  p is a pointer (*) to an int that is const
 int* const p        →  p is a const pointer (*) to an int
 const int* const p  →  p is a const pointer to a const int
```

| Declaration | Change `*p` (the value)? | Change `p` (the address)? |
|---|---|---|
| `int* p` | ✅ | ✅ |
| `const int* p` (same as `int const* p`) | ❌ | ✅ |
| `int* const p = &x;` | ✅ | ❌ (must be initialized) |
| `const int* const p = &x;` | ❌ | ❌ |

```
 const int* p = &x;                       int* const p = &x;

 p ──► ┌────────┐                         p ══► ┌────────┐
       │ x = 10 │  read-only through p     ║    │ x = 10 │  writable through p
       └────────┘                         fixed └────────┘
 p can point elsewhere                    p can't point elsewhere
```

### A pointer to const preserves const, even for non-const variables

```cpp
int x = 5;
const int* p = &x;   // allowed: adding const is always safe
*p = 10;             // ❌ error, even though x itself isn't const
x = 10;              // ✅ x can still be changed directly
```

`const int*` means "I promise not to modify it **through this pointer**", not "the value never changes".

---

## Part 4: `const` with references

A plain reference must bind to a variable. A **`const` reference** can also bind to a **literal or temporary**:

```cpp
int& r1 = 10;          // ❌ error: cannot bind non-const lvalue reference to an rvalue
const int& r2 = 10;    // ✅
```

> [!NOTE]
> The course says this works because a const reference "doesn't require any address". What actually happens: the compiler creates a hidden **temporary** `int` holding 10 and binds `r2` to it, extending the temporary's lifetime to match `r2`. It's safe because nobody can modify it through a `const` reference.

```
 const int& r2 = 10;

 r2 ──► ┌─────────────────┐
        │ (temporary) 10  │  created by the compiler, lives as long as r2
        └─────────────────┘
```

---

## Part 5: `const` in function parameters

### Pointer parameter: prevent accidental modification

```cpp
void Print(const int* ptr) {
    std::cout << *ptr << "\n";
    *ptr = 1000;           // ❌ caught at compile time
}
```

### Reference parameter: the common C++ idiom

```cpp
void Print(int& ref)        { ref = 1000; }    // can modify the caller's variable (maybe by accident)
void Print(const int& ref)  { std::cout << ref; }   // ✅ read-only, no copy
```

`const T&` gives three benefits at once:

| Parameter | Copies the argument | Can modify caller's object | Accepts a literal / temporary |
|---|---|---|---|
| `T x` | ✅ (costly for big objects) | ❌ | ✅ |
| `T& x` | ❌ | ✅ | ❌ (`Print(3)` fails) |
| `const T& x` | ❌ | ❌ | ✅ (`Print(3)` works) |

```cpp
void Print(const std::string& s);
Print(name);            // no copy of the string
Print("hello");         // a temporary string is created and bound
```

Why a reference rather than a `const` pointer? Simpler syntax, no null case, and it works naturally with objects and operators.

> [!TIP]
> For small built-in types (`int`, `double`, pointers) pass **by value** (`void f(int x)`): copying 4–8 bytes is as cheap as passing an address. Use `const T&` for strings, vectors and classes.

<details>
<summary><b>Real scenario: const in embedded code</b></summary>

```cpp
const uint8_t kSineTable[256] = { ... };     // const global → placed in flash/.rodata, not RAM

const volatile uint32_t* const STATUS_REG =  // read-only hardware register:
    reinterpret_cast<const volatile uint32_t*>(0x40001000);
//  const volatile → we may not write it, but hardware may change it
//  * const        → the pointer itself never changes
```

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| `#define` for constants | `const` / `constexpr` |
| Confusing `const int*` and `int* const` | Read right to left |
| `void f(std::string s)` for read-only input | `const std::string& s` |
| `void f(int& x)` called with a literal | `const int&`, or by value for small types |

## Summary

- `const` = read-only, must be initialized, enforced at compile time.
- Better than macros: typed, scoped, debuggable.
- `const T*` → can't change the value through it. `T* const` → can't re-point it.
- `const T&` binds to anything (including temporaries) and is the default for read-only object parameters.

---

## Check yourself

<details>
<summary>1. Which lines compile? <code>int x = 1, y = 2; const int* a = &x; int* const b = &x; a = &y; *a = 3; b = &y; *b = 3;</code></summary>

`a = &y;` ✅, `*a = 3;` ❌, `b = &y;` ❌, `*b = 3;` ✅.

</details>

<details>
<summary>2. Why can <code>const int&</code> bind to <code>10</code> but <code>int&</code> can't?</summary>

Binding a non-const reference to a temporary would let you modify a value that's about to disappear, which is almost always a bug. With `const`, the compiler creates a temporary, extends its lifetime, and you can only read it.

</details>

<details>
<summary>3. <code>int x = 5; const int* p = &x; x = 7;</code> What is <code>*p</code>?</summary>

7. `const` restricts access through `p`, it doesn't freeze `x`.

</details>

## Interview questions

<details>
<summary>What's the difference between <code>const int*</code>, <code>int const*</code> and <code>int* const</code>?</summary>

`const int*` and `int const*` are the same: a pointer to a const int; the pointer can change, the value can't be changed through it. `int* const` is a const pointer to a (non-const) int; it must be initialized and can't point elsewhere, but the value can be changed.

</details>

<details>
<summary>Why prefer <code>const</code> over <code>#define</code>?</summary>

`const` objects have a type (checked by the compiler), obey scope rules, are visible in the debugger and can't produce text-substitution bugs. Macros have none of those properties.

</details>

<details>
<summary>Why pass by <code>const&</code>?</summary>

It avoids copying the argument, guarantees the function won't modify it, and accepts lvalues, rvalues and literals alike. It's the default for passing non-trivial objects that are only read.

</details>

<details>
<summary>Can you modify a <code>const</code> variable with <code>const_cast</code>?</summary>

You can cast away `const` from a pointer/reference, but writing through it to an object that was originally declared `const` is undefined behavior (it may be in read-only memory, or the compiler may have used the constant value directly). `const_cast` is only safe when the original object wasn't `const`.

</details>

---

## Related
- [Pointers](05-Pointers.md)
- [References](06-References.md)
- [auto](08-auto.md)
- [Inline Functions vs Macros](11-Inline-Functions-vs-Macros.md)
