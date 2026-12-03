---
tags: [cpp, cpp/classes]
aliases: [Static members, static data member, static member function, Class variables, inline static]
course: "04 - Classes & Objects"
videos: "8. Static Class Members"
---

# Static Members

> [!TIP]
> **TL;DR**: A **static data member** belongs to the **class**, not to objects: exactly one copy exists, shared by all objects, stored in the data section (not inside objects). Before C++17 it's declared in the class and **defined** once in a `.cpp` (`int Car::totalCount;`, zero by default); since C++17 `inline static int totalCount = 0;` does both in the class. A **static member function** has **no `this`**, so it can only use static members; call it with the class name: `Car::ShowCount()`.

**Contents**
1. The problem: data shared by all objects
2. Static data members
3. Static member functions
4. In memory

---

## Part 1: The problem: data shared by all objects

We want to count how many `Car` objects exist. A normal member doesn't work: each object would have its own counter. A global variable works but isn't tied to the class and anyone can modify it.

---

## Part 2: Static data members

```cpp
// Car.h
class Car {
    float fuel{0};
    float speed{0};
    int   passengers{0};
    static int totalCount;           // DECLARATION only
public:
    Car()  { ++totalCount; }
    ~Car() { --totalCount; }
    void Dashboard() const;
};
```

```cpp
// Car.cpp
int Car::totalCount;                 // DEFINITION: allocates the variable (= 0 by default)
// int Car::totalCount = 0;          // same, explicit initializer
```

| | Normal data member | Static data member |
|---|---|---|
| Belongs to | each object | the class |
| Copies | one per object | **one** in total |
| Lifetime | the object's | the whole program |
| Initialized by | constructors / default member initializers | its definition (zero if no initializer) |
| Accessed as | `obj.x` | `Car::x` (or `obj.x`) |

Without the definition in a `.cpp`, every use fails at **link** time: *undefined reference to `Car::totalCount`*.

> [!NOTE]
> The course says static members "can't be initialized inside the class". Two exceptions:
> - `static const int MAX = 10;` (const **integral** types) has always been allowed in the class,
> - **C++17** `inline static int totalCount = 0;` declares *and* defines it in the class, so no `.cpp` line is needed. Prefer this in modern code.

---

## Part 3: Static member functions

To see the count we needed an object (`car.Dashboard()`). A **static member function** can be called without any object:

```cpp
class Car {
    static int totalCount;
public:
    static void ShowCount();         // 'static' only in the declaration
};

void Car::ShowCount() {              // no 'static' here
    std::cout << "Total cars: " << totalCount << "\n";
}

int main() {
    Car::ShowCount();                // Total cars: 0   ← no object needed
    Car c;
    Car::ShowCount();                // Total cars: 1
    c.ShowCount();                   // also allowed, but misleading: prefer Car::
}
```

### No `this`
A static function isn't called on an object, so the compiler passes **no object address**:

```
 c.Dashboard();        → lea rdi, [c] ; call Car::Dashboard     (this passed)
 Car::ShowCount();     → call Car::ShowCount                    (nothing passed)
```

(The course verifies this in 32-bit MSVC disassembly: no `lea ecx, ...` before the static call.)

Consequences:

```cpp
void Car::ShowCount() {
    std::cout << totalCount;   // ✅ static member
    std::cout << speed;        // ❌ error: invalid use of member 'Car::speed' in static member function
    Accelerate();              // ❌ error: no object to call it on
}
```

Static member functions also can't be `const` or `virtual` (both are about `this`).

---

## Part 4: In memory

```
 car1                 car2                 data section (one copy)
┌──────────────┐     ┌──────────────┐     ┌──────────────────────────┐
│ fuel         │     │ fuel         │     │ Car::totalCount = 2      │
│ speed        │     │ speed        │     └──────────────────────────┘
│ passengers   │     │ passengers   │       shared by every Car,
└──────────────┘     └──────────────┘       exists even with zero cars
 sizeof(Car) = 12: static members aren't counted
```

<details>
<summary><b>Real scenarios</b></summary>

- **ID generators:** the [Account class in Section 09](../09-Object-Oriented-Programming/03-Constructors-and-Destructors-in-Inheritance.md) uses `static int generator;` to give each account a unique number.
- **Instance counters / leak checks:** count live objects in debug builds.
- **Shared configuration or constants:** `static constexpr int kMaxSensors = 8;`
- **Factory functions:** `static Car CreateDefault();` creates objects without needing one first.
- **Singletons:** `static Logger& Instance() { static Logger inst; return inst; }`.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Declared in the class, never defined → linker error | Define it in one `.cpp`, or use C++17 `inline static` |
| Defining it in the header (pre-C++17) → multiple definition | Define in one `.cpp` (or `inline static`) |
| Using non-static members in a static function | Pass an object as a parameter, or make the function non-static |
| Calling static functions through objects | `ClassName::Function()` |
| Static data shared between threads | Protect it (mutex / `std::atomic`) |

## Summary

- Static data member: one copy per class, in the data section, not in objects.
- Pre-C++17: declare in the class, define in a `.cpp`. C++17: `inline static`.
- Static member function: no `this`, only static members, call via `Class::`.

---

## Check yourself

<details>
<summary>1. A class has <code>int a;</code> and <code>static int b;</code>. What's its <code>sizeof</code>?</summary>

4 (just `a`); `b` isn't stored in objects.

</details>

<details>
<summary>2. Why can't a static member function call a non-static member function?</summary>

A non-static member function needs `this` (an object), and a static function has no object.

</details>

<details>
<summary>3. Can a non-static member function use static members?</summary>

Yes, freely.

</details>

## Interview questions

<details>
<summary>What is a static data member? How is it initialized?</summary>

A data member shared by all objects of the class, with static storage duration (one instance for the program). Traditionally it's declared in the class and defined (optionally initialized) exactly once at namespace scope in a `.cpp`; without an initializer it's zero-initialized. Since C++17 it can be `inline` and initialized in the class. `static const` integral members can be initialized in the class.

</details>

<details>
<summary>What are the restrictions on static member functions?</summary>

No `this` pointer, so they can only directly access static members; they can't be `virtual`, `const` or `volatile`. They can access private members of objects passed to them.

</details>

<details>
<summary>What's the static initialization order fiasco?</summary>

Static objects in different translation units are initialized in an unspecified order, so one static object's constructor may use another that hasn't been constructed yet. Fix: function-local statics (constructed on first use), `constexpr`/`constinit`, or avoiding cross-file static dependencies.

</details>

---

## Related
- [this Pointer & const Member Functions](03-this-Pointer-and-const-Member-Functions.md)
- [Constructors, Destructors & Initialization](02-Constructors-Destructors-and-Initialization.md)
- [OOP Principles, Classes & Structs](01-OOP-Principles-Classes-and-Structs.md)
