---
tags: [cpp, cpp/operators, cpp/move-semantics]
aliases: [Assignment operator, Copy assignment, Move assignment, operator=, Self-assignment]
course: "06 - Operator Overloading"
videos: "2. Operator Overloading – Part II (Assignment Operator)"
---

# Copy & Move Assignment Operators

> [!TIP]
> **TL;DR**: `c = a;` on an **existing** object calls `operator=`. The compiler-generated version copies member by member, so a class owning a raw pointer gets a **shallow copy**: a leak of the old memory plus a later double free. A correct copy assignment **checks for self-assignment**, releases the current resource, deep-copies the source's, and returns `*this` by reference. The **move assignment** does the same but steals the source's resource and nulls it. Both belong to the [Rule of 5](../05-Move-Semantics/03-Rule-of-5-and-Rule-of-0.md).

**Contents**
1. Assignment vs copy construction
2. The problem with the generated `operator=`
3. Writing copy assignment
4. The self-assignment bug
5. Move assignment

---

## Part 1: Assignment vs copy construction

```cpp
Integer a(1);
Integer b = a;     // b is NEW → copy constructor
Integer c(5);
c = a;             // c ALREADY EXISTS → copy assignment operator
```

The difference matters: an existing object may **already own a resource**, which must be released first. A constructor starts from nothing.

---

## Part 2: The problem with the generated `operator=`

```
 before c = a;                              after the generated (shallow) c = a;
 a.m_pInt ──► [1] 0xA0                      a.m_pInt ──► [1] 0xA0 ◄── c.m_pInt
 c.m_pInt ──► [5] 0xB0                                   [5] 0xB0   ← leaked: nobody points here
```

Two bugs: `0xB0` leaks, and later both destructors free `0xA0` (double free).

---

## Part 3: Writing copy assignment

```cpp
Integer& Integer::operator=(const Integer& a) {
    if (this != &a) {                  // ① self-assignment check (Part 4)
        delete m_pInt;                 // ② release what we own
        m_pInt = new int(*a.m_pInt);   // ③ deep copy the source
    }
    return *this;                      // ④ return the object itself
}
```

```
 c = a;
 ② delete 0xB0           ③ new block 0xC0 with a's value
 a.m_pInt ──► [1] 0xA0   c.m_pInt ──► [1] 0xC0      independent copies, nothing leaked
```

### Why return `Integer&`
`*this` isn't a local, so it can be returned by reference (no copy), and it enables **chaining** like built-in types: `x = y = z;` is `x.operator=(y.operator=(z))`.

---

## Part 4: The self-assignment bug

Self-assignment looks silly, but it happens through references and pointers:

```cpp
Integer& ref = a;
// ... far away in the code ...
a = ref;                          // a = a
std::swap(v[i], v[j]);            // when i == j
```

Without the check:

```
 a = a;    (this == &a)
 ② delete m_pInt             → frees a's block
 ③ new int(*a.m_pInt)        → reads a.m_pInt: the block we JUST freed → garbage
```

The course shows the result: a garbage value is printed. The fix is comparing **addresses**: `if (this != &a)`.

> [!TIP]
> A more exception-safe order: allocate first, then delete. If `new` throws, the object keeps its old value:
> ```cpp
> int* p = new int(*a.m_pInt);   // may throw: nothing changed yet
> delete m_pInt;
> m_pInt = p;
> ```
> This version even handles self-assignment correctly without the check (though the check avoids pointless work). The copy-and-swap idiom is another option: see the [Rule of 5](../05-Move-Semantics/03-Rule-of-5-and-Rule-of-0.md) note.

---

## Part 5: Move assignment

When the right side is an rvalue (`c = Add(a, b);`, `c = std::move(a);`), steal instead of copying:

```cpp
Integer& Integer::operator=(Integer&& a) noexcept {
    if (this != &a) {
        delete m_pInt;           // release what we own
        m_pInt = a.m_pInt;       // take the source's block
        a.m_pInt = nullptr;      // leave the source empty
    }
    return *this;
}
```

```
 c = std::move(a);
 before: a ──► [1] 0xA0     c ──► [5] 0xB0
 after:  a ──► nullptr      c ──► [1] 0xA0       0xB0 freed, no allocation
```

| | Copy constructor | Copy assignment | Move constructor | Move assignment |
|---|---|---|---|---|
| Target | new object | existing object | new object | existing object |
| Release old resource | — | ✅ | — | ✅ |
| Self-check needed | — | ✅ | — | ✅ |
| Source | copied | copied | emptied | emptied |
| Returns | — | `T&` | — | `T&` |

With copy constructor, destructor and copy assignment in place, the class follows the Rule of 3; adding the two moves completes the Rule of 5.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Relying on the generated `operator=` with an owning raw pointer | Write it (or use `unique_ptr`/value members: Rule of 0) |
| No self-assignment check with delete-then-copy | `if (this != &a)` or allocate-then-delete |
| Forgetting to release the old resource | `delete` before taking the new one |
| Returning by value (`Integer operator=`) | Return `Integer&` |
| Move assignment without `noexcept` | Add it |

## Summary

- `operator=` runs on existing objects; it must release the old resource.
- Copy assignment: self-check, release, deep copy, `return *this;`.
- Move assignment: self-check, release, steal, null the source, `return *this;`.
- Return `T&` for chaining and to avoid copies.

---

## Check yourself

<details>
<summary>1. Which runs for <code>Integer b = a;</code> and which for <code>b = a;</code>?</summary>

Copy constructor for the first (b is being created), copy assignment for the second (b already exists).

</details>

<details>
<summary>2. In the course's implementation, why does <code>a = a;</code> print garbage without the check?</summary>

The operator deletes `a`'s memory, then reads the value from that same (now freed) memory to make the copy.

</details>

<details>
<summary>3. What does <code>x = y = z;</code> require from <code>operator=</code>?</summary>

That it returns the assigned object (a reference to `*this`), so `y = z` yields `y`, which is then assigned to `x`.

</details>

## Interview questions

<details>
<summary>How do you implement a copy assignment operator correctly?</summary>

Signature `T& operator=(const T& other)`. Handle self-assignment (check `this != &other` or use an order that's safe), release the current resource, copy the other's resource, return `*this`. For strong exception safety, acquire the new resource before releasing the old one, or use copy-and-swap.

</details>

<details>
<summary>What's the difference between a copy constructor and a copy assignment operator?</summary>

The copy constructor initializes a new object, so there's nothing to release and no self-assignment possible. The assignment operator modifies an existing object, so it must release its current resources, guard against self-assignment, and return a reference to itself.

</details>

<details>
<summary>What is the copy-and-swap idiom?</summary>

Implement `operator=(T other)` taking the argument by value (copy or move constructor builds it), then `swap` the members with `other` and return `*this`. The old resources are freed when `other` is destroyed. It's exception-safe, handles self-assignment, and covers both copy and move assignment in one function.

</details>

---

## Related
- [Copy Constructor & Rule of 3](../04-Classes-and-Objects/05-Copy-Constructor-and-Rule-of-3.md)
- [Rule of 5 & Rule of 0](../05-Move-Semantics/03-Rule-of-5-and-Rule-of-0.md)
- [Operator Overloading Basics](01-Operator-Overloading-Basics.md)
- [Initialization vs Assignment](07-Initialization-vs-Assignment-and-Member-Initializer-List.md)
