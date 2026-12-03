---
tags: [cpp, cpp/classes, cpp/memory]
aliases: [Copy constructor, Shallow copy, Deep copy, Rule of 3, Rule of three, Double free]
course: "04 - Classes & Objects"
videos: "9. Copy Constructor I · 10. Copy Constructor II"
---

# Copy Constructor, Shallow vs Deep Copy & the Rule of 3

> [!TIP]
> **TL;DR**: The **copy constructor** `Integer(const Integer& obj)` creates a new object as a copy of another. If you don't write one, the compiler generates a **member-by-member copy**. For a class owning heap memory through a pointer, that copies only the **address** (**shallow copy**): two objects share one block, and both destructors free it → **double free** crash. Write a copy constructor that allocates new memory and copies the **value** (**deep copy**). **Rule of 3:** if a class needs a custom destructor, copy constructor or copy assignment operator, it needs all three.

**Contents**
1. When copies are made
2. The problem: shallow copy
3. The fix: deep copy
4. Why the parameter must be `const Integer&`
5. The Rule of 3

The course's example class wraps an `int` stored on the heap:

```cpp
class Integer {
    int* m_pInt;
public:
    Integer()          { m_pInt = new int(0); }
    Integer(int value) { m_pInt = new int(value); }
    ~Integer()         { delete m_pInt; }             // releases what the constructor allocated
    int  GetValue() const   { return *m_pInt; }
    void SetValue(int value) { *m_pInt = value; }
};
```

---

## Part 1: When copies are made

```cpp
Integer i(5);

Integer i2(i);              // ① explicit copy                → copy constructor
Integer i3 = i;             // ② copy initialization          → copy constructor
void Print(Integer obj);
Print(i);                   // ③ pass by value                → copy constructor
Integer Add(const Integer& a, const Integer& b);
Integer r = Add(a, b);      // ④ return by value              → copy constructor (often elided)
i2 = i;                     // ⑤ assignment to an EXISTING object → copy ASSIGNMENT operator
```

Case ④ is usually optimized away (copy elision, [Section 05](../05-Move-Semantics/README.md)). Case ⑤ is a different function, `operator=`, covered in [Section 06](../06-Operator-Overloading/README.md), but it has the same problem.

---

## Part 2: The problem: shallow copy

The compiler-generated copy constructor copies each member. `m_pInt` is a pointer, so it copies the **address**:

```cpp
Integer i(5);
Integer i2(i);      // generated copy constructor: i2.m_pInt = i.m_pInt
```

```
 stack                         heap
┌──────────────────┐
│ i.m_pInt  = 0xA0 │ ──┐      ┌──────────┐
├──────────────────┤   ├────► │    5     │ 0xA0
│ i2.m_pInt = 0xA0 │ ──┘      └──────────┘
└──────────────────┘          ONE int, TWO owners
```

Consequences:
1. **Shared state:** `i2.SetValue(10)` also changes `i`.
2. **Double free:** at the end of scope, `~Integer()` runs for `i2` (deletes `0xA0`), then for `i` (deletes `0xA0` **again**).

Measured on Linux/glibc:

```
free(): double free detected in tcache 2
Aborted (core dumped)
```

The course sees it as a crash "in some library function" in a Visual Studio debug build. In a release build it might not crash immediately, which is worse: the heap silently corrupts.

Same story with pass by value: `Print(i)` copies `i` into the parameter; when `Print` returns, the parameter's destructor frees `i`'s memory. `i` now holds a **dangling pointer**.

---

## Part 3: The fix: deep copy

Allocate **new** memory and copy the **value**:

```cpp
Integer::Integer(const Integer& obj) {
    m_pInt = new int(*obj.m_pInt);     // new block, same value
}
```

```
 stack                         heap
┌──────────────────┐          ┌──────────┐
│ i.m_pInt  = 0xA0 │ ───────► │    5     │ 0xA0
├──────────────────┤          └──────────┘
│ i2.m_pInt = 0xB0 │ ───────► ┌──────────┐
└──────────────────┘          │    5     │ 0xB0   independent copy
                              └──────────┘
```

Now each object owns its own memory: changing one doesn't affect the other, and each destructor frees its own block. Measured:

```cpp
Integer i(5);
Integer i2(i);        // Integer(const Integer&)
i2.SetValue(10);
Print(i);             // Integer(const Integer&)  then 5
std::cout << i.GetValue() << " " << i2.GetValue();   // 5 10
```

No crash.

| | Shallow copy | Deep copy |
|---|---|---|
| Copies | the pointer (address) | the pointed-to data |
| Objects share data | ✅ (bug) | ❌ |
| Destructors | free the same block twice | each frees its own |
| Default (generated) behavior | ✅ | must be written |

---

## Part 4: Why the parameter must be `const Integer&`

**Reference, not value:** a by-value parameter would itself be a copy, which needs the copy constructor, which needs a copy... infinite recursion. The compiler rejects it outright:

```cpp
Integer(Integer obj);   // ❌ error: invalid constructor; you probably meant 'Integer (const Integer&)'
```

**`const`:** copying must not modify the source; and `const` lets you copy from `const` objects and temporaries.

---

## Part 5: The Rule of 3

> If a class needs a user-defined **destructor**, **copy constructor** or **copy assignment operator**, it almost certainly needs **all three**.

Why: a custom destructor means the class **owns a resource** (memory, file, socket). Then the compiler-generated copy operations copy the resource *handle*, not the resource, so two objects end up owning one resource.

```cpp
class Integer {
    int* m_pInt;
public:
    Integer(int value) : m_pInt(new int(value)) {}
    ~Integer() { delete m_pInt; }                                      // ①
    Integer(const Integer& obj) : m_pInt(new int(*obj.m_pInt)) {}      // ②
    Integer& operator=(const Integer& obj) {                          // ③
        if (this != &obj) {                 // self-assignment check
            delete m_pInt;
            m_pInt = new int(*obj.m_pInt);
        }
        return *this;
    }
};
```

C++11 extends this to the **Rule of 5** (adding move constructor and move assignment) and recommends the **Rule of 0** (use members like `std::unique_ptr`/`std::vector` that already manage themselves, and write none of them): see [Section 05](../05-Move-Semantics/README.md).

> [!TIP]
> In C++ we try to **avoid unnecessary copies**: pass objects as `const T&`, return by value (elision/moves make it cheap), and for objects that shouldn't be copied at all, [`= delete`](06-default-and-delete.md) the copy operations.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Raw owning pointer member + generated copy → double free | Deep copy (Rule of 3) or a smart pointer member |
| Copy constructor taking the parameter by value | `const T&` |
| Writing the copy constructor but not `operator=` | Rule of 3: both |
| Passing big objects by value without need | `const T&` |
| Assignment operator without self-assignment check | `if (this != &obj)` (or copy-and-swap) |

## Summary

- Copy constructor: `T(const T&)`; used for explicit copies, pass by value, return by value.
- Generated version = member-wise copy → for pointers, a shallow copy.
- Shallow copy of an owned pointer → shared data + double free.
- Deep copy: allocate new memory, copy the value.
- Rule of 3: destructor, copy constructor, copy assignment go together.

---

## Check yourself

<details>
<summary>1. Which of these call the copy constructor: <code>Integer a(b);</code> <code>Integer a = b;</code> <code>a = b;</code> <code>f(a)</code> with <code>void f(Integer)</code>?</summary>

The first, second and fourth. `a = b;` assigns to an existing object, so it calls the copy assignment operator.

</details>

<details>
<summary>2. A class has a <code>std::string</code> member and no pointers. Does it need a custom copy constructor?</summary>

No. The generated one calls `std::string`'s copy constructor, which already deep-copies. That's the Rule of 0.

</details>

<details>
<summary>3. After <code>Print(i)</code> with a shallow-copying class and a by-value parameter, what's wrong with <code>i</code>?</summary>

The parameter's destructor freed the shared memory, so `i.m_pInt` is dangling. Using `i` (or its destructor at scope end) is undefined behavior.

</details>

## Interview questions

<details>
<summary>What is a copy constructor? When is it called?</summary>

A constructor taking a (usually const) reference to the same class, creating a new object as a copy. Called for direct and copy initialization from an existing object, passing by value, returning by value (unless elided), throwing/catching by value, and when containers copy elements.

</details>

<details>
<summary>Shallow copy vs deep copy?</summary>

A shallow copy copies member values as they are, so pointer members end up pointing to the same resource. A deep copy duplicates the pointed-to resource so each object owns its own. Classes that own resources through raw pointers need deep copies.

</details>

<details>
<summary>Why must a copy constructor take its argument by reference?</summary>

Passing by value would require copying the argument, which calls the copy constructor itself, recursively forever. The language forbids it.

</details>

<details>
<summary>What is the Rule of 3 (and 5, and 0)?</summary>

Rule of 3: a class that defines a destructor, copy constructor or copy assignment operator usually needs all three because it manages a resource. Rule of 5 (C++11): add move constructor and move assignment for efficient transfers. Rule of 0: prefer designing classes whose members manage resources themselves (smart pointers, containers), so none of the five need to be written.

</details>

---

## Related
- [Constructors, Destructors & Initialization](02-Constructors-Destructors-and-Initialization.md)
- [default and delete](06-default-and-delete.md)
- [Section 05: Move Semantics & Rule of 5](../05-Move-Semantics/README.md)
- [Dynamic Memory](../03-Memory-Management-Part-I/01-Dynamic-Memory-malloc-vs-new.md)
