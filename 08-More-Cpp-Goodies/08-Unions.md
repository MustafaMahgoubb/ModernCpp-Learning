---
tags: [cpp, cpp/goodies, cpp/memory]
aliases: [union, Unions, Placement new, Active member, std::variant, Type punning]
course: "08 - More C++ Goodies"
videos: "10. Union – I · 11. Union – II"
---

# Unions

> [!TIP]
> **TL;DR**: In a **union**, all members **share the same memory**: its size is the size of its largest member, and only **one** member (the **active** one) holds a value at a time. That saves memory (useful on embedded targets), but the union doesn't know which member is active, and reading a non-active member is undefined behavior. Members with constructors/destructors (like `std::string`) are allowed since C++11, but then the union's default constructor and destructor are deleted: you write them, construct members with **placement `new`**, and call their destructors **manually**. C++17's `std::variant` is the type-safe alternative.

**Contents**
1. Struct vs union, in memory
2. A basic union
3. The big problem: which member is active?
4. Unions with class-type members
5. Placement `new` and manual destruction
6. Rules and alternatives

---

## Part 1: Struct vs union, in memory

```cpp
struct S { int x; char ch; double d; };    // each member has its own memory
union  U { int x; char ch; double d; };    // all members overlap
```

```
 struct S (16 bytes)                       union U (8 bytes = largest member)
 offset                                    offset
   0 ┌──────────┐                            0 ┌─────────────────────────────┐
     │ x (4)    │                              │ x  (bytes 0-3)              │
   4 ├──────────┤                              │ ch (byte 0)                 │  same bytes,
     │ ch (1)   │                              │ d  (bytes 0-7)              │  different views
   5 │ padding  │                            8 └─────────────────────────────┘
   8 ├──────────┤
     │ d (8)    │
  16 └──────────┘
```

Measured: `union Test { int x; char ch; }` has `sizeof` **4**; adding a `double` makes it **8**.

---

## Part 2: A basic union

```cpp
union Test {
    int  x;
    char ch;
    Test() : ch{'a'} {}         // a union constructor may initialize ONE member
    // Test() : ch{'a'}, x{5} {} ❌ error: only one member can be initialized
    ~Test() {}
};

Test t;
std::cout << t.ch;     // 'a': ch is the active member
t.x = 1000;            // now x is the active member (it overwrote ch's byte)
std::cout << t.ch;     // ❌ reading the non-active member: undefined behavior
```

Members are **public by default** (like a `struct`).

---

## Part 3: The big problem: which member is active?

The union stores no tag. Nothing stops code from reading `ch` after `x` was written. The course shows the junk output. You must track the active member yourself, typically with an `enum` next to the union (a "tagged union"):

```cpp
struct Value {
    enum class Type { Int, Char } type;
    union { int x; char ch; };          // anonymous union: members accessed as v.x, v.ch
};

Value v{Value::Type::Int};
v.x = 42;
if (v.type == Value::Type::Int) std::cout << v.x;
```

> [!NOTE]
> Writing one member and reading another to reinterpret bytes ("type punning") is **allowed in C** but **undefined behavior in C++**. Compilers often tolerate it, but portable C++ uses `std::memcpy` or C++20 `std::bit_cast` to reinterpret bytes.

---

## Part 4: Unions with class-type members

Before C++11 a union couldn't contain members with non-trivial constructors/destructors. C++11 allows it, with consequences:

```cpp
struct A { A() { std::cout << "A()\n"; }  ~A() { std::cout << "~A()\n"; } };
struct B { B() { std::cout << "B()\n"; }  ~B() { std::cout << "~B()\n"; } };

union UDT {
    A a;
    B b;
    std::string s;
};
UDT u;    // ❌ error: use of deleted function 'UDT::UDT()'
          //    union member 'UDT::a' with non-trivial 'A::A()'
```

Which member should the default constructor build? Which destructor should run? The compiler can't know, so it **deletes** the union's default constructor and destructor. You must write them (`= default` doesn't work here), and they construct/destroy **nothing**:

```cpp
union UDT {
    A a;
    B b;
    std::string s;
    UDT() {}       // doesn't construct any member
    ~UDT() {}      // doesn't destroy any member
};
```

Now `UDT u;` prints nothing: neither `A` nor `B` was constructed.

---

## Part 5: Placement `new` and manual destruction

### Assignment doesn't work: there's no object yet
```cpp
u.s = "Hello";    // ❌ calls std::string::operator= on memory that was never a string
                  //    → crash (the course's program exits with a non-zero code)
```

### Placement `new`: construct an object in memory you already have
```cpp
#include <new>

new (&u.s) std::string{"Hello"};   // construct a string AT u.s's address (no allocation of the slot)
std::cout << u.s;                  // Hello
u.s.~basic_string();               // destroy it MANUALLY before switching members

new (&u.a) A{};                    // A()
u.a.~A();                          // ~A()
```

```
 placement new:  new (address) Type{args}
                  │              └─ runs the constructor
                  └─ memory already exists (the union's storage): nothing is allocated for it
```

| Normal `new` | Placement `new` |
|---|---|
| allocates memory + constructs | constructs only, in memory you provide |
| freed with `delete` | destroy with an explicit destructor call; the memory belongs to its owner |

Members of class type are **never destroyed automatically** in a union: forgetting the destructor call leaks (the `std::string`'s heap buffer, for example).

---

## Part 6: Rules and alternatives

- Only one member is active; its size is the largest member's.
- A union **can't have a base class**, **can't be a base class**, and **can't have virtual functions**.
- With non-trivial members: write the constructor and destructor; use placement `new` and explicit destructor calls.

### C++17 `std::variant`: the type-safe union

```cpp
#include <variant>

std::variant<int, char, std::string> v = 42;
v = std::string{"Hello"};                 // destroys the int, constructs the string: automatic
std::cout << std::get<std::string>(v);    // OK
std::get<int>(v);                         // throws std::bad_variant_access: no silent garbage
v.index();                                // which alternative is active
```

It tracks the active member, constructs and destroys correctly, and checks access. Prefer it over raw unions holding class types. Raw unions remain useful for plain data (memory-constrained embedded code, binary layouts, implementing types like `variant` itself).

<details>
<summary><b>Real scenario: a CAN payload viewed several ways</b></summary>

```cpp
union CanPayload {
    std::uint8_t  bytes[8];
    std::uint16_t words[4];
    std::uint64_t raw;
};
```

Common in C firmware to fill a frame byte by byte and send it as one 64-bit value. In C++ that's technically type punning (undefined behavior), and the byte order depends on the CPU's endianness. Portable C++: keep `std::uint8_t bytes[8]` and use `std::memcpy` (or `std::bit_cast`) to convert.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Reading a non-active member | Track the active member (tag) or use `std::variant` |
| Assigning to a class-type member that was never constructed | Placement `new` |
| Forgetting the destructor of a class-type member | Call it explicitly before switching / in `~Union()` |
| Type punning through a union in C++ | `std::memcpy` / `std::bit_cast` |
| Raw union for `std::string` and friends | `std::variant` |

## Summary

- Members share memory; size = largest member; one active member at a time.
- The union doesn't track the active member; reading another is undefined behavior.
- Class-type members (C++11+): write constructor/destructor; construct with placement `new`; destroy manually.
- No inheritance, no virtual functions.
- `std::variant` (C++17) is the safe alternative.

---

## Check yourself

<details>
<summary>1. <code>union U { char c; int i; double d; };</code> What's <code>sizeof(U)</code>?</summary>

8: the size of the largest member (`double`), possibly rounded up for alignment.

</details>

<details>
<summary>2. Why does a union with a <code>std::string</code> member have a deleted default constructor?</summary>

The compiler can't know which member to construct (and which destructor to run later), so it deletes both special functions and leaves the decision to you.

</details>

<details>
<summary>3. What does placement <code>new</code> do differently from normal <code>new</code>?</summary>

It doesn't allocate memory; it only constructs an object at an address you provide.

</details>

## Interview questions

<details>
<summary>What is a union and when would you use it?</summary>

A class type whose non-static members share the same storage, so only one is active at a time and the size is that of the largest member. Used to save memory when a value is one of several types (with a tag), in low-level code, and to implement variant-like types. In modern C++ prefer `std::variant` for type safety.

</details>

<details>
<summary>What is placement new?</summary>

A form of `new` that constructs an object in already-allocated memory: `new (ptr) T(args)`. It doesn't allocate; the object must later be destroyed with an explicit destructor call, and the memory released by whoever owns it. Used in unions, memory pools, containers like `std::vector`, and `std::optional`/`std::variant` implementations.

</details>

<details>
<summary>What is <code>std::variant</code>?</summary>

A C++17 type-safe tagged union: it holds exactly one value of one of its alternative types, remembers which (`index()`), constructs and destroys values correctly when switching, and throws `std::bad_variant_access` on wrong access (`std::get`). `std::visit` dispatches on the active type.

</details>

---

## Related
- [Dynamic Memory: malloc vs new](../03-Memory-Management-Part-I/01-Dynamic-Memory-malloc-vs-new.md)
- [Rule of 5 & Rule of 0](../05-Move-Semantics/03-Rule-of-5-and-Rule-of-0.md)
- [Enums](01-Enums-Unscoped-and-Scoped.md)
