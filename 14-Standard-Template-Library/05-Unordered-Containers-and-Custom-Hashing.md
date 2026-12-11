---
tags: [cpp, cpp/stl, cpp/unordered_map, cpp/unordered_set, cpp/hash]
aliases: [std::unordered_set, std::unordered_map, std::hash, Hash table, Separate chaining, Load factor, Rehashing, Custom hash]
course: "14 - Standard Template Library"
videos: "8. Unordered Containers (C++11) - I; 9. Unordered Containers (C++11) - II; 10. std::hash (C++11)"
---

# Unordered Containers & Custom Hashing

> [!TIP]
> **TL;DR**: C++11's unordered containers (`unordered_set`, `unordered_multiset`, `unordered_map`, `unordered_multimap`) are **hash tables** implemented via **separate chaining** (an array of buckets pointing to linked lists of nodes). When the hash function distributes keys evenly, `find`, `insert`, and `erase` run in **average $O(1)$** — faster than Red-Black trees' $O(\log n)$ — at the cost of unspecified iteration order and occasional **rehashing** when `load_factor = size() / bucket_count()` exceeds `max_load_factor()`. Storing a custom type like `Employee` requires **two** things: a **Hash** functor and an **Equality** functor (comparing the same fields used in the hash).

| Container | Header | Template Parameters | Average `find`/`insert` | Worst-case |
|---|---|---|---|---|
| `std::unordered_set` | `<unordered_set>` | `<Key, Hash, KeyEqual, Alloc>` | $O(1)$ | $O(n)$ (all collide) |
| `std::unordered_multiset` | `<unordered_set>` | `<Key, Hash, KeyEqual, Alloc>` | $O(1)$ | $O(n)$ |
| `std::unordered_map` | `<unordered_map>` | `<Key, Val, Hash, KeyEqual, Alloc>` | $O(1)$ | $O(n)$ |
| `std::unordered_multimap` | `<unordered_map>` | `<Key, Val, Hash, KeyEqual, Alloc>` | $O(1)$ | $O(n)$ |

**Contents**
1. The problem: paying $O(\log n)$ tree traversal when you don't need sorting
2. In memory: hash table buckets, separate chaining, collisions & rehashing
3. Using `unordered_set` / `unordered_map` and inspecting buckets
4. Custom types with `std::hash`: hashing & equality for `Employee`

---

## Part 1: The problem — paying for sorting you never use

`std::set` and `std::map` keep elements sorted at all times, which costs $O(\log n)$ pointer hops on every lookup and insert. If you just want to ask "is this session ID / sensor tag / username present?" and **never care about sorted order**, a **hash table** jumps directly to the element's bucket in **$O(1)$** average time.

---

## Part 2: In memory — hash table with separate chaining

### How insertion and collision handling work

1. Pass the key into the **hash function** → produces a `size_t` hash code.
2. Map the hash code to a bucket index (`hash % bucket_count()`).
3. Store the element in a linked-list node attached to that bucket (**separate chaining**).

```text
  INSERT "Hulk", "Batman", "Iron man":

  key ──► std::hash<string> ──► hash % bucket_count() ──► bucket index

  BUCKETS (dynamic array of pointers)      CHAINED NODES (linked list per bucket)
  ┌─────┬─────────┐
  │ [0] │   ●─────┼──► ┌────────────┬──────┐
  ├─────┼─────────┤    │ "Batman"   │ null │
  │ [1] │  null   │    └────────────┴──────┘
  ├─────┼─────────┤
  │ [2] │   ●─────┼──► ┌────────────┬──────┐    ┌────────────┬──────┐
  ├─────┼─────────┤    │ "Hulk"     │  ●───┼───►│ "Iron man" │ null │  ◄── COLLISION!
  │ [3] │  null   │    └────────────┴──────┘    └────────────┴──────┘      (same bucket)
  └─────┴─────────┘
```

- **Collision:** Two different keys hash to the same bucket index. Separate chaining appends the new node to that bucket's list.
- **Why collisions hurt:** Searching a bucket walks its linked list linearly using `KeyEqual` (`operator==`). If every key collided into bucket 2, lookup degrades from $O(1)$ to **$O(n)$**!

### Load factor & rehashing

$$\text{load\_factor} = \frac{\text{size()}}{\text{bucket\_count()}}$$

When `load_factor()` exceeds `max_load_factor()` (default `1.0`), the container **rehashes**: allocates a larger bucket array, recomputes `hash % new_bucket_count` for every existing node, and relinks nodes into their new buckets.

```text
  BEFORE REHASH (7 elems, 13 buckets, lf = 0.54)   AFTER REHASH (14 elems, 29 buckets, lf = 0.48)
  [0..12]  ──► chains getting denser               [0..28]  ──► spread across 29 buckets
  (Note: rehashing invalidates ALL iterators,      (existing element references/pointers remain valid
   because bucket positions change!)                because nodes are relinked, not copied!)
```

> [!NOTE]
> **MSVC vs. GCC bucket counts:** In Video 9 (MSVC), `unordered_set` grew from `8` buckets → `64` buckets (powers of 2). On **GCC 11.4.0 (64-bit libstdc++)**, `unordered_set` uses **prime** bucket counts (`13` → `29`), verified below:
> - 7 elements → `bucket_count() = 13`, `load_factor() = 0.538462`
> - 14 elements → `bucket_count() = 29`, `load_factor() = 0.482759`
>
> Also note: Video 8 states "iterators in unordered containers are constant." That is true for `unordered_set` (keys cannot be mutated), whereas in `unordered_map`, only `it->first` (the key) is `const` — `it->second` (the value) **can** be modified through a non-const iterator.

---

## Part 3: Using `unordered_set` & `unordered_map`

```cpp
#include <iostream>
#include <string>
#include <unordered_map>
#include <unordered_set>

int main() {
    std::unordered_set<std::string> heroes{
        "Hulk", "Batman", "Green Lantern", "The Flash",
        "Wonder Woman", "Iron man", "Wolverine"
    };

    for (const auto& name : heroes) {
        std::cout << "Bucket #" << heroes.bucket(name) << " -> " << name << '\n';
    }
    std::cout << "Buckets: " << heroes.bucket_count()
              << " | Size: " << heroes.size()
              << " | Load factor: " << heroes.load_factor() << '\n';

    std::unordered_map<std::string, std::string> universe;
    universe["Batman"] = "DC";
    universe["Iron man"] = "Marvel";
    universe.insert({"Superman", "DC"});

    for (const auto& [hero, pub] : universe) {
        std::cout << "Bucket #" << universe.bucket(hero)
                  << " -> " << hero << " (" << pub << ")\n";
    }
}
```

- Need duplicates? Use `std::unordered_multiset` or `std::unordered_multimap` (note: `unordered_multimap` has no `operator[]`).
- Know the expected element count? Call **`c.reserve(n)`** upfront so the table allocates enough buckets once and never rehashes during inserts.

---

## Part 4: Custom types with `std::hash` (`Employee` example)

### Why custom types fail by default
The STL provides `std::hash<T>` specializations for built-in types (`int`, `double`, pointers) and `std::string`, **not** for your own structs. To store `Employee` in an `unordered_set` or as a key in an `unordered_map`, you must supply:
1. **Hash functor (`EmployeeHash`)**: `size_t operator()(const Employee&) const`
2. **Equality functor (`EmployeeEqual`)**: `bool operator()(const Employee&, const Employee&) const` (or overload `operator==` on `Employee`).

```text
  LOOKUP Employee{"Umar", 123}:
  Employee ──► EmployeeHash(e) ──► bucket #1 ──► walk chain comparing with EmployeeEqual(e, node)
                                                       ▲
                                  INVARIANT: if Equal(a, b) is true, Hash(a) MUST equal Hash(b)!
```

### Example (verified on GCC 11.4.0)

```cpp
#include <functional>
#include <iostream>
#include <string>
#include <unordered_set>

class Employee {
    std::string m_Name;
    int m_Id;
public:
    Employee(std::string name, int id) : m_Name(std::move(name)), m_Id(id) {}
    const std::string& GetName() const { return m_Name; }
    int GetId() const { return m_Id; }
};

struct EmployeeHash {
    size_t operator()(const Employee& emp) const {
        auto h1 = std::hash<std::string>{}(emp.GetName());
        auto h2 = std::hash<int>{}(emp.GetId());
        // Simple XOR + shift; in production prefer boost::hash_combine
        return h1 ^ (h2 << 1);
    }
};

struct EmployeeEqual {
    bool operator()(const Employee& e1, const Employee& e2) const {
        return e1.GetId() == e2.GetId() && e1.GetName() == e2.GetName();
    }
};

int main() {
    std::unordered_set<Employee, EmployeeHash, EmployeeEqual> staff;
    staff.insert(Employee{"Umar", 123});
    staff.insert(Employee{"Bob", 678});
    staff.insert(Employee{"Joey", 612});

    for (const auto& e : staff) {
        std::cout << "bucket=" << staff.bucket(e)
                  << " -> " << e.GetId() << ":" << e.GetName() << '\n';
    }
}
```

Verified output (GCC 11.4.0, 64-bit):
```text
bucket=8 -> 612:Joey
bucket=0 -> 678:Bob
bucket=1 -> 123:Umar
```

<details><summary>Deep dive: why plain `h1 ^ h2` is a weak hash combiner (and `boost::hash_combine`)</summary>

XOR is **symmetric** (`a ^ b == b ^ a`) and **self-cancelling** (`a ^ a == 0`). If a `Point{x, y}` hashes as `hash(x) ^ hash(y)`, then `{3, 5}` and `{5, 3}` always collide, and every diagonal point `{k, k}` hashes to `0`!

`boost::hash_combine` breaks symmetry with a golden-ratio constant (`0x9e3779b9`) and bit shifts:

```cpp
template<typename T>
void hash_combine(size_t& seed, const T& val) {
    seed ^= std::hash<T>{}(val) + 0x9e3779b9 + (seed << 6) + (seed >> 2);
}
```

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Hashing `{name, id}` in `Hash`, but comparing only `id` in `Equal` | Breaks the hash contract (`a == b` must imply `hash(a) == hash(b)`) → duplicates slip in or lookups fail! Compare the exact same fields. |
| Relying on iteration order of `unordered_set` / `unordered_map` | Order is unspecified and changes on rehash. Use `std::set` / `std::map` if order matters. |
| Inserting many elements without `reserve()` | Triggers multiple full-table rehashes. Call `c.reserve(expected_count)` upfront. |
| Using `unordered_map[key]` just to check membership | Same trap as `std::map`: inserts `{key, Value{}}` if missing! Use `find(key)` or C++20 `contains(key)`. |
| Using `unordered_map` in hard real-time / safety-critical loops | Worst-case $O(n)$ collisions or a sudden rehash spike can blow latency budgets; prefer `std::map` or a fixed open-addressing table. |

---

## Summary

- Unordered containers are **hash tables** using **separate chaining** (bucket array → linked lists).
- Average $O(1)$ `find`, `insert`, `erase`; worst-case $O(n)$ under heavy collisions.
- `load_factor = size() / bucket_count()`; exceeding `max_load_factor()` triggers a **rehash** (invalidating iterators, keeping node references valid).
- Custom keys need both a **Hash** functor and an **Equality** functor matching the exact same attributes (prefer `boost::hash_combine` over raw XOR).

---

## Check yourself

<details><summary>1. What is the load factor of a hash table, and what happens when it gets too high?</summary>

`load_factor = size() / bucket_count()`. As it grows, more keys collide into the same buckets, lengthening the chained lists and degrading lookups toward $O(n)$. Once it exceeds `max_load_factor()` (default `1.0`), the container **rehashes** into a larger bucket array.

</details>

<details><summary>2. What two things must you provide to store a custom class `Employee` in `std::unordered_set`?</summary>

1. A **hash function object** (`size_t operator()(const Employee&) const`) that computes a hash from the key attributes.
2. An **equality predicate** (`bool operator()(const Employee&, const Employee&) const` or `operator==`) that compares the exact same attributes.

</details>

<details><summary>3. If `e1 == e2` is true, what MUST be true about `hash(e1)` and `hash(e2)`? What about the converse?</summary>

- `e1 == e2` **must** imply `hash(e1) == hash(e2)` (otherwise `find(e2)` searches the wrong bucket!).
- The converse is **not** required: `hash(e1) == hash(e2)` does *not* imply `e1 == e2` (that's a normal hash collision, resolved by `KeyEqual`).

</details>

---

## Interview questions

<details><summary>1. How does the C++ standard library implement `std::unordered_map`, and why not open addressing?</summary>

The C++ standard mandates **pointer/reference stability** across insertions and rehashes, plus a bucket-inspection API (`bucket_count`, `bucket_size`, `begin(n)`). Those guarantees effectively require **node-based separate chaining** (each element lives in its own heap node linked into a bucket chain). Open-addressing hash tables (like Abseil's `flat_hash_map`) move elements inside a flat array during rehash, which is faster and more cache-friendly but violates the standard's reference-stability guarantee.

</details>

<details><summary>2. What happens to iterators vs. references during a rehash of `std::unordered_map`?</summary>

- **All iterators** are invalidated (bucket layout and traversal order changed).
- **Pointers and references** to existing elements remain **valid** (the nodes themselves stay at their original heap addresses; only their bucket links are rewired).

</details>

<details><summary>3. Why is `std::unordered_map` sometimes slower than `std::map` or even a sorted `std::vector`?</summary>

Hash tables pay a constant overhead per lookup (computing the hash + modulo + pointer-chasing heap nodes). For small $n$ (e.g. $< 20$ elements), a contiguous `std::vector` with linear/binary search fits in a single CPU cache line and beats both. Under a poor hash function or adversarial inputs (hash-flooding DoS), `unordered_map` degrades to $O(n)$, whereas `std::map` is always bounded by $O(\log n)$.

</details>

<details><summary>4. What is the difference between `reserve(n)` and `rehash(b)` on unordered containers?</summary>

- `reserve(n)` sets the bucket count large enough to hold at least `n` **elements** without triggering a rehash (`ceil(n / max_load_factor())` buckets).
- `rehash(b)` sets the number of **buckets** to at least `b`.

In practice, always prefer `reserve(n)` because you think in terms of element count, not bucket count.

</details>

---

## Related

- [Ordered Associative Containers: `set` & `map`](04-Ordered-Associative-Containers-set-and-map.md)
- [Big-O Complexity & Choosing a Container](06-Big-O-Complexity-and-Choosing-a-Container.md)
- [STL Algorithms & User-Defined Types](07-STL-Algorithms-and-User-Defined-Types.md)
- [Modern Container Upgrades (C++11–C++20)](08-Modern-Container-Upgrades-Cpp11-to-Cpp20.md)
