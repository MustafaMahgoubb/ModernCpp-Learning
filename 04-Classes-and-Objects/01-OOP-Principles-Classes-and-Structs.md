---
tags: [cpp, cpp/classes]
aliases: [OOP principles, Abstraction, Encapsulation, Class, Object, Instantiation, struct vs class, Header guard]
course: "04 - Classes & Objects"
videos: "1. Object Oriented Programming Basics · 2. Class · 4. Structures"
---

# OOP Principles, Classes & Structs

> [!TIP]
> **TL;DR**: OOP builds programs from **objects**, each an **instance** of a **class** (a blueprint). Four principles: **abstraction** (keep only what matters), **encapsulation** (hide how it works behind public functions), **inheritance** (is-a reuse of classes) and **polymorphism** (one behavior, many implementations). A class bundles data members and member functions; members are `private` by default. A `struct` is the same thing with `public` default access, conventionally used for plain data records.

**Contents**
1. The four OOP principles
2. Classes and objects
3. Writing a class: header + source
4. What an object looks like in memory
5. `struct` vs `class`

---

## Part 1: The four OOP principles

```
   Abstraction ──► Encapsulation ──► Inheritance ──► Polymorphism
   what matters    hide the how      reuse classes    same call,
                                     (is-a)           different behavior
```

| Principle | Meaning | Example | C++ tools |
|---|---|---|---|
| **Abstraction** | Model only the characteristics relevant to the problem | A banking `Person` needs a name and ID, not height or weight | `class`, `struct`, interfaces, `enum`, `union` |
| **Encapsulation** | Hide the internal implementation; expose behavior | Callers use `car.Accelerate()` without touching `fuel` directly | `private` / `public` / `protected` |
| **Inheritance** | A class reuses and extends another (is-a) | `Dog` is an `Animal` | `class Dog : public Animal` |
| **Polymorphism** | One behavior, implemented differently by each type | A car, a bicycle and a person all `Move()` differently | overloading, templates (compile time); virtual functions (runtime) |

Plus **composition** (has-a): reuse objects by containing them (a `Car` has an `Engine`).

Benefits: code that mirrors the problem domain, is reusable and extensible, and lets implementations change without breaking callers. Inheritance and polymorphism are covered in depth in [Section 09](../09-Object-Oriented-Programming/README.md).

---

## Part 2: Classes and objects

- A **class** is a blueprint: it describes what data an object holds and what it can do.
- An **object** is created from it by **instantiation**. One class, many objects, each with its own data, operating independently.

```cpp
class Car {
private:                 // default for class: you may omit this line
    float fuel;
    float speed;
    int   passengers;
public:
    void FillFuel(float amount);
    void Accelerate();
    void Brake();
    void AddPassengers(int count);
    void Dashboard();
};                       // ← the semicolon is required

Car car1, car2;          // two independent objects
```

Members can be **data members** (attributes), **member functions** (behaviors), and even nested types.

---

## Part 3: Writing a class: header + source

```cpp
// Car.h
#pragma once                   // header guard: include only once per translation unit
class Car {
    float fuel;
    float speed;
    int   passengers;
public:
    void FillFuel(float amount);
    void Accelerate();
    void Dashboard();
    int  GetPassengers() { return passengers; }   // defined in the class → implicitly inline
};
```

```cpp
// Car.cpp
#include "Car.h"
#include <iostream>

void Car::FillFuel(float amount) {     // Car:: says "this belongs to Car"
    fuel = amount;
}
void Car::Accelerate() {
    ++speed;
    fuel -= 0.5f;
}
void Car::Dashboard() {
    std::cout << "Fuel: " << fuel << " Speed: " << speed
              << " Passengers: " << passengers << "\n";
}
```

```cpp
// main.cpp
#include "Car.h"
int main() {
    Car car;
    car.FillFuel(6);
    car.Accelerate();
    car.Accelerate();
    car.Dashboard();     // Speed and Passengers print GARBAGE (e.g. -1.07374e+08)
}
```

The last line shows why constructors exist: `speed` and `passengers` were never initialized, so they hold whatever bytes were in memory. Fixed in [Constructors & Destructors](02-Constructors-Destructors-and-Initialization.md).

> [!TIP]
> Visual Studio can generate definitions (Ctrl+. on a declaration → "Create definition"). VS Code / CLion have similar quick fixes.

---

## Part 4: What an object looks like in memory

Only **data members** are stored in each object. Member functions exist **once** in the code section, shared by all objects:

```
 car1 (12 bytes)            car2 (12 bytes)            code (.text), shared
┌──────────────────┐       ┌──────────────────┐       ┌───────────────────────┐
│ fuel       (4)   │       │ fuel       (4)   │       │ Car::FillFuel(float)  │
│ speed      (4)   │       │ speed      (4)   │       │ Car::Accelerate()     │
│ passengers (4)   │       │ passengers (4)   │       │ Car::Dashboard()      │
└──────────────────┘       └──────────────────┘       └───────────────────────┘
```

`sizeof(Car)` is 12: functions add no size. How does the shared `Accelerate()` know *which* car's `speed` to change? Through the hidden [`this` pointer](03-this-Pointer-and-const-Member-Functions.md).

---

## Part 5: `struct` vs `class`

In C++ they're **the same thing** with one difference:

| | `struct` | `class` |
|---|---|---|
| Default member access | `public` | `private` |
| Default inheritance | `public` | `private` |
| Everything else (constructors, functions, inheritance, templates...) | identical | identical |

**Convention:** `struct` for simple data records whose members are meant to be accessed directly; `class` for types with invariants and hidden state. Structs are also common for function objects (Section 14).

### The course's example: making parameters meaningful

```cpp
void DrawLine(int x1, int y1, int x2, int y2);    // which number is what?

struct Point {
    int x;
    int y;
};

void DrawLine(Point start, Point end) {
    std::cout << start.x << "," << start.y << " → " << end.x << "," << end.y << "\n";
}

DrawLine({0, 0}, {10, 5});     // members accessed directly: public by default
```

Grouping `x` and `y` into one `Point` makes the function self-explanatory and impossible to call with coordinates mixed up.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Missing `;` after the class's `}` | Add it (the error message often points somewhere confusing) |
| Data members left uninitialized | Constructors / default member initializers |
| Defining member functions without `Car::` | `void Car::Accelerate()` |
| Public data in a class with rules (e.g. fuel can't be negative) | Keep data private, expose functions |
| Header without a guard | `#pragma once` |

## Summary

- Abstraction, encapsulation, inheritance, polymorphism (+ composition).
- A class is a blueprint; objects are instances with their own data.
- Members are private by default in a class, public in a struct; otherwise identical.
- Objects store only data members; functions are shared code.

---

## Check yourself

<details>
<summary>1. A class has 3 <code>int</code> members and 20 member functions. What's its <code>sizeof</code> (no virtual functions)?</summary>

12 bytes (plus possible padding): non-virtual member functions take no space in objects.

</details>

<details>
<summary>2. What's the difference between abstraction and encapsulation?</summary>

Abstraction decides **what** to model (the relevant data and behavior). Encapsulation hides **how** it's implemented behind an interface, so the internals can change without affecting users.

</details>

<details>
<summary>3. Can a struct have private members, constructors and virtual functions?</summary>

Yes. A struct is a class with public default access.

</details>

## Interview questions

<details>
<summary>What are the four pillars of OOP?</summary>

Abstraction (model only relevant characteristics), encapsulation (hide implementation behind an interface, enforce invariants), inheritance (derive classes, reuse and extend: is-a), and polymorphism (one interface, many implementations: overloading/templates at compile time, virtual functions at runtime).

</details>

<details>
<summary>What is the difference between a class and a struct in C++?</summary>

Only the defaults: struct members and base classes are public by default, class members and base classes are private by default. By convention, structs are used for passive data aggregates.

</details>

<details>
<summary>Where are member functions stored? Does each object have a copy?</summary>

No. Member functions are compiled once into the code section and shared by all objects. Each call passes the object's address as the hidden `this` parameter. Objects only contain data members (plus a vptr if the class has virtual functions).

</details>

<details>
<summary>Why is encapsulation useful?</summary>

The class can enforce invariants (e.g. fuel can't go negative) because only its own functions modify the data, and the implementation can change (storage, algorithms) without breaking client code, since clients depend only on the public interface.

</details>

---

## Related
- [Constructors, Destructors & Initialization](02-Constructors-Destructors-and-Initialization.md)
- [this Pointer & const Member Functions](03-this-Pointer-and-const-Member-Functions.md)
- [Section 09: Object Oriented Programming](../09-Object-Oriented-Programming/README.md)
