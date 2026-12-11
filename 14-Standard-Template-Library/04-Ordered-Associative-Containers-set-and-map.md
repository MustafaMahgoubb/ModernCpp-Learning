---
tags: [cpp, cpp/stl, cpp/set, cpp/map]
aliases: [std::set, std::multiset, std::map, std::multimap, Associative containers, Red-Black tree, equal_range]
course: "14 - Standard Template Library"
videos: "6. std::set & std::multiset; 7. std::map & std::multimap"
---

# Ordered Associative Containers: `set` & `map`

> [!TIP]
> **TL;DR**: `std::set`, `std::multiset`, `std::map`, and `std::multimap` are **ordered associative containers** backed by a **self-balancing binary search tree (Red-Black tree)**. Every insert, erase, and lookup runs in guaranteed **$O(\log n)$**, and iterating from `begin()` to `end()` always yields elements in **sorted order** (by `std::less<Key>` by default). Keys are **immutable** so you cannot break the tree invariant; use `find()` instead of `map[key]` when searching, and `equal_range()` to retrieve all duplicates in `multiset`/`multimap`.

| Container | Header | Stores | Duplicates? | `operator[]`? | Complexity (`insert`/`erase`/`find`) |
|---|---|---|---|---|---|
| `std::set<K, Cmp>` | `<set>` | `const K` (value is key) | No | No | $O(\log n)$ |
| `std::multiset<K, Cmp>` | `<set>` | `const K` | Yes | No | $O(\log n)$ |
| `std::map<K, V, Cmp>` | `<map>` | `std::pair<const K, V>` | No | Yes (inserts if missing!) | $O(\log n)$ |
| `std::multimap<K, V, Cmp>` | `<map>` | `std::pair<const K, V>` | Yes | No | $O(\log n)$ |

**Contents**
1. The problem: $O(n)$ linear search in sequence containers
2. How ordered associative containers work in memory (Red-Black BST)
3. `std::set` & `std::multiset` (custom comparators & `equal_range`)
4. `std::map` & `std::multimap` (pairs, `operator[]` trap, `find`)

---

## Part 1: The problem — slow lookup in unsorted sequence containers

Searching for a key in a `vector`, `deque`, or `list` takes **$O(n)$** time (scanning element by element). Keeping a `vector` sorted allows $O(\log n)$ binary search, but every insertion or deletion shifts elements in $O(n)$.

Ordered associative containers solve both at once: they maintain a **self-balancing Binary Search Tree (BST)** so **search, insert, and erase are all $O(\log n)$**, while keeping elements continuously sorted.

---

## Part 2: In memory — the Red-Black Binary Search Tree

> [!NOTE]
> The course videos refer to `set` and `map` simply as "binary trees". Specifically, GCC libstdc++, Clang libc++, and MSVC STL all implement them as **Red-Black trees** — a *self-balancing* BST that guarantees tree height $\le 2\log_2(n + 1)$, preventing the tree from degenerating into an $O(n)$ linked list when you insert already-sorted data.

### Tree structure & `O(log n)` lookup trace

Every node obeys the BST invariant: **left subtree < node < right subtree**. Searching for `5` in `{0, 2, 5, 8, 9}` cuts the remaining search space in half at each step:

```text
                       ┌─────────────┐
                       │   5  (B)    │  ◄── root
                       └──────┬──────┘
                    ┌─────────┴─────────┐
                    ▼                   ▼
             ┌─────────────┐     ┌─────────────┐
             │   2  (B)    │     │   8  (B)    │
             └──────┬──────┘     └──────┬──────┘
               ┌────┘                   └────┐
               ▼                             ▼
        ┌─────────────┐               ┌─────────────┐
        │   0  (R)    │               │   9  (R)    │
        └─────────────┘               └─────────────┘
        (B = Black, R = Red)

  In-order traversal (begin() → end()):  0 → 2 → 5 → 8 → 9  (always sorted!)
```

### Single tree node layout (GCC 11.4.0, 64-bit)

```text
  HEAP NODE (std::set<int>: ~40 bytes per node; header handle on stack = 48 bytes)
  ┌──────────┬──────────┬──────────┬──────────┬──────────────────────┐
  │ color    │ parent*  │ left*    │ right*   │ value                │
  │ (B / R)  │  8 B     │  8 B     │  8 B     │ set: const K         │
  │ 4B + pad │          │          │          │ map: pair<const K,V> │
  └──────────┴──────────┴──────────┴──────────┴──────────────────────┘
```

**Why keys are `const` (cannot be modified through an iterator):**
If you mutated `0` in-place to `99`, the node would still sit in the far-left subtree where `find(99)` would **never** look (it would go right from root `5`) — silently corrupting the entire tree! That's why `*set_it = 99` and `map_it->first = 99` fail to compile. (To change a key without copying, see C++17 `extract()` in [Modern Container Upgrades](08-Modern-Container-Upgrades-Cpp11-to-Cpp20.md).)

---

## Part 3: `std::set` & `std::multiset`

### What it is
- `std::set<Key, Compare = std::less<Key>, Allocator>` stores unique sorted keys (the value *is* the key).
- `std::multiset` allows duplicate keys, stored contiguously in in-order traversal.

### Example: custom comparator (`std::greater`) & `equal_range`

```cpp
#include <functional>
#include <iostream>
#include <set>

int main() {
    // Descending order using std::greater<int> from <functional>
    std::multiset<int, std::greater<int>> ms{8, 2, 0, 9, 5};
    ms.insert(1);
    ms.insert(3);
    ms.insert(3);
    ms.insert(3);

    // Search for a single key
    if (auto it = ms.find(9); it != ms.end()) {
        std::cout << "Found: " << *it << '\n';
    }

    // Retrieve ALL occurrences of key 3 via equal_range
    auto [first, last] = ms.equal_range(3);     // C++17 structured binding
    std::cout << "All 3s: ";
    for (auto it = first; it != last; ++it) {
        std::cout << *it << ' ';                // prints: 3 3 3
    }
    std::cout << '\n';

    ms.erase(0);                                // erase by key
    ms.erase(ms.begin());                       // erase by iterator
}
```

### How `equal_range(3)` works (in ascending order)

```text
  sorted order:   0    1    2   [ 3    3    3 ]   5    8    9
                                  ▲               ▲
                             range.first     range.second
                           (first == 3)    (first > 3, i.e. upper_bound)
```

If the key is not present, `range.first == range.second`, so the loop executes 0 times cleanly.

---

## Part 4: `std::map` & `std::multimap`

### What it is
`std::map<Key, Value, Compare = std::less<Key>, Allocator>` (`<map>`) stores **`std::pair<const Key, Value>`** objects sorted by `first` (the key). The key (`it->first`) is `const`, while the value (`it->second`) **is mutable**.

### Example: inserting, iterating, and the `operator[]` trap

```cpp
#include <iostream>
#include <map>
#include <string>

int main() {
    std::map<int, std::string> m{
        {1, "Superman"},
        {2, "Batman"},
        {3, "Green Lantern"}
    };

    m.insert(std::pair<int, std::string>(8, "Aquaman"));
    m.insert(std::make_pair(6, "Wonder Woman"));
    m[0] = "Flash";                 // inserts {0, "Flash"}
    m[0] = "Kid Flash";             // overwrites existing value for key 0

    // SAFE search: find() never modifies the map
    if (auto it = m.find(1); it != m.end()) {
        std::cout << "Found: " << it->first << " -> " << it->second << '\n';
    }

    // TRAP: reading with operator[] silently inserts missing keys!
    std::cout << "Key 10: [" << m[10] << "]\n";  // INSERTS {10, ""} into m!

    for (const auto& [k, v] : m) {
        std::cout << k << " : " << v << '\n';
    }
}
```

### Why `m[10]` silently inserts

`operator[]` cannot tell whether you are reading (`cout << m[10]`) or writing (`m[10] = "Cyborg"`). It must return a `Value&` reference, so if key `10` doesn't exist, it **default-constructs** a new node `{10, ""}`, inserts it into the tree, and returns a reference to its empty string!
- Use **`m.find(k)`** (or C++20 `m.contains(k)`) to check/search without mutating.
- Use **`m.at(k)`** if you want a read-only/bounds-checked lookup that throws `std::out_of_range` on missing keys.
- In **`std::multimap`**, `operator[]` is **not provided** (a key can map to multiple values); use `insert()` / `emplace()` and `equal_range(k)`.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Using `m[key]` just to check if `key` exists | Silently inserts `{key, Value{}}`! Use `m.find(key) != m.end()` (or C++20 `m.contains(key)`). |
| Expecting `m.insert({1, "New"})` to overwrite existing key `1` | `insert()` ignores duplicate keys and returns `{existing_it, false}`. Use `m[1] = "New"` or C++17 `m.insert_or_assign(1, "New")`. |
| Trying to modify a `set` element or `map` key via iterator | Keys are `const` to protect the BST invariant. Erase + re-insert, or use C++17 `extract()`. |
| Calling `std::find(s.begin(), s.end(), k)` on a `set`/`map` | Global `std::find` does an $O(n)$ linear scan! Always call the **member** `s.find(k)` for $O(\log n)$ tree search. |
| Calling `m.erase(k)` on a `multimap` wanting to erase only ONE match | `erase(key)` removes **all** entries with that key. To erase one, call `m.erase(m.find(k))` (after checking `!= end()`). |

---

## Summary

- `set`/`multiset`/`map`/`multimap` are **Red-Black BSTs**: guaranteed $O(\log n)$ `find`, `insert`, `erase`, and always iterated in sorted key order.
- Keys are `const`; in `map`, `it->second` (the value) is mutable.
- Never use `map[k]` for lookup — it inserts default values for missing keys; use `find(k)` or `at(k)`.
- For `multiset`/`multimap`, use `equal_range(k)` to get the `[first, second)` range of all matching keys.

---

## Check yourself

<details><summary>1. What happens when you run `std::cout << m[99];` on a `std::map<int, std::string>` that does not contain key `99`?</summary>

`operator[]` inserts a new entry `{99, ""}` into the map (increasing `m.size()` by 1) and prints an empty string. Use `m.find(99)` or `m.at(99)` instead.

</details>

<details><summary>2. Why can't you modify `*it` in a `std::set` or `it->first` in a `std::map`?</summary>

Because the Red-Black tree places each node according to its key's sort order. Mutating a key in place would leave the node in the wrong subtree, silently breaking binary search (`find`, `lower_bound`, etc.).

</details>

<details><summary>3. Why is `s.find(x)` much faster than `std::find(s.begin(), s.end(), x)`?</summary>

`std::find` walks linearly from `begin()` to `end()` in **$O(n)$**. The member function `s.find(x)` descends the Red-Black tree directly from the root in **$O(\log n)$**.

</details>

---

## Interview questions

<details><summary>1. What data structure backs `std::map` and `std::set`, and why not a plain binary search tree?</summary>

A **self-balancing BST** — specifically a **Red-Black tree** in all major C++ standard libraries. A plain unbalanced BST degenerates into a linked list ($O(n)$ lookup) if keys are inserted in sorted order. A Red-Black tree rebalances via rotations and recoloring on insert/erase, guaranteeing $O(\log n)$ worst-case height.

</details>

<details><summary>2. What does `std::map::insert` return, and how does it differ from `operator[]` and `insert_or_assign`?</summary>

`m.insert({k, v})` returns `std::pair<iterator, bool>` where `.second` is `true` if inserted and `false` if `k` already existed (existing value is **not** overwritten). `m[k] = v` default-constructs `v` if `k` is missing and then assigns (requiring `V` to be default-constructible). C++17 `m.insert_or_assign(k, v)` inserts or overwrites without requiring a default constructor.

</details>

<details><summary>3. What is **strict weak ordering**, and why does `std::set`/`std::map` require it from comparators?</summary>

A comparator `cmp(a, b)` must be irreflexive (`cmp(a, a) == false`), asymmetric (`cmp(a, b) => !cmp(b, a)`), and transitive. Using `<=` instead of `<` violates irreflexivity and causes **Undefined Behavior** (infinite loops or corrupted trees). Notably, `set`/`map` determine **equivalence** using only `<`: `a` and `b` are equivalent iff `!cmp(a, b) && !cmp(b, a)` — `operator==` is never called.

</details>

<details><summary>4. When should you pick `std::map` over `std::unordered_map`?</summary>

Pick `std::map` when you need **sorted traversal**, **range queries** (`lower_bound`, `upper_bound` — e.g., "all timestamps between $t_1$ and $t_2$"), **strict worst-case $O(\log n)$ latency** (no $O(n)$ hash-collision spikes or rehashing pauses — critical in real-time/embedded systems), or when your key has a natural `<` ordering without a good hash function.

</details>

---

## Related

- [STL Overview & Iterators](01-STL-Overview-and-Iterators.md)
- [Unordered Containers & Custom Hashing](05-Unordered-Containers-and-Custom-Hashing.md)
- [Big-O Complexity & Choosing a Container](06-Big-O-Complexity-and-Choosing-a-Container.md)
- [Modern Container Upgrades (C++11–C++20)](08-Modern-Container-Upgrades-Cpp11-to-Cpp20.md)
