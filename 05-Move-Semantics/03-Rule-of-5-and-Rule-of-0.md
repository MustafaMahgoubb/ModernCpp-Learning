---
tags: [cpp, cpp/move-semantics, cpp/classes]
aliases: [Rule of 5, Rule of five, Rule of 0, Rule of zero, Special member functions, Implicitly generated functions]
course: "05 - Move Semantics"
videos: "4. Rule of 5 & 0"
---

# Rule of 5 & Rule of 0

> [!TIP]
> **TL;DR**: A class that **owns a resource** (heap memory, file, socket, thread) must decide what happens when it's destroyed, copied and moved, so it defines all five: **destructor, copy constructor, copy assignment, move constructor, move assignment** (**Rule of 5**). A class that owns nothing directly should define **none** of them and let the compiler generate them (**Rule of 0**). Watch the generation rules: declaring a destructor or a copy operation **silently removes the implicit moves** (rvalues then get copied), and declaring a move operation **deletes the implicit copies**. Use `= default` to bring back what you need.

**Contents**
1. The five special member functions
2. Rule of 5: classes with ownership
3. Rule of 0: classes without ownership
4. What the compiler generates, and what it stops generating
5. Fixing it with `= default`

---

## Part 1: The five special member functions

```cpp
class Integer {
    int* m_pInt;
public:
    ~Integer();                                   // ① destructor
    Integer(const Integer& obj);                  // ② copy constructor
    Integer& operator=(const Integer& obj);       // ③ copy assignment
    Integer(Integer&& obj) noexcept;              // ④ move constructor
    Integer& operator=(Integer&& obj) noexcept;   // ⑤ move assignment
};
```

(Plus the default constructor, which follows its own rule: it's generated only if no constructor is declared.)

---

## Part 2: Rule of 5: classes with ownership

If a class acquires a resource, each operation must handle it:

| Operation | What it must do with the resource |
|---|---|
| Destructor | release it |
| Copy constructor | create an independent duplicate (deep copy) |
| Copy assignment | release the current one, then duplicate the source's |
| Move constructor | take the source's handle, leave the source empty |
| Move assignment | release the current one, take the source's, leave the source empty |

```cpp
Integer& Integer::operator=(const Integer& obj) {        // copy assignment
    if (this != &obj) {
        delete m_pInt;
        m_pInt = new int(*obj.m_pInt);
    }
    return *this;
}
Integer& Integer::operator=(Integer&& obj) noexcept {    // move assignment
    if (this != &obj) {
        delete m_pInt;
        m_pInt = obj.m_pInt;
        obj.m_pInt = nullptr;
    }
    return *this;
}
```

(Assignment operators are covered in detail in [Section 06](../06-Operator-Overloading/README.md).)

---

## Part 3: Rule of 0: classes without ownership

A class whose members already manage themselves shouldn't write any of the five:

```cpp
class Number {
    Integer m_Value{};             // Integer follows the Rule of 5
public:
    Number() = default;
    Number(int value) : m_Value(value) {}
    // no destructor, no copy/move functions
};
```

The compiler generates each one **member by member**, so `Number`'s generated copy constructor calls `Integer`'s copy constructor, its generated move constructor calls `Integer`'s move constructor, and so on. That's correct automatically.

> [!TIP]
> Best practice: keep resource ownership in a few small Rule-of-5 classes (or just use `std::unique_ptr`, `std::vector`, `std::string`, `std::fstream`), and make everything else Rule of 0.

---

## Part 4: What the compiler generates, and what it stops generating

The course's experiment: `Number` contains an `Integer` that logs each special function, so we can see which functions the compiler generated for `Number`. Measured with GCC, C++17 (constructor/destructor lines removed):

| What `Number` declares | `auto n2{n1};` | `n2 = n1;` | `n3 = CreateNumber(3);` (rvalue) |
|---|---|---|---|
| nothing (Rule of 0) | copy ctor | copy assign | **move assign** ✅ |
| a copy constructor | copy ctor | copy assign | **copy assign** (no move!) |
| a destructor | copy ctor | copy assign | **copy assign** (no move!) |
| a move constructor | ❌ error: use of deleted `Number(const Number&)` | ❌ error: deleted `operator=(const Number&)` | ❌ error: deleted `operator=(const Number&)` |

### The rules

| If you declare... | Copy ctor | Copy assign | Move ctor | Move assign | Destructor |
|---|---|---|---|---|---|
| nothing | generated | generated | generated | generated | generated |
| destructor | generated (deprecated) | generated (deprecated) | **not declared** | **not declared** | yours |
| copy constructor | yours | generated (deprecated) | **not declared** | **not declared** | generated |
| copy assignment | generated (deprecated) | yours | **not declared** | **not declared** | generated |
| move constructor | **deleted** | **deleted** | yours | **not declared** | generated |
| move assignment | **deleted** | **deleted** | **not declared** | yours | generated |

> [!NOTE]
> The course says the move operations become **"deleted"** when you declare a destructor or a copy operation. Precisely, they're **not declared at all**, and the difference matters: a *deleted* move constructor would make moving a compile error, while a *missing* one makes rvalues fall back to the **copy** functions silently. That's exactly what the measured output shows. The copy operations, on the other hand, really are **deleted** when you declare a move operation, which is why the last row fails to compile.

> [!WARNING]
> The most common silent performance bug: adding a destructor (even an empty one, "just for logging") to a class that relied on generated moves. Everything still compiles, but every move becomes a copy.

---

## Part 5: Fixing it with `= default`

`= default` counts as **user-declared** (it affects the rules above) but asks for the compiler's implementation:

```cpp
class Number {
    Integer m_Value{};
public:
    Number() = default;
    Number(int value) : m_Value(value) {}

    Number(Number&& n) noexcept : m_Value(std::move(n.m_Value)) { /* custom */ }
    Number& operator=(Number&&) noexcept = default;   // bring back move assignment

    Number(const Number&) = default;                  // bring back copying
    Number& operator=(const Number&) = default;
};
```

### Move-only types
Declaring the moves and **not** the copies gives a class that can be moved but not copied, which is what you want for unique ownership. `std::unique_ptr`, `std::thread` and `std::fstream` are move-only.

```cpp
class Uart {
public:
    Uart(Uart&&) noexcept = default;
    Uart& operator=(Uart&&) noexcept = default;
    // copies are deleted automatically: one hardware port, one owner
};
```

<details>
<summary><b>Extra: a common alternative, copy-and-swap</b></summary>

One assignment operator taking the parameter **by value** handles both copy and move assignment:

```cpp
Integer& operator=(Integer other) noexcept {   // copied OR moved into 'other'
    std::swap(m_pInt, other.m_pInt);           // take its resource, give it ours
    return *this;                              // 'other' dies and frees our old resource
}
```

Strong exception safety and no self-assignment check needed, at the cost of an extra move.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Writing a destructor and losing implicit moves | Also `= default` the moves (or don't write the destructor) |
| Writing a move constructor and losing copies unintentionally | `= default` the copy operations if copying should work |
| Implementing all five when members already manage themselves | Rule of 0 |
| Forgetting `noexcept` on moves | Add it |

## Summary

- Resource-owning class → write all five (Rule of 5).
- Otherwise write none (Rule of 0); generated versions work member by member.
- Declaring a destructor or copy op → no implicit moves (rvalues are copied).
- Declaring a move op → implicit copies are deleted, the other move isn't declared.
- `= default` restores generated versions; move-only types delete copies on purpose.

---

## Check yourself

<details>
<summary>1. A class only adds <code>~Widget() { std::cout << "bye"; }</code>. What happens to <code>Widget w2 = std::move(w1);</code>?</summary>

It compiles but calls the copy constructor: the implicit move constructor isn't declared because of the user-declared destructor.

</details>

<details>
<summary>2. A class declares only a move constructor. Can it be copied? Move-assigned?</summary>

No copying (copy constructor and copy assignment are deleted). Move assignment isn't declared either, so `a = std::move(b);` tries the deleted copy assignment: compile error.

</details>

<details>
<summary>3. Why does a <code>Number</code> holding an <code>Integer</code> not need its own destructor?</summary>

The generated destructor calls `Integer`'s destructor, which frees the memory. `Number` doesn't own the resource directly.

</details>

## Interview questions

<details>
<summary>Explain the Rule of 3, Rule of 5 and Rule of 0.</summary>

Rule of 3: if a class needs a user-defined destructor, copy constructor or copy assignment, it needs all three (it manages a resource). Rule of 5: in C++11, add move constructor and move assignment, both for efficiency and because declaring the others suppresses implicit moves. Rule of 0: classes that don't directly manage resources should declare none of the five, relying on members (smart pointers, containers) to do the right thing.

</details>

<details>
<summary>When does the compiler not generate a move constructor?</summary>

When the class has a user-declared copy constructor, copy assignment operator, move assignment operator or destructor. It's also defined as deleted if a member or base can't be moved/copied.

</details>

<details>
<summary>What happens to copy operations if you declare a move constructor?</summary>

The implicit copy constructor and copy assignment are defined as deleted. You must declare them (`= default` or custom) to make the class copyable.

</details>

<details>
<summary>How do you create a move-only class?</summary>

Declare the move constructor and move assignment (custom or `= default`); the copy operations are then implicitly deleted (or delete them explicitly for clarity). Examples: `std::unique_ptr`, `std::thread`, `std::fstream`.

</details>

---

## Related
- [Move Semantics & the Move Constructor](02-Move-Semantics-and-Move-Constructor.md)
- [Copy Constructor & Rule of 3](../04-Classes-and-Objects/05-Copy-Constructor-and-Rule-of-3.md)
- [default and delete](../04-Classes-and-Objects/06-default-and-delete.md)
- [std::move](05-std-move.md)
