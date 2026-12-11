---
tags: [cpp, cpp/stl, cpp/deque, cpp/list, cpp/forward_list]
aliases: [std::deque, std::list, std::forward_list, Double ended queue, Doubly linked list, Singly linked list]
course: "14 - Standard Template Library"
videos: "4. std::deque; 5. std::list & std::forward_list (C++11)"
---

# Deque & Linked Lists (`deque`, `list`, `forward_list`)

> [!TIP]
> **TL;DR**: When `std::vector`'s single contiguous block isn't enough, STL offers three non-contiguous sequence containers. **`std::deque`** uses a map of fixed-size memory chunks to give $O(1)$ random access *and* $O(1)$ push/pop at **both** ends without moving existing elements. **`std::list`** is a doubly linked list with $O(1)$ insert/erase anywhere (given an iterator) at the cost of 2 pointers per node and no random access. **`std::forward_list`** (C++11) strips that down to a singly linked list with 1 pointer per node and no `size()` for minimum memory footprint.

| Feature | `std::deque<T>` | `std::list<T>` | `std::forward_list<T>` (C++11) |
|---|---|---|---|
| Underlying structure | Map of fixed-size blocks (chunks) | Doubly linked list (`prev`/`next`) | Singly linked list (`next` only) |
| `sizeof` (GCC 64-bit, `int`) | `80` bytes | `24` bytes | `8` bytes (1 head pointer) |
| Per-element overhead | Tiny (amortized block ptr) | 2 pointers (+16 B on 64-bit) | 1 pointer (+8 B on 64-bit) |
| Random access `[]` | $O(1)$ | None | None |
| `push_front` / `pop_front` | $O(1)$ | $O(1)$ | $O(1)$ |
| `push_back` / `pop_back` | $O(1)$ | $O(1)$ | None |
| Middle `insert` / `erase` | $O(n)$ | $O(1)$ (given iterator) | $O(1)$ via `insert_after`/`erase_after` |
| `size()` | $O(1)$ | $O(1)$ (since C++11) | **Not provided** |
| Iterator category | Random Access | Bidirectional | Forward |

**Contents**
1. The problem: `vector` cannot grow at the front or insert in the middle cheaply
2. `std::deque`: double-ended queue with chunked blocks
3. `std::list`: doubly linked list for $O(1)$ middle insert/erase
4. `std::forward_list` (C++11): minimal singly linked list

---

## Part 1: The problem — `vector`'s two weak spots

`std::vector` is unbeatable for random access and back-appends, but two access patterns fight its single contiguous buffer:
1. **Queue / sliding-window pattern (`push_back` + `pop_front` or `push_front`):** Removing or inserting at index 0 in a `vector` shifts all $n$ elements → $O(n)$.
2. **Frequent middle insertions/deletions with stable references:** Inserting/erasing inside a `vector` shifts elements ($O(n)$) and invalidates pointers/iterators.

STL addresses (1) with **`std::deque`** and (2) with **`std::list`** and **`std::forward_list`**.

---

## Part 2: `std::deque` — chunked double-ended queue

### What it is
**Deque** ("deck") = **Double-Ended Queue** (`<deque>`). It supports $O(1)$ `push_back`, `pop_back`, `push_front`, `pop_front`, *and* $O(1)$ random access `[]`, while growing automatically at either end without relocating existing elements.

### Example

```cpp
#include <deque>
#include <iostream>

int main() {
    std::deque<int> dq;
    for (int i = 0; i < 5; ++i) dq.push_back(i * 10);   // 0 10 20 30 40
    for (int i = 0; i < 5; ++i) dq.push_front(i * 10);  // 40 30 20 10 0 0 10 20 30 40

    dq[0] = 100;             // O(1) random access
    dq.pop_front();          // O(1) remove from front
    dq.pop_back();           // O(1) remove from back

    for (int x : dq) std::cout << x << ' ';
}
```

### In memory: map of fixed-size blocks (chunks)

Unlike `vector` (one big contiguous array), `std::deque` stores a **central array of pointers (the "map")**, where each pointer owns a fixed-size contiguous chunk (e.g., 512 bytes = 128 `int`s on GCC libstdc++):

```text
  CENTRAL POINTER MAP (resizable array of chunk pointers)
  ┌─────┬─────────┬─────────┬─────────┬─────┐
  │ ... │ chunk 0 │ chunk 1 │ chunk 2 │ ... │
  └─────┴────┬────┴────┬────┴────┬────┴─────┘
             │         │         │
             ▼         ▼         ▼
        ┌──┬──┬──┬──┐ ┌──┬──┬──┬──┐ ┌──┬──┬──┬──┐
        │--│--│40│30│ │20│10│ 0│ 0│ │10│20│--│--│
        └──┴──┴──┴──┘ └──┴──┴──┴──┘ └──┴──┴──┴──┘
               ▲                      ▲
             front                  back
         ◄── push_front            push_back ──►
         grows left into           grows right into
         empty slots or            empty slots or
         allocates new chunk       allocates new chunk
```

Look how clever this layout is:
- **Random access `dq[i]` is still $O(1)$:** Two simple math steps — `chunk_idx = (start_offset + i) / CHUNK_SIZE`, `elem_idx = (start_offset + i) % CHUNK_SIZE` → double dereference `map[chunk_idx][elem_idx]`.
- **Growing at either end never moves existing elements:** When chunk 0 or chunk 2 fills up, `deque` just allocates one new chunk and stores its pointer in the central map (only the tiny pointer map ever reallocates!).
- **No `data()` method:** Because elements are split across chunks, `deque` is **not** contiguous — you cannot pass `&dq[0]` to a C API expecting a flat array.
- **Middle `insert`/`erase` is still $O(n)$:** Elements between the insertion point and the nearer end must be shifted across chunks.

### Rules
- `deque` is the default backing container for `std::queue` and `std::stack`.
- `push_front`/`push_back` **never invalidate references** to existing elements (unlike `vector`), though they *do* invalidate iterators!

---

## Part 3: `std::list` — doubly linked list

### What it is
`std::list<T>` (`<list>`) is a **doubly linked list**: each element lives in its own heap-allocated node with pointers to both `prev` and `next` nodes.

### Example

```cpp
#include <iostream>
#include <list>

int main() {
    std::list<int> coll{1, 2, 3, 4};
    for (int i = 0; i < 5; ++i) coll.push_back(i * 10);

    auto it = coll.begin();
    ++it;                     // advance 1 step (no it + 1!)
    coll.insert(it, 800);     // O(1): inserts 800 BEFORE *it (2)
    coll.erase(it);           // O(1): removes 2, relinks neighbors

    for (int x : coll) std::cout << x << ' ';
}
```

### In memory: doubly linked nodes + sentinel (GCC 11.4.0, 64-bit)

```text
  STACK: std::list<int> (sizeof == 24 bytes: sentinel.prev, sentinel.next, size)
  ┌──────────────────────────┐
  │ sentinel (end() node)    │◄──────────────────────────────────────┐
  │  prev ──► [node 30]      │                                       │
  │  next ──► [node 10]      │                                       │
  │  size = 3                │                                       │
  └──────────┬───────────────┘                                       │
             ▼                                                       │
       ┌────┬────┬────┐     ┌────┬────┬────┐     ┌────┬────┬────┐    │
       │prev│ 10 │next├────►│prev│ 20 │next├────►│prev│ 30 │next├────┘
       │    │    │    │◄────┤    │    │    │◄────┤    │    │    │
       └────┴────┴────┘     └────┴────┴────┘     └────┴────┴────┘
        8 B  4 B  8 B        (24 bytes per int node on 64-bit!)
             ▲
          begin()
```

**Why `insert(it, 800)` is $O(1)$:** Only 4 pointers are rewired — zero elements are moved or shifted, and **no other iterators or references are invalidated**:

```text
  BEFORE:  [ 10 ] ◄══════════════► [ 20 ] (it)

  AFTER:   [ 10 ] ◄──► [ 800 ] ◄──► [ 20 ] (it still valid!)
```

### Rules
- **No `operator[]` and no `it + n`:** Reaching index $k$ requires walking $k$ pointers ($O(n)$).
- **Pointer/iterator stability:** Inserting or erasing other nodes never invalidates iterators or references to remaining nodes.
- **Member algorithms:** `std::list` provides `.sort()`, `.merge()`, `.splice()`, `.remove()`, `.unique()` — all work by relinking node pointers without copying elements.

---

## Part 4: `std::forward_list` (C++11) — minimal singly linked list

### What it is
`std::forward_list<T>` (`<forward_list>`) is a **singly linked list** designed for strict memory budgets: each node stores only `next` + `data`, and the container object itself is just **one pointer** (`sizeof == 8` bytes on 64-bit — identical to a hand-written C linked list!).

### In memory: singly linked nodes & why `insert_after` / `erase_after` exist

```text
  STACK: std::forward_list<int> (sizeof == 8 bytes: single head pointer, NO size!)
  ┌──────────┐
  │ head     ├──┐
  └──────────┘  ▼
           ┌────┬────┐     ┌────┬────┐     ┌────┬────┐
           │ 40 │next├────►│ 30 │next├────►│ 20 │nullptr
           └────┴────┘     └────┴────┘     └────┴────┘
             ▲
           begin()  (push_front prepends here → elements appear in REVERSE push order!)
```

**Why there is no `insert(it, val)` or `erase(it)`:**
In a singly linked list, a node has **no `prev` pointer**. If `it` points to `[30]`, you cannot rewire `[40]->next` without walking from `head`! So `forward_list` provides **`insert_after(it, val)`** and **`erase_after(it)`** (plus `before_begin()` to insert/erase at the head):

```text
  fl.insert_after(it, 10)  where it points to [40]:

  BEFORE:  [ 40 ] ────────────────► [ 30 ] ──► [ 20 ]
             ▲
             it

  AFTER:   [ 40 ] ──► [ 10 ] ─────► [ 30 ] ──► [ 20 ]
             ▲          ▲
             it       inserted AFTER it (2nd position, NOT 1st!)
```

### Example (verified on GCC 11.4.0)

```cpp
#include <forward_list>
#include <iostream>

int main() {
    std::forward_list<int> fl;
    for (int i = 0; i < 5; ++i) fl.push_front(i * 10);  // 40 30 20 10 0

    fl.insert_after(fl.begin(), 99);   // inserts 99 AFTER 40 → 40 99 30 20 10 0
    fl.erase_after(fl.begin());        // erases 99 (element AFTER 40)
    fl.sort();                         // member sort works! → 0 10 20 30 40

    for (int x : fl) std::cout << x << ' ';
}
```

> [!NOTE]
> The course's Video 11 claims `forward_list` cannot be sorted because it only has forward iterators. While global **`std::sort`** does fail to compile on `forward_list`, `std::forward_list` provides its own **member `fl.sort()`** ($O(n \log n)$ merge sort by pointer relinking), verified above on GCC 11.4.0!

<details><summary>Real-world scenario: embedded / driver use of `forward_list` and `deque`</summary>

- **Embedded event/observer chains:** When RAM is tight and you maintain a list of registered callbacks or ISR handlers that are added/removed dynamically and traversed forward-only, `std::forward_list` adds zero overhead over a hand-coded C `struct Node { T data; Node* next; };`.
- **Telemetry / command queues:** `std::deque` backs `std::queue` for producer-consumer FIFOs where items enter at the back and leave from the front in $O(1)$ without shifting a `vector`.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Passing `&dq[0]` to a C API expecting a contiguous buffer | `std::deque` is chunked, NOT contiguous! Use `std::vector` or `std::array` for contiguous C buffers. |
| Calling `fl.insert_after(fl.begin(), x)` expecting `x` to become the *first* element | `insert_after(begin(), x)` inserts at index 1. Use `push_front(x)` or `insert_after(fl.before_begin(), x)` for index 0. |
| Calling `fl.size()` on `std::forward_list` | Does not exist! Use `fl.empty()` to test emptiness, or `std::distance(fl.begin(), fl.end())` ($O(n)$) if you truly need the count. |
| Calling `std::sort(l.begin(), l.end())` on `list` or `forward_list` | `std::sort` requires Random Access iterators. Use the member function `l.sort()` / `fl.sort()`. |
| Using `std::list<int>` by default for "frequent inserts" on small datasets | Each `int` node takes 24 B + heap allocation overhead + cache misses. Benchmark against `std::vector` first! |

---

## Summary

- **`std::deque`**: chunked map-of-blocks; $O(1)$ random access + $O(1)$ push/pop at **both ends**; not contiguous; references survive end-pushes.
- **`std::list`**: doubly linked list; $O(1)$ insert/erase anywhere with stable iterators/references; +16 B/node overhead; no random access; has `.sort()` and `.splice()`.
- **`std::forward_list`**: singly linked list; 8-byte container, +8 B/node overhead, no `size()`, no `push_back()`; uses `push_front()`, `insert_after()`, `erase_after()`, `before_begin()`, and `.sort()`.

---

## Check yourself

<details><summary>1. How does `std::deque` achieve both $O(1)$ `push_front` AND $O(1)$ random access `dq[i]`?</summary>

It stores elements in fixed-size chunks indexed by a central pointer map. `push_front` simply places elements in unused leading slots or allocates a new chunk at the front of the map (no element shifting), while `dq[i]` computes the chunk index and offset in $O(1)$ arithmetic (`map[chunk][offset]`).

</details>

<details><summary>2. Why does `std::forward_list` have `insert_after`/`erase_after` instead of `insert`/`erase`?</summary>

Each node only holds a `next` pointer (no `prev` pointer). To insert or erase *at* `it`, you'd need to update the *previous* node's `next` pointer, which is unreachable from `it` in $O(1)$. Operating *after* `it` lets `forward_list` update `it->next` in $O(1)$.

</details>

<details><summary>3. If you push `0, 10, 20, 30, 40` into a `std::forward_list` with `push_front`, in what order do they print?</summary>

In **reverse order**: `40 30 20 10 0`, because every `push_front` inserts at the head of the list.

</details>

---

## Interview questions

<details><summary>1. Compare `std::vector` and `std::deque` under the hood. When is `deque` better?</summary>

`vector` uses a single contiguous heap block; `deque` uses a central map of fixed-size heap chunks. `deque` is better when you need $O(1)$ push/pop at **both** ends (FIFO queues, sliding windows), when you want **reference stability** on `push_back`/`push_front` (existing elements never move on growth), or when allocating one giant contiguous block would fail due to memory fragmentation. `vector` is better when you need C-array contiguity (`data()`), maximum cache locality, or minimal `sizeof`.

</details>

<details><summary>2. Why does `std::forward_list` omit `size()` while `std::list` provides $O(1)$ `size()` in C++11?</summary>

`std::forward_list` was designed with a strict "zero overhead vs. a hand-written C singly linked list" philosophy: storing a size counter would double its footprint (from 8 B to 16 B) and force `splice_after(range)` to count spliced elements in $O(n)$ instead of relinking in $O(1)$. `std::list` chose the opposite trade-off in C++11 (storing a `size` member so `size()` is guaranteed $O(1)$).

</details>

<details><summary>3. Why is `std::list::splice` useful, and what is its complexity?</summary>

`splice()` transfers one node or a range of nodes from one `std::list` to another in **$O(1)$** (for single node or whole list) by simply rewiring pointers — **zero copies, zero moves, zero allocations, and zero exceptions** (`noexcept`). Even non-copyable, non-movable objects can be spliced between lists.

</details>

<details><summary>4. What happens to iterators in `std::list` vs `std::deque` when you insert at the front?</summary>

In `std::list`, **all** iterators and references remain valid. In `std::deque`, `push_front` invalidates **all iterators** (because the central pointer map may reallocate), but **references and pointers** to existing elements remain valid (because elements themselves never move between chunks).

</details>

---

## Related

- [STL Overview & Iterators](01-STL-Overview-and-Iterators.md)
- [Contiguous Containers: `std::array` & `std::vector`](02-Contiguous-Containers-array-and-vector.md)
- [Big-O Complexity & Choosing a Container](06-Big-O-Complexity-and-Choosing-a-Container.md)
- [Modern Container Upgrades (C++11–C++20)](08-Modern-Container-Upgrades-Cpp11-to-Cpp20.md)
