---
tags: [cpp, cpp/classes, cpp/operators]
aliases: [Initialization vs assignment, Member initializer list, Constructor initializer list, Initialization order]
course: "06 - Operator Overloading"
videos: "11. Initialization Vs. Assignment & Member Initialization List"
---

# Initialization vs Assignment & the Member Initializer List

> [!TIP]
> **TL;DR**: **Initialization** gives an object its value **when it's created** (one constructor call). **Assignment** gives a new value to an object that **already exists**: default construction + a temporary + `operator=` + destruction. Prefer initialization. Inside constructors, initialize members in the **member initializer list** (`Product(const Integer& id) : m_Id(id) {}`), not by assigning in the body. It's **required** for `const` members, references, members without a default constructor and base classes. Members are initialized in **declaration order**, whatever order the list is written in.

**Contents**
1. Initialization vs assignment, measured
2. The same problem inside a class
3. The member initializer list
4. When it's required
5. Initialization order

---

## Part 1: Initialization vs assignment, measured

Using the course's logging `Integer` class (GCC, C++17):

```cpp
Integer a(5);        // initialization        Integer a;  a = 5;     // assignment
```

```
 Initialization            Assignment
 Integer(int)              Integer()               ← a default-constructed
 ~Integer()                Integer(int)            ← temporary built from 5
                           operator=(Integer&&)    ← moved into a
                           ~Integer()              ← temporary destroyed
                           ~Integer()              ← a
```

One call vs four. For a class that allocates in its constructors, the default construction even allocates memory that's thrown away immediately. **Prefer initialization.**

---

## Part 2: The same problem inside a class

```cpp
class Product {
    Integer m_Id;
public:
    Product(const Integer& id) {
        m_Id = id;                               // ASSIGNMENT in the body
        std::cout << "Product(const Integer&)\n";
    }
};

Product p(5);
```

Measured:

```
Integer(int)                  ← 5 converted to an Integer for the parameter
Integer()                     ← m_Id default-constructed BEFORE the body runs
operator=(const Integer&)     ← then overwritten in the body
Product(const Integer&)
```

Why: by the time a constructor's **body** runs, **all members already exist**. Members not mentioned elsewhere are default-constructed first, so the body can only *assign*.

```
 Product(const Integer& id) { m_Id = id; }

 ┌─ before the body ──────────────┐   ┌─ body ──────────────────┐
 │ m_Id constructed: Integer()    │ → │ m_Id = id;  (operator=)  │
 └────────────────────────────────┘   └──────────────────────────┘
```

---

## Part 3: The member initializer list

Initialize members **while they're being constructed**, between the `:` and the body:

```cpp
class Product {
    Integer m_Id;
    int     m_Count;
public:
    Product(const Integer& id)
        : m_Id(id),          // copy-constructed from id directly
          m_Count{0}         // any type, () or {} syntax
    {
        std::cout << "Product(const Integer&)\n";
    }
};
```

Measured:

```
Integer(int)                  ← parameter
Integer(const Integer&)       ← m_Id built directly as a copy: no default construction, no assignment
Product(const Integer&)
```

> [!TIP]
> Even better: take the parameter by value and move it in: `Product(Integer id) : m_Id(std::move(id)) {}`. Callers passing temporaries then pay only for moves.

---

## Part 4: When it's required

The body can only assign, so anything that **must** be initialized at creation **has** to use the list:

```cpp
class Driver {
    const int baseAddress;    // const: can't be assigned later
    Bus&      bus;            // reference: must be bound at creation
    Timer     timer;          // class with no default constructor
public:
    Driver(int addr, Bus& b)
        : baseAddress(addr), bus(b), timer(1000)   // ✅ the only way
    {}
};
```

Base class constructors are also called there: `class Savings : public Account { Savings(...) : Account(name, balance), rate(r) {} };` ([Section 09](../09-Object-Oriented-Programming/03-Constructors-and-Destructors-in-Inheritance.md)).

---

## Part 5: Initialization order

Members are initialized in the order they're **declared in the class**, never in the order you write the list:

```cpp
class Buffer {
    int size;       // declared 1st → initialized 1st
    int capacity;   // declared 2nd → initialized 2nd
public:
    Buffer(int c) : capacity(c), size(capacity) {}
    //                              ↑ capacity isn't initialized yet → size gets garbage
};
```

Write the list in declaration order. GCC/Clang warn with `-Wall` (`-Wreorder`).

<details>
<summary><b>Extra: uniform initialization vs <code>std::initializer_list</code> vs member initializer list</b></summary>

Three unrelated features with similar names:

| Name | What it is | Looks like |
|---|---|---|
| Uniform initialization | a **syntax**: braces everywhere | `int x{5};` |
| `std::initializer_list` | a **type** passing a list of values | `std::vector<int> v{1, 2, 3};` |
| Member initializer list | a **part of a constructor** | `Product(...) : m_Id(id) {}` |

They often combine: `Dashboard(int id) : screenId{id}, gauges{10, 20, 30} {}` uses brace syntax inside the member initializer list, and `gauges{...}` goes through `vector`'s `initializer_list` constructor. See [Uniform Initialization](../02-Basic-Language-Facilities/03-Uniform-Initialization.md).

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| `T x; x = value;` | `T x{value};` |
| Assigning members in the constructor body | Member initializer list |
| `const`/reference members assigned in the body → compile error | Initializer list |
| List order different from declaration order | Match declaration order |

## Summary

- Initialization = construct with the value (1 call). Assignment = construct, then overwrite (several calls).
- Constructor bodies run after all members exist; assigning there is a second step.
- The member initializer list constructs members directly.
- Required for `const` members, references, members without default constructors, and base classes.
- Initialization order = declaration order.

---

## Check yourself

<details>
<summary>1. How many <code>Integer</code> constructor calls for <code>Integer a; a = 5;</code>?</summary>

Two constructors (default for `a`, `Integer(int)` for the temporary), plus a move assignment and the temporary's destructor.

</details>

<details>
<summary>2. Why can't a <code>const int</code> member be set in the constructor body?</summary>

It already exists (initialized) before the body runs; setting it there is an assignment to a const object, which isn't allowed.

</details>

<details>
<summary>3. With <code>int b; int a;</code> declared in that order and <code>: a(1), b(a)</code>, what's <code>b</code>?</summary>

Garbage: `b` is initialized first, from `a`, which isn't initialized yet.

</details>

## Interview questions

<details>
<summary>Why use a member initializer list instead of assigning in the constructor body?</summary>

Members are constructed before the body runs, so assignment in the body means default construction followed by assignment: extra work, and impossible for const members, references and types without a default constructor. The initializer list constructs each member directly with the right value.

</details>

<details>
<summary>In what order are members initialized?</summary>

Base classes first (in declaration order of the bases), then non-static data members in the order they are declared in the class, regardless of the order in the initializer list. Destruction happens in reverse.

</details>

<details>
<summary>What's the difference between initialization and assignment?</summary>

Initialization happens when an object is created, via a constructor. Assignment replaces the value of an existing object via `operator=`, which must first release/overwrite the old state. For class types, initialization is usually cheaper and sometimes the only option.

</details>

---

## Related
- [Type Conversions](06-Type-Conversions.md)
- [Copy & Move Assignment Operators](02-Copy-and-Move-Assignment-Operators.md)
- [Constructors, Destructors & Initialization](../04-Classes-and-Objects/02-Constructors-Destructors-and-Initialization.md)
- [Uniform Initialization](../02-Basic-Language-Facilities/03-Uniform-Initialization.md)
