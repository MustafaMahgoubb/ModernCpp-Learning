---
tags: [cpp, cpp/stl, cpp/algorithms, cpp/lambdas]
aliases: [STL algorithms, std::sort, std::count_if, std::find_if, std::for_each, User-defined types in STL, Predicates]
course: "14 - Standard Template Library"
videos: "12. Algorithms - Part I; 13. Algorithms - Part II"
---

# STL Algorithms & User-Defined Types

> [!TIP]
> **TL;DR**: STL algorithms (`<algorithm>`) operate on iterator pairs `[begin, end)` independently of the container type, making code shorter, clearer, and often faster than handwritten loops. For **user-defined types** like `Employee`, you don't have to hardcode `operator<` or `operator==` inside the class — pass a **predicate** (lambda or functor) to `std::sort`, `std::count_if`, `std::find_if`, or a custom comparator struct (`EmpCompare`) to `std::set`. Uniquely, **`std::for_each` returns its functor by value**, letting a stateful functor (`EmpIds`) collect results cleanly.

| Algorithm (`<algorithm>`) | Purpose | Customization | Return value |
|---|---|---|---|
| `std::sort(first, last, cmp)` | Sorts random-access range in $O(n \log n)$ | Binary predicate `cmp(a, b)` | `void` |
| `std::count` / `std::count_if` | Counts matching elements in $O(n)$ | Value (`==`) or unary predicate | Count (`difference_type`) |
| `std::find` / `std::find_if` | Finds first matching element in $O(n)$ | Value (`==`) or unary predicate | Iterator (or `last` if not found) |
| `std::for_each(first, last, fn)` | Applies `fn` to every element in $O(n)$ | Any callable / stateful functor | **Copy/move of `fn`** |

**Contents**
1. The problem: handwritten loops hide intent and hardcode operators
2. Storing & sorting user-defined types (`Employee`) with predicates vs. operators
3. Searching, counting, and stateful `std::for_each` (`EmpIds`)
4. Global algorithms vs. container member functions

---

## Part 1: The problem — raw loops vs. self-documenting algorithms

Compare these two snippets counting C++ programmers in `std::vector<Employee> v`:

```cpp
// Handwritten loop: reader must mentally parse the loop body to learn the goal
int cppCount{};
for (const auto& e : v) {
    if (e.GetProgrammingLanguage() == "C++")
        ++cppCount;
}

// STL algorithm: the name "count_if" declares intent immediately
auto cppCount = std::count_if(v.begin(), v.end(), [](const auto& e) {
    return e.GetProgrammingLanguage() == "C++";
});
```

STL algorithms also work across any compatible container (`vector`, `deque`, `array`, `list`, `set`, raw pointers) via iterators:

```text
  std::vector<Employee> v  ──► [v.begin(), v.end()) ──► std::sort / find_if / count_if
                                                              ▲
                                                   predicate (lambda or functor)
                                                   defines policy without editing Employee!
```

---

## Part 2: User-defined types (`Employee`) — operators vs. callbacks

### Course running example (`Algorithms.zip`)

```cpp
class Employee {
    std::string m_Name;
    int m_Id;
    std::string m_ProgLang;
public:
    Employee(const std::string& n, int id, const std::string& pl)
        : m_Name(n), m_Id(id), m_ProgLang(pl) {}
    const std::string& GetName() const { return m_Name; }
    int GetId() const { return m_Id; }
    const std::string& GetProgrammingLanguage() const { return m_ProgLang; }
};
```

If you call `std::sort(v.begin(), v.end())` on `std::vector<Employee>`, it fails to compile because `std::sort` defaults to `operator<`, which `Employee` doesn't overload.

**Two ways to solve it:**
1. **Overload `operator<` on `Employee`** (e.g., compare `m_Id`): works, but locks you into **one** fixed sort criterion! What if later you want to sort by `m_Name`?
2. **Pass a binary predicate (lambda or comparator struct):** keeps `Employee` clean and lets each call site choose its own ordering!

```cpp
// Sort by Name using a lambda predicate (no operator< needed on Employee!)
std::sort(v.begin(), v.end(), [](const auto& e1, const auto& e2) {
    return e1.GetName() < e2.GetName();
});

// Store Employee in std::set sorted by Id using a custom comparator functor
struct EmpCompare {
    bool operator()(const Employee& e1, const Employee& e2) const {
        return e1.GetId() < e2.GetId();
    }
};

std::set<Employee, EmpCompare> byId{
    Employee{"Umar", 101, "C++"},
    Employee{"Bob", 202, "Java"},
    Employee{"Joey", 200, "C++"}
};
```

**Why `EmpCompare::operator()` MUST be `const`:** `std::set` invokes its comparator through a `const` reference internally; omitting `const` causes a compiler error (especially on GCC/Clang).

---

## Part 3: `count_if`, `find_if`, and stateful `std::for_each`

### Example (verified on GCC 11.4.0)

```cpp
#include <algorithm>
#include <iostream>
#include <string>
#include <vector>

struct EmpIds {
    std::vector<int> m_Ids;
    void operator()(const Employee& emp) {
        if (emp.GetProgrammingLanguage() == "C++")
            m_Ids.push_back(emp.GetId());
    }
};

void DemoAlgorithms() {
    std::vector<Employee> v{
        Employee{"Umar", 101, "C++"},
        Employee{"Bob", 202, "Java"},
        Employee{"Joey", 200, "C++"}
    };

    std::sort(v.begin(), v.end(), [](const auto& a, const auto& b) {
        return a.GetName() < b.GetName();
    });

    // 1. count_if: count C++ programmers
    auto cppCount = std::count_if(v.begin(), v.end(), [](const auto& e) {
        return e.GetProgrammingLanguage() == "C++";
    });

    // 2. find_if: find first Java programmer
    auto it = std::find_if(v.begin(), v.end(), [](const auto& e) {
        return e.GetProgrammingLanguage() == "Java";
    });
    if (it != v.end()) {
        std::cout << "Found: " << it->GetName() << " (Java)\n";
    }

    // 3. for_each returning a stateful functor (EmpIds)
    auto foundIds = std::for_each(v.begin(), v.end(), EmpIds{});
    for (int id : foundIds.m_Ids) {
        std::cout << "C++ Id: " << id << '\n';
    }
}
```

Verified output (GCC 11.4.0, 64-bit — sorted by Name: Bob, Joey, Umar):
```text
Found: Bob (Java)
C++ Id: 200
C++ Id: 101
```

### How `std::for_each` returns state

```text
  EmpIds{} (empty m_Ids)
      │  passed by value into std::for_each
      ▼
  for each e in [begin, end):
      step 1: Bob  (Java) ──► ignored      m_Ids = []
      step 2: Joey (C++)  ──► push 200     m_Ids = [200]
      step 3: Umar (C++)  ──► push 101     m_Ids = [200, 101]
      │
      ▼  std::for_each returns the mutated functor (moved in C++11)
  foundIds.m_Ids == {200, 101}
```

This pattern works **only** with function objects (or lambdas capturing state by reference) — a plain C function pointer cannot carry per-call state.

---

## Part 4: Global algorithms vs. container member functions

When a container provides a **member function** with the same name as a global `<algorithm>`, **always prefer the member function** — it knows the container's internal data structure and runs dramatically faster:

| Operation | Global `<algorithm>` | Container member | Why member wins |
|---|---|---|---|
| Sort a `std::list` | `std::sort` (won't compile) | `list.sort()` | Relinks pointers in $O(n \log n)$ without moving elements |
| Sort a `std::forward_list` | `std::sort` (won't compile) | `fl.sort()` | Relinks singly-linked nodes in $O(n \log n)$ |
| Find in `set` / `map` | `std::find` ($O(n)$ scan!) | `s.find(k)` ($O(\log n)$) | Uses Red-Black tree structure |
| Find in `unordered_*` | `std::find` ($O(n)$ scan!) | `u.find(k)` (avg $O(1)$) | Uses hash bucket lookup |
| Bounds in `set` / `map` | `std::lower_bound` ($O(n)$ hops!) | `s.lower_bound(k)` ($O(\log n)$) | Tree descent instead of stepping bidirectional iterators |

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Dereferencing `std::find_if`'s result without checking `it != v.end()` | Always guard with `if (it != v.end())` before `*it` or `it->...`. |
| Using `std::find` on a `std::set` or `std::unordered_map` | That runs an $O(n)$ linear scan! Call `c.find(key)` instead. |
| Writing `<=` instead of `<` in a `std::sort` or `std::set` comparator | Violates strict weak ordering → **Undefined Behavior** (can crash/corrupt heap!). Always use `<` or `>`. |
| Forgetting `const` on `EmpCompare::operator()(...) const` | Standard containers call comparators on `const` instances; always mark `operator()` `const`. |
| Passing a `std::list` to `std::sort` | `std::sort` needs Random Access iterators. Call `myList.sort()`. |

---

## Summary

- Prefer STL algorithms (`sort`, `count_if`, `find_if`, `for_each`) over raw loops: clearer intent, fewer off-by-one bugs, reusable across containers.
- Customize algorithms with **lambda predicates** or **comparator functors** instead of hardcoding `operator<` / `operator==` into classes like `Employee`.
- `std::for_each` uniquely **returns its function object**, allowing stateful accumulation (`EmpIds`).
- Always prefer **container member algorithms** (`list::sort`, `set::find`, `unordered_map::find`) over generic global versions.

---

## Check yourself

<details><summary>1. Why is `std::count_if` with a lambda often better than `std::count` with `operator==` for `Employee`?</summary>

`std::count` requires constructing a dummy `Employee` object and locks you into whatever single equality rule `operator==` implements. `std::count_if` lets you count by any attribute (`m_ProgLang`, `m_Id`, `m_Name`) on the fly without modifying `Employee`.

</details>

<details><summary>2. What makes `std::for_each` unique compared to most other STL algorithms?</summary>

`std::for_each` **returns the function object** passed to it (after invoking it on every element in `[first, last)`), so a stateful functor like `EmpIds` can accumulate data during traversal and hand it back to the caller.

</details>

<details><summary>3. What is the difference between `std::lower_bound(s.begin(), s.end(), k)` and `s.lower_bound(k)` on a `std::set`?</summary>

`std::lower_bound` only has bidirectional iterators on `std::set`, so advancing iterators takes **$O(n)$** steps (even though it does $O(\log n)$ comparisons). The member `s.lower_bound(k)` walks down the Red-Black tree in true **$O(\log n)$** time.

</details>

---

## Interview questions

<details><summary>1. What is a predicate in STL, and what is the difference between a unary and binary predicate?</summary>

A **predicate** is a callable (function pointer, functor, or lambda) returning a value convertible to `bool` without modifying the elements it inspects. A **unary predicate** takes 1 argument (used by `find_if`, `count_if`, `remove_if`); a **binary predicate** takes 2 arguments (used by `sort`, `unique`, `equal`).

</details>

<details><summary>2. Why does `std::sort` fail to compile on `std::list`, and what algorithm does `std::sort` typically use under the hood?</summary>

`std::sort` requires **Random Access** iterators (`it + n`, `it[k]`), which `std::list` cannot provide in $O(1)$. Under the hood, major STL implementations use **Introsort** (Quicksort that switches to Heapsort if recursion depth exceeds $2\log n$ to guarantee $O(n \log n)$ worst-case, and Insertion Sort for tiny partitions). `std::list::sort()` uses Merge Sort by relinking pointers.

</details>

<details><summary>3. Why should you prefer STL algorithms over handwritten `for` loops?</summary>

(1) **Expressiveness:** names like `find_if`, `any_of`, `count_if`, `partition` state *what* you're doing immediately. (2) **Correctness:** eliminates off-by-one and iterator-invalidation bugs. (3) **Performance:** library authors optimize algorithms (e.g., `std::copy` compiles down to `memmove` for trivially copyable types; C++17 even adds parallel execution policies like `std::execution::par`).

</details>

<details><summary>4. When storing a user-defined class in `std::set` vs `std::unordered_set`, what minimum requirements must the class or container satisfy?</summary>

- **`std::set`:** Needs a strict weak ordering (`operator<` on the class, or a custom `Compare` functor like `EmpCompare`).
- **`std::unordered_set`:** Needs **both** a hash function (`std::hash<T>` specialization or custom `Hash` functor) and an equality test (`operator==` or custom `KeyEqual` functor).

</details>

---

## Related

- [STL Overview & Iterators](01-STL-Overview-and-Iterators.md)
- [Ordered Associative Containers: `set` & `map`](04-Ordered-Associative-Containers-set-and-map.md)
- [Unordered Containers & Custom Hashing](05-Unordered-Containers-and-Custom-Hashing.md)
- [Lambda Syntax & Closure Internals](../13-Lambda-Expressions/02-Lambda-Syntax-and-Closure-Internals.md)
