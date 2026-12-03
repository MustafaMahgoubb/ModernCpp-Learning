---
tags: [cpp, cpp/basics, cpp/functions]
aliases: [Function overloading, Overloading, Name mangling, extern "C", Static polymorphism, Overload resolution]
course: "02 - Basic Language Facilities"
videos: "18. Function Overloading"
---

# Function Overloading, Name Mangling & `extern "C"`

> [!TIP]
> **TL;DR**: Several functions can share one name if their **parameter lists differ** (number, types, or `const` on what a pointer/reference points to). The compiler picks the right one from the arguments at **compile time** (static polymorphism). The return type doesn't count. To give each overload a unique name for the linker, the compiler **mangles** names (`Add(int,int)` → `_Z3Addii`). `extern "C"` turns mangling off so C code (or other languages) can call the function.

**Contents**
1. The problem: one behavior, many names
2. Overloading
3. What counts as "different"
4. How the compiler chooses
5. Name mangling
6. `extern "C"`

---

## Part 1: The problem: one behavior, many names

```cpp
int Add(int a, int b) { return a + b; }

double r = Add(3.1, 6.2);   // compiles with a WARNING: conversion from double to int,
                            // possible loss of data → r = 9, not 9.3
```

Adding a second function `AddDouble(double, double)` works, but then callers must remember a different name for **the same behavior** (`AddInt`, `AddDouble`, `AddFloat`...).

---

## Part 2: Overloading

Give them the same name:

```cpp
int    Add(int a, int b)       { return a + b; }
double Add(double a, double b) { return a + b; }

Add(3, 5);        // → Add(int, int)
Add(3.1, 6.2);    // → Add(double, double)
```

The compiler looks at the **arguments at the call** and picks the matching function. One name for one behavior, multiple implementations. Since it's decided at compile time, it's called **static (compile-time) polymorphism**.

---

## Part 3: What counts as "different"

| Change | Overloads? |
|---|---|
| Number of parameters: `f(int)` vs `f(int, int)` | ✅ |
| Parameter types: `f(int)` vs `f(float)` | ✅ |
| `const` on what a pointer/reference refers to: `f(int*)` vs `f(const int*)`, `f(int&)` vs `f(const int&)` | ✅ |
| Only the **return type**: `int f(int)` vs `double f(int)` | ❌ error (*ambiguating new declaration*) |
| Only parameter **names**: `f(int a)` vs `f(int b)` | ❌ same function (*redefinition*) |
| Top-level `const` on a by-value parameter: `f(int)` vs `f(const int)` | ❌ same function (*redefinition*) |
| `const` qualifier on **member functions** | ✅ (Section 04) |

Why the `const` pointer case works but top-level `const` doesn't:

```cpp
void Print(int* p);            // ①
void Print(const int* p);      // ② different: what p points to is const

int x = 5;          Print(&x);   // → ① (exact match)
const int y = 5;    Print(&y);   // → ② (only ② accepts a const int*)
```

For a by-value `const int` parameter, the caller's argument is copied anyway, so `const` only restricts the function body; callers can't tell the difference.

---

## Part 4: How the compiler chooses

For each candidate, the compiler ranks how well each argument converts:

```
 1. Exact match           int → int,  T → const T&,  array → pointer
 2. Promotion             char/short → int,  float → double
 3. Standard conversion   int → double,  double → int,  int → long
 4. User-defined          via constructors / conversion operators
```

The best match wins. If two candidates tie, the call is **ambiguous**:

```cpp
int    Add(int, int);
double Add(double, double);

Add(5, 2.5);     // ❌ error: call of overloaded 'Add(int, double)' is ambiguous
                 //    each candidate needs one conversion: a tie
```

Fix with an explicit argument type: `Add(5.0, 2.5)`.

---

## Part 5: Name mangling

The linker only sees **names**. If two functions are both called `Add`, it can't tell them apart. So the compiler **encodes the parameter types into the symbol name**: name mangling.

Real names from GCC (`nm program`):

| Source | Mangled symbol (GCC/Clang, Itanium ABI) |
|---|---|
| `int Add(int, int)` | `_Z3Addii` |
| `double Add(double, double)` | `_Z3Adddd` |
| `void Print(int*)` | `_Z5PrintPi` |
| `void Print(const int*)` | `_Z5PrintPKi` |
| `extern "C" void PrintC(int)` | `PrintC` ← not mangled |

```
 _Z  3Add  i i
 │   │     └┴─ parameter types: int, int
 │   └──────── name length + name
 └──────────── "mangled C++ name"
```

Decode with `c++filt`: `echo _Z5PrintPKi | c++filt` → `Print(int const*)`.

> [!NOTE]
> The course generates a **linker map file** in Visual Studio (Linker → Debugging → Generate Map File) to see MSVC's mangled names, which look different (`?Add@@YAHHH@Z`). **Mangling isn't standardized**: each compiler family has its own scheme, which is one reason C++ libraries built by different compilers can't always be linked together.

---

## Part 6: `extern "C"`

### ① The problem
C has no overloading and no mangling: a C function `Print` has the symbol `Print`. Code in C (or Python, Rust, etc. through a C interface) can't call `_Z5PrintPi`.

### ② The solution
`extern "C"` tells the C++ compiler: use C naming (no mangling) for this function.

```cpp
extern "C" void Print(int x);          // single function

extern "C" {                           // a block of functions
    void Print(int x);
    int  Add(int a, int b);
}
```

Rules:
- Only **one** function of an overload set can be `extern "C"` (two `Print` symbols would collide).
- Applies to global functions and variables, not member functions.
- The function body is still C++: it can use classes, templates, etc. inside.

### ③ Declaration and definition must agree
```
 math.h:    extern "C" void Print(int);   → calls are generated as "Print"
 math.cpp:  void Print(int x) { ... }     → defined as "_Z5Printi" (mangled!)
 result:    ❌ linker error: undefined reference to `Print'
```

Fix: **include the header in the `.cpp`** that defines the function. The compiler then sees the `extern "C"` declaration first and applies it to the definition too. No need to repeat `extern "C"` there.

### ④ Headers shared by C and C++

```cpp
// sensor_hal.h: usable from C and C++
#ifdef __cplusplus
extern "C" {
#endif

int  Hal_ReadTemperature(void);
void Hal_SetLed(int on);

#ifdef __cplusplus
}
#endif
```

`__cplusplus` is defined only by C++ compilers, so a C compiler never sees `extern "C"` (which it wouldn't understand). This pattern is everywhere in vendor SDKs, RTOS APIs and drivers written in C and called from C++.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Overloading on return type only | Use different names or parameters |
| Ambiguous call with mixed argument types | Make argument types explicit |
| `extern "C"` on the declaration but the `.cpp` doesn't include the header | Include the header in the defining `.cpp` |
| Two overloads marked `extern "C"` | Only one can be |
| C header included in C++ without `extern "C"` → "undefined reference" to C functions | Wrap with the `__cplusplus` guard |

## Summary

- Overloads = same name, different parameter lists. Chosen at compile time from the arguments.
- Return type doesn't count; `const` on pointed-to/referred-to types does.
- Name mangling encodes parameter types into symbol names for the linker.
- `extern "C"` disables mangling for C/foreign-language interop; use the `__cplusplus` guard in shared headers.

---

## Check yourself

<details>
<summary>1. Do <code>void f(int)</code> and <code>void f(const int)</code> overload?</summary>

No, they're the same function (top-level const on a by-value parameter is ignored in the signature): redefinition error.

</details>

<details>
<summary>2. Why can't you overload on return type alone?</summary>

The call `f(5);` (or `x = f(5)` with conversions) doesn't tell the compiler which return type you want. Overload resolution uses only the arguments.

</details>

<details>
<summary>3. A C++ program calls a C library function and gets "undefined reference to `_Z9uart_initv`". What's wrong?</summary>

The C header was included without `extern "C"`, so the C++ compiler looked for a mangled name, while the C library exports plain `uart_init`. Wrap the include/declarations in `extern "C"`.

</details>

## Interview questions

<details>
<summary>What is function overloading and how does the compiler resolve it?</summary>

Defining several functions with the same name but different parameter lists. At each call, the compiler collects candidates with that name, ranks argument conversions (exact match, promotion, standard conversion, user-defined) and picks the unique best one; otherwise the call is ambiguous. It's resolved entirely at compile time.

</details>

<details>
<summary>What is name mangling and why is it needed?</summary>

The compiler encodes extra information (namespaces, classes, parameter types, qualifiers) into symbol names so that overloads, functions in different namespaces and member functions get unique names for the linker. The scheme is compiler-specific (Itanium ABI for GCC/Clang, MSVC's own).

</details>

<details>
<summary>What does <code>extern "C"</code> do? Why is it needed?</summary>

It gives a function C language linkage: no name mangling and C calling conventions, so it can be called from C or other languages via a C ABI, and so C++ code can link against C libraries. Only one overload can have C linkage.

</details>

<details>
<summary>Is overloading a form of polymorphism?</summary>

Yes, compile-time (static/ad-hoc) polymorphism: one name, multiple implementations, selected by the compiler from the argument types. Runtime polymorphism uses virtual functions.

</details>

---

## Related
- [Functions Basics](04-Functions-Basics.md)
- [The const Qualifier](07-const-Qualifier.md)
- [Namespaces](13-Namespaces.md)
- [Virtual Functions & Polymorphism](../09-Object-Oriented-Programming/04-Virtual-Functions-and-Polymorphism.md)
