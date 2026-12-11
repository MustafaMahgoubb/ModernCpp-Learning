---
tags: [cpp, cpp/stl, cpp/big-o, cpp/performance]
aliases: [Big O notation, Time complexity, Container complexity, Choosing an STL container, Container performance]
course: "14 - Standard Template Library"
videos: "11. Big O Notation & Performance of Containers"
---

# Big-O Complexity & Choosing a Container

> [!TIP]
> **TL;DR**: **Big-O notation** describes how an operation's runtime scales as element count $n$ grows: $O(1)$ (constant) beats $O(\log n)$ (logarithmic) beats $O(n)$ (linear) beats $O(n \log n)$. Pick your container by matching its strengths to your dominant operation: **`vector`** is the default (contiguous, $O(1)$ random access + back append), **`deque`** adds $O(1)$ front append, **`list`/`forward_list`** give $O(1)$ middle insert/erase, **`set`/`map`** give $O(\log n)$ sorted lookup, and **`unordered_set`/`unordered_map`** give average $O(1)$ unsorted lookup.

**Contents**
1. The problem: picking the wrong container turns milliseconds into minutes
2. Big-O growth intuition (visual comparison)
3. Full complexity matrix across all STL containers
4. Decision tree: how to choose the right container

---

## Part 1: The problem — why container choice matters at scale

For $n = 10$ elements, almost any container feels instant. At $n = 1{,}000{,}000$ elements, doing $1{,}000{,}000$ lookups in a `std::vector` ($O(n)$ each → $10^{12}$ steps) takes **minutes**, while the exact same lookups in `std::unordered_set` ($O(1)$ → $10^6$ steps) or `std::set` ($O(\log n)$ → $\approx 2 \times 10^7$ steps) finish in **milliseconds**.

---

## Part 2: Big-O growth intuition

Big-O ignores constant factors and captures the dominant growth curve as $n \to \infty$:

```text
  Operations (approximate) vs. input size n:

  n            O(1)      O(log₂ n)      O(n)          O(n log₂ n)
  ───────────  ────────  ─────────────  ────────────  ──────────────
  10           1         ~3             10            ~33
  1,000        1         ~10            1,000         ~10,000
  1,000,000    1         ~20            1,000,000     ~20,000,000

  Growth curve:
  time ▲               O(n log n)
       │             ╱   O(n)
       │           ╱   ╱
       │         ╱   ╱
       │       ╱   ╱   ──────────── O(log n)
       │     ╱   ╱ ───
       │   ╱___╱─────────────────── O(1)
       └──────────────────────────────► n
```

---

## Part 3: Full complexity matrix of STL containers

| Container | `[]` | `push_back` | `pop_back` | `push_front` | `insert` / `erase` | `find` | `sort` |
|---|---|---|---|---|---|---|---|
| `std::array` | $O(1)$ | — | — | — | — | $O(n)$ | $O(n \log n)$ (`std::sort`) |
| `std::vector` | $O(1)$ | Amort. $O(1)$ | $O(1)$ | $O(n)$ | $O(n)$ | $O(n)$ | $O(n \log n)$ (`std::sort`) |
| `std::deque` | $O(1)$ | $O(1)$ | $O(1)$ | $O(1)$ | $O(n)$ | $O(n)$ | $O(n \log n)$ (`std::sort`) |
| `std::list` | — | $O(1)$ | $O(1)$ | $O(1)$ | $O(1)$ *(at iter)* | $O(n)$ | $O(n \log n)$ (`.sort()`) |
| `std::forward_list` | — | — | — | $O(1)$ | $O(1)$ *(`*_after`)* | $O(n)$ | $O(n \log n)$ (`.sort()`) |
| `set` / `multiset` | — | — | — | — | $O(\log n)$ | $O(\log n)$ | Already sorted |
| `map` / `multimap` | $O(\log n)$ *(map only)* | — | — | — | $O(\log n)$ | $O(\log n)$ | Already sorted |
| `unordered_set` / `multi` | — | — | — | — | Avg $O(1)$, worst $O(n)$ | Avg $O(1)$, worst $O(n)$ | Unordered |
| `unordered_map` / `multi` | Avg $O(1)$ *(map only)* | — | — | — | Avg $O(1)$, worst $O(n)$ | Avg $O(1)$, worst $O(n)$ | Unordered |

> [!NOTE]
> **Two clarifications vs. Slide 148 / Video 11:**
> 1. **`std::forward_list` CAN be sorted** via its member function `fl.sort()` in $O(n \log n)$ (merge sort on singly linked nodes). Only global `std::sort` fails because `forward_list` lacks random-access iterators.
> 2. **`std::vector::push_back` is *amortized* $O(1)$** (a single push that triggers reallocation is $O(n)$), and `unordered_*` is **$O(1)$ average** (degrades to $O(n)$ if load factor / collisions spike).

### Memory footprint summary (GCC 11.4.0, 64-bit libstdc++)

| Container | Stack `sizeof` | Heap overhead per element | Cache locality |
|---|---:|---|---|
| `std::array<int, 5>` | 20 B | 0 B (no heap) | Excellent (contiguous) |
| `std::vector<int>` | 24 B | 0 B (contiguous array) | Excellent (contiguous) |
| `std::deque<int>` | 80 B | Tiny (block map) | Good (chunked contiguous) |
| `std::list<int>` | 24 B | +16 B (`prev`, `next`) + malloc hdr | Poor (scattered nodes) |
| `std::forward_list<int>` | 8 B | +8 B (`next`) + malloc hdr | Poor (scattered nodes) |
| `std::set<int>` / `map` | 48 B | +32 B (color, parent, L, R) + malloc hdr | Poor (tree nodes) |
| `std::unordered_set<int>` | 56 B | +8–16 B (next, cached hash) + bucket ptr | Moderate/Poor |

---

## Part 4: Decision tree — choosing the right container

```text
  Need fast lookup by KEY?
   ├── YES ──► Need sorted order, range queries, or strict O(log n) worst-case?
   │            ├── YES ──► Key only?  ──► std::set  (or std::multiset for duplicates)
   │            │           Key + Val? ──► std::map  (or std::multimap for duplicates)
   │            └── NO  ──► Key only?  ──► std::unordered_set  (or unordered_multiset)
   │                        Key + Val? ──► std::unordered_map  (or unordered_multimap)
   │
   └── NO (sequence / position-based) ──► Size fixed at compile time?
                ├── YES ──► std::array<T, N>
                └── NO  ──► Frequent push/pop at FRONT and BACK?
                             ├── YES ──► std::deque
                             └── NO  ──► Frequent middle insert/erase with iterator stability?
                                          ├── YES ──► Tight RAM & forward-only? ──► std::forward_list
                                          │           Need bidirectional / size? ──► std::list
                                          └── NO  ──► std::vector  ◄── DEFAULT CHOICE!
```

<details><summary>Real-world scenario: Big-O isn't everything — cache locality in embedded & systems C++</summary>

Big-O hides constant factors, and on modern CPUs a **L3 cache miss (~100–200 cycles)** costs ~100× more than an L1 hit (~4 cycles). That means:
- For **small maps ($n < 50$)** or read-heavy lookup tables (e.g., CAN ID → handler, sensor calibration tables), a **sorted `std::vector<std::pair<K, V>>`** with `std::lower_bound` (binary search) uses zero per-node heap allocations and frequently outperforms `std::map` and `std::unordered_map`!
- Rule of thumb: **start with `std::vector`**, measure with a profiler, and switch to node-based containers only when $n$ and the access pattern justify it.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Choosing `std::list` just because you have occasional middle deletes | Traversing to the middle of a `list` is still $O(n)$ with cache misses; `vector` often wins unless you already hold the iterator and `T` is huge/non-movable. |
| Calling `std::sort` on `list`, `forward_list`, `set`, or `unordered_set` | `std::sort` requires Random Access iterators (`array`, `vector`, `deque`). Use `.sort()` on `list`/`forward_list`; `set` is already sorted. |
| Assuming `unordered_map` is always faster than `map` | Poor hashes, tiny $n$, or real-time worst-case requirements can make `map` or sorted `vector` faster and safer. |
| Ignoring `reserve()` on `vector` and `unordered_*` | Repeated reallocations/rehashes add hidden $O(n)$ spikes even when amortized complexity is $O(1)$. |

---

## Summary

- **Default sequence container:** `std::vector` (contiguous, cache-friendly, $O(1)$ random access, amortized $O(1)$ back append).
- **Fixed compile-time size:** `std::array`.
- **Both ends (`push_front` + `push_back`):** `std::deque`.
- **Frequent middle insert/erase with stable iterators:** `std::list` (or `std::forward_list` when RAM is tight).
- **Fast lookup + sorted / range queries / strict worst-case:** `std::set` / `std::map` ($O(\log n)$).
- **Fastest average lookup without ordering:** `std::unordered_set` / `std::unordered_map` (avg $O(1)$).

---

## Check yourself

<details><summary>1. Which STL containers work with global `std::sort(c.begin(), c.end())`, and why?</summary>

Only **`std::array`**, **`std::vector`**, and **`std::deque`**, because `std::sort` requires **Random Access** iterators. (`std::list` and `std::forward_list` have their own member `.sort()`.)

</details>

<details><summary>2. You need a FIFO queue where items are pushed at the back and popped from the front. Why is `std::deque` better than `std::vector`?</summary>

`deque::pop_front()` is **$O(1)$**, whereas `vector::erase(vector.begin())` shifts every remaining element left in **$O(n)$**.

</details>

<details><summary>3. You need to store 100,000 user records keyed by `userId` and query them by ID without ever needing them sorted. Which container do you pick?</summary>

**`std::unordered_map<UserId, User>`** (with `reserve(100000)` upfront) for average **$O(1)$** lookup. (Switch to `std::map` only if you need sorted iteration, range queries, or guaranteed $O(\log n)$ worst-case latency.)

</details>

---

## Interview questions

<details><summary>1. Explain amortized $O(1)$ vs. worst-case $O(1)$ using `std::vector::push_back`.</summary>

Most `push_back` calls simply construct an element in the next free slot ($O(1)$). Occasionally, when `size == capacity`, `vector` reallocates to $2\times$ capacity and moves all $n$ elements ($O(n)$). Averaged over $n$ pushes, the total work is $< 2n$ operations, which is **amortized $O(1)$** — fast on average, but with occasional $O(n)$ latency spikes unless `reserve()` is used.

</details>

<details><summary>2. Why can a `std::vector` beat a `std::list` even for middle insertions when $n$ is a few hundred integers?</summary>

Because finding the insertion position in a `list` still takes $O(n)$ pointer-chasing across scattered heap nodes (causing CPU cache misses), and allocating a node calls `malloc`/`new`. In a `vector`, shifting a few hundred `int`s is a single contiguous `memmove` that runs inside L1 cache in nanoseconds.

</details>

<details><summary>3. When is `std::set`/`std::map` strictly better than `std::unordered_set`/`std::unordered_map`?</summary>

Four cases: (1) you need elements in **sorted order**, (2) you need **range queries** (`lower_bound`/`upper_bound`), (3) you need **guaranteed $O(\log n)$ worst-case** latency without hash-collision or rehash spikes, or (4) keys are cheap to compare with `<` but expensive/hard to hash.

</details>

<details><summary>4. You are designing a Contacts app (like the section's STL project) that needs: display sorted by first or last name, filter by company/group, search by name, and count by company/group. Which containers would you choose?</summary>

Store contacts in a primary **`std::vector<Contact>`** (fast iteration, easy `std::sort` with a lambda for first vs. last name, `std::count_if` / `std::find_if` for filters). If the contact list grows very large and lookups by company/group are frequent, maintain secondary **`std::unordered_multimap<std::string, size_t>`** indexes mapping company/group → index (or `std::map` if alphabetical group summaries are needed).

</details>

---

## Related

- [Contiguous Containers: `std::array` & `std::vector`](02-Contiguous-Containers-array-and-vector.md)
- [Deque & Linked Lists (`deque`, `list`, `forward_list`)](03-Deque-and-Linked-Lists.md)
- [Ordered Associative Containers: `set` & `map`](04-Ordered-Associative-Containers-set-and-map.md)
- [Unordered Containers & Custom Hashing](05-Unordered-Containers-and-Custom-Hashing.md)
