---
tags: [cpp, cpp/move-semantics, cpp/cpp11]
aliases: [std::move, move, Moved-from state, Move-only types]
course: "05 - Move Semantics"
videos: "6. std::move Function (C++11)"
---

# `std::move` (C++11)

> [!TIP]
> **TL;DR**: `std::move(x)` **doesn't move anything**. It's a cast to an rvalue reference (`static_cast<T&&>(x)`) that tells the compiler "I won't need `x`'s value anymore", so overload resolution picks the **move** constructor/assignment instead of the copy. Use it to hand over an lvalue's resources (passing to a function, storing in a container) and to transfer **move-only** objects (`unique_ptr`, `thread`, streams). Afterwards `x` is in a valid but unspecified state: don't read it, only destroy or reassign it. It has no effect on `const` objects (they get copied) or on primitive types.

**Contents**
1. The problem: lvalues are always copied
2. Forcing a move: the cast, then `std::move`
3. Use case 1: giving away state you no longer need
4. The moved-from object
5. Use case 2: move-only types
6. When `std::move` does nothing

---

## Part 1: The problem: lvalues are always copied

```cpp
Integer a(1);
Integer b(a);     // a is an lvalue → Integer(const Integer&): deep copy
```

Overload resolution picks the copy constructor because `a` has a name: the compiler must assume you'll use `a` again. But sometimes you won't, and you'd like `b` to simply take `a`'s memory.

---

## Part 2: Forcing a move: the cast, then `std::move`

Turn `a` into an rvalue with a cast:

```cpp
Integer b(static_cast<Integer&&>(a));     // → Integer(Integer&&) ✅ works, but unclear intent
```

The standard library wraps exactly this cast in a function with a clear name, in `<utility>`:

```cpp
Integer b(std::move(a));                  // → Integer(Integer&&)
```

Measured: both print `Integer(Integer&&)`. A simplified implementation:

```cpp
template <typename T>
std::remove_reference_t<T>&& move(T&& arg) noexcept {
    return static_cast<std::remove_reference_t<T>&&>(arg);   // just a cast, zero runtime code
}
```

```
 std::move(a)  ──►  "treat a as an rvalue"  ──►  overload resolution picks T(T&&)
                     (no code runs here)          (the move happens HERE, in the constructor)
```

---

## Part 3: Use case 1: giving away state you no longer need

```cpp
void Print(Integer val) { std::cout << val.GetValue() << "\n"; }

Integer a(5);
// ... use a ...
Print(a);              // copies: a's memory stays allocated until a's scope ends
Print(std::move(a));   // moves: val takes a's memory; it's freed when Print returns
```

```
 Print(a):                              Print(std::move(a)):
  a   ──► [5] 0xA0                       a   ──► nullptr
  val ──► [5] 0xB0  (new allocation)     val ──► [5] 0xA0  (same block, taken over)
  → 2 blocks alive during Print          → 1 block; freed as soon as Print returns
```

Same pattern for storing into containers or members: `items.push_back(std::move(item));`, `m_name = std::move(name);`.

---

## Part 4: The moved-from object

After `Print(std::move(a))`, `a.m_pInt` is `nullptr`:

```cpp
std::cout << a.GetValue();   // ❌ dereferences nullptr → crash (as in the course)
```

Rule: a moved-from object is **valid but unspecified**. You may:
- let it be destroyed ✅
- assign a new value / reinitialize it ✅
- call functions with no preconditions ✅ (e.g. `std::string::clear()`, `size()`)

You may **not** assume it still holds its old value. The course fixes `SetValue` so reinitialization works:

```cpp
void Integer::SetValue(int value) {
    if (m_pInt == nullptr)           // moved-from: allocate again
        m_pInt = new int(value);
    else
        *m_pInt = value;
}

a.SetValue(7);                       // reinitialized
std::cout << a.GetValue();           // 7 ✅
```

Standard types behave sensibly: a moved-from `std::string` is typically empty (measured: size 0), a moved-from `unique_ptr` is null.

---

## Part 5: Use case 2: move-only types

Some types **can't be copied**, only moved: `std::unique_ptr`, `std::thread`, `std::fstream`, `std::mutex` (not even movable), and your own classes with deleted copy operations. Transferring them **requires** `std::move`:

```cpp
std::unique_ptr<Sensor> p = std::make_unique<Sensor>(1);
std::unique_ptr<Sensor> q = p;              // ❌ error: copy constructor is deleted
std::unique_ptr<Sensor> q = std::move(p);   // ✅ ownership transferred, p is now null

std::vector<std::unique_ptr<Sensor>> sensors;
sensors.push_back(std::move(q));            // ✅
```

You'll see this constantly with smart pointers ([Section 07](../07-Memory-Management-Part-II/README.md)).

---

## Part 6: When `std::move` does nothing

**Primitive types:** an `int` has no resource to steal; "moving" it copies it.

```cpp
int x = 5;
int y = std::move(x);   // y = 5, x = 5: just a copy
```

**`const` objects:** `std::move(constObj)` gives `const Integer&&`. The move constructor takes `Integer&&` (non-const), so it can't bind; `const Integer&` can, so the **copy** constructor runs, silently. Measured:

```cpp
const Integer f(9);
Integer g(std::move(f));    // prints Integer(const Integer&) ← copied, not moved
```

**Returning a local:** don't. `return std::move(local);` disables copy elision ([Copy Elision](04-Copy-Elision.md)).

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Reading a moved-from object | Only destroy / reassign it |
| `std::move` on a `const` object, expecting a move | Can't move from const; drop the `const` |
| `return std::move(local);` | `return local;` |
| `std::move` on an object you still use later | Only move what you're finished with |
| Expecting `std::move` itself to do work | It's only a cast; the move constructor/assignment does the work |

## Summary

- `std::move(x)` = `static_cast<T&&>(x)`: makes an lvalue eligible for moving.
- The actual move happens in the move constructor/assignment it selects.
- Use it to give away resources and to transfer move-only objects.
- Moved-from objects: valid, unspecified, reassignable.
- No effect on primitives or `const` objects; don't use on returned locals.

---

## Check yourself

<details>
<summary>1. Does <code>std::move(a);</code> on its own line change <code>a</code>?</summary>

No. It's just a cast whose result is discarded. Nothing is moved unless the result is used to construct or assign something.

</details>

<details>
<summary>2. <code>void Store(Integer&& x) { m_item = x; }</code>: copy or move?</summary>

Copy. `x` is a named variable, so an lvalue. Write `m_item = std::move(x);`.

</details>

<details>
<summary>3. Why is <code>std::unique_ptr</code> passed with <code>std::move</code> into functions taking it by value?</summary>

It's move-only: its copy constructor is deleted, so the parameter can only be initialized by moving, which requires an rvalue.

</details>

## Interview questions

<details>
<summary>What does <code>std::move</code> do?</summary>

It unconditionally casts its argument to an rvalue reference (an xvalue), signalling that the object may be moved from. It generates no code itself; the move happens when the result is passed to a move constructor or move assignment operator.

</details>

<details>
<summary>What can you do with a moved-from object?</summary>

Destroy it, assign to it, or call operations without preconditions. Its value is unspecified (for standard types) unless the type documents otherwise, e.g. a moved-from `unique_ptr` is guaranteed null.

</details>

<details>
<summary>What's the difference between <code>std::move</code> and <code>std::forward</code>?</summary>

`std::move` always casts to an rvalue. `std::forward<T>` casts to an rvalue only if the original argument was an rvalue, used with forwarding references (`T&&` in templates) to pass arguments on with their original value category (perfect forwarding).

</details>

<details>
<summary>Why does moving a const object copy it?</summary>

`std::move` on a const object yields `const T&&`, which can't bind to the move constructor's `T&&` parameter, but can bind to the copy constructor's `const T&`, so overload resolution chooses the copy.

</details>

---

## Related
- [Lvalues, Rvalues & Rvalue References](01-Lvalues-Rvalues-and-Rvalue-References.md)
- [Move Semantics & the Move Constructor](02-Move-Semantics-and-Move-Constructor.md)
- [Copy Elision](04-Copy-Elision.md)
- [Section 07: Smart pointers](../07-Memory-Management-Part-II/README.md)
