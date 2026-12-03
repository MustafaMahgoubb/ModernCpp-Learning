---
tags: [cpp, cpp/goodies, cpp/cpp11]
aliases: [initializer_list, std::initializer_list, Brace list, Container initialization]
course: "08 - More C++ Goodies"
videos: "8. std::initializer_list (C++11)"
---

# `std::initializer_list` (C++11)

> [!TIP]
> **TL;DR**: A brace list like `{3, 1, 8}` automatically becomes a `std::initializer_list<int>` (`<initializer_list>`) when a function or constructor expects one, when used with `auto x = {...}`, or in a range-for. It's a **lightweight view** of a hidden, compiler-created **const array**: just a pointer and a size, with `begin()`, `end()`, `size()`. Give your container class a constructor taking `std::initializer_list<T>` and it can be initialized like an array: `Bag b{3, 1, 8};`. Not to be confused with the *member initializer list* of constructors.

**Contents**
1. The problem: initializing a custom container
2. What an `initializer_list` is
3. Adding an `initializer_list` constructor
4. Other uses: function parameters, range-for, `auto`
5. In memory, and the traps

---

## Part 1: The problem: initializing a custom container

The course's `Bag`: a tiny container holding up to 10 ints.

```cpp
#include <cassert>

class Bag {
    int arr[10];
    int m_Size{};
public:
    void Add(int value) {
        assert(m_Size < 10);
        arr[m_Size++] = value;
    }
    void Remove() { --m_Size; }
    int operator[](int index) { return arr[index]; }
    int GetSize() const { return m_Size; }
};

Bag b;
b.Add(3); b.Add(1); b.Add(8);      // works, but verbose
Bag b2{3, 1, 8};                   // ❌ what we'd like: like an array or a std::vector
```

---

## Part 2: What an `initializer_list` is

```cpp
#include <initializer_list>

std::initializer_list<int> data = {1, 2, 3, 4};
auto values = {1, 2, 3, 4};                // also std::initializer_list<int>
```

- A **class template**: the element type goes in `<>`.
- **Created automatically by the compiler** from a brace list of elements.
- Not a real container: you can't add or remove elements. It offers `begin()`, `end()` (iterators, here plain `const int*`) and `size()`.

---

## Part 3: Adding an `initializer_list` constructor

```cpp
class Bag {
    int arr[10];
    int m_Size{};
public:
    Bag(std::initializer_list<int> values) {
        assert(values.size() <= 10);
        auto it = values.begin();               // pointer-like: points at the first element
        while (it != values.end()) {            // end() = one past the last
            Add(*it);                           // * reads the element
            ++it;                               // next element
        }
    }
    // ... Add, Remove, operator[], GetSize as before
};

Bag b{3, 1, 8};
for (int i = 0; i < b.GetSize(); ++i)
    std::cout << b[i] << " ";                   // 3 1 8
```

The loop is the same pointer walk as in the [range-for internals](../02-Basic-Language-Facilities/09-Range-Based-For-Loop.md). A range-for is simpler:

```cpp
Bag(std::initializer_list<int> values) {
    assert(values.size() <= 10);
    for (int v : values) Add(v);
}
```

This is exactly how `std::vector<int> v{1, 2, 3};` works.

---

## Part 4: Other uses: function parameters, range-for, `auto`

```cpp
void Print(std::initializer_list<int> values) {
    for (auto v : values) std::cout << v << " ";
}

Print({8, 2, 6, 7});                 // brace list → initializer_list
for (auto x : {8, 2, 6, 7}) { }      // brace list in range-for → initializer_list
auto list = {8, 2, 6, 7};            // std::initializer_list<int>
```

An `initializer_list` is created automatically when a brace list is:
- passed to a function/constructor parameter of type `std::initializer_list<T>`,
- used as the range of a range-for,
- used to initialize an `auto` variable with `=`.

---

## Part 5: In memory, and the traps

For `Bag b{3, 1, 8};`:

```
 initializer_list<int> (16 bytes)          hidden array (created by the compiler, READ-ONLY)
 ┌────────────────────────┐               ┌─────┬─────┬─────┐
 │ begin ─────────────────┼─────────────► │  3  │  1  │  8  │   const int[3]
 │ size  = 3              │               └─────┴─────┴─────┘
 └────────────────────────┘
```

1. The compiler creates a temporary `const int[3]`.
2. It builds an `initializer_list` holding a pointer to it and the size.
3. It passes that small object (by value: it's cheap) to the constructor.

### Trap 1: elements are `const` → always copied
You can't move out of an `initializer_list`. `std::vector<std::string> v{a, b, c};` copies each string. For move-only types (`std::unique_ptr`), brace initialization of a container doesn't work at all.

### Trap 2: it doesn't own the array
The hidden array lives only as long as the full expression (or the `initializer_list` variable initialized from it). Don't store an `initializer_list` as a member to use later.

### Trap 3: braces prefer `initializer_list` constructors

```cpp
std::vector<int> v1(3, 4);   // (count, value) → {4, 4, 4}
std::vector<int> v2{3, 4};   // initializer_list → {3, 4}
```

See [Uniform Initialization](../02-Basic-Language-Facilities/03-Uniform-Initialization.md).

<details>
<summary><b>Extra: three things with similar names</b></summary>

| Name | What it is | Looks like |
|---|---|---|
| Uniform initialization | a **syntax** | `int x{5};` |
| `std::initializer_list` | a **type** carrying a list of values | `Bag b{3, 1, 8};` |
| Member initializer list | a **part of a constructor** | `Bag() : m_Size{0} {}` |

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Expecting `vector<int>{10}` to have 10 elements | `vector<int>(10)` |
| Storing an `initializer_list` member for later | Copy the elements into your own storage |
| Brace-initializing containers of move-only types | `push_back(std::move(...))` / `emplace_back` |
| Confusing it with the member initializer list | Different features |

## Summary

- A brace list becomes `std::initializer_list<T>` where one is expected.
- It's a pointer + size view of a hidden const array.
- An `initializer_list` constructor lets your containers be initialized like arrays.
- Elements are const (copied), the array is temporary, and braces prefer these constructors.

---

## Check yourself

<details>
<summary>1. What's <code>sizeof(std::initializer_list&lt;int&gt;)</code> on 64-bit, and why so small?</summary>

16 bytes: a pointer to the hidden array and a size. The elements aren't stored inside it.

</details>

<details>
<summary>2. Why can't you move elements out of an <code>initializer_list</code>?</summary>

Its iterators give `const T&`; the underlying array is const.

</details>

<details>
<summary>3. Name three situations where the compiler creates an <code>initializer_list</code> automatically.</summary>

Passing a brace list to an `initializer_list` parameter, iterating a brace list with range-for, and `auto x = {...}`.

</details>

## Interview questions

<details>
<summary>What is <code>std::initializer_list</code>?</summary>

A lightweight, read-only view of a compiler-generated array, created from a brace-enclosed list. It provides `begin`, `end` and `size`. It allows containers and functions to accept an arbitrary number of values of one type with array-like syntax.

</details>

<details>
<summary>How does <code>std::vector&lt;int&gt; v{1, 2, 3}</code> work?</summary>

The braced list is converted to `std::initializer_list<int>` referring to a temporary `const int[3]`, and `vector`'s `initializer_list` constructor copies those elements into its own heap storage.

</details>

<details>
<summary>What's the difference between <code>std::vector&lt;int&gt;(5)</code> and <code>std::vector&lt;int&gt;{5}</code>?</summary>

Parentheses call the size constructor: 5 zero-initialized elements. Braces prefer the `initializer_list` constructor: one element with value 5.

</details>

---

## Related
- [Uniform Initialization](../02-Basic-Language-Facilities/03-Uniform-Initialization.md)
- [std::vector Basics](07-std-vector-Basics.md)
- [Range-Based for Loop](../02-Basic-Language-Facilities/09-Range-Based-For-Loop.md)
- [auto](../02-Basic-Language-Facilities/08-auto.md)
