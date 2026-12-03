---
tags: [cpp, cpp/classes, moc]
aliases: [Section 4, Classes & Objects, Classes and Objects]
course: "04 - Classes & Objects"
---

# 04 · Classes & Objects

Defining your own types: OOP principles, classes and structs, constructors and destructors, `this`, `const` and `static` members, copying objects safely, and C++11's `= default` / `= delete`.

[← Home](../README.md)

## Notes

| # | Note | In one line |
|---|---|---|
| 01 | [OOP Principles, Classes & Structs](01-OOP-Principles-Classes-and-Structs.md) | the four pillars, class syntax, objects in memory, `struct` vs `class` |
| 02 | [Constructors, Destructors & Initialization](02-Constructors-Destructors-and-Initialization.md) | default/parameterized constructors, destructors, default member initializers, delegating constructors |
| 03 | [this Pointer & const Member Functions](03-this-Pointer-and-const-Member-Functions.md) | the hidden parameter in assembly, `const` functions and objects |
| 04 | [Static Members](04-Static-Members.md) | one copy per class, definition rules, functions without `this` |
| 05 | [Copy Constructor & Rule of 3](05-Copy-Constructor-and-Rule-of-3.md) | when copies happen, shallow vs deep, double free |
| 06 | [default and delete](06-default-and-delete.md) | restoring generated functions, non-copyable classes, blocking overloads |

## Course videos → notes

<details>
<summary>Which video is covered where</summary>

| Video | Note |
|---|---|
| 1. Object Oriented Programming Basics | 01 |
| 2. Class | 01 |
| 3. Constructor & Destructor | 02 |
| 4. Structures | 01 |
| 5. Non-static Data Member Initializers (C++11) | 02 |
| 6. this Pointer | 03 |
| 7. Constant Member Functions | 03 |
| 8. Static Class Members | 04 |
| 9. Copy Constructor – Part I | 05 |
| 10. Copy Constructor – Part II | 05 |
| 11. Delegating Constructors (C++11) | 02 |
| 12. Default & Deleted Functions (C++11) | 06 |

</details>

## The course examples

```
 Car                                   Integer (wraps an int on the heap)
 ├── fuel, speed, passengers           ├── int* m_pInt
 ├── static totalCount                 ├── Integer(), Integer(int)
 ├── Car(), Car(float), Car(float,int) ├── Integer(const Integer&)  ← deep copy
 │     (delegating)                    ├── ~Integer()               ← delete m_pInt
 ├── FillFuel, Accelerate, Brake       └── GetValue() const, SetValue()
 ├── Dashboard() const
 └── static ShowCount()
```

## Quick revision

<details>
<summary>The whole section on one screen</summary>

- OOP: abstraction, encapsulation, inheritance, polymorphism (+ composition).
- Class members are private by default, struct members public; otherwise identical.
- Objects contain only data members; member functions are shared code.
- Constructor: class name, no return type, overloadable. Default constructor generated only if you declare none.
- Destructor: `~Name()`, no params, one per class; releases resources (RAII).
- Default member initializers (`int x{0};`) apply to every constructor that doesn't set the member.
- Delegating constructors: `A() : A(0) {}`; the target runs first.
- `this` = hidden pointer to the calling object (`rdi` on x86-64). Use for name conflicts, `*this`, chaining.
- `const` member function → `this` is `const T*`; const objects/references can call only const functions.
- `static` data: one copy, defined in a `.cpp` (or C++17 `inline static`). Static functions: no `this`.
- Generated copy = shallow; owned raw pointer → double free. Write a deep copy. Rule of 3.
- `= default` brings back generated special members; `= delete` forbids any function (non-copyable, blocked overloads).

</details>
