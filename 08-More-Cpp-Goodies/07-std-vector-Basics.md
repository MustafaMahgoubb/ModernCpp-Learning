---
tags: [cpp, cpp/goodies, cpp/stl]
aliases: [vector, std::vector, Dynamic array, push_back, Iterators, capacity, erase, insert]
course: "08 - More C++ Goodies"
videos: "9. Dynamic Array (std::vector)"
---

# `std::vector` Basics

> [!TIP]
> **TL;DR**: `std::vector<T>` (`<vector>`) is a **dynamic array that manages its own memory**. Elements are contiguous on the heap, `push_back` adds at the end and the vector **grows automatically** (GCC doubles its capacity), and the memory is freed when the vector dies. Access with `[]` (unchecked) or `.at()` (checked), a range-for, or **iterators** (pointer-like objects: `*it`, `++it`, `it + n`). `erase(it)` and `insert(it, value)` take iterators. Growing reallocates, which **invalidates** pointers, references and iterators to elements.

**Contents**
1. The problem: arrays can't grow
2. Creating and filling a vector
3. In memory: size, capacity, growth
4. Accessing elements
5. Iterators, `erase` and `insert`

---

## Part 1: The problem: arrays can't grow

```cpp
int arr[10];                       // never more than 10

int* data = new int[10];           // dynamic, but still fixed after allocation
// need an 11th element? → allocate a bigger array, copy everything over,
//                         delete[] the old one, update the pointer... every time, by hand
```

Manual growth is tedious and error-prone (leaks, off-by-one, forgotten `delete[]`).

---

## Part 2: Creating and filling a vector

```cpp
#include <vector>

std::vector<int> data{1, 2, 3};    // class template: element type in <>
                                   // brace list → initializer_list constructor
for (int i = 0; i < 5; ++i)
    data.push_back(i * 10);        // appends at the end; grows automatically
std::cout << data.size();          // 8
```

No `new`, no `delete`, no size bookkeeping.

---

## Part 3: In memory: size, capacity, growth

```
   STACK: std::vector<int> (24 bytes, measured)          HEAP
 ┌───────────────────────────────┐            ┌────┬────┬────┬────┬────┬────┬────┬────┐
 │ begin ────────────────────────┼──────────► │ 1  │ 2  │ 3  │ 0  │ 10 │ 20 │ 30 │ 40 │ ...spare
 │ end (one past the last elem)  │            └────┴────┴────┴────┴────┴────┴────┴────┘
 │ end of capacity               │              ◄──────── size() = 8 ────────►
 └───────────────────────────────┘              ◄───────────── capacity() ─────────────►
```

- **size**: number of elements stored.
- **capacity**: number of elements that fit before it must reallocate.

When `push_back` finds `size == capacity`, the vector allocates a **bigger** block, moves/copies the elements over, and frees the old block. Measured capacities for 20 `push_back`s on an empty vector (GCC):

```
1 → 2 → 4 → 8 → 16 → 32         (doubling: MSVC grows by 1.5×)
```

Doubling makes `push_back` cheap on average (amortized constant time). If you know the final size, `data.reserve(n)` allocates once up front.

> [!WARNING]
> Reallocation moves the elements to a new address. Any pointer, reference or iterator to an element taken **before** a `push_back`/`insert` that reallocates is **dangling** afterwards.

---

## Part 4: Accessing elements

```cpp
for (std::size_t i = 0; i < data.size(); ++i)
    std::cout << data[i] << " ";          // index access, like an array

data[0] = 100;                            // [] also writes
data.at(50);                              // .at() checks bounds: throws std::out_of_range
data[50];                                 // ❌ no check: undefined behavior

for (auto x : data)                       // range-for: vector is a range
    std::cout << x << " ";
```

---

## Part 5: Iterators, `erase` and `insert`

An **iterator** is a pointer-like object for walking a container. Every STL container provides them; the range-for uses them underneath.

```cpp
auto it = data.begin();      // iterator to the first element
std::cout << *it;            // read the element     (* operator)
*it = 7;                     // write the element
++it;                        // next element         (++ / --)
it = it + 5;                 // jump 5 positions     (+ for vectors: random access)
```

`erase` and `insert` take a **position** as an iterator:

```cpp
auto it = data.begin();
data.erase(it);              // remove the first element: the rest shift left

it = data.begin();
data.insert(it + 5, 500);    // insert 500 before position 5: the rest shift right
```

```
 erase(begin):               insert(begin + 5, 500):
 [100][2][3][0]...           [2][3][0][10][20][30][40]
   ✗  ◄──◄──◄ shift            0  1  2   3   4   ▲ 500 goes here, the rest ──► shift right
```

Both shift elements, so they cost O(n) in the middle; `push_back`/`pop_back` at the end are cheap. Iterators at or after the changed position are invalidated, so re-fetch them (`erase` returns the next valid iterator).

The vector is covered in depth in the STL section (Section 14).

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Keeping `&v[0]` / iterators across `push_back` | Re-obtain after modifications, or `reserve` first |
| `v[i]` with an invalid index | `v.at(i)` or check `i < v.size()` |
| `int i` loop index vs `size()` (unsigned) | `std::size_t`, or a range-for |
| Many `push_back`s with a known final count | `reserve(n)` |
| Frequent insert/erase at the front | Consider `std::deque` |

## Summary

- `std::vector<T>`: contiguous, auto-growing heap array; frees itself.
- size ≤ capacity; growth reallocates (GCC: ×2) and invalidates element pointers/iterators.
- `[]` unchecked, `.at()` checked, range-for, iterators.
- `erase(it)` / `insert(it, v)` shift elements; ends are cheap.

---

## Check yourself

<details>
<summary>1. A vector has size 4 and capacity 4. What happens on <code>push_back</code>?</summary>

It allocates a larger block (capacity 8 with GCC), moves the 4 elements over, frees the old block, then adds the new element.

</details>

<details>
<summary>2. Why is <code>sizeof(std::vector&lt;int&gt;)</code> 24 regardless of the element count?</summary>

The elements live on the heap; the vector object only holds three pointers (begin, end, end of capacity).

</details>

<details>
<summary>3. What's the difference between <code>v[i]</code> and <code>v.at(i)</code>?</summary>

`at` checks `i < size()` and throws `std::out_of_range`; `[]` doesn't check, so a bad index is undefined behavior.

</details>

## Interview questions

<details>
<summary>How does <code>std::vector</code> grow?</summary>

When full, it allocates a new buffer larger by a constant factor (2 in libstdc++, 1.5 in MSVC), moves (if `noexcept`) or copies the elements, destroys the old ones and frees the old buffer. Geometric growth gives amortized O(1) `push_back`.

</details>

<details>
<summary>What is iterator invalidation?</summary>

Operations that change a container's storage can make existing iterators, pointers and references to elements invalid. For `vector`: any reallocation invalidates all of them; `insert`/`erase` invalidate those at or after the position.

</details>

<details>
<summary>Size vs capacity? What do <code>reserve</code> and <code>shrink_to_fit</code> do?</summary>

Size is the number of elements; capacity is the allocated room. `reserve(n)` ensures capacity ≥ n (one allocation, no size change). `shrink_to_fit` requests capacity be reduced to size (non-binding).

</details>

---

## Related
- [std::initializer_list](06-std-initializer_list.md)
- [Dynamic Arrays: new[]](../03-Memory-Management-Part-I/02-Dynamic-Arrays-and-2D-Arrays.md)
- [Range-Based for Loop](../02-Basic-Language-Facilities/09-Range-Based-For-Loop.md)
- [Move Semantics (noexcept and vector)](../05-Move-Semantics/02-Move-Semantics-and-Move-Constructor.md)
