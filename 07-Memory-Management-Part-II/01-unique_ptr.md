---
tags: [cpp, cpp/memory, cpp/smart-pointers]
aliases: [unique_ptr, std::unique_ptr, Unique ownership, Smart pointers, reset, get, release]
course: "07 - Memory Management Part II"
videos: "1. Raw Pointers · 2. std::unique_ptr"
---

# `std::unique_ptr`

> [!TIP]
> **TL;DR**: `std::unique_ptr<T>` (`<memory>`) **owns** a heap object and deletes it automatically when the `unique_ptr` is destroyed. Exactly **one** owner: copying is forbidden, **moving** transfers ownership (the source becomes null). It's the same size as a raw pointer with no runtime cost, and it supports pointer syntax (`->`, `*`, `if (p)`, `== nullptr`). Useful members: `reset()`, `get()`, `release()`. Pass it **by value + `std::move`** to give ownership away, **by reference** to let a function use or modify it, or pass `p.get()` / `*p` when the function doesn't care about ownership. Default choice for owning pointers.

**Contents**
1. The problem: raw pointer bookkeeping
2. What a `unique_ptr` is, in memory
3. Converting the code: the `unique_ptr` API
4. Lifetime traced step by step
5. Passing `unique_ptr` to functions

---

## Part 1: The problem: raw pointer bookkeeping

The course's starting code (abridged):

```cpp
Integer* GetPointer(int value) {
    Integer* p = new Integer{value};       // a factory function
    return p;
}

void Display(Integer* p) {
    if (!p) return;                        // must check for null
    std::cout << p->GetValue() << std::endl;
}

void Operate(int value) {
    Integer* p = GetPointer(value);
    if (p == nullptr)
        p = new Integer{value};
    p->SetValue(100);
    Display(p);
    delete p;                              // must remember
    p = nullptr;                           // good practice
    p = new Integer{};
    *p = __LINE__;                         // standard macro: the current line number
    Display(p);
    delete p;                              // must remember again
}
```

It works (constructor and destructor counts match), but every `delete` must be remembered on every path, and an exception or early `return` leaks. Modern C++ doesn't write code like this.

---

## Part 2: What a `unique_ptr` is, in memory

Conceptually:

```cpp
template <typename T>
class unique_ptr {
    T* ptr;                         // just a raw pointer inside
public:
    explicit unique_ptr(T* p) : ptr(p) {}
    ~unique_ptr() { delete ptr; }   // the whole trick (RAII)
    unique_ptr(const unique_ptr&) = delete;              // no copies
    unique_ptr& operator=(const unique_ptr&) = delete;
    unique_ptr(unique_ptr&& o) noexcept : ptr(o.ptr) { o.ptr = nullptr; }   // moves
    T* operator->() const { return ptr; }
    T& operator*() const  { return *ptr; }
};
```

```
   STACK                        HEAP
 ┌──────────────────┐         ┌──────────────┐
 │ p: ptr = 0x5000  │ ──────► │ Integer{100} │  0x5000
 └──────────────────┘         └──────────────┘
   8 bytes (measured: sizeof(std::unique_ptr<int>) == 8, same as int*)
```

No extra fields, no counter: the compiled code is what you'd write by hand with `new`/`delete`. That's why it's fine even in embedded code.

---

## Part 3: Converting the code: the `unique_ptr` API

```cpp
#include <memory>

void Operate(int value) {
    std::unique_ptr<Integer> p{GetPointer(value)};   // ① direct initialization only
    if (p == nullptr)                                 // ② compares like a pointer
        p.reset(new Integer{value});                  // ③ reset: delete old, own new
    p->SetValue(100);                                 // ④ -> works
    Display(p.get());                                 // ⑤ get(): the raw pointer, ownership kept
    p = nullptr;                                      // ⑥ deletes the object, p becomes null
    p.reset(new Integer{});                           // ⑦ own a new object
    *p = __LINE__;                                    // ⑧ * works (assigns via Integer's operator=)
    Display(p.get());
}                                                     // ⑨ ~unique_ptr deletes it: no delete anywhere
```

| Operation | Meaning |
|---|---|
| `std::unique_ptr<T> p{raw}` | take ownership. The constructor is `explicit`, so `std::unique_ptr<T> p = raw;` doesn't compile |
| `p->m`, `*p` | access the object |
| `if (p)`, `p == nullptr` | does it own something? |
| `p.get()` | raw pointer, for functions that just use it; `p` still owns it |
| `p.reset()` / `p = nullptr` | delete the object now; `p` becomes null |
| `p.reset(raw)` | delete the old object, own `raw` |
| `p.release()` | give up ownership **without deleting**, returns the raw pointer: you must delete it |

> [!WARNING]
> `p.release();` with the result ignored **leaks**: nobody owns the object anymore. Usually you want `reset()`.

The type in `<>` is the **object type**, without `*`: `std::unique_ptr<Integer>`, not `std::unique_ptr<Integer*>`. Prefer creating it with [`std::make_unique`](05-make_unique-and-make_shared.md).

---

## Part 4: Lifetime traced step by step

```cpp
{
    auto p = std::make_unique<Integer>(1);   // (1)
    auto q = std::move(p);                   // (2)
    q.reset(new Integer(2));                 // (3)
}                                            // (4)
```

| Step | `p` | `q` | Heap |
|---|---|---|---|
| (1) | `0x5000` | — | Integer{1} at `0x5000` |
| (2) move | `nullptr` | `0x5000` | same object: only the 8-byte address moved |
| (3) reset | `nullptr` | `0x6000` | Integer{1} deleted, Integer{2} at `0x6000` |
| (4) scope ends | destroyed (null: nothing to delete) | destroyed → deletes `0x6000` | empty |

Moving never touches the heap object: it copies the address and nulls the source.

---

## Part 5: Passing `unique_ptr` to functions

```cpp
void Store(std::unique_ptr<Integer> p) {         // by value: takes ownership
    std::cout << "Storing " << p->GetValue() << "\n";
}                                                // object deleted HERE

Store(p);                  // ❌ error: use of deleted function (copy constructor)
Store(std::move(p));       // ✅ ownership moves into Store; p is null afterwards
```

If the caller still needs it afterwards, pass by **reference**: no move, `p` stays valid:

```cpp
void Store(std::unique_ptr<Integer>& p) { ... }
Store(p);
*p = 1000;                 // ✅ still owned here
```

The signature documents ownership:

| Parameter | Meaning |
|---|---|
| `std::unique_ptr<T> p` | "I take ownership" (caller writes `std::move`) |
| `std::unique_ptr<T>& p` | "I may modify/replace your pointer" |
| `const std::unique_ptr<T>& p` | rarely useful; prefer one of the next two |
| `T& obj` / `const T& obj` | "I just use the object" (most common) |
| `T* p` | "I just use it, and it may be null" (`p.get()`) |
| return `std::unique_ptr<T>` | "here's a new object, you own it" (factories) |

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| `std::unique_ptr<T> p = new T;` | `std::unique_ptr<T> p{new T};` or `std::make_unique<T>()` |
| Using `p` after `std::move(p)` | It's null; reassign before use |
| Two `unique_ptr`s from the same raw pointer → double delete | Never wrap the same raw pointer twice; use `make_unique` |
| Keeping `p.get()` after `p` died → dangling | Raw pointers from `get()` must not outlive the owner |
| `p.release();` ignoring the result | Use `reset()` |

## Summary

- `unique_ptr`: sole owner, deletes in its destructor; 8 bytes, zero overhead.
- No copies; `std::move` transfers ownership.
- `reset`, `get`, `release`, `=nullptr`, `->`, `*`, `if (p)`.
- Pass by value + move to transfer, by reference to share access, `T&`/`T*` to just use.

---

## Check yourself

<details>
<summary>1. What does <code>p = nullptr;</code> do on a <code>unique_ptr</code> that owns an object?</summary>

Deletes the object (calls its destructor) and leaves `p` empty, like `p.reset()`.

</details>

<details>
<summary>2. <code>Display</code> takes <code>Integer*</code>. How do you pass a <code>unique_ptr</code> to it, and who owns the object during the call?</summary>

`Display(p.get())`. `p` keeps ownership; `Display` only borrows the pointer.

</details>

<details>
<summary>3. Why is <code>sizeof(std::unique_ptr&lt;int&gt;)</code> 8?</summary>

It only stores the raw pointer; the default deleter is an empty type that takes no space.

</details>

## Interview questions

<details>
<summary>What is <code>std::unique_ptr</code> and when should you use it?</summary>

A move-only smart pointer that exclusively owns a dynamically allocated object and deletes it when destroyed (or reset). Use it by default for owning pointers: factory return values, polymorphic objects in containers, pimpl members, any single-owner resource.

</details>

<details>
<summary>Why can't a <code>unique_ptr</code> be copied?</summary>

A copy would give two owners that both delete the object (double delete). Its copy operations are deleted; ownership can only be transferred by moving.

</details>

<details>
<summary>What's the difference between <code>reset()</code> and <code>release()</code>?</summary>

`reset()` deletes the owned object (optionally taking a new one). `release()` gives up ownership without deleting and returns the raw pointer, which the caller must then manage.

</details>

<details>
<summary>What overhead does <code>unique_ptr</code> have compared to a raw pointer?</summary>

None in size or speed with the default (or any empty) deleter: it's one pointer, and the generated code is equivalent to manual `new`/`delete`. A stateful deleter (e.g. a function pointer) adds its size.

</details>

---

## Related
- [shared_ptr](02-shared_ptr.md)
- [Custom Deleters & Dynamic Arrays](04-Custom-Deleters-and-Dynamic-Arrays.md)
- [make_unique & make_shared](05-make_unique-and-make_shared.md)
- [RAII & Smart Pointer Basics](../06-Operator-Overloading/04-RAII-and-Smart-Pointer-Basics.md)
- [std::move](../05-Move-Semantics/05-std-move.md)
