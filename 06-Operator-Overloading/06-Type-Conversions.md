---
tags: [cpp, cpp/operators, cpp/casts]
aliases: [Type conversions, Casting, static_cast, reinterpret_cast, const_cast, C-style cast, Converting constructor, explicit, Conversion operator, operator int]
course: "06 - Operator Overloading"
videos: "8. Type Conversions I (Basics) · 9. Type Conversions II (Primitive to User Type) · 10. Type Conversions III (User to Primitive Type)"
---

# Type Conversions

> [!TIP]
> **TL;DR**: Conversions happen **implicitly** (by the compiler) or **explicitly** (casts). Between built-in types, prefer the C++ casts over C-style `(T)x`: `static_cast` (related types, checked at compile time), `reinterpret_cast` (reinterpret bits/addresses, keeps `const`), `const_cast` (add/remove `const`), [`dynamic_cast`](../09-Object-Oriented-Programming/09-RTTI-typeid-and-dynamic_cast.md) (checked downcasts). **Primitive → class**: a single-argument constructor is a *converting constructor* and is used implicitly unless marked **`explicit`**. **Class → primitive**: a **conversion operator** `operator int() const`, also markable `explicit` (C++11).

| Conversion | Mechanism |
|---|---|
| basic → basic | implicit rules, or casts |
| basic → user-defined | converting constructor `Integer(int)` |
| user-defined → basic | conversion operator `operator int()` |
| user-defined → user-defined | either of the two above |

**Contents**
1. Basic ↔ basic: implicit conversions and their traps
2. The C++ cast operators
3. Primitive → user-defined: converting constructors
4. `explicit` constructors
5. User-defined → primitive: conversion operators

---

## Part 1: Basic ↔ basic: implicit conversions and their traps

```cpp
int a = 5, b = 2;
float f = a;          // implicit int → float: fine
float g = a / b;      // 2, not 2.5!
```

`a / b` is **integer division** (both operands are `int`), giving `2`; only then is the result converted to `float`. (MSVC warns: *conversion from 'int' to 'float', possible loss of data*.) Fix: convert one operand **before** dividing:

```cpp
float h = (float)a / b;                 // C-style cast: 2.5
float k = static_cast<float>(a) / b;    // C++ cast:     2.5 ✅ preferred
```

---

## Part 2: The C++ cast operators

### `static_cast<T>(x)`: conversions that make sense
Numeric conversions, related pointer types (up/down a class hierarchy), `void*` → `T*`, calling conversion constructors/operators. **Checked at compile time**:

```cpp
int a = 5;
char* p = (char*)&a;                    // C-style: compiles, silently
char* q = static_cast<char*>(&a);       // ❌ error: invalid 'static_cast' from type 'int*' to type 'char*'
```

### `reinterpret_cast<T>(x)`: "treat these bits as another type"
For unrelated pointer types and pointer ↔ integer. Used for hardware registers, byte-level buffers and C APIs. **You** take responsibility:

```cpp
char* bytes = reinterpret_cast<char*>(&a);                          // view an int's bytes
volatile uint32_t* reg = reinterpret_cast<volatile uint32_t*>(0x40021000);   // memory-mapped register
```

Unlike a C-style cast, it **doesn't remove `const`**:

```cpp
const int x = 1;
int* p1 = (int*)&x;                      // C-style: compiles, const silently dropped
int* p2 = reinterpret_cast<int*>(&x);    // ❌ error: casts away qualifiers
```

### `const_cast<T>(x)`: add or remove `const` (only that)

```cpp
const int* cp = &value;
int* p = const_cast<int*>(cp);    // compiles; writing through p is OK only if value
                                  // wasn't originally declared const
```

Typical use: calling an old C API that takes `char*` but doesn't modify it.

### Why avoid C-style casts
A C-style cast silently tries `const_cast`, `static_cast`, then `reinterpret_cast` (and combinations), so it can do something far more dangerous than intended, and it's impossible to search for. The named casts state the intent, are checked, and are easy to `grep`.

| Cast | Checked | Typical use |
|---|---|---|
| `static_cast` | compile time | numeric conversions, hierarchy casts, `void*` |
| `reinterpret_cast` | barely | unrelated pointers, addresses, hardware |
| `const_cast` | only const/volatile | legacy APIs |
| `dynamic_cast` | **runtime** | safe downcasts ([Section 09](../09-Object-Oriented-Programming/09-RTTI-typeid-and-dynamic_cast.md)) |
| `(T)x` | no | avoid in C++ |

> [!TIP]
> The best cast is no cast: frequent casting usually means the types are wrong.

---

## Part 3: Primitive → user-defined: converting constructors

```cpp
class Integer {
public:
    Integer(int value);      // a constructor callable with ONE argument = converting constructor
};

Integer a1(5);               // explicit call
Integer a2 = 5;              // implicit: compiler calls Integer(5)
Integer a3 = "abc";          // ❌ error: no constructor taking const char*

void Print(Integer a);       // also with const Integer&
Print(5);                    // implicit: Integer(5) created for the parameter

a1 = 7;                      // implicit: Integer(7) temporary, then move assignment
```

The last line, traced in the debugger:

```
 a1 = 7;
   1. Integer(int)            build a temporary from 7
   2. operator=(Integer&&)    it's an rvalue → move assignment
   3. ~Integer()              temporary destroyed
```

`Integer a2 = 5;` is **initialization** (one constructor call), `a1 = 7;` is **assignment** (three calls). See [Initialization vs Assignment](07-Initialization-vs-Assignment-and-Member-Initializer-List.md).

---

## Part 4: `explicit` constructors

Implicit conversions can be surprising:

```cpp
class Buffer {
public:
    Buffer(int size);        // allocates 'size' bytes
};
void Send(const Buffer& b);
Send(42);                    // compiles: sends a NEW 42-byte buffer. Was that intended?
```

Mark single-argument constructors `explicit` to forbid implicit use:

```cpp
class Integer {
public:
    explicit Integer(int value);
};

Integer a1(5);     // ✅ direct initialization
Integer a4{5};     // ✅
Integer a2 = 5;    // ❌ error: conversion from 'int' to non-scalar type 'Integer' requested
Print(5);          // ❌ error: could not convert '5' from 'int' to 'Integer'
a1 = 7;            // ❌ error
Print(Integer(5)); // ✅ explicit is fine
```

> [!TIP]
> Make single-argument constructors `explicit` by default. Leave it off only for thin wrapper types where implicit conversion is the point (the course's `Integer`, `std::string` from `const char*`).

---

## Part 5: User-defined → primitive: conversion operators

```cpp
Integer a(5);
int x = a;          // ❌ error: cannot convert 'Integer' to 'int'
```

Add a **conversion operator**: `operator` + target type, **no return type, no parameters**:

```cpp
class Integer {
public:
    operator int() const { return *m_pInt; }    // const: converting doesn't modify
};

int x = a;                       // ✅ implicit: a.operator int()
int y = static_cast<int>(a);     // ✅ explicit also works (but redundant here)
```

Implicit conversion operators can fire where you didn't expect (`a + 3.5`, `if (a)`, overload resolution surprises). C++11 allows `explicit` here too:

```cpp
explicit operator int() const { return *m_pInt; }

int x = a;                       // ❌ error: cannot convert 'Integer' to 'int' in initialization
int y = static_cast<int>(a);     // ✅ only explicit casts
```

> [!NOTE]
> `explicit operator bool()` is special: it still converts implicitly in **conditions** (`if (ptr)`, `while (stream)`, `!x`, `&&`), but not in arithmetic or assignments. That's how `std::unique_ptr` and streams work in `if` statements safely.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| `int / int` assigned to a float | Cast an operand before dividing |
| C-style casts hiding dangerous conversions | Named C++ casts |
| `reinterpret_cast` to "convert" values | It reinterprets bits; use `static_cast` for value conversions |
| Writing through a `const_cast` pointer to a truly const object | Undefined behavior |
| Implicit converting constructors causing surprise conversions | `explicit` |
| Implicit `operator int()` / `operator bool()` | `explicit` |

## Summary

- `static_cast`: checked, sensible conversions. `reinterpret_cast`: raw reinterpretation, keeps const. `const_cast`: const only. `dynamic_cast`: runtime-checked downcast.
- Avoid C-style casts.
- Single-argument constructors convert primitive → class implicitly unless `explicit`.
- `operator T() const` converts class → `T`; can be `explicit` since C++11.

---

## Check yourself

<details>
<summary>1. <code>double d = 7 / 2;</code> What's <code>d</code>?</summary>

3.0: integer division happens first.

</details>

<details>
<summary>2. With <code>explicit Integer(int)</code>, which compile: <code>Integer a(1);</code> <code>Integer b = 1;</code> <code>Integer c{1};</code> <code>Integer d = Integer(1);</code>?</summary>

All except `Integer b = 1;` (copy initialization needs an implicit conversion).

</details>

<details>
<summary>3. Why can't <code>static_cast</code> convert <code>int*</code> to <code>char*</code> when a C-style cast can?</summary>

`int` and `char` are unrelated pointee types, so the conversion isn't a "sensible" static conversion. A C-style cast falls back to `reinterpret_cast` silently.

</details>

## Interview questions

<details>
<summary>Explain the four C++ cast operators.</summary>

`static_cast`: compile-time checked conversions between related types (numeric, up/downcasts without runtime check, `void*`). `dynamic_cast`: runtime-checked conversion in polymorphic hierarchies, returns null or throws on failure. `const_cast`: adds or removes cv-qualifiers only. `reinterpret_cast`: reinterprets bit patterns between unrelated pointer/integer types, implementation-defined and unchecked.

</details>

<details>
<summary>What does the <code>explicit</code> keyword do?</summary>

On a constructor: prevents its use for implicit conversions and copy-initialization. On a conversion operator (C++11): prevents implicit conversion; only explicit casts (and, for `bool`, contextual conversions like `if`) use it.

</details>

<details>
<summary>Why are C-style casts discouraged?</summary>

They try several cast kinds silently and can strip `const` or reinterpret unrelated types without any warning, hiding bugs. They're also hard to find in code. Named casts express intent and are checked by the compiler.

</details>

<details>
<summary>What is a converting constructor?</summary>

A non-explicit constructor that can be called with a single argument. The compiler can use it implicitly to convert that argument's type into the class type, e.g. when passing arguments, initializing with `=`, or assigning.

</details>

---

## Related
- [Initialization vs Assignment & Member Initializer List](07-Initialization-vs-Assignment-and-Member-Initializer-List.md)
- [Global Overloads (implicit conversion of operands)](03-Global-Overloads-Stream-Operators-and-friend.md)
- [Upcasting, Downcasting & Object Slicing](../09-Object-Oriented-Programming/08-Upcasting-Downcasting-and-Object-Slicing.md)
- [RTTI: typeid & dynamic_cast](../09-Object-Oriented-Programming/09-RTTI-typeid-and-dynamic_cast.md)
