---
tags: [cpp, cpp/basics, cpp/memory]
aliases: [Pointers, Pointer, Address-of operator, Dereference, nullptr, NULL, void pointer]
course: "02 - Basic Language Facilities"
videos: "10. Pointers"
---

# Pointers

> [!TIP]
> **TL;DR**: A pointer is a variable that holds a **memory address**. `&x` gives the address of `x`; `*p` reads or writes the value at the address in `p` (**dereference**). The pointer's type must match what it points to (`void*` can hold any address but can't be dereferenced). Always initialize pointers; use **`nullptr`** (C++11) for "points to nothing", and never dereference a null or garbage pointer.

**Contents**
1. What a pointer is, in memory
2. Declaring pointers
3. `&` and `*`
4. Type rules and `void*`
5. Null pointers: `NULL` vs `nullptr`

---

## Part 1: What a pointer is, in memory

```cpp
int x = 10;
int* ptr = &x;
```

```
 address      memory
          ┌──────────────┐
 0x1000   │ x   = 10     │ ◄─────┐
          ├──────────────┤       │
 0x1008   │ ptr = 0x1000 │ ──────┘   ptr is a variable too: it has its own address (0x1008)
          └──────────────┘           and its own size (8 bytes on 64-bit, 4 on 32-bit)
```

A pointer lets you **indirectly** read and modify another variable, which is how functions can change the caller's variables, and how heap memory and arrays are accessed.

---

## Part 2: Declaring pointers

```cpp
int* p1;                 // pointer to int (uninitialized: garbage address!)
int* p2 = nullptr;       // pointer to int, points to nothing
int *p3, *p4;            // two pointers: each name needs its own *
int *p5, p6;             // ❌ trap: p5 is int*, p6 is a plain int
```

The `*` belongs to the **name**, not the type. Declare one pointer per line to avoid the trap.

---

## Part 3: `&` and `*`

| Operator | Name | In a declaration | In an expression |
|---|---|---|---|
| `&` | address-of | declares a [reference](06-References.md) | `&x` → the address of `x` |
| `*` | dereference / indirection | declares a pointer | `*p` → the object at the address in `p` |

```cpp
int x = 10;
int* ptr = &x;

std::cout << &x  << "\n";   // 0x7ffd...  address of x
std::cout << ptr << "\n";   // 0x7ffd...  same address
std::cout << *ptr << "\n";  // 10         value at that address

*ptr = 5;                   // WRITE through the pointer
std::cout << x << "\n";     // 5          x changed indirectly

int y = *ptr;               // READ through the pointer → y = 5
```

```
 *ptr = 5;

 ptr = 0x1000 ──► 0x1000 ┌──────────┐
                         │ x = 10→5 │
                         └──────────┘
```

---

## Part 4: Type rules and `void*`

The pointer type must match the object's type:

```cpp
int x = 10;
float* pf = &x;     // ❌ error: cannot convert 'int*' to 'float*'
```

The type tells the compiler **how many bytes to read** and **how to interpret them** when dereferencing. Reading an `int`'s 4 bytes as a `float` would give a meaningless number.

`void*` can hold the address of **any** object, but can't be dereferenced; you must cast it back to the right type first:

```cpp
void* pv = &x;                        // OK
std::cout << *pv;                     // ❌ error: void* can't be dereferenced
int* pi = static_cast<int*>(pv);      // ✅ back to the real type
```

`void*` appears in C APIs (`malloc`, `memcpy`, thread arguments, callbacks' user data). C++ code rarely needs it.

---

## Part 5: Null pointers: `NULL` vs `nullptr`

A pointer that points to nothing is a **null pointer**. Initialize pointers you can't point anywhere yet with `nullptr`:

```cpp
int* ptr = nullptr;     // C++11
int* old = NULL;        // C / pre-C++11: a macro, usually 0
```

**Why `nullptr` is better:** `NULL` is just the integer `0`, which confuses overloading:

```cpp
void f(int);
void f(int*);

f(NULL);      // calls f(int) (or is ambiguous): NULL is an integer!
f(nullptr);   // calls f(int*) ✅: nullptr has its own type, std::nullptr_t
```

### Never dereference a null pointer

```cpp
int* ptr = nullptr;
int v = *ptr;      // ❌ read access violation / Segmentation fault
*ptr = 5;          // ❌ write access violation / Segmentation fault
```

Address 0 is deliberately left unmapped by the OS, so the CPU faults. Formally it's undefined behavior. Check before dereferencing when null is possible:

```cpp
if (ptr != nullptr) {    // or simply: if (ptr)
    std::cout << *ptr;
}
```

> [!NOTE]
> Visual Studio (course) reports "Exception thrown: read access violation". On Linux the program is killed with **Segmentation fault (core dumped)**. On a microcontroller without an MMU, address 0 may be valid memory (often the vector table), so a null write can silently corrupt it.

<details>
<summary><b>Extra: pointers and arrays (preview)</b></summary>

An array's name converts to a pointer to its first element, and adding 1 to a pointer moves it by **one element** (`sizeof(T)` bytes), not one byte:

```cpp
int arr[3] = {10, 20, 30};
int* p = arr;           // &arr[0]
std::cout << *(p + 1);  // 20  (address + 4 bytes)
p++;                    // now points at arr[1]
```

This is how the [range-based for loop](09-Range-Based-For-Loop.md) works on arrays underneath, and how dynamic arrays are accessed in [Section 03](../03-Memory-Management-Part-I/README.md).

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| `int *a, b;` → `b` isn't a pointer | One declaration per line |
| Uninitialized pointer → random address | Initialize with an address or `nullptr` |
| Dereferencing `nullptr` | Check `if (p)` when null is possible |
| Using `NULL` / `0` for pointers | `nullptr` |
| Pointer to a local that went out of scope (dangling) | Don't keep addresses of locals beyond their scope |

## Summary

- A pointer stores an address; it's a variable with its own address and size.
- `&x` → address; `*p` → the object pointed to (read or write).
- Types must match; `void*` holds anything but can't be dereferenced.
- `nullptr` = no object. Dereferencing null or garbage = crash / undefined behavior.

---

## Check yourself

<details>
<summary>1. <code>int x = 7; int* p = &x; *p += 3;</code> What is <code>x</code>?</summary>

10.

</details>

<details>
<summary>2. What's <code>sizeof(int*)</code> vs <code>sizeof(double*)</code> on 64-bit?</summary>

Both 8. A pointer's size depends on the address width, not on the type pointed to.

</details>

<details>
<summary>3. Why does <code>f(NULL)</code> call <code>f(int)</code> instead of <code>f(int*)</code>?</summary>

`NULL` is an integer constant (0 or `0L`), so the integer overload is the better match. `nullptr` has type `std::nullptr_t`, which converts only to pointer types.

</details>

## Interview questions

<details>
<summary>What is a pointer? What is a null pointer? A dangling pointer? A wild pointer?</summary>

A pointer stores the address of an object. A null pointer holds `nullptr` and points to no object. A dangling pointer holds the address of an object whose lifetime has ended (freed or out of scope). A wild pointer is uninitialized and holds a random address. Dereferencing null, dangling or wild pointers is undefined behavior.

</details>

<details>
<summary>Why was <code>nullptr</code> introduced?</summary>

`NULL` is an integer constant, so it can select integer overloads, be deduced as `int` in templates, and silently mix with numbers. `nullptr` has its own type `std::nullptr_t` that converts only to pointer types, making code type-safe.

</details>

<details>
<summary>What is <code>void*</code> used for?</summary>

A generic address that can point to any object type, used mainly in C interfaces (`malloc`, `memcpy`, callback user data). It can't be dereferenced or used in pointer arithmetic; it must be cast back to the correct type. In C++ templates usually replace it.

</details>

---

## Related
- [References](06-References.md)
- [The const Qualifier](07-const-Qualifier.md)
- [Function Pointers](12-Function-Pointers.md)
- [Section 03: Dynamic memory](../03-Memory-Management-Part-I/README.md)
