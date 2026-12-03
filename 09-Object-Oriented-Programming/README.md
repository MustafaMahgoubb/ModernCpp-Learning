---
tags: [cpp, cpp/oop, moc]
aliases: [Section 9, OOP, Object Oriented Programming]
course: "09 - Object Oriented Programming"
---

# 09 · Object Oriented Programming

How classes relate (composition, inheritance), how polymorphism works (virtual functions, vtables), how to convert between types safely, and how to design with abstract classes, interfaces and multiple inheritance.

[← Home](../README.md)

## Notes

| # | Note | In one line |
|---|---|---|
| 01 | [Inheritance & Composition](01-Inheritance-and-Composition.md) | is-a vs has-a, function hiding, calling the base version |
| 02 | [Access Modifiers in Inheritance](02-Access-Modifiers-and-Inheritance.md) | public/protected/private inheritance, `class` vs `struct` default |
| 03 | [Constructors & Destructors in Inheritance](03-Constructors-and-Destructors-in-Inheritance.md) | order, calling the base constructor, `using Base::Base` |
| 04 | [Virtual Functions & Polymorphism](04-Virtual-Functions-and-Polymorphism.md) | static vs dynamic binding, compile-time vs runtime polymorphism |
| 05 | [The Virtual Mechanism: vtable & vptr](05-Virtual-Mechanism-vtable-and-vptr.md) | what the compiler generates, step by step, with real assembly |
| 06 | [Virtual Destructor](06-Virtual-Destructor.md) | why `delete basePtr` needs it |
| 07 | [override & final](07-override-and-final.md) | compiler-checked overriding, sealing classes and functions |
| 08 | [Upcasting, Downcasting & Object Slicing](08-Upcasting-Downcasting-and-Object-Slicing.md) | what each cast does in memory, why slicing happens |
| 09 | [RTTI: typeid & dynamic_cast](09-RTTI-typeid-and-dynamic_cast.md) | checking the real type at runtime, and why to avoid it |
| 10 | [Abstract Classes & Interfaces](10-Abstract-Classes-and-Interfaces.md) | pure virtual functions, contracts, real scenarios |
| 11 | [Multiple & Diamond Inheritance](11-Multiple-and-Diamond-Inheritance.md) | the diamond problem and virtual inheritance in memory |

**Suggested order:** 01 → 02 → 03 → 04 → 05 → 06 → 07 → 08 → 09 → 10 → 11. Notes 04 and 05 are the core; most others build on them.

## Course videos → notes

<details>
<summary>Which video is covered where</summary>

| Video | Note(s) |
|---|---|
| 1. Inheritance & Composition | 01 |
| 2. Inheritance & Access Modifiers | 02, 03 |
| 3. Project I (Introduction) | project intro: the Account hierarchy used across all notes |
| 4. Project II (Account & Savings) | 02, 03 |
| 5. Project III (C++11 Inheriting Constructors) | 01, 03 |
| 6. Project IV (Virtual Keyword) | 04 |
| 7. Project V (Virtual Mechanism 1) | 04, 05 |
| 8. Project VI (Virtual Mechanism 2) | 05, 06 |
| 9. override & final (C++11) | 07 |
| 10. Object Slicing | 08 |
| 11. typeid Operator | 09 |
| 12. dynamic_cast Operator | 09 |
| 13. Abstract Class | 10 |
| 14. Multiple (Diamond) Inheritance | 11 |

</details>

## The course project: bank accounts

The examples follow the course's project, so notes and videos match:

```
                 ┌───────────────────────────┐
                 │ Account                   │  name, accNo (auto), balance
                 │  Deposit()                │  same for all
                 │  virtual Withdraw()       │
                 │  virtual AccumulateInterest()
                 │  virtual GetInterestRate()│
                 └───────────────────────────┘
                     ▲                   ▲
     ┌─────────────────────┐   ┌──────────────────────────┐
     │ Savings             │   │ Checking                 │
     │  rate               │   │  minBalance              │
     │  AccumulateInterest │   │  Withdraw (keeps ≥ min)  │
     │  GetInterestRate    │   │  GetMinimumBalance()     │
     └─────────────────────┘   └──────────────────────────┘

 Transact(Account*) → works with any account through polymorphism
```

Other examples: `Document` / `Text` / `XML` (override, abstract classes), `Zip` (final), `Stream` / `InputStream` / `OutputStream` / `IOStream` (diamond).

## Quick revision

<details>
<summary>The whole section on one screen</summary>

- **has-a** → composition (member object). **is-a** → `public` inheritance.
- Same-name non-virtual function in the child **hides** the base one. `Base::f()` calls the base version.
- `protected` = class + children. Base `private` members are inherited but never accessible.
- Default inheritance: `class` → private, `struct` → public.
- Construction **base → child**, destruction **child → base**. Pass args to the base in the initializer list. `using Base::Base;` inherits constructors.
- Non-virtual → **static binding** (pointer type). `virtual` → **dynamic binding** (object type). Only through pointers/references.
- Each polymorphic class has a **vtable**; each object a **vptr** (set by constructors). Virtual call = load vptr → load slot → call.
- Polymorphic base → **virtual destructor**, or `delete basePtr` skips the child's destructor.
- `override` = compiler-checked override. `final` = no more inheritance/overriding.
- Upcast: implicit, safe. Upcast **by value** = **slicing**. Downcast: explicit; `static_cast` unchecked, `dynamic_cast` checked (`nullptr` / `bad_cast`).
- `typeid(*p)` = real type (polymorphic). RTTI costs; prefer virtual functions.
- `= 0` → pure virtual → **abstract** class. Only pure virtuals + no data → **interface**.
- Diamond → two copies of the grandparent. `virtual` inheritance → one copy, constructed by the **most-derived** class, first.

</details>
