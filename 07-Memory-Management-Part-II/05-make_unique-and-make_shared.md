---
tags: [cpp, cpp/memory, cpp/smart-pointers]
aliases: [make_unique, make_shared, std::make_unique, std::make_shared, Make functions]
course: "07 - Memory Management Part II"
videos: "11. Make Functions"
---

# `std::make_unique` & `std::make_shared`

> [!TIP]
> **TL;DR**: The make functions create the object **and** the smart pointer in one call, so your code never writes `new`: `auto p = std::make_unique<Point>(3, 5);`. They forward any arguments to the object's constructor. `make_shared` is also **faster**: it allocates the object and the control block **in one allocation** instead of two. `make_unique<T[]>(n)` creates a zero-initialized array. Limitation: no custom deleter. Use them by default; use the constructor form only when you need a deleter (or adopt a pointer from elsewhere).

**Contents**
1. The problem: `new` is still in the code
2. `make_unique`
3. `make_shared` and the single allocation
4. Limitations

---

## Part 1: The problem: `new` is still in the code

```cpp
std::unique_ptr<int> p{new int{5}};
std::shared_ptr<Point> s{new Point{3, 5}};
```

Modern C++ discourages writing `new`/`delete` yourself. The type is also repeated twice. The make functions remove both.

---

## Part 2: `make_unique`

```cpp
auto p = std::make_unique<int>(5);            // unique_ptr<int> → 5
auto pt = std::make_unique<Point>(3, 5);      // calls Point(int, int)
auto arr = std::make_unique<int[]>(5);        // unique_ptr<int[]>, 5 elements, all 0
arr[0] = 10;                                  // set values afterwards
```

- It's a **function template**: the object type goes in `<>`, constructor arguments in `()`.
- It accepts **any number and type** of arguments and forwards them to the matching constructor (it's a *variadic* template, using perfect forwarding).
- For arrays: put `[]` in the type; the argument is the **size**. Elements are value-initialized (0 for `int`, measured), and you can't pass initial values.
- `make_unique` costs exactly the same as `new` + constructor: `unique_ptr` stores nothing extra.

> [!NOTE]
> `std::make_unique` arrived in **C++14** (C++11 only had `make_shared`, an omission).

---

## Part 3: `make_shared` and the single allocation

```cpp
auto s = std::make_shared<Point>(3, 5);
auto n = std::make_shared<int>(5);
```

A `shared_ptr` needs a **control block** besides the object. Measured with a counting `operator new` (GCC, 64-bit, 4-byte object):

```
 std::shared_ptr<Integer> a(new Integer(5));     std::make_shared<Integer>(5)
   operator new(4)    ← the object                 operator new(24)   ← object + control block together
   operator new(24)   ← the control block
```

```
 shared_ptr(new T)                              make_shared<T>()
 ┌───────────────────┐   ┌──────────┐          ┌───────────────────┐
 │ control block     │   │ object   │          │ control block     │
 └───────────────────┘   └──────────┘          │ object            │  one block
   allocation #2           allocation #1       └───────────────────┘
```

Benefits: one allocation and one deallocation instead of two (faster, less fragmentation), and the counts sit next to the object (better cache locality).

> [!NOTE]
> `std::make_shared<T[]>(n)` exists only since **C++20**. Before that, use `std::shared_ptr<T[]>(new T[n])` (C++17).

<details>
<summary><b>Extra: exception safety (before C++17)</b></summary>

```cpp
Process(std::unique_ptr<Widget>(new Widget), ComputePriority());
```

Before C++17 the compiler could evaluate `new Widget`, then `ComputePriority()`, then construct the `unique_ptr`. If `ComputePriority()` threw in between, the `Widget` leaked. `Process(std::make_unique<Widget>(), ComputePriority());` can't leak, because allocation and ownership happen inside one function call. C++17 tightened evaluation order so the first form is also safe now, but the make functions remain the simpler habit.

</details>

---

## Part 4: Limitations

| Limitation | Workaround |
|---|---|
| **No custom deleter** | Use the constructor: `std::unique_ptr<int, Free> p{(int*)malloc(4)};` |
| Can't adopt an existing raw pointer | Constructor form (`std::unique_ptr<T> p{raw};`) |
| Needs an accessible constructor (private constructors + factory functions don't work directly) | Constructor form inside the class's own factory |
| Braces: `make_unique<std::vector<int>>(3, 4)` calls `vector(3, 4)` → `{4, 4, 4}`, never the `initializer_list` constructor | Build the vector first, or pass an `initializer_list` explicitly |
| `make_shared` + long-lived `weak_ptr`s: the object's memory stays reserved until the last `weak_ptr` dies (one block) | Use `shared_ptr(new T)` for large objects observed by long-lived `weak_ptr`s |

---

## Summary

- `std::make_unique<T>(args...)` / `std::make_shared<T>(args...)`: create object + smart pointer, no `new`.
- Arguments are forwarded to `T`'s constructor; `make_unique<T[]>(n)` makes a zeroed array.
- `make_shared` = one allocation for object + control block (measured 1 vs 2).
- Can't specify a deleter → use the constructor form then.

---

## Check yourself

<details>
<summary>1. How many heap allocations do <code>std::make_shared&lt;int&gt;(5)</code> and <code>std::shared_ptr&lt;int&gt;(new int(5))</code> perform?</summary>

One and two, respectively.

</details>

<details>
<summary>2. Is there a performance reason to prefer <code>make_unique</code> over <code>unique_ptr(new T)</code>?</summary>

No: both do one allocation. The reasons are clarity (no `new`, no repeated type) and, historically, exception safety.

</details>

<details>
<summary>3. Why can't <code>make_unique</code> take a custom deleter?</summary>

Its parameters are forwarded to the object's constructor; there's no place for a deleter, and the deleter type would need to be part of the returned `unique_ptr` type.

</details>

## Interview questions

<details>
<summary>Why prefer <code>make_shared</code> over <code>shared_ptr&lt;T&gt;(new T)</code>?</summary>

One allocation for object and control block instead of two (faster, less memory overhead, better locality), no explicit `new`, no duplicated type, and exception safety in complex expressions (pre-C++17).

</details>

<details>
<summary>When can't you use <code>make_shared</code>/<code>make_unique</code>?</summary>

When you need a custom deleter, when adopting an existing pointer, when the constructor isn't accessible to the make function (private constructors), when you need brace (`initializer_list`) initialization, or, for `make_shared`, when large objects are observed by long-lived `weak_ptr`s and you want their memory freed as soon as the last owner goes.

</details>

<details>
<summary>What does <code>std::make_unique&lt;int[]&gt;(5)</code> return?</summary>

A `std::unique_ptr<int[]>` owning a new array of 5 value-initialized (zero) ints, released with `delete[]`.

</details>

---

## Related
- [unique_ptr](01-unique_ptr.md)
- [shared_ptr](02-shared_ptr.md)
- [weak_ptr & Circular References](03-weak_ptr-and-Circular-References.md)
- [Custom Deleters & Dynamic Arrays](04-Custom-Deleters-and-Dynamic-Arrays.md)
