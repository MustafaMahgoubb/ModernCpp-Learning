---
tags: [cpp, cpp/memory, cpp/smart-pointers]
aliases: [weak_ptr, std::weak_ptr, Weak ownership, Circular references, Reference cycles, expired, lock]
course: "07 - Memory Management Part II"
videos: "6. Weak Ownership · 7. std::weak_ptr Internals · 8. Circular References"
---

# `std::weak_ptr` & Circular References

> [!TIP]
> **TL;DR**: A `std::weak_ptr` **observes** an object owned by `shared_ptr`s **without owning it**: it doesn't increase the strong count, so it never keeps the object alive. It points to the **control block**, which survives the object (thanks to the **weak count**), so it can tell whether the object still exists: `expired()`. To use the object, call **`lock()`**, which returns a `shared_ptr` (empty if the object is gone) that keeps the object alive while you use it. It solves two problems: **dangling observers** (a raw pointer can't know its target was deleted; a `shared_ptr` would keep the target alive too long) and **reference cycles** (two objects holding `shared_ptr`s to each other never get freed).

**Contents**
1. Problem 1: an observer that outlives the object
2. Why `shared_ptr` isn't the answer
3. `weak_ptr`: observe without owning
4. How it works: the control block and the weak count
5. Problem 2: circular references
6. Breaking the cycle

---

## Part 1: Problem 1: an observer that outlives the object

```cpp
class Printer {
    int* m_pValue{};
public:
    void SetValue(int* p) { m_pValue = p; }
    void Print() { std::cout << "Value is: " << *m_pValue << std::endl; }
};

Printer prn;
int num;
std::cin >> num;
int* p = new int{num};
prn.SetValue(p);
if (*p > 10) {
    delete p;                 // no longer needed
    p = nullptr;              // good practice... for THIS pointer only
}
prn.Print();                  // input 15 → prints JUNK: prn.m_pValue is dangling
```

```
 after delete p; p = nullptr;
 p              = nullptr
 prn.m_pValue   = 0x5000 ──► ┌──────────┐
                             │ (freed)  │   Printer has no way to know
                             └──────────┘
```

Setting `p` to null doesn't help: `m_pValue` is a separate copy of the address. Making every pointer aware of the deletion by hand is extremely hard.

---

## Part 2: Why `shared_ptr` isn't the answer

```cpp
class Printer {
    std::shared_ptr<int> m_pValue{};
public:
    void SetValue(std::shared_ptr<int> p) { m_pValue = p; }
    void Print() { std::cout << "Value is: " << *m_pValue
                             << "\nRef count: " << m_pValue.use_count() << '\n'; }
};

std::shared_ptr<int> p{new int{num}};
prn.SetValue(p);            // count = 2
if (*p > 10) p = nullptr;   // count = 1: memory NOT released
prn.Print();                // works, prints the value, ref count 1
```

No crash, but the `Printer` now **co-owns** the memory and keeps it alive until the `Printer` itself dies, maybe much later. We wanted the memory released at `p = nullptr`, and the printer to *find out*.

---

## Part 3: `weak_ptr`: observe without owning

```cpp
class Printer {
    std::weak_ptr<int> m_pValue{};
public:
    void SetValue(std::weak_ptr<int> p) { m_pValue = p; }   // a shared_ptr converts to weak_ptr
    void Print() {
        if (m_pValue.expired()) {
            std::cout << "Resource is no longer available\n";
            return;
        }
        auto sp = m_pValue.lock();          // shared_ptr: object kept alive while sp exists
        std::cout << "Value is: " << *sp << "\nRef count: " << sp.use_count() << '\n';
    }
};
```

Measured:

```
 input 5:                         input 15:
 Value is: 5                      Resource is no longer available
 Ref count: 2   ← p + sp (lock)
```

| `weak_ptr` member | Does |
|---|---|
| `expired()` | `true` if the strong count is 0 (object gone) |
| `lock()` | returns a `shared_ptr`: valid (count +1) if alive, empty if not |
| `use_count()` | current strong count |
| `reset()` | stop observing |

You **can't** use `->` or `*` on a `weak_ptr`: the object might already be gone. Always go through `lock()`.

> [!TIP]
> `lock()` checks **and** acquires in one atomic step. Prefer `if (auto sp = w.lock()) { use(*sp); }` over `if (!w.expired()) { auto sp = w.lock(); }`: in multithreaded code the object could die between `expired()` and `lock()`.

---

## Part 4: How it works: the control block and the weak count

```cpp
std::shared_ptr<int> p{new int{5}};
std::weak_ptr<int> w = p;
p.reset();
```

```
 ① shared_ptr created          ② weak_ptr created            ③ p.reset(): strong → 0
 p ──► ┌──────────────┐        p ──┬─► ┌──────────────┐       p (empty)
       │ strong = 1   │            │   │ strong = 1   │                ┌──────────────┐
       │ weak   = 0   │        w ──┘   │ weak   = 1   │       w ─────► │ strong = 0   │  control block
       ├──────────────┤                ├──────────────┤                │ weak   = 1   │  STILL ALIVE
       │ int: 5       │                │ int: 5       │                ├──────────────┤
       └──────────────┘                └──────────────┘                │ (destroyed)  │  object deleted
                                                                       └──────────────┘
```

- The object is destroyed when the **strong** count reaches 0.
- The control block is freed only when **strong and weak** both reach 0, so a `weak_ptr` can always safely read "strong = 0" and report `expired()`.
- `lock()` increments the strong count, so the object can't be deleted while the returned `shared_ptr` exists, even if every other owner lets go.

---

## Part 5: Problem 2: circular references

```cpp
class Employee;                                  // forward declaration
class Project {
public:
    std::shared_ptr<Employee> m_emp;
    Project()  { std::cout << "Project()\n"; }
    ~Project() { std::cout << "~Project()\n"; }
};
class Employee {
public:
    std::shared_ptr<Project> m_prj;
    Employee()  { std::cout << "Employee()\n"; }
    ~Employee() { std::cout << "~Employee()\n"; }
};

int main() {
    std::shared_ptr<Employee> emp{new Employee{}};
    std::shared_ptr<Project>  prj{new Project{}};
    emp->m_prj = prj;
    prj->m_emp = emp;
}
```

Measured output:

```
Employee()
Project()
                   ← no destructors: both objects LEAK
```

| Moment | Employee strong count | Project strong count |
|---|---|---|
| After both assignments | 2 (`emp`, `prj->m_emp`) | 2 (`prj`, `emp->m_prj`) |
| `prj` (local) destroyed | 2 | 1 |
| `emp` (local) destroyed | 1 | 1 |
| Result | **never 0** | **never 0** |

```
 ┌──────────────────┐  m_prj (strong)  ┌──────────────────┐
 │ Employee  cnt=1  │ ───────────────► │ Project   cnt=1  │
 │                  │ ◄─────────────── │                  │
 └──────────────────┘  m_emp (strong)  └──────────────────┘
      each keeps the other alive; nothing outside points to them
```

Reference counting **can't detect cycles**. This happens in real code with parent ↔ child, observer ↔ subject, doubly linked lists.

---

## Part 6: Breaking the cycle

Make **one** direction weak:

```cpp
class Employee {
public:
    std::weak_ptr<Project> m_prj;       // ← weak: doesn't keep the project alive
    ...
};
```

Measured output:

```
Employee()
Project()
~Project()
~Employee()
```

| Moment | Employee strong | Project strong | What happens |
|---|---|---|---|
| After assignments | 2 (`emp`, `prj->m_emp`) | **1** (`prj` only) | |
| `prj` destroyed | 2 | **0** | Project deleted → its member `m_emp` destroyed |
| ↳ `m_emp` destroyed | 1 | — | |
| `emp` destroyed | **0** | — | Employee deleted |

When an `Employee` needs its project, it calls `m_prj.lock()` and checks the result.

> [!TIP]
> Which side should be weak? The **non-owning** direction: a child pointing back to its parent, an observer pointing to its subject, a cache entry. The owning direction (parent → children) stays `shared_ptr` (or `unique_ptr`).

<details>
<summary><b>Extra: memory detail with <code>make_shared</code></b></summary>

With `std::make_shared`, the object and the control block are **one allocation**. When the strong count reaches 0 the object's **destructor** runs, but the memory block can't be returned until the weak count also reaches 0. A large object observed by a long-lived `weak_ptr` keeps its bytes reserved. See [make functions](05-make_unique-and-make_shared.md).

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Raw pointer observing an object others may delete | `weak_ptr` |
| `shared_ptr` observer keeping the object alive too long | `weak_ptr` |
| `expired()` then `lock()` in threaded code | `if (auto sp = w.lock())` |
| Two objects with `shared_ptr` to each other | Make the back-reference `weak_ptr` |
| Trying `w->member` | `lock()` first |

## Summary

- `weak_ptr` = non-owning observer of a `shared_ptr`-managed object.
- Doesn't change the strong count; increments the weak count; points to the control block.
- `expired()` checks, `lock()` gives a temporary `shared_ptr`.
- Control block lives until strong and weak counts are both 0.
- Breaks reference cycles: make the back-pointer weak.

---

## Check yourself

<details>
<summary>1. Why can a <code>weak_ptr</code> tell that the object is gone, when a raw pointer can't?</summary>

It points to the control block, which stays alive (weak count > 0) after the object is deleted and records that the strong count is 0.

</details>

<details>
<summary>2. In the cycle example, why does making only <code>Employee::m_prj</code> weak free both objects?</summary>

The project is then owned only by `prj`. When `prj` dies, the project is deleted, which destroys its `m_emp` member, dropping the employee's count to 1; then `emp` dies and it reaches 0.

</details>

<details>
<summary>3. What's the reference count while <code>sp</code> from <code>lock()</code> exists, if one <code>shared_ptr</code> owns the object?</summary>

2: the owner plus `sp`.

</details>

## Interview questions

<details>
<summary>What is <code>weak_ptr</code> and why is it needed?</summary>

A non-owning smart pointer that refers to an object managed by `shared_ptr` without affecting its lifetime. It's needed to observe objects that may be destroyed (caches, observers, callbacks) safely, and to break reference cycles between `shared_ptr`s that would otherwise leak.

</details>

<details>
<summary>How does <code>weak_ptr</code> know if the object still exists?</summary>

It shares the control block with the `shared_ptr`s. The control block keeps a separate weak count and isn't freed while weak pointers exist, so `expired()` can check whether the strong count is zero.

</details>

<details>
<summary>What is a circular reference and how do you fix it?</summary>

Objects that hold `shared_ptr`s to each other (directly or through a chain) keep each other's counts above zero, so they're never freed even when unreachable. Fix by making at least one link in the cycle a `weak_ptr`, typically the back-pointer to the owner.

</details>

<details>
<summary>Why use <code>lock()</code> instead of checking <code>expired()</code>?</summary>

`lock()` atomically checks and acquires ownership. Between `expired()` returning false and using the object, another thread could release the last owner; `lock()` closes that race by returning a `shared_ptr` that keeps the object alive.

</details>

---

## Related
- [shared_ptr](02-shared_ptr.md)
- [make_unique & make_shared](05-make_unique-and-make_shared.md)
- [unique_ptr](01-unique_ptr.md)
