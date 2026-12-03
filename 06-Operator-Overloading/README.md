---
tags: [cpp, cpp/operators, moc]
aliases: [Section 6, Operator Overloading]
course: "06 - Operator Overloading"
---

# 06 · Operator Overloading

Making your own types work with operators (`+`, `++`, `==`, `=`, `<<`, `()`, `->`), the rules that govern it, RAII and the idea of smart pointers, type conversions and casts, and why initialization beats assignment.

[← Home](../README.md)

## Notes

| # | Note | In one line |
|---|---|---|
| 01 | [Operator Overloading Basics](01-Operator-Overloading-Basics.md) | member vs global, `+`, prefix/postfix `++`, `==` |
| 02 | [Copy & Move Assignment Operators](02-Copy-and-Move-Assignment-Operators.md) | release-then-copy, self-assignment, move assignment |
| 03 | [Global Overloads, Stream Operators & friend](03-Global-Overloads-Stream-Operators-and-friend.md) | `5 + a`, `<<`/`>>`, functors, `friend` |
| 04 | [RAII & Smart Pointer Basics](04-RAII-and-Smart-Pointer-Basics.md) | binding resources to scope, `->` and `*`, `unique_ptr`/`shared_ptr` intro |
| 05 | [Operator Overloading Rules](05-Operator-Overloading-Rules.md) | fixed precedence/arity, lost short-circuit, what can't be overloaded |
| 06 | [Type Conversions](06-Type-Conversions.md) | the C++ casts, converting constructors, conversion operators, `explicit` |
| 07 | [Initialization vs Assignment & Member Initializer List](07-Initialization-vs-Assignment-and-Member-Initializer-List.md) | measured call counts, required cases, order |

## Course videos → notes

<details>
<summary>Which video is covered where</summary>

| Video | Note |
|---|---|
| 1. Part I (Basics) | 01 |
| 2. Part II (Assignment Operator) | 02 |
| 3. Part III (Global Overloads) | 03 |
| 4. Part IV (Friend Keyword) | 03 |
| 5. Part V (Smart Pointer Basics) | 04 |
| 6. Part VI (Smart Pointers in C++11) | 04 |
| 7. Part VII (Rules) | 05 |
| 8. Type Conversions – Part I (Basics) | 06 |
| 9. Type Conversions – Part II (Primitive to User Type) | 06 |
| 10. Type Conversions – Part III (User to Primitive Type) | 06 |
| 11. Initialization Vs. Assignment & Member Initialization List | 07 |

</details>

## The course example

```
 Integer (heap int, Rule of 5)
 ├── operator+(const Integer&) const      a + b
 ├── operator++()  / operator++(int)      ++a / a++
 ├── operator==(const Integer&) const
 ├── operator=(const Integer&) / operator=(Integer&&)
 ├── operator()() const                   a()  → prints value
 ├── operator int() const                 int x = a;
 └── friend operator>>(istream&, Integer&)

 Global: operator+(int, const Integer&), operator<<(ostream&, const Integer&)
 IntPtr: RAII wrapper with operator-> and operator*
 Product { Integer m_Id; }: member initializer list demo
```

## Quick revision

<details>
<summary>The whole section on one screen</summary>

- `a @ b` → `a.operator@(b)` (member) or `operator@(a, b)` (global). Pure syntactic sugar.
- Member binary operator: 1 parameter; unary: 0.
- `+` returns a new object by value; prefix `++` returns `*this` by reference; postfix `++(int)` returns the old value by value (costlier).
- `operator=`: self-check, release, copy/steal, `return *this;`.
- Primitive or foreign type on the left (`5 + a`, `cout << a`) → global function; `= () [] ->` → member.
- `<<`/`>>`: take and return the stream by non-const reference.
- `operator()` → functors (callable objects with state).
- `friend` grants access to privates; use rarely.
- RAII: resource owned by a local object; `->`/`*` make it a smart pointer. `unique_ptr` sole owner, `shared_ptr` ref-counted.
- Overloading never changes precedence, arity, associativity; `&&`/`||` lose short-circuiting.
- Can't overload `.` `.*` `::` `?:` `sizeof` `typeid` named casts; can't invent operators.
- Casts: `static_cast` (checked), `reinterpret_cast` (bits), `const_cast` (const), `dynamic_cast` (runtime). Avoid C-style.
- Single-argument constructors convert implicitly unless `explicit`; `operator T()` converts out, `explicit` since C++11.
- Prefer initialization; use the member initializer list; order = declaration order.

</details>
