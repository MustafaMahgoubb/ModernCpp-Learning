---
tags: [cpp, cpp/operators]
aliases: [Operator overloading, operator+, Pre-increment, Post-increment, operator==, Syntactic sugar]
course: "06 - Operator Overloading"
videos: "1. Operator Overloading – Part I (Basics)"
---

# Operator Overloading Basics

> [!TIP]
> **TL;DR**: Operator overloading lets your own types work with operators: `a + b` instead of `Add(a, b)`. An overloaded operator is an ordinary function named `operator+`, `operator==`... and the compiler rewrites `a + b` as `a.operator+(b)` (member) or `operator+(a, b)` (global): **syntactic sugar over function calls**. As a member, the left operand is `this`, so a binary operator takes **one** parameter and a unary one **none**. Prefix `++` returns `*this` by reference; postfix `++` takes a dummy `int`, returns the **old value** by value, and is therefore more expensive.

**Contents**
1. The problem
2. Syntax: member vs global
3. Overloading `+`
4. Prefix and postfix `++`
5. Comparison `==`

The examples extend the course's `Integer` class (an `int` stored on the heap).

---

## Part 1: The problem

```cpp
Integer a(1), b(3), c(5);
Integer sum = Add(Add(a, b), c);     // readable? not really
Integer sum = a + b + c;             // what we want
```

Built-in types have operators; user-defined types don't, until you provide them. For math-like types (complex numbers, vectors, matrices, money, units) operators make expressions read like the formulas they implement.

---

## Part 2: Syntax: member vs global

```cpp
ReturnType operator<symbol>(parameters);
```

| | Member function | Global function |
|---|---|---|
| Left operand | `*this` (implicit) | first parameter |
| Binary operator parameters | **1** | **2** |
| Unary operator parameters | **0** | **1** |
| `a + b` becomes | `a.operator+(b)` | `operator+(a, b)` |

```cpp
class Integer {
public:
    Integer operator+(const Integer& rhs) const;            // member: 1 explicit parameter
};
Integer operator+(const Integer& lhs, const Integer& rhs);  // global: 2 parameters
```

Don't define both for the same operand types: `a + b` becomes **ambiguous**. When to choose a global version: [Global Overloads & friend](03-Global-Overloads-Stream-Operators-and-friend.md).

---

## Part 3: Overloading `+`

```cpp
Integer Integer::operator+(const Integer& a) const {   // const: doesn't modify *this
    Integer temp;
    *temp.m_pInt = *m_pInt + *a.m_pInt;                // dereference: members are pointers
    return temp;                                       // new object → return BY VALUE
}

Integer a(1), b(3);
Integer sum = a + b;
std::cout << sum.GetValue();    // 4
```

### What the compiler does

```
 a + b
   │  compiler rewrites
   ▼
 a.operator+(b)            ← a normal member function call; 'this' = &a
```

In the disassembly you see a plain `call Integer::operator+` (or `call operator+` for the global version). There's no special runtime machinery.

### Why `const Integer&` and return by value
- The parameter is read only → `const&`, no copy.
- The function doesn't change `a` → `const` member function.
- The result is a **new** object (a local), so it must be returned **by value**; returning a reference to `temp` would dangle. Move semantics / [copy elision](../05-Move-Semantics/04-Copy-Elision.md) make that return cheap.

---

## Part 4: Prefix and postfix `++`

Both are written `operator++`, so they need different signatures. The language uses a **dummy `int` parameter** to mark the postfix version.

### Prefix `++a`: increment, then return the object itself

```cpp
Integer& Integer::operator++() {     // returns a reference: ++a is an lvalue
    ++(*m_pInt);
    return *this;                    // the same object, no copy
}
```

### Postfix `a++`: return the OLD value, then increment

```cpp
Integer Integer::operator++(int) {   // dummy int: never used, only distinguishes the signature
    Integer temp(*this);             // ① copy the current value
    ++(*m_pInt);                     // ② increment the object
    return temp;                     // ③ return the old value BY VALUE (temp is local)
}
```

```
 ++a                                   a++
 ┌──────────┐                          ┌──────────┐   ① temp = copy of a (new allocation!)
 │ a: 5 → 6 │ ──► returns a itself     │ a: 5 → 6 │   ② a incremented
 └──────────┘     (reference)          └──────────┘   ③ returns temp (holds 5) by value
                                       ┌──────────┐
                                       │ temp: 5  │
                                       └──────────┘
```

| | Prefix `++a` | Postfix `a++` |
|---|---|---|
| Signature | `T& operator++()` | `T operator++(int)` |
| Returns | the object (lvalue) | a copy of the old value (rvalue) |
| Extra work | none | one copy (+ destruction) |

> [!TIP]
> Prefer **`++it`** over `it++` when you don't need the old value, especially for iterators and class types. For `int` the compiler optimizes both equally; for objects, postfix pays for a copy. Rule of thumb from the course: a function that returns `*this` can return by reference, with no temporary.

---

## Part 5: Comparison `==`

```cpp
bool Integer::operator==(const Integer& a) const {
    return *m_pInt == *a.m_pInt;     // compare VALUES, not pointer addresses
}

if (a == b) { ... }
```

Comparing `m_pInt == a.m_pInt` would compare **addresses**, and two different objects always have different addresses. When you define `==`, also define `!=` (`return !(*this == a);`). In C++20, writing `==` is enough: the compiler derives `!=`.

<details>
<summary><b>Extra: C++20 <code>&lt;=&gt;</code> and defaulted comparisons</b></summary>

```cpp
struct Version {
    int major, minor, patch;
    auto operator<=>(const Version&) const = default;   // generates <, <=, >, >= (and == via default)
    bool operator==(const Version&) const = default;
};

Version{1, 2, 0} < Version{1, 10, 0};   // true: compared member by member
```

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Returning a reference to a local from `operator+` | Return by value |
| `operator+` modifying `*this` | `+` returns a new object; `+=` modifies |
| Both member and global `operator+` for the same types | Keep one (ambiguity) |
| Postfix `++` returning a reference | Return the old value by value |
| `==` comparing pointer members instead of values | Dereference |

## Summary

- Overloaded operators are functions named `operator<symbol>`; `a + b` → `a.operator+(b)` or `operator+(a, b)`.
- Member: left operand is `this` (binary: 1 param, unary: 0). Global: all operands are parameters.
- `+` returns a new object by value. Prefix `++` returns `*this` by reference. Postfix `++(int)` returns the old value by value.
- `==` compares values; define `!=` with it (automatic in C++20).

---

## Check yourself

<details>
<summary>1. How does the compiler call a member <code>operator-</code> for <code>x - y</code>? For unary <code>-x</code>?</summary>

`x.operator-(y)` and `x.operator-()`.

</details>

<details>
<summary>2. Why does postfix <code>++</code> take an <code>int</code> parameter?</summary>

Only to give it a different signature from prefix `++`; the value is unused (the compiler passes 0).

</details>

<details>
<summary>3. Why can prefix <code>++</code> return by reference but postfix can't?</summary>

Prefix returns the object itself (`*this`), which outlives the call. Postfix returns the old value stored in a local copy, which is destroyed when the function returns.

</details>

## Interview questions

<details>
<summary>What is operator overloading? Is it slower than a function call?</summary>

Defining the meaning of operators for user-defined types by writing functions named `operator@`. It's purely syntactic: `a @ b` is compiled into a call of that function, so it costs exactly the same as the equivalent named function (and can be inlined).

</details>

<details>
<summary>How do you distinguish prefix and postfix increment when overloading?</summary>

Prefix: `T& operator++()`. Postfix: `T operator++(int)`, with a dummy `int` parameter. Prefix returns a reference to the incremented object; postfix returns a copy of the previous value.

</details>

<details>
<summary>Why is <code>++i</code> preferred over <code>i++</code> for iterators?</summary>

Postfix must copy the iterator to return the old value; prefix doesn't. For simple types the optimizer removes the difference, but for complex iterators or objects the copy has a real cost.

</details>

<details>
<summary>What's the canonical relationship between <code>+</code> and <code>+=</code>?</summary>

Implement `+=` as a member that modifies `*this` and returns `*this` by reference; implement `+` as a non-member that copies the left operand, applies `+=`, and returns the copy by value. This keeps the logic in one place.

</details>

---

## Related
- [Copy & Move Assignment Operators](02-Copy-and-Move-Assignment-Operators.md)
- [Global Overloads, Stream Operators & friend](03-Global-Overloads-Stream-Operators-and-friend.md)
- [Operator Overloading Rules](05-Operator-Overloading-Rules.md)
- [Lvalues & Rvalues](../05-Move-Semantics/01-Lvalues-Rvalues-and-Rvalue-References.md)
