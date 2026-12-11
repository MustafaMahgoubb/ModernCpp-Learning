---
tags: [cpp, cpp/stl, cpp/iterators]
aliases: [STL overview, Standard Template Library, Iterators, begin and end, Half-open range, Container types]
course: "14 - Standard Template Library"
videos: "1. Introduction; 2. std::array (iterators overview)"
---

# STL Overview & Iterators

> [!TIP]
> **TL;DR**: The **Standard Template Library (STL)** separates **data** (containers) from **operations** (algorithms) and connects them through **iterators** — pointer-like objects that expose a uniform `[begin, end)` range interface. Because algorithms speak only to iterators, $M$ containers and $N$ algorithms require $M + N$ implementations instead of $M \times N$. Every STL container delegates memory management to an **allocator** and shares a common core API (`begin()`, `end()`, `clear()`, constructors).

| STL Pillar | Role | Examples |
|---|---|---|
| **Containers** | Store and organize data in memory | `vector`, `deque`, `list`, `set`, `map`, `unordered_map` |
| **Iterators** | Pointer-like glue exposing positions as `[begin, end)` | `v.begin()`, `v.end()`, `std::cbegin(v)` |
| **Algorithms** | Generic operations over iterator ranges | `std::sort`, `std::find_if`, `std::count_if`, `std::for_each` |
| **Allocators** | Encapsulate raw memory allocation/deallocation | `std::allocator<T>` (default) |

**Contents**
1. The problem: $M \times N$ coupling between data structures and algorithms
2. The three STL pillars and container taxonomy
3. How iterators work: the `[begin, end)` half-open range
4. Iterator categories and what operations each supports

---

## Part 1: The problem — writing every algorithm for every data structure

Suppose you have 5 data structures (array, dynamic array, doubly linked list, binary tree, hash table) and 10 operations (`find`, `count`, `copy`, `reverse`, `accumulate`, ...). If each operation is coded directly against each container's internals:

```text
  WITHOUT ITERATORS (M × N = 50 functions)         WITH ITERATORS (M + N = 15 pieces)

  Array  ──┬── find_array()                        Array  ──┐
  Vector ──┼── find_vector()                       Vector ──┤               ┌── std::find
  List   ──┼── find_list()                         List   ──┼── Iterators ──┼── std::count_if
  Set    ──┼── find_set()                          Set    ──┤  [begin, end) ├── std::copy
  Map    ──┴── find_map()                          Map    ──┘               └── std::for_each
  (repeat for every algorithm!)
```

Developed by Alexander Stepanov and Meng Lee at Hewlett-Packard, the STL solves this with **templates + iterators**:
- **Containers** know how elements are laid out in memory, and provide iterators to traverse them.
- **Algorithms** accept a pair of iterators `[first, last)` and never care whether the elements live in a contiguous array, a linked list, or a balanced tree.
- **Why use the STL?** Quicker development, battle-tested reliability, portability, cache-friendly efficiency, readable code, and lower maintenance cost (you don't debug hand-rolled trees or hash tables).

---

## Part 2: Container taxonomy & common interface

### Three families of STL containers

```text
                        STL Containers
       ┌───────────────────────┼───────────────────────┐
       ▼                       ▼                       ▼
   Sequence               Associative             Unordered (C++11)
 (position-based)        (sorted by key,         (hashed by key,
                          Red-Black tree)         hash table)
  • array        <array>  • set         <set>     • unordered_set       <unordered_set>
  • vector       <vector> • multiset    <set>     • unordered_multiset  <unordered_set>
  • deque        <deque>  • map         <map>     • unordered_map       <unordered_map>
  • list         <list>   • multimap    <map>     • unordered_multimap  <unordered_map>
  • forward_list <forward_list>
```

*(Note: STL also provides container adapters — `stack`, `queue`, `priority_queue` — built on top of sequence containers, plus C++11 libraries for concurrency, `<random>`, `<regex>`, and utilities.)*

### Common member functions across containers

| Feature | Purpose |
|---|---|
| Default constructor | Creates an empty container (for `std::array`, default-initializes `N` elements) |
| Initializer-list constructor | Uniform initialization: `std::vector<int> v{1, 2, 3};` |
| Copy / move constructors | Deep-copies or transfers ownership of elements |
| Iterator-range constructor | Builds a container from another container's `[first, last)` range |
| `size()` / `empty()` | Element count / empty check *(see note below for `forward_list`)* |
| `clear()` | Destroys all elements (not present on fixed-size `std::array`) |
| `begin()`, `end()` | Returns iterators defining the container's `[begin, end)` range |
| Default `Allocator` | Last template parameter (`std::allocator<T>`) handling heap allocation |

> [!NOTE]
> The course intro states that *all* containers provide `size()` and `clear()`. Two important exceptions:
> - **`std::forward_list`** intentionally has **no `size()`** (to keep `sizeof(std::forward_list<T>) == 8` bytes — a single head pointer — and keep `splice_after()` $O(1)$).
> - **`std::array<T, N>`** has a fixed compile-time size `N`, so it has **no `clear()`** and **no allocator** (it never allocates on the heap).

---

## Part 3: How iterators work — the `[begin, end)` half-open range

### What it is
An **iterator** is a lightweight, pointer-like object representing a position inside a container. It overloads operators (`*`, `->`, `++`, `==`, `!=`, and depending on the container, `--`, `+`, `-`, `[]`).

### In memory: the half-open range `[begin, end)`

```text
  index:       0         1         2         3         4       (past-the-end)
           ┌─────────┬─────────┬─────────┬─────────┬─────────┐
  memory:  │   10    │   20    │   30    │   40    │   50    │  [sentinel]
           └─────────┴─────────┴─────────┴─────────┴─────────┘
               ▲                                                 ▲
               │                                                 │
            begin()                                            end()
       (first element)                                 (ONE PAST the last element!
                                                        NEVER dereference *end()!)
```

Why does `end()` point **one past** the last element instead of *at* the last element?
1. **Uniform loop termination:** `for (auto it = c.begin(); it != c.end(); ++it)` works identically for every container, even when `c` is empty (`begin() == end()`).
2. **Built-in "not found" sentinel:** Algorithms like `std::find` return `end()` on failure — no magic `-1` index or null pointer needed.
3. **Clean sub-range math:** The number of elements in `[first, last)` is simply `last - first`, and splitting a range at `mid` gives two non-overlapping ranges `[first, mid)` and `[mid, last)`.

### Example: manual iterator loop vs. range-based `for`

```cpp
#include <array>
#include <iostream>

int main() {
    std::array<int, 5> arr{10, 20, 30, 40, 50};

    // Explicit iterator loop
    for (auto it = arr.begin(); it != arr.end(); ++it) {
        std::cout << *it << ' ';      // *it dereferences to int&
    }
    std::cout << '\n';

    // Range-based for (compiler rewrites this into begin()/end() above)
    for (const auto& x : arr) {
        std::cout << x << ' ';
    }
}
```

### Rules
- **Never dereference `end()`** (`*c.end()` is **Undefined Behavior**).
- Prefer **`++it` (pre-increment)** over `it++` (post-increment) for iterators: `it++` must construct and return a copy of the old iterator, whereas `++it` mutates in place.
- Use `cbegin()` / `cend()` (C++11) when you only want read-only access; `begin()`/`end()` on all standard containers are `noexcept` since C++11.

---

## Part 4: Iterator categories

Not all containers support the same iterator operations. The STL organizes iterators into a hierarchy so algorithms can state their minimum requirements:

```text
  Input / Output          (single-pass read or write: istream_iterator, back_inserter)
        │
        ▼
     Forward              (++ only, multi-pass)        ──► forward_list, unordered_*
        │
        ▼
   Bidirectional          (++ and --)                  ──► list, set, multiset, map, multimap
        │
        ▼
   Random Access          (++, --, + n, - n, <, [])    ──► array, vector, deque, raw pointers
        │
        ▼
  Contiguous (C++17/20)   (adjacent in physical RAM)   ──► array, vector, std::string
```

Why this matters in practice:
- `std::sort(first, last)` requires **Random Access** iterators → works on `array`, `vector`, `deque`, **fails to compile** on `list` or `forward_list` (which provide member `.sort()` instead).
- `std::advance(it, n)` uses `it += n` in $O(1)$ for random-access iterators, and loops `++it` in $O(n)$ for forward/bidirectional iterators.

<details><summary>Real-world scenario: custom allocators in embedded / automotive systems</summary>

Because every dynamic STL container takes an `Allocator` template parameter, embedded and automotive teams can swap `std::allocator<T>` (which calls global `operator new` / heap) for a **fixed-pool or arena allocator** (or C++17 `std::pmr::monotonic_buffer_resource`) to eliminate heap fragmentation and guarantee deterministic allocation latency without rewriting the container or algorithms.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Dereferencing `c.end()` or erasing `c.end()` (`v.erase(v.end())`) | `end()` is past-the-end; always check `it != c.end()` before `*it` or `erase(it)`. |
| Using `it < c.end()` in generic loops | `<` only exists on Random Access iterators (fails on `list`, `set`, `map`). Always use `it != c.end()`. |
| Writing `it++` in iterator loops | Prefer `++it` to avoid unnecessary temporary iterator copies. |
| Assuming all containers have `size()` or `clear()` | `std::forward_list` has no `size()`; `std::array` has no `clear()`. |
| Holding onto iterators after modifying a container | Reallocation (`vector`) or erasure can **invalidate** iterators; re-acquire or use the iterator returned by `erase()`. |

---

## Summary

- STL = **Containers** (data) + **Algorithms** (operations) + **Iterators** (glue) + **Allocators** (memory).
- Containers split into **Sequence** (`array`, `vector`, `deque`, `list`, `forward_list`), **Associative** (`set`/`map` + `multi*`), and **Unordered** (`unordered_set`/`unordered_map` + `multi*`).
- Every traversal uses the half-open range **`[begin(), end())`** — never dereference `end()`.
- Iterator category (**Forward → Bidirectional → Random Access → Contiguous**) dictates which algorithms compile for a container.

---

## Check yourself

<details><summary>1. Why does STL use iterators instead of making every algorithm a member function of every container?</summary>

To avoid the $M \times N$ explosion. With iterators, $M$ containers and $N$ algorithms require only $M + N$ implementations instead of re-implementing `find`, `count`, `copy`, etc. inside every container class.

</details>

<details><summary>2. What is wrong with `for (auto it = myList.begin(); it < myList.end(); ++it)`?</summary>

`std::list` provides **Bidirectional** iterators, which do not overload `operator<` (nodes aren't contiguous in memory, so `<` is meaningless). Always write `it != myList.end()`.

</details>

<details><summary>3. Why does `end()` point one position past the last element rather than at the last element?</summary>

Three reasons: (1) an empty container naturally has `begin() == end()`, (2) algorithms can return `end()` as a universal "not found" sentinel, and (3) half-open ranges `[first, last)` make range lengths (`last - first`) and splits (`[first, mid)` + `[mid, last)`) clean without off-by-one errors.

</details>

---

## Interview questions

<details><summary>1. What are the core components of the C++ STL and how do they interact?</summary>

The STL has four core pillars: **Containers** (data structures), **Algorithms** (generic operations), **Iterators** (pointer-like abstractions over `[begin, end)` ranges that decouple algorithms from containers), and **Allocators** (pluggable memory allocation policies). Function objects / predicates (`<functional>`) further parameterize algorithms and associative containers at compile time with zero-overhead inlining.

</details>

<details><summary>2. Explain the difference between Forward, Bidirectional, and Random Access iterators with container examples.</summary>

- **Forward** (`++` only, multi-pass): `std::forward_list`, `std::unordered_set`, `std::unordered_map`.
- **Bidirectional** (`++` and `--`): `std::list`, `std::set`, `std::map`.
- **Random Access** (`++`, `--`, `+= n`, `-`, `<`, `[]` in $O(1)$): `std::array`, `std::vector`, `std::deque`.

Algorithms require the weakest category they need (e.g., `std::find` needs Input, `std::reverse` needs Bidirectional, `std::sort` needs Random Access).

</details>

<details><summary>3. Why is `++it` preferred over `it++` for STL iterators?</summary>

Pre-increment (`++it`) advances the iterator in place and returns a reference to `*this`. Post-increment (`it++`) must save a copy of the previous iterator state, advance `*this`, and return the old copy. For raw pointers the optimizer removes the copy, but for complex user/container iterators (e.g. `deque` or tree iterators) in debug builds or non-inlined code, `it++` incurs extra work.

</details>

<details><summary>4. What is the role of an STL allocator, and when would you write a custom one?</summary>

An allocator abstracts raw memory allocation (`allocate`/`deallocate`) away from container logic. The default `std::allocator<T>` uses global `::operator new`/`::operator delete`. You use a custom allocator (or C++17 `<memory_resource>` PMR allocators) in real-time, embedded, game, or high-frequency systems to allocate from a pre-reserved pool/arena, prevent heap fragmentation, improve cache locality, or track memory usage per subsystem.

</details>

---

## Related

- [Contiguous Containers: `std::array` & `std::vector`](02-Contiguous-Containers-array-and-vector.md)
- [Deque & Linked Lists (`deque`, `list`, `forward_list`)](03-Deque-and-Linked-Lists.md)
- [Big-O Complexity & Choosing a Container](06-Big-O-Complexity-and-Choosing-a-Container.md)
- [STL Algorithms & User-Defined Types](07-STL-Algorithms-and-User-Defined-Types.md)
