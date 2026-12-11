---
tags: [cpp, cpp/stl, moc]
aliases: [Section 14, Standard Template Library, STL, Containers, Iterators, Algorithms]
course: "14 - Standard Template Library"
---

# 14 · Standard Template Library (STL)

The core of Modern C++: how STL decouples **containers**, **iterators**, and **algorithms**, visual memory layouts for every sequence, associative, and unordered container, Big-O complexity & container selection, generic algorithms on user-defined types, and C++11/17/20 container upgrades.

[← Home](../README.md)

## Notes

| # | Note | In one line |
|---|---|---|
| 01 | [STL Overview & Iterators](01-STL-Overview-and-Iterators.md) | 3-pillar architecture, container taxonomy, `[begin, end)` half-open range, iterator categories |
| 02 | [Contiguous Containers: `std::array` & `std::vector`](02-Contiguous-Containers-array-and-vector.md) | stack `array` vs heap `vector`, geometric growth/reallocation, middle-insert shifting & invalidation |
| 03 | [Deque & Linked Lists (`deque`, `list`, `forward_list`)](03-Deque-and-Linked-Lists.md) | chunked `deque` map, doubly linked `list` nodes, minimal 8-byte `forward_list` & `insert_after` |
| 04 | [Ordered Associative Containers: `set` & `map`](04-Ordered-Associative-Containers-set-and-map.md) | Red-Black BST layout, $O(\log n)$ lookup, `pair<const K, V>`, `map[]` trap, `equal_range` |
| 05 | [Unordered Containers & Custom Hashing](05-Unordered-Containers-and-Custom-Hashing.md) | separate-chaining hash tables, collisions, load factor & rehashing, custom `EmployeeHash`/`EmployeeEqual` |
| 06 | [Big-O Complexity & Choosing a Container](06-Big-O-Complexity-and-Choosing-a-Container.md) | Big-O curves, full complexity & memory table, container selection decision tree |
| 07 | [STL Algorithms & User-Defined Types](07-STL-Algorithms-and-User-Defined-Types.md) | `Employee` with `sort`/`count_if`/`find_if`, stateful `for_each` (`EmpIds`), member vs global algorithms |
| 08 | [Modern Container Upgrades (C++11–C++20)](08-Modern-Container-Upgrades-Cpp11-to-Cpp20.md) | `emplace_back`, `noexcept` move reallocation, `shrink_to_fit`/`data()`, C++20 `std::erase`/`contains`, C++17 `extract()` |

**Suggested order:** 01 → 02 → 03 → 04 → 05 → 06 → 07 → 08. Notes 02–05 build the mental memory diagrams that make Big-O (Note 06) and modern upgrades (Note 08) obvious.

## Course videos → notes

<details><summary>Which video is covered where</summary>

| Video | Note(s) |
|---|---|
| 1. Introduction | 01 |
| 2. `std::array` (C++11) | 01, 02 |
| 3. `std::vector` | 02 |
| 4. `std::deque` | 03 |
| 5. `std::list` & `std::forward_list` (C++11) | 03 |
| 6. `std::set` & `std::multiset` | 04 |
| 7. `std::map` & `std::multimap` | 04 |
| 8. Unordered Containers (C++11) - I | 05 |
| 9. Unordered Containers (C++11) - II | 05 |
| 10. `std::hash` (C++11) | 05 |
| 11. Big O Notation & Performance of Containers | 06 |
| 12. Algorithms - Part I | 07 |
| 13. Algorithms - Part II | 07 |
| 14. Container Changes in C++11 - I | 08 |
| 15. Container Changes in C++11 - II | 08 |
| 16. Container Changes in C++11 - III | 08 |
| 17. Container Changes in C++11 - IV | 08 |
| 18. Container Changes in C++11 - V | 08 |

</details>

## Data structures & running examples at a glance

```text
  Sequence Containers
    ├── std::array<T, N>     ──► [ 0 | 10 | 20 | 30 | 40 ]        (inline stack, fixed)
    ├── std::vector<T>       ──► ptr ──► [ 0 | 10 | 20 | -- ]     (contiguous heap, 2x growth)
    ├── std::deque<T>        ──► map ──► [chunk0] [chunk1] ...    (O(1) both ends + random access)
    ├── std::list<T>         ──► [prev|val|next] ◄──► [...]       (doubly linked, O(1) splice)
    └── std::forward_list<T> ──► [val|next] ──► [...]             (singly linked, 8 B, no size())

  Associative (Red-Black BST, O(log n), sorted)
    ├── std::set / multiset  ──► node(color, parent, L, R, const K)
    └── std::map / multimap  ──► node(color, parent, L, R, pair<const K, V>)

  Unordered (Hash Table + Separate Chaining, avg O(1))
    └── unordered_set / map  ──► buckets[hash % B] ──► [node] ──► [node]

  Running classes in this section
    ├── Employee {Name, Id, ProgLang} ──► EmployeeHash + EmployeeEqual, EmpCompare, EmpIds
    └── Integer {int* m_pInt}         ──► push_back vs emplace_back, noexcept move reallocation
```

## Quick revision

<details><summary>The whole section on one screen</summary>

- **STL = Containers + Iterators + Algorithms (+ Allocators)**: `[begin(), end())` is a half-open range — never dereference `end()`.
- **`std::array`** = zero-overhead fixed stack array (`sizeof(array<int,5>) == 20`); **`std::vector`** = default dynamic contiguous array (`sizeof == 24`, amortized $O(1)$ `push_back`, call `reserve()` to avoid reallocations).
- **`std::deque`** = chunked map-of-blocks ($O(1)$ front/back + random access, not contiguous); **`std::list`** = doubly linked ($O(1)$ middle insert/erase, stable iterators); **`std::forward_list`** = singly linked (8 B, no `size()`, uses `insert_after`/`erase_after`, has `.sort()`).
- **`set`/`map` (+ `multi*`)** = Red-Black BSTs ($O(\log n)$, sorted, immutable keys; avoid `map[k]` for lookup — it inserts defaults; use `find()` or `equal_range()`).
- **`unordered_set`/`unordered_map` (+ `multi*`)** = separate-chaining hash tables (avg $O(1)$, rehash on `load_factor > max_load_factor`; custom keys need matching **Hash** and **KeyEqual** functors).
- **Prefer member algorithms** (`list::sort`, `forward_list::sort`, `set::find`, `unordered_map::find`) over global `<algorithm>` equivalents.
- **`std::for_each`** uniquely returns its function object, enabling stateful collectors like `EmpIds`.
- **Modern upgrades:** `emplace_back` constructs in-place; mark move ctors **`noexcept`** so `vector` moves on reallocation; `shrink_to_fit()` + `data()` manage buffers cleanly; C++17 `extract()` mutates associative keys with zero copies; C++20 `std::erase` (returns erased count) & `contains()` simplify everyday code.

</details>
