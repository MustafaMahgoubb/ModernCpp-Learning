---
tags: [cpp, cpp/oop]
aliases: [Inheritance, Composition, is-a, has-a, Function hiding]
course: "09 - Object Oriented Programming"
videos: "1. Inheritance & Composition · 5. Project III (calling the base version)"
---

# Inheritance & Composition

> [!TIP]
> **TL;DR**: Objects collaborate through two relationships. **Composition** = an object *contains* another object (**has-a**). **Inheritance** = a class *is a kind of* another class (**is-a**) and reuses its members. A child can **redefine** a base function, and can still call the base version with `Base::function()`.

| | Composition | Inheritance |
|---|---|---|
| Relationship | **has-a** / part-of | **is-a** / kind-of |
| Between | objects | classes |
| Syntax | a member: `Engine engine;` | `class Dog : public Animal` |
| Reuse by | calling the inner object's functions | inheriting the base's members |
| Example | Car **has an** Engine | Dog **is an** Animal |

**Contents**
1. Why classes need relationships
2. Composition (has-a)
3. Inheritance (is-a)
4. Redefining a base function (hiding)
5. Calling the base version from the child
6. Choosing between them

---

## Part 1: Why classes need relationships

A system is made of objects, and real objects **collaborate**. A car can't move on its own: it uses an engine. To model that in software, classes must be related. C++ gives two ways:

```
 Composition (has-a)                 Inheritance (is-a)

 ┌───────────────────┐                  ┌──────────┐
 │ Car               │                  │  Animal  │
 │  ┌─────────────┐  │                  └──────────┘
 │  │   Engine    │  │                  ▲    ▲     ▲
 │  └─────────────┘  │                 /     │      \
 └───────────────────┘          ┌───────┐ ┌──────┐ ┌──────┐
  object inside an object       │ Sheep │ │ Dog  │ │ Cow  │
                                └───────┘ └──────┘ └──────┘
                                 classes derived from a class
```

---

## Part 2: Composition (has-a)

### ① What it is
An **outer** object contains an **inner** object as a member, and uses the inner object's behavior to do its own job.

### ② Example

```cpp
class Engine {
public:
    void Start()      { std::cout << "Engine started\n"; }
    void IncreasePower() { std::cout << "More fuel\n"; }
};

class Car {
    Engine engine;                  // ← composition: Car HAS an Engine
public:
    void Accelerate() {
        engine.IncreasePower();     // reuse Engine's behavior
        std::cout << "Car accelerating\n";
    }
};
```

`Car` doesn't re-implement power generation. It **delegates** to the engine.

### ③ In memory
The inner object is stored **inside** the outer object. No pointer, no extra allocation:

```
 Car object
┌─────────────────────────┐
│ engine  (Engine object) │  ← created when Car is created,
│   ...Engine's members   │    destroyed when Car is destroyed
├─────────────────────────┤
│ ...Car's other members  │
└─────────────────────────┘
```

### ④ Rules
- The inner object's lifetime is tied to the outer object.
- The outer class can use only the inner object's **public** interface.
- The inner object is constructed **before** the outer constructor body runs (in the member initializer list).

---

## Part 3: Inheritance (is-a)

### ① What it is
A **child** (derived) class gets the members of a **parent** (base) class automatically, and can add or change behavior.

### ② Syntax

```cpp
class Child : access-modifier Base { ... };
//          ↑ colon      ↑ optional: public / protected / private
```

The access modifier is covered in [Access Modifiers in Inheritance](02-Access-Modifiers-and-Inheritance.md). Use `public` for now.

### ③ Example

```cpp
class Animal {
public:
    void Eat()   { std::cout << "Animal eating\n"; }
    void Run()   { std::cout << "Animal running\n"; }
    void Speak() { std::cout << "Animal speaking\n"; }
};

class Dog : public Animal { };      // Dog IS an Animal

int main() {
    Dog d;
    d.Eat();     // Animal eating   ← inherited, not written again
    d.Run();     // Animal running
    d.Speak();   // Animal speaking
}
```

### ④ In memory
A derived object **contains a complete base part**, followed by its own members:

```
 Dog object
┌──────────────────────────┐
│ Animal part              │  ← base members (inherited)
├──────────────────────────┤
│ Dog's own members        │
└──────────────────────────┘
```

> [!NOTE]
> Composition and inheritance look **almost the same in memory**: one object embedded in another. The difference is the **type relationship**: a `Dog` can be used wherever an `Animal` is expected (an `Animal*` can point to a `Dog`). A `Car` can never be used as an `Engine`. That type relationship is what makes [polymorphism](04-Virtual-Functions-and-Polymorphism.md) possible.

---

## Part 4: Redefining a base function (hiding)

### ① What it is
A child can write a function with the **same name** as a base function. The child's version **hides** the base one when called on a child object.

### ② Example

```cpp
class Dog : public Animal {
public:
    void Eat()   { std::cout << "Dog eating meat\n"; }   // hides Animal::Eat
    void Speak() { std::cout << "Dog barking\n"; }       // hides Animal::Speak
};

Dog d;
d.Eat();     // Dog eating meat
d.Speak();   // Dog barking
d.Run();     // Animal running  ← not redefined, still inherited
```

### ③ How the compiler picks the function
These functions are **not virtual**, so the compiler decides at **compile time** from the **declared type**:

```cpp
Dog d;
Animal* p = &d;
d.Eat();     // Dog eating meat    (type is Dog)
p->Eat();    // Animal eating      (type of p is Animal* → Animal::Eat)
```

That last line is the problem that [virtual functions](04-Virtual-Functions-and-Polymorphism.md) solve.

### ④ Pitfall: hiding hides **all** overloads with that name

```cpp
class Base {
public:
    void f(int)    { std::cout << "Base::f(int)\n"; }
    void f(double) { std::cout << "Base::f(double)\n"; }
};
class Derived : public Base {
public:
    void f(int)    { std::cout << "Derived::f(int)\n"; }
};

Derived d;
d.f(2.5);    // Derived::f(int)  ← 2.5 converted to 2! Base::f(double) is hidden
```

Once `Derived` declares any `f`, the compiler stops searching in `Base`. Bring the base overloads back with `using`:

```cpp
class Derived : public Base {
public:
    using Base::f;                 // make Base::f(int) and Base::f(double) visible
    void f(int) { ... }            // this one still replaces Base::f(int)
};
d.f(2.5);    // Base::f(double) ✅
```

---

## Part 5: Calling the base version from the child

Often the child wants to **add** to the base behavior, not replace it. In the course project, a `Checking` account must keep a minimum balance of 50, but the actual withdrawal logic already exists in `Account::Withdraw`:

```cpp
void Checking::Withdraw(float amount) {
    if (balance - amount > 50)
        Account::Withdraw(amount);       // ✅ call the BASE version
    else
        std::cout << "Invalid amount\n";
}
```

> [!WARNING]
> Without `Account::`, the call `Withdraw(amount)` means `this->Withdraw(amount)`, which is `Checking::Withdraw` itself → **infinite recursion → stack overflow**.

```
 Checking::Withdraw(amount)
     │  check minimum balance (the extra rule)
     ▼
 Account::Withdraw(amount)        ← reused, not copy-pasted
     │  check sufficient balance, subtract
     ▼
   done
```

---

## Part 6: Choosing between them

**The test:** is "*B is an A*" true **always**, in every situation?

| Situation | Relationship | Use |
|---|---|---|
| A `Savings` account is an `Account` | always true | inheritance |
| A `Car` has an `Engine` | part-of | composition |
| A `Stack` "is a" `vector`? | ❌ a stack must not allow insert-in-the-middle | composition: a stack **has** a vector |
| A `Square` "is a" `Rectangle`? | ❌ setting width alone breaks a square | usually neither: separate classes |

> [!TIP]
> Common guideline: **prefer composition**. Use inheritance when you need the is-a relationship, mainly to use objects **polymorphically** through a base pointer/reference. Inheriting only to reuse code couples the child tightly to the base's internals.

<details>
<summary><b>Real scenarios (embedded / automotive)</b></summary>

- **Composition:** a `TemperatureMonitor` *has an* `I2cBus` and *has a* `Filter`. It delegates the transfer to the bus and the smoothing to the filter.
- **Inheritance:** `CanBus`, `Display`, `Camera` *are* `Device`s, so a boot manager can initialize all of them through `Device*` (see [Abstract Classes & Interfaces](10-Abstract-Classes-and-Interfaces.md)).
- **Both together:** a `SmartValve` *is a* `Device` (inheritance) and *has a* `PositionSensor` and a `Motor` (composition).

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Inheriting just to reuse code when "is-a" isn't true | Use composition |
| Redefining a non-virtual function and expecting it to work through a base pointer | Make it `virtual` ([note 04](04-Virtual-Functions-and-Polymorphism.md)) |
| Redefining one overload hides all overloads with that name | `using Base::name;` |
| Calling `Withdraw()` inside `Checking::Withdraw` meaning the base version | Write `Account::Withdraw()` |

## Summary

- **Composition** = has-a, object inside object, reuse by delegation.
- **Inheritance** = is-a, `class Child : public Base`, child contains a base part.
- Same-name function in the child **hides** the base one (decided at compile time unless `virtual`).
- `Base::func()` calls the base version from the child.

---

## Check yourself

<details>
<summary>1. What does <code>p->Eat()</code> print if <code>Animal* p = &dog;</code> and <code>Eat</code> is not virtual? Why?</summary>

`Animal eating`. Non-virtual calls are resolved at compile time from the **pointer's type** (`Animal*`), not the object's type.

</details>

<details>
<summary>2. What happens if <code>Checking::Withdraw</code> calls <code>Withdraw(amount)</code> without <code>Account::</code>?</summary>

It calls itself forever (infinite recursion) until the stack overflows and the program crashes.

</details>

<details>
<summary>3. A <code>Logger</code> needs a file to write to. Inherit from <code>File</code> or contain a <code>File</code>?</summary>

Contain it (composition). A logger **uses** a file; it isn't a kind of file. Inheriting would expose all `File` functions (seek, truncate...) as part of the logger's interface.

</details>

## Interview questions

<details>
<summary>What is the difference between composition and inheritance? When do you prefer each?</summary>

Composition is a has-a relationship between objects: the outer object contains the inner one and delegates to it. Inheritance is an is-a relationship between classes: the derived class reuses the base's members and can be used wherever the base is expected. Prefer composition by default because it couples less (only the public interface of the inner object is used) and can be changed more easily. Use inheritance when the is-a relationship is always true, especially to use objects polymorphically through a base pointer or reference.

</details>

<details>
<summary>What is function hiding? How is it different from overriding?</summary>

Hiding: a derived class declares a function with the same **name** as a base function. All base functions with that name become invisible through the derived type, and the call is resolved at compile time. Overriding: the base function is `virtual` and the derived class provides one with the **same signature**; the call is resolved at runtime from the real object type. Hiding with a non-virtual function gives different results through `Base*` and `Derived*`, which is usually a bug.

</details>

<details>
<summary>Why might <code>d.f(2.5)</code> call <code>f(int)</code> even though the base class has <code>f(double)</code>?</summary>

Name lookup stops at the first scope that has the name. If `Derived` declares any `f`, the base's `f` overloads are hidden, so only `Derived::f(int)` is a candidate and 2.5 is converted to 2. Fix with `using Base::f;` inside `Derived`.

</details>

<details>
<summary>Is a Square a Rectangle? (Liskov Substitution Principle)</summary>

Mathematically yes, but in code usually no. If `Rectangle` has `SetWidth()` and `SetHeight()`, a `Square` can't honor them independently, so code written for `Rectangle` breaks when given a `Square`. The Liskov Substitution Principle says a derived object must be usable anywhere the base is expected without breaking correctness. If it can't, don't use inheritance.

</details>

---

## Related
- [Access Modifiers in Inheritance](02-Access-Modifiers-and-Inheritance.md)
- [Constructors & Destructors in Inheritance](03-Constructors-and-Destructors-in-Inheritance.md)
- [Virtual Functions & Polymorphism](04-Virtual-Functions-and-Polymorphism.md)
