---
tags: [cpp, cpp/basics, cpp/cpp11]
aliases: [Range-based for loop, range for, for each, begin end, Iterators]
course: "02 - Basic Language Facilities"
videos: "16. Range-Based For Loop I · 17. Range-Based For Loop II (internals)"
---

# Range-Based `for` Loop (C++11)

> [!TIP]
> **TL;DR**: `for (auto x : range)` visits every element of an array, container or `initializer_list` without an index, bounds or increment, so off-by-one errors disappear. Use `const auto&` to read without copying, `auto&` to modify. Underneath, the compiler rewrites it into a loop over **`begin()`/`end()`** using `!=`, `++` and `*`. Any type providing those works with it.

**Contents**
1. The problem with index loops
2. Syntax and the three variable forms
3. `for` vs range-based `for`
4. How it works: the expansion
5. Making your own type work with it

---

## Part 1: The problem with index loops

```cpp
int arr[] = {1, 2, 3, 4, 5};
for (int i = 0; i < 5; ++i) {
    std::cout << arr[i] << " ";
}
```

Three things to get right: the index variable, the end condition (`< 5`, `<= 5`?), and the increment. A wrong condition reads past the array (overflow) or misses elements. Change the array size and the `5` must be updated too.

---

## Part 2: Syntax and the three variable forms

```cpp
for (declaration : range)
    statement;
```

```cpp
int arr[] = {1, 2, 3, 4, 5};

for (int x : arr)               // x gets a COPY of each element
    std::cout << x << " ";      // 1 2 3 4 5

for (auto& x : arr)             // x IS each element (reference)
    x = 3;                      // arr becomes {3, 3, 3, 3, 3}

for (const auto& x : arr)       // reference, read-only: no copy, no accidental change
    std::cout << x << " ";

for (auto x : {10, 20, 30})     // an initializer_list is a range too
    std::cout << x << " ";
```

| Form | Copies elements | Can modify the range |
|---|---|---|
| `auto x` | ✅ | ❌ (modifies the copy) |
| `auto& x` | ❌ | ✅ |
| `const auto& x` | ❌ | ❌ |

> [!TIP]
> Default to `const auto&` for objects (strings, structs); `auto` is fine for small types like `int`.

---

## Part 3: `for` vs range-based `for`

| | `for` | range-based `for` |
|---|---|---|
| Iteration | index based | iterator/pointer based, hidden |
| End condition | written by you | provided by the range's `end()` |
| Increment | written by you | automatic |
| Error-prone | wrong bounds, wrong increment | can't go out of bounds |
| Control | full: skip, go backwards, step by 2, use the index | always the whole range, front to back |

Use the classic `for` when you need the index or finer control; range-for otherwise.

---

## Part 4: How it works: the expansion

### Walking an array with pointers

```cpp
int arr[] = {1, 2, 3, 4, 5};
int* beg = &arr[0];        // or just: arr
int* end = &arr[5];        // ONE PAST the last element (never dereferenced)

while (beg != end) {
    std::cout << *beg << " ";
    ++beg;
}
```

```
 arr:  ┌───┬───┬───┬───┬───┐
       │ 1 │ 2 │ 3 │ 4 │ 5 │
       └───┴───┴───┴───┴───┘
         ▲                   ▲
        beg                 end   ← "one past the end": the stop marker
       ──► ++beg moves one element (4 bytes) each step
```

C++11 added `std::begin(arr)` and `std::end(arr)`, which compute those pointers for arrays (and call `.begin()`/`.end()` on containers). They come with `<iterator>`, and in practice through `<iostream>` or any container header.

### What the compiler generates

```cpp
for (auto x : range) { body }
```

becomes (C++17):

```cpp
{
    auto&& __range = range;                 // forwarding reference: works for lvalues and temporaries
    auto __begin = std::begin(__range);     // (or __range.begin())
    auto __end   = std::end(__range);       // (or __range.end())
    for (; __begin != __end; ++__begin) {
        auto x = *__begin;
        body
    }
}
```

So a range needs:
1. `begin()` and `end()` (members, or free functions found for the type),
2. an "iterator" returned by them supporting `!=`, prefix `++` and `*`.

Pointers have all three, which is why arrays work. Standard containers provide iterators, so they work too.

> [!NOTE]
> **C++17 change:** before C++17 the expansion wrote `auto __begin = ..., __end = ...;` in one declaration, forcing both to have the **same type**. C++17 allows **different types**, so `end()` can return a *sentinel* (e.g. "stop at the null character" for a C string) as long as `__begin != __end` compiles. C++20 ranges rely on this.

<details>
<summary><b>Extra: making your own type work with range-for</b></summary>

Provide `begin()` and `end()` returning something with `!=`, `++`, `*`. For contiguous storage, plain pointers are enough:

```cpp
class SampleBuffer {
    int data[8]{};
    int count = 0;
public:
    void Add(int v) { if (count < 8) data[count++] = v; }
    int*       begin()       { return data; }
    int*       end()         { return data + count; }
    const int* begin() const { return data; }
    const int* end()   const { return data + count; }
};

SampleBuffer buf;
buf.Add(10); buf.Add(20);
for (int v : buf) std::cout << v << " ";     // 10 20
```

For non-contiguous data (linked list, ring buffer), write a small iterator class with `operator*`, `operator++` and `operator!=`.

</details>

<details>
<summary><b>Extra: C++20 init-statement</b></summary>

```cpp
for (auto data = ReadSamples(); auto v : data) { ... }   // data lives only for the loop
```

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| `for (auto x : v)` on big objects → a copy per element | `const auto&` |
| `for (auto x : v) x = 0;` expecting `v` to change | `auto&` |
| Adding/removing elements of a `vector` inside the loop | Iterators get invalidated → use an index loop or collect changes and apply after |
| `for (auto x : GetObject().items())` | The temporary object dies before the loop (dangling until C++23); store it in a variable first |

## Summary

- `for (decl : range)` iterates every element, no index/bounds/increment.
- `auto` copies, `auto&` modifies, `const auto&` reads without copying.
- Expands to a `begin`/`end` loop using `!=`, `++`, `*`.
- C++17: `begin` and `end` may have different types (sentinels).

---

## Check yourself

<details>
<summary>1. Why does <code>end</code> point one past the last element instead of at it?</summary>

So the loop condition is simply `begin != end`, and an empty range has `begin == end`. The end position is never dereferenced.

</details>

<details>
<summary>2. Can you use range-for on a pointer to an array, like <code>int* p = arr;</code>?</summary>

No. A plain pointer doesn't know the size, so there's no `std::end(p)`. It works on the array itself (whose type includes its size) or on a container.

</details>

<details>
<summary>3. What three operations must an iterator support for range-for?</summary>

`!=` (compare with end), prefix `++` (advance), unary `*` (access the element).

</details>

## Interview questions

<details>
<summary>How does the range-based for loop work internally?</summary>

The compiler binds the range to `auto&& __range`, obtains `__begin` and `__end` via member or free `begin`/`end`, and loops `for (; __begin != __end; ++__begin) { decl = *__begin; body }`.

</details>

<details>
<summary>What do you need to make a custom class usable in range-for?</summary>

`begin()` and `end()` (member or free functions) returning iterators (or iterator + sentinel since C++17) that support `operator!=`, prefix `operator++` and `operator*`.

</details>

<details>
<summary>When would you still use a classic <code>for</code> loop?</summary>

When you need the index, iterate backwards or with a step, iterate over part of a range, iterate two containers in parallel, or modify the container's size during iteration.

</details>

---

## Related
- [auto](08-auto.md)
- [Pointers](05-Pointers.md)
- [Uniform Initialization](03-Uniform-Initialization.md)
