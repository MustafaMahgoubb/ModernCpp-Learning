---
tags: [cpp, cpp/operators, cpp/memory]
aliases: [RAII, Resource Acquisition Is Initialization, Smart pointer basics, operator->, operator*, IntPtr]
course: "06 - Operator Overloading"
videos: "5. Operator Overloading – Part V (Smart Pointer Basics) · 6. Part VI (Smart Pointers in C++11)"
---

# RAII & Smart Pointer Basics

> [!TIP]
> **TL;DR**: Forgetting `delete` leaks memory. **RAII** (Resource Acquisition Is Initialization) fixes it by binding a resource to a **local object**: the constructor takes it, the destructor releases it, and destructors run automatically at the end of the scope. Overload **`operator->`** and **`operator*`** on that object and it **behaves like a pointer** while freeing memory by itself: a **smart pointer**. The standard library provides general ones in `<memory>`: `std::unique_ptr` (sole owner, move-only) and `std::shared_ptr` (shared owners, reference counted). Full details in [Section 07](../07-Memory-Management-Part-II/README.md).

**Contents**
1. The problem: forgetting `delete`
2. RAII: bind the resource to a local object
3. Making it behave like a pointer: `->` and `*`
4. The standard smart pointers

---

## Part 1: The problem: forgetting `delete`

```cpp
void CreateInteger() {
    Integer* p = new Integer;
    p->SetValue(3);
    std::cout << p->GetValue() << std::endl;
}                        // ❌ no delete
```

```
Integer()
3
                         ← no ~Integer(): leaked
```

Adding `delete p;` works here, but in real code there are many paths out of a function (early `return`, exceptions, `break`), and every one must remember to free. Tools can *detect* leaks; RAII *prevents* them.

---

## Part 2: RAII: bind the resource to a local object

Local objects are destroyed automatically at the end of their scope, however the scope is left. So put the pointer **inside** a local object whose destructor deletes it:

```cpp
class IntPtr {
    Integer* m_p;
public:
    IntPtr(Integer* p) : m_p(p) {}    // acquire
    ~IntPtr() { delete m_p; }         // release, automatically
};

void CreateInteger() {
    IntPtr p = new Integer;           // p is a LOCAL object, not a pointer
    // p->SetValue(3);                // ❌ for now: IntPtr has no SetValue
}                                     // ~IntPtr() → delete → ~Integer()
```

```
Integer()
~Integer()        ← freed automatically
```

```
 stack                         heap
┌──────────────────┐         ┌──────────────┐
│ p (IntPtr)       │         │ Integer      │
│   m_p ───────────┼───────► │              │
└──────────────────┘         └──────────────┘
 end of scope: ~IntPtr() runs → delete m_p → Integer destroyed
```

**RAII** (named by Bjarne Stroustrup): the resource's lifetime equals the lifetime of the object that owns it. It works for any resource: memory, files, locks, sockets, hardware handles.

---

## Part 3: Making it behave like a pointer: `->` and `*`

```cpp
class IntPtr {
    Integer* m_p;
public:
    IntPtr(Integer* p) : m_p(p) {}
    ~IntPtr() { delete m_p; }

    Integer* operator->() { return m_p; }     // p->SetValue(3)
    Integer& operator*()  { return *m_p; }    // (*p).SetValue(3)
};

void CreateInteger() {
    IntPtr p = new Integer;
    p->SetValue(3);                           // ✅ looks like a pointer
    std::cout << (*p).GetValue() << std::endl;
}                                             // ✅ and frees itself
```

### How `operator->` works
`->` is special: the compiler calls your `operator->`, and then applies `->` **again** to whatever it returns, until it reaches a raw pointer:

```
 p->SetValue(3)
   → (p.operator->())->SetValue(3)
   → (Integer* raw)->SetValue(3)       ← ordinary member call
```

So `operator->` takes no parameters and returns a raw pointer (or another object with `operator->`).

`p` is a local object, but it **behaves like a pointer** and **frees memory automatically**. That's a **smart pointer**.

> [!WARNING]
> This teaching version has the [Rule of 3](../04-Classes-and-Objects/05-Copy-Constructor-and-Rule-of-3.md) problem: copying an `IntPtr` copies the raw pointer, and both copies delete it. Real smart pointers either forbid copying (`unique_ptr`) or count owners (`shared_ptr`). It also only works for `Integer`; the standard ones are templates that work for any type.

---

## Part 4: The standard smart pointers

`#include <memory>`

### `std::unique_ptr<T>`: one owner

```cpp
void Process(std::unique_ptr<Integer> ptr) {
    std::cout << ptr->GetValue() << std::endl;
}                                                      // ptr dies → Integer deleted here

void CreateInteger() {
    std::unique_ptr<Integer> p(new Integer);           // better: std::make_unique<Integer>()
    p->SetValue(3);

    auto p2(p);              // ❌ error: use of deleted function (copy constructor is deleted)
    Process(p);              // ❌ same: passing by value would copy
    Process(std::move(p));   // ✅ ownership moves into Process
    // p is now null: don't use it
}
```

### `std::shared_ptr<T>`: shared owners

When `CreateInteger` still needs the object after `Process`, ownership must be **shared**:

```cpp
void Process(std::shared_ptr<Integer> ptr) {       // copy → reference count 2
    std::cout << ptr->GetValue() << std::endl;
}                                                  // ptr dies → count 1

void CreateInteger() {
    std::shared_ptr<Integer> p(new Integer);       // count 1 (better: std::make_shared)
    p->SetValue(3);
    Process(p);                                    // copied, not moved
    std::cout << p->GetValue() << std::endl;       // ✅ still valid
}                                                  // p dies → count 0 → Integer deleted
```

| | `unique_ptr` | `shared_ptr` |
|---|---|---|
| Owners | one | many |
| Copy | ❌ (move only) | ✅ (count +1) |
| Freed when | the owner dies | the last owner dies (count reaches 0) |
| Overhead | none (same as a raw pointer) | control block + atomic counting |

> [!TIP]
> Modern C++ guideline: don't write `new`/`delete` for ownership. Use `std::make_unique` / `std::make_shared`, and `unique_ptr` by default. Memory layout, `weak_ptr`, deleters, cycles and more: [Section 07](../07-Memory-Management-Part-II/README.md).

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Owning raw pointers with manual `delete` on every path | RAII / smart pointers |
| Copyable hand-written smart pointer → double delete | Delete copying, or count owners |
| Using a `unique_ptr` after `std::move` | It's null; don't |
| `shared_ptr` everywhere "just in case" | Default to `unique_ptr`; share only when ownership is truly shared |

## Summary

- RAII: acquire in the constructor, release in the destructor; scope exit frees automatically.
- Overloading `->` and `*` lets an RAII object act like a pointer → smart pointer.
- `operator->` is reapplied until a raw pointer is reached.
- `unique_ptr` = sole, move-only owner. `shared_ptr` = reference-counted shared ownership.

---

## Check yourself

<details>
<summary>1. A function with a <code>unique_ptr</code> local throws an exception halfway. Is the memory freed?</summary>

Yes. During stack unwinding, local objects' destructors run, so `~unique_ptr` deletes the object.

</details>

<details>
<summary>2. What must <code>operator-&gt;</code> return?</summary>

A raw pointer (or an object that itself overloads `->`); the compiler applies `->` again to the result.

</details>

<details>
<summary>3. Why doesn't <code>Process(p)</code> compile with a <code>unique_ptr</code> parameter?</summary>

The parameter is by value, which needs a copy, and `unique_ptr`'s copy constructor is deleted. Use `Process(std::move(p))`, or take `const Integer&` if Process only uses the object.

</details>

## Interview questions

<details>
<summary>What is RAII?</summary>

Resource Acquisition Is Initialization: a resource is acquired in an object's constructor and released in its destructor, so its lifetime is tied to the object's scope. Destructors run automatically, including during exception unwinding, which prevents leaks. Smart pointers, `std::lock_guard`, file streams use it.

</details>

<details>
<summary>What is a smart pointer?</summary>

A class that behaves like a pointer (overloads `->` and `*`) and manages the lifetime of the object it points to, deleting it automatically according to an ownership policy: unique (`unique_ptr`) or shared with reference counting (`shared_ptr`), with `weak_ptr` as a non-owning observer.

</details>

<details>
<summary>How do you implement a simple smart pointer?</summary>

A class template holding a `T*`, taking it in the constructor, deleting it in the destructor, overloading `operator->` (return the pointer) and `operator*` (return a reference), and deciding copy semantics: delete copying and implement moves for unique ownership, or add a shared reference count.

</details>

---

## Related
- [Operator Overloading Basics](01-Operator-Overloading-Basics.md)
- [Constructors, Destructors & Initialization (RAII)](../04-Classes-and-Objects/02-Constructors-Destructors-and-Initialization.md)
- [std::move](../05-Move-Semantics/05-std-move.md)
- [Section 07: Smart pointers in depth](../07-Memory-Management-Part-II/README.md)
