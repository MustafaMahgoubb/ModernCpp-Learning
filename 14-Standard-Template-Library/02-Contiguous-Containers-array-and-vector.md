---
tags: [cpp, cpp/stl, cpp/array, cpp/vector]
aliases: [std::array, std::vector, Contiguous containers, Dynamic array, Vector capacity, Vector reallocation]
course: "14 - Standard Template Library"
videos: "2. std::array (C++11); 3. std::vector"
---

# Contiguous Containers: `std::array` & `std::vector`

> [!TIP]
> **TL;DR**: Both `std::array` and `std::vector` store elements **contiguously in memory**, giving $O(1)$ random access (`[]`) and the best CPU cache locality of any STL container. **`std::array<T, N>`** is a zero-overhead wrapper over a fixed-size C array on the stack (`sizeof(std::array<int,5>) == 20`), while **`std::vector<T>`** is a 24-byte stack handle pointing to a heap buffer that grows geometrically when `size() == capacity()`. Use `vector` as your default dynamic container, and `array` when the size is fixed at compile time.

| Feature | `std::array<T, N>` (`<array>`) | `std::vector<T>` (`<vector>`) |
|---|---|---|
| Memory location | Inline (stack / inside enclosing object) | Control block on stack (24 B), elements on heap |
| Size | Fixed at compile time (`N`) | Dynamic at runtime (`push_back`, `resize`) |
| `sizeof` (GCC 64-bit, `int`) | `20` bytes for `array<int, 5>` (zero overhead) | `24` bytes (3 pointers, regardless of `size()`) |
| Random access `[]` / `.at()` | $O(1)$ | $O(1)$ |
| `push_back` / `pop_back` | Not supported | Amortized $O(1)$ / $O(1)$ |
| Middle `insert` / `erase` | Not supported | $O(n)$ (must shift trailing elements) |
| C API interop (`data()`) | `arr.data()` → `T*` | `vec.data()` → `T*` |

**Contents**
1. The problem: raw C arrays decay and raw `new[]` leaks
2. `std::array` (C++11): fixed-size stack array with zero overhead
3. `std::vector`: dynamic contiguous array & geometric growth
4. Why middle `insert`/`erase` is slow (and iterator invalidation)

---

## Part 1: The problem — C arrays forget their size, `new[]` demands manual management

Raw C arrays (`int a[5]`) silently **decay to a pointer** (`int*`) when passed to a function — losing their length, lacking `.size()` and `.begin()`/`.end()`, and refusing value assignment (`a = b`). Meanwhile, resizing a dynamic `new int[n]` buffer by hand requires allocating a bigger block, copying/moving elements, deleting the old block, and tracking both used length and allocated capacity — one missed `delete[]` or exception leaks memory.

STL solves both cases with two contiguous containers: `std::array` (fixed compile-time size) and `std::vector` (resizable heap buffer).

---

## Part 2: `std::array` (C++11) — zero-overhead static array

### What it is
`std::array<T, N>` (`<array>`) is a thin aggregate struct wrapping `T elems[N]`. It never touches the heap, knows its own size via `.size()`, supports iterators and STL algorithms, and does **not** decay to a pointer implicitly.

### Example

```cpp
#include <array>
#include <iostream>

void PrintCArray(const int* ptr, size_t n) {   // legacy C-style API
    for (size_t i = 0; i < n; ++i) std::cout << ptr[i] << ' ';
    std::cout << '\n';
}

int main() {
    std::array<int, 5> arr{3, 1, 8, 5, 9};     // uniform initialization

    for (size_t i = 0; i < arr.size(); ++i) {
        arr[i] = static_cast<int>(i * 10);     // O(1) random access
    }

    for (int x : arr) std::cout << x << ' ';   // range-based for (uses begin/end)
    std::cout << '\n';

    PrintCArray(arr.data(), arr.size());       // backward-compatible with C APIs
}
```

### In memory (GCC 11.4.0, 64-bit)

```text
  STACK FRAME (sizeof(std::array<int, 5>) == 20 bytes == sizeof(int[5]))
  ┌────────┬────────┬────────┬────────┬────────┐
  │   0    │   10   │   20   │   30   │   40   │
  └────────┴────────┴────────┴────────┴────────┘
  offset:  +0       +4       +8       +12      +16
  ▲                                             ▲
  arr.data() / arr.begin()                  arr.end()
  (NO heap allocation, NO pointer indirection, NO hidden size field!)
```

### Rules
- `N` must be a **compile-time constant** (`std::array<int, n>` where `n` is a runtime variable does not compile).
- Pass by `const std::array<T, N>&` to avoid copying all `N` elements by value.
- `arr[i]` has no bounds check (fast); `arr.at(i)` throws `std::out_of_range` if `i >= N`.

---

## Part 3: `std::vector` — dynamic contiguous array

### What it is
`std::vector<T, Allocator>` (`<vector>`) manages a single contiguous heap array that grows automatically when full.

### In memory: stack handle + heap buffer (GCC 11.4.0, 64-bit)

```text
  STACK: std::vector<int> v  (sizeof == 24 bytes: 3 pointers)
  ┌──────────────────┬──────────────────┬──────────────────┐
  │ _M_start         │ _M_finish        │ _M_end_of_storage│
  │ 0x55a0...00      │ 0x55a0...14      │ 0x55a0...20      │
  └────────┬─────────┴────────┬─────────┴────────┬─────────┘
           │                  │                  │
           ▼                  ▼                  ▼
  HEAP:  ┌────┬────┬────┬────┬────┬────┬────┬────┐
         │ 0  │ 10 │ 20 │ 30 │ 40 │ -- │ -- │ -- │   capacity = 8 ints (32 B)
         └────┴────┴────┴────┴────┴────┴────┴────┘   size     = 5 ints (20 B)
         index: 0    1    2    3    4    5    6    7
         ▲                        ▲              ▲
       begin()                  end()      end of allocated buffer
```

- **`size()`** = `_M_finish - _M_start` (elements currently constructed).
- **`capacity()`** = `_M_end_of_storage - _M_start` (slots allocated before next reallocation).

### Geometric growth & reallocation trace

When `push_back` is called while `size() == capacity()`, `vector` cannot extend the heap block in place — it must:
1. Allocate a new larger buffer (GCC libstdc++ doubles capacity `2×`; MSVC grows by `1.5×`).
2. Move (if `noexcept`) or copy all existing elements into the new buffer.
3. Destroy the old elements and free the old buffer.

```text
  BEFORE push_back(40) when size == capacity == 4:
  old heap: [ 0 | 10 | 20 | 30 ]  ◄── FULL!

  REALLOCATION:
  1. alloc new buffer (cap = 8)
  2. move/copy 4 elements ───────────────┐
  3. construct 40 at index 4             ▼
  new heap: [ 0 | 10 | 20 | 30 | 40 | -- | -- | -- ]
  4. destroy & free old heap   (ALL old pointers/iterators/references are NOW DANGLING!)
```

Verified on **GCC 11.4.0 (64-bit libstdc++)**:

| `push_back` # | `size()` | `capacity()` | Reallocated? |
|---:|---:|---:|---|
| 1 (`0`) | 1 | 1 | Yes (0 → 1) |
| 2 (`10`) | 2 | 2 | Yes (1 → 2) |
| 3 (`20`) | 3 | 4 | Yes (2 → 4) |
| 4 (`30`) | 4 | 4 | No |
| 5 (`40`) | 5 | 8 | Yes (4 → 8) |
| 6–8 | 6–8 | 8 | No |
| 9 (`80`) | 9 | 16 | Yes (8 → 16) |

Because capacity multiplies geometrically, reallocations happen only at powers of 2 ($1, 2, 4, 8, \dots, n$), so total copies across $n$ pushes is $< 2n$ → **amortized $O(1)$** per `push_back`. If you know the count ahead of time, call **`v.reserve(n)`** once to avoid all intermediate reallocations.

---

## Part 4: Middle `insert` / `erase` — why shifting costs $O(n)$

### Example

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> coll{1, 2, 3, 4};
    for (int i = 0; i < 5; ++i) {
        coll.push_back(i * 10);
    }

    auto it = coll.begin();
    coll.insert(it, 700);          // O(n): shifts every element right by 1
    coll.erase(coll.begin());      // O(n): shifts every element left by 1
    coll.pop_back();               // O(1): destroys last element, no shift
}
```

### In memory: shifting on `insert` at index 1

```text
  BEFORE insert(begin() + 1, 99):
  ┌────┬────┬────┬────┬────┬────┐
  │ 10 │ 20 │ 30 │ 40 │ -- │ -- │   size = 4, cap = 6
  └────┴────┴────┴────┴────┴────┘
         ▲
         └── insert 99 here: must shift 40→[4], 30→[3], 20→[2]

  AFTER insert:
  ┌────┬────┬────┬────┬────┬────┐
  │ 10 │ 99 │ 20 │ 30 │ 40 │ -- │   size = 5, cap = 6
  └────┴────┴────┴────┴────┴────┘
              └─── shifted right (O(n) moves/copies) ───┘
```

### Iterator invalidation rules for `std::vector`
- **`push_back` / `emplace_back` / `insert`:** If `size() == capacity()` (reallocation), **ALL** iterators, pointers, and references are invalidated. Otherwise, only iterators at or after the insertion point are invalidated.
- **`erase`:** Invalidates iterators at and after the erased position (returns a valid iterator to the next element).
- **`pop_back`:** Invalidates only `end()` and iterators to the removed last element.

<details><summary>Real-world scenario: embedded / driver buffers with `std::array` and `std::vector::reserve`</summary>

- **Fixed CAN/SPI frame or DMA ring buffer:** Use `std::array<uint8_t, 64>` — deterministic stack/static memory, zero heap allocations, `.data()` passes straight into C HAL/DMA drivers.
- **Telemetry/packet capture buffer of runtime-known size:** Use `std::vector<uint8_t>` with `reserve(maxBytes)` at startup so runtime pushes never trigger heap reallocation in a real-time loop.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| `v.erase(v.end())` to remove the last element | `end()` is past-the-end (UB!). Use `v.pop_back()` (after checking `!v.empty()`). |
| Keeping a pointer/reference `&v[0]` across `v.push_back(...)` | Reallocation frees the old buffer → dangling pointer! Call `v.reserve()` upfront or re-index via integer index. |
| Calling `v.resize(100)` when you meant `v.reserve(100)` | `resize(100)` constructs 100 default elements (`size == 100`); `reserve(100)` only allocates raw capacity (`size == 0`). |
| Using `std::vector<T>` with frequent front/middle insertions | Every front insert shifts all $n$ elements. Use `std::deque` (for front/back) or `std::list` (for middle). |
| Erasing inside a loop with `++it` unconditionally | `erase(it)` invalidates `it`; assign `it = v.erase(it)` on match, and `++it` only in the `else` branch. |

---

## Summary

- **`std::array<T, N>`**: fixed compile-time size, stack-allocated, zero overhead vs `T[N]`, supports `.size()`, `.data()`, iterators, and value semantics.
- **`std::vector<T>`**: 3-pointer stack handle (24 B on 64-bit) to a contiguous heap buffer; $O(1)$ random access, amortized $O(1)$ `push_back`, $O(n)$ middle `insert`/`erase`.
- Call **`reserve(n)`** when the target size is known to eliminate repeated reallocations and element moves.
- Never trust pointers/iterators into a `vector` after an operation that may reallocate.

---

## Check yourself

<details><summary>1. What is `sizeof(std::array<int, 5>)` vs `sizeof(std::vector<int>)` (with 5 elements) on 64-bit GCC?</summary>

- `sizeof(std::array<int, 5>)` = **20 bytes** (the 5 `int`s inline; zero extra metadata).
- `sizeof(std::vector<int>)` = **24 bytes** on the stack (3 pointers: start, finish, end-of-storage) + **heap memory** for the elements (`capacity() * 4` bytes).

</details>

<details><summary>2. What is the difference between `v.size()`, `v.capacity()`, `v.resize(n)`, and `v.reserve(n)`?</summary>

- `size()`: number of constructed elements currently in `v`.
- `capacity()`: number of elements the currently allocated buffer can hold before reallocating.
- `resize(n)`: changes `size()` (default-constructs new elements if growing, destroys extras if shrinking).
- `reserve(n)`: ensures `capacity() >= n` without changing `size()`.

</details>

<details><summary>3. Why is `std::vector::push_back` amortized $O(1)$ even though reallocation copies all $n$ elements?</summary>

Because capacity grows geometrically (e.g. `1 → 2 → 4 → 8 → ... → n`). Across $n$ insertions, the total number of element moves during all reallocations sums to $1 + 2 + 4 + \dots + n/2 < n$, so the average work per `push_back` is $< 2$ operations = amortized $O(1)$.

</details>

---

## Interview questions

<details><summary>1. Why does `std::vector` often beat `std::list` in real benchmarks even when inserting/searching?</summary>

**CPU cache locality.** `vector` stores elements contiguously in RAM, so linear scans and shifts trigger hardware prefetching and fit dozens of elements per 64-byte cache line. `list` scatters individually heap-allocated nodes across RAM, causing a cache miss on nearly every pointer hop. For small-to-medium $n$ (hundreds of `int`s), shifting contiguous memory in a `vector` is frequently faster than pointer-chasing a `list`.

</details>

<details><summary>2. What happens to iterators, pointers, and references into a `std::vector` on `push_back`?</summary>

If `size() < capacity()`, no reallocation occurs: all existing pointers/references and iterators before `end()` remain valid (only `end()` is invalidated). If `size() == capacity()`, the vector allocates a new buffer and frees the old one, invalidating **every** iterator, pointer, and reference into the vector.

</details>

<details><summary>3. When would you choose `std::array` over `std::vector` and over a raw C array?</summary>

Choose `std::array<T, N>` when the size is known at compile time and small enough for the stack/object: compared to `vector`, it avoids heap allocation and pointer indirection; compared to a raw C array `T[N]`, it never decays to a pointer, knows `.size()`, supports assignment/comparison, and plugs directly into STL algorithms while staying C-compatible via `.data()`.

</details>

<details><summary>4. How does `std::vector` achieve strong exception safety during reallocation?</summary>

During reallocation, if `T`'s move constructor is `noexcept`, `vector` moves elements into the new buffer (cannot fail). If `T`'s move constructor might throw (not marked `noexcept`), `vector` falls back to **copying** elements so that if an exception is thrown halfway through, the original buffer is still completely intact and unchanged. (See [Modern Container Upgrades](08-Modern-Container-Upgrades-Cpp11-to-Cpp20.md).)

</details>

---

## Related

- [STL Overview & Iterators](01-STL-Overview-and-Iterators.md)
- [Deque & Linked Lists (`deque`, `list`, `forward_list`)](03-Deque-and-Linked-Lists.md)
- [Big-O Complexity & Choosing a Container](06-Big-O-Complexity-and-Choosing-a-Container.md)
- [Modern Container Upgrades (C++11–C++20)](08-Modern-Container-Upgrades-Cpp11-to-Cpp20.md)
