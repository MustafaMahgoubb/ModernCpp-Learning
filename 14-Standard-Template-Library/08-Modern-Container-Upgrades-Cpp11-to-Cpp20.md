---
tags: [cpp, cpp/stl, cpp/cpp11, cpp/cpp17, cpp/cpp20]
aliases: [emplace_back, noexcept move, shrink_to_fit, vector::data, Erase-remove idiom, std::erase, emplace_hint, set::extract, contains]
course: "14 - Standard Template Library"
videos: "14-18. Container Changes in C++11 - I to V"
---

# Modern Container Upgrades (C++11–C++20)

> [!TIP]
> **TL;DR**: Modern C++ upgraded every STL container for zero-waste construction, safer reallocation, and cleaner APIs: **`emplace_back`/`emplace`** (C++11) construct objects directly inside container memory without temporaries; **`noexcept` move constructors** (C++11) unlock moving instead of copying during `vector` reallocation; **`shrink_to_fit()`** and **`data()`** (C++11) trim unused capacity and expose contiguous buffers safely; **`std::erase`** (C++20) replaces the verbose erase-remove idiom; and **`extract()`** (C++17) + **`contains()`** (C++20) let you mutate associative keys without copying and test membership cleanly.

| Feature | Standard | Applies to | What it replaces / improves |
|---|---|---|---|
| Brace initialization `{...}` | C++11 | All containers | Replaces repeated `push_back`/`insert` at creation |
| `noexcept` `begin()`/`end()` | C++11 | All containers | Guarantees iterator creation never throws |
| `emplace` / `emplace_back` / `emplace_front` | C++11 | All containers | Constructs element in-place (avoids temp + move/copy) |
| Move-aware reallocation (`noexcept`) | C++11 | `vector` (and all) | Moves instead of copies on reallocation when move ctor is `noexcept` |
| `shrink_to_fit()` / `data()` | C++11 | `vector`, `string` (`shrink_to_fit` also `deque`) | Releases excess capacity; raw `T*` buffer for C/file I/O |
| `std::erase` / `std::erase_if` | **C++20** | Sequence (and assoc. `erase_if`) | Uniform value-based erasure (replaces erase-remove idiom) |
| `emplace_hint(it, args...)` | C++11 | Associative / unordered | Amortized $O(1)$ insert when iterator hint is accurate |
| `extract(key_or_it)` | **C++17** | Associative & unordered | Unlinks node handle to mutate key with **zero copies** |
| `contains(key)` | **C++20** | Associative & unordered | Returns `bool` instead of `c.find(k) != c.end()` |

> [!NOTE]
> The course video titles label all five lectures "Container Changes in C++11 - I..V", even though `extract()` was introduced in **C++17** and `std::erase()` / `contains()` were introduced in **C++20**. Each feature is tagged with its exact C++ standard above.

**Contents**
1. Brace initialization & in-place construction (`emplace_back` vs. `push_back`)
2. Move-aware `std::vector` reallocation — why `noexcept` is mandatory
3. `vector::shrink_to_fit()` and `vector::data()` for RAII buffers
4. Erase-remove idiom vs. C++20 `std::erase`
5. Associative upgrades: `emplace_hint`, C++20 `contains`, and C++17 `extract`

---

## Part 1: `emplace_back` vs. `push_back` (C++11)

### The problem
With `v.push_back(5)` on `std::vector<Integer>`, C++ must first construct a **temporary** `Integer(5)` on the stack, then **move (or copy)** it into the vector's buffer, then destroy the temporary — two constructions for one element!

### In memory: `push_back` vs. `emplace_back`

```text
  v.push_back(5):
  STACK:  [ temp Integer(5) ] ──(move/copy)──► HEAP: [ slot: Integer(5) ]
                  └── destroyed immediately!   (2 constructor calls!)

  v.emplace_back(5):                           (variadic perfect-forwarding)
  args (5) ──────(placement new in-place)────► HEAP: [ slot: Integer(5) ]
                                               (1 constructor call, ZERO temp!)
```

### Example

```cpp
std::vector<std::pair<int, std::string>> pairs;

// push_back: must construct a temporary pair first
pairs.push_back(std::pair<int, std::string>(1, "One"));

// emplace_back: forwards (1, "One") directly to pair's constructor in-place
pairs.emplace_back(1, "One");
```

### Rule: when `emplace_back` actually helps
- **Creating a new object from constructor arguments** (`v.emplace_back(1, "One")`): `emplace_back` wins (constructs in-place, avoids temporary).
- **Inserting an already-existing lvalue object** (`Integer val(5); v.emplace_back(val);`): **no difference** from `v.push_back(val)` — both copy `val` into the container.
- Sequence containers provide `emplace_back`, `emplace`, and `emplace_front` (`vector` omits `emplace_front`).

---

## Part 2: Move-aware `std::vector` — the `noexcept` catch (C++11)

### The problem
When `std::vector<Integer>` reallocates (e.g. capacity `1 → 2`), the old buffer is about to be destroyed anyway — so `vector` *should* **move** existing elements instead of **copying** them. Yet if `Integer`'s move constructor is **not marked `noexcept`**, `vector` silently falls back to **copying**!

### Why: strong exception safety during reallocation

```text
  Moving elements 0..k-1 into new buffer when element k THROWS:
  old buffer: [ moved-from | moved-from |  elem k (THREW!) | elem k+1 ]
  new buffer: [   elem 0   |   elem 1   |  <incomplete>    |          ]
                 ▲
                 └── CANNOT roll back! Old buffer is already gutted!

  Copying elements 0..k-1 when element k THROWS:
  old buffer: [   elem 0   |   elem 1   |  elem k          | elem k+1 ] ◄── UNTOUCHED!
  new buffer: destroy 0..k-1 & free new buffer → vector stays 100% valid!
```

Therefore, `std::vector` uses `std::move_if_noexcept`: it moves **only if** the move constructor is `noexcept` (or if the type is non-copyable).

### Verified output (GCC 11.4.0, 64-bit)

```cpp
// Integer(Integer&&) WITHOUT noexcept:
std::vector<Integer> v;
v.emplace_back(1);
v.emplace_back(2);   // triggers reallocation 1 → 2
// Output:
//   Integer(int=1)
//   Integer(int=2)
//   Integer(const Integer&) [COPY 1]    ◄── FELL BACK TO COPY!

// Integer(Integer&&) noexcept:
// Output:
//   Integer(int=1)
//   Integer(int=2)
//   Integer(Integer&&) noexcept [MOVE 1] ◄── MOVED!
```

**Rule:** Always mark your move constructor and move assignment operator **`noexcept`** (whenever they cannot throw — e.g. pointer/handle swaps).

---

## Part 3: `vector::shrink_to_fit()` & `vector::data()` (C++11)

### `shrink_to_fit()` — reclaiming unused capacity
Erasing elements from a `vector` lowers `size()`, **never** `capacity()`. Calling `shrink_to_fit()` requests the vector to reallocate down to `size()`.

Verified on **GCC 11.4.0 (64-bit libstdc++)**:

| Step | `size()` | `capacity()` |
|---|---:|---:|
| After 100 `push_back`s | 100 | 128 *(MSVC: 141)* |
| After `erase(begin, begin + 90)` | 10 | 128 *(memory still held!)* |
| After `shrink_to_fit()` | 10 | 10 *(trimmed!)* |

*(Note: `shrink_to_fit()` is a non-binding request in the standard, though GCC/Clang/MSVC all honor it.)*

### `data()` — RAII buffer for file / C APIs
Instead of `new char[fileSize]` + manual `delete[]` (risking leaks on early returns or exceptions), use `std::vector<char>` (or `std::string`) and pass `.data()` to C/OS read APIs:

```cpp
#include <filesystem>
#include <fstream>
#include <vector>

void ReadFile(const std::filesystem::path& path) {
    auto sz = std::filesystem::file_size(path);
    std::vector<char> buffer(sz);            // zero-initialized, RAII-managed
    std::ifstream in(path, std::ios::binary);
    in.read(buffer.data(), static_cast<std::streamsize>(buffer.size()));
    // automatic cleanup on scope exit — no delete[]!
}
```

---

## Part 4: Erase-remove idiom vs. C++20 `std::erase`

Before C++20, removing all `2`s by value from a `vector` vs. a `list` was inconsistent:
- `std::list` had member `l.remove(2)`.
- `std::vector` and `std::deque` only had position-based `erase(it)`, forcing the clunky **erase-remove idiom**:

```cpp
// Pre-C++20 erase-remove idiom (vector / deque):
v.erase(std::remove(v.begin(), v.end(), 2), v.end());
```

```text
  STEP 1: std::remove(begin, end, 2) shifts kept elements left (size UNCHANGED!)
  before: [ 1 | 2 | 3 | 2 | 4 | 2 ]
  after:  [ 1 | 3 | 4 | ? | ? | ? ]   returns new_end ──► index 3

  STEP 2: v.erase(new_end, v.end()) actually shrinks size:
  result: [ 1 | 3 | 4 ]               size = 3
```

**C++20 `std::erase(container, value)`** (and `std::erase_if(container, pred)`) unifies this across `vector`, `deque`, `list`, `forward_list`, and `string`:

```cpp
// C++20: identical one-liner for vector, list, and deque!
auto n1 = std::erase(v, 2);    // returns number of erased elements (3)
auto n2 = std::erase(l, 2);    // returns 2
auto n3 = std::erase(d, 2);    // returns 2
```

> [!NOTE]
> Video 17 says `std::erase` returns `void`. In fact, C++20 **`std::erase` and `std::erase_if` return `size_type`** — the number of elements removed (verified on GCC 11.4.0 with `-std=c++20`: `v=3, l=2, d=2`).

---

## Part 5: Associative container upgrades (`emplace_hint`, `contains`, `extract`)

### 1. `emplace_hint(hint_it, args...)` (C++11)
If you already have an iterator pointing right where the new key belongs (e.g., inserting already-sorted data with `s.end()` as hint), `s.emplace_hint(hint, args...)` drops insertion from $O(\log n)$ to **amortized $O(1)$**. A *wrong* hint still inserts correctly, but can be slightly slower than plain `emplace()`.

### 2. `contains(key)` (C++20)
Replaces `if (s.find(key) != s.end())` with readable `if (s.contains(key))` returning `bool` (available on `set`, `multiset`, `map`, `multimap`, and all `unordered_*`).

### 3. `extract()` (C++17) — mutating a key with zero copies
Because keys in `set`/`map` are `const`, changing `"umar"` → `"Umar"` previously required copying the string, `erase()`, and `insert()` (which fails completely for move-only types like `std::unique_ptr`!).

C++17 **`extract()`** unlinks the tree node from the container and returns a move-only **node handle** owning that exact heap node:

```text
  1. auto node = names.extract(it);     // UNLINKS node from Red-Black tree (ZERO copy, ZERO alloc!)
        Tree:  [ "bob" ] ──► [ "joey" ]          node handle ──► [ "umar" ]  (now mutable!)

  2. node.value()[0] = 'U';             // Mutate key in place!  [ "Umar" ]

  3. names.insert(std::move(node));     // RE-LINKS the exact same node in sorted position!
        Tree:  [ "Umar" ] ──► [ "bob" ] ──► [ "joey" ]
```

Verified on **GCC 11.4.0 (C++17)**:
```cpp
std::set<std::string> names{"umar", "bob", "joey"};
if (auto it = names.find("umar"); it != names.end()) {
    auto node = names.extract(it);   // unlinks node, no copy/deallocation
    node.value()[0] = 'U';           // mutate key directly
    names.insert(std::move(node));   // re-inserts same node; prints: Umar bob joey
}
```
*(In `std::map`, use `node.key()` to mutate the key and `node.mapped()` for the value!)*

<details><summary>Real-world scenario: zero-allocation priority updates in embedded/networking</summary>

In a timer wheel or packet scheduler storing pending jobs in a `std::map<Timestamp, Job>` where `Job` holds a move-only `std::unique_ptr<Packet>`, rescheduling a job's `Timestamp` with `extract()` → `node.key() = newTime` → `insert(std::move(node))` updates the tree with **zero heap allocations, zero deallocations, and zero copies** — even for non-copyable payloads!

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Forgetting `noexcept` on your class's move constructor | `std::vector` silently copies instead of moving on reallocation! Always mark non-throwing move ops `noexcept`. |
| Calling `std::remove(v.begin(), v.end(), x)` without `v.erase(...)` | `std::remove` does NOT shrink the vector — it leaves garbage at the tail! Pair with `v.erase(...)` or use C++20 `std::erase(v, x)`. |
| Passing `v.data()` to a C function that writes past `v.size()` | Buffer overflow = UB! Always `v.resize(requiredSize)` (not `reserve`) before writing into `v.data()`. |
| Copying a `node_type` returned by `extract()` | Node handles are move-only. Always pass `std::move(node)` into `insert()`. |
| Using `emplace_back` blindly when `push_back` is safer | `emplace_back` invokes `explicit` constructors (e.g. `vector<vector<int>> v; v.emplace_back(1000000);` silently allocates a 1M-element vector!). Use `push_back` when passing an already-constructed object. |

---

## Summary

- **`emplace_back` / `emplace`** (C++11): constructs objects in-place from constructor args (no temporary); identical to `push_back` when given an existing lvalue.
- **Mark move operations `noexcept`** so `std::vector` moves instead of copies during reallocation.
- **`shrink_to_fit()`** trims excess `vector` capacity; **`data()`** gives RAII-safe raw buffer access for C/file APIs.
- **C++20 `std::erase(c, val)`** replaces the erase-remove idiom and returns the erased count.
- **C++11 `emplace_hint`**, **C++17 `extract()`** (zero-copy key mutation via node handles), and **C++20 `contains()`** modernize associative containers.

---

## Check yourself

<details><summary>1. Why did `std::vector<Integer>` call the COPY constructor during reallocation even though `Integer` had a move constructor?</summary>

Because `Integer`'s move constructor was not marked **`noexcept`**. To preserve the strong exception guarantee during reallocation, `std::vector` uses `std::move_if_noexcept`, which falls back to copying if moving could throw.

</details>

<details><summary>2. What is the bug in `std::vector<char> buf; buf.reserve(1024); file.read(buf.data(), 1024);`?</summary>

`reserve(1024)` only allocates raw memory — `buf.size()` is still `0`! Writing directly into `buf.data()` beyond `buf.size()` is Undefined Behavior (and `buf.size()` stays 0). Use **`buf.resize(1024)`** instead.

</details>

<details><summary>3. How does C++17 `set::extract()` let you modify a key in a `std::set` without copying or reallocating?</summary>

`extract(it)` unlinks the existing heap node from the tree and transfers its ownership into a move-only node handle (`node_type`). You mutate `node.value()` in place and re-link the exact same node with `insert(std::move(node))`.

</details>

---

## Interview questions

<details><summary>1. Explain the exact difference between `push_back` and `emplace_back`. When is `emplace_back` NOT faster?</summary>

`push_back` takes an already-constructed `T` (or constructs a temporary `T` first, then moves/copies it into the container). `emplace_back` uses variadic templates and perfect forwarding to construct `T` directly in the container's storage via placement `new`. When you already have an lvalue `T obj;`, `v.emplace_back(obj)` still invokes `T`'s copy constructor — identical to `v.push_back(obj)`.

</details>

<details><summary>2. Why does `std::vector` require `noexcept` on move constructors to use them during reallocation?</summary>

`std::vector::push_back` offers the **strong exception guarantee**: if an exception is thrown, the vector must remain in its exact prior state. If moving the 5th element throws after elements 0–3 were already moved out of the old buffer, the old buffer is corrupted and rollback is impossible. By falling back to copying whenever `std::is_nothrow_move_constructible_v<T>` is `false`, the old buffer stays intact if a copy throws.

</details>

<details><summary>3. Why did `std::remove` not actually change the size of a `std::vector`?</summary>

Because `std::remove` is a generic `<algorithm>` that only receives **iterators** (`first`, `last`) — it has no reference to the container itself and therefore cannot call `erase()` or modify `size()`. It shifts retained elements to the front and returns the new logical end iterator, which you must pass to `v.erase(new_end, v.end())`. C++20 `std::erase(v, val)` wraps both steps cleanly.

</details>

<details><summary>4. What happens if you call `names.insert(std::move(node))` after `extract()`, and the mutated key collides with a key already in `names`?</summary>

The insertion fails gracefully: `insert(std::move(node))` returns an `insert_return_type` with `.inserted == false`, `.position` pointing to the existing duplicate element, and `.node` still holding ownership of your extracted node (so nothing is leaked or overwritten).

</details>

---

## Related

- [Contiguous Containers: `std::array` & `std::vector`](02-Contiguous-Containers-array-and-vector.md)
- [Ordered Associative Containers: `set` & `map`](04-Ordered-Associative-Containers-set-and-map.md)
- [Move Semantics](../05-Move-Semantics/README.md)
- [Exception Handling & `noexcept`](../10-Exception-Handling/README.md)
