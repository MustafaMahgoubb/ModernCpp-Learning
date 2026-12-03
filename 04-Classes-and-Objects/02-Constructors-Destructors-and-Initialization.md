---
tags: [cpp, cpp/classes]
aliases: [Constructor, Destructor, Default constructor, Parameterized constructor, Non-static data member initializers, NSDMI, Default member initializer, Delegating constructors]
course: "04 - Classes & Objects"
videos: "3. Constructor & Destructor · 5. Non-static Data Member Initializers (C++11) · 11. Delegating Constructors (C++11)"
---

# Constructors, Destructors & Member Initialization

> [!TIP]
> **TL;DR**: A **constructor** runs automatically when an object is created and puts it into a valid state; it has the class's name, no return type, and can be overloaded. A **destructor** (`~Car()`) runs automatically when the object is destroyed and releases what the constructor acquired; one per class, no parameters. The compiler generates a default constructor **only if you write no constructor at all**. C++11 adds **default member initializers** (`float speed{0};` in the class) and **delegating constructors** (`Car() : Car(0) {}`) to avoid repeating initialization code.

**Contents**
1. The problem: garbage member values
2. Constructors
3. Destructors
4. When the compiler calls them
5. Default member initializers (C++11)
6. Delegating constructors (C++11)

---

## Part 1: The problem: garbage member values

```cpp
Car car;
car.Dashboard();    // Fuel: -1.07374e+08  Speed: -1.07374e+08  Passengers: -858993460
```

Members of built-in types aren't initialized automatically (MSVC debug builds fill them with `0xCC` bytes, which is where those numbers come from). Every object must start in a **valid state**, and the class itself should guarantee it, not each user.

---

## Part 2: Constructors

### ① What it is
A special member function with the **class's name** and **no return type** (not even `void`), called automatically at creation.

```cpp
class Car {
    float fuel;
    float speed;
    int   passengers;
public:
    Car() {                       // default constructor: no parameters
        fuel = 0;
        speed = 0;
        passengers = 0;
    }
    Car(float amount) {           // parameterized constructor
        fuel = amount;
        speed = 0;
        passengers = 0;
    }
};

Car c1;          // → Car()
Car c2(5);       // → Car(float)
Car c3{5};       // → Car(float)
```

Constructors can be **overloaded** like any function.

### ② Who writes the default constructor

| You wrote... | Compiler generates a default constructor? |
|---|---|
| no constructor at all | ✅ (only if it's needed) |
| any constructor (e.g. `Car(float)`) | ❌: `Car c;` no longer compiles |

```cpp
class Car {
public:
    Car(float amount);
};
Car c;      // ❌ error: no matching function for call to 'Car::Car()'
```

Get it back with `Car() = default;` ([default & delete](06-default-and-delete.md)) or by writing it.

The compiler-generated default constructor doesn't initialize built-in members either (they stay garbage) unless they have default member initializers (Part 5).

---

## Part 3: Destructors

### ① What it is
Name = `~` + class name, no return type, **no parameters**, so it **can't be overloaded**: exactly one per class.

```cpp
class Car {
public:
    Car()  { std::cout << "Car()\n"; }
    ~Car() { std::cout << "~Car()\n"; }
};
```

### ② What it's for
Releasing **resources** the object acquired: heap memory, files, sockets, locks, hardware handles. If the class acquires nothing, you usually don't write one; the compiler generates an empty one.

```cpp
class Logger {
    FILE* file;
public:
    Logger(const char* path) { file = fopen(path, "w"); }   // acquire
    ~Logger() { if (file) fclose(file); }                     // release, always
};
```

This pairing (acquire in the constructor, release in the destructor) is the basis of **RAII**, the most important resource-management idea in C++ (smart pointers in Section 07 are built on it).

---

## Part 4: When the compiler calls them

```cpp
int main() {
    Car car;            // ← constructor call inserted here
    car.Accelerate();
    car.Dashboard();
}                       // ← destructor call inserted here (end of scope)
```

```
Car()
...
~Car()
```

In the debugger's disassembly you can see `call Car::Car` at the declaration and `call Car::~Car` at the closing brace. Nobody calls them by hand: the compiler inserts them.

| Object | Constructor runs | Destructor runs |
|---|---|---|
| Local variable | at its declaration | at the end of its scope (reverse order of creation) |
| `new Car` | in the `new` expression | at `delete` |
| Global / `static` | before `main` / on first use | after `main` returns |
| Member of another object | before the owner's constructor body | after the owner's destructor body |

---

## Part 5: Default member initializers (C++11)

### ① The problem
Every constructor repeats `speed = 0; passengers = 0;`. Add a constructor, forget a line, and that member is garbage.

### ② The fix: initialize in the declaration

```cpp
class Car {
    float fuel{0};             // brace syntax
    float speed = 0;           // or = syntax
    int   passengers{0};
    int   arr[5]{1, 2, 3};     // arrays too
    char* p{};                 // pointer → nullptr
    std::string name{"Car"};   // objects too
public:
    Car() { }                  // nothing to repeat
    Car(float amount) { fuel = amount; }
};
```

The course calls them **non-static data member initializers** (NSDMI); the standard term is **default member initializers**.

### ③ How it works
The compiler copies the initialization into **every constructor** (you can see it in the constructor's disassembly). If no constructor is written, it generates one containing them.

If a constructor initializes the member itself **in its member initializer list**, that value **replaces** the default:

```cpp
class Car {
    float fuel{0};
public:
    Car(float amount) : fuel{amount} { }   // fuel = amount; the {0} is never applied
};
```

(Assigning in the constructor *body*, as in the course, also ends with the constructor's value, but only after first applying the default.)

### ④ Rules
- Can't use `auto`: `auto x = 5;` as a member → *non-static data member declared with placeholder 'auto'*.
- Fine for simple values; complex setup (allocating, opening files, validation) belongs in constructors.

---

## Part 6: Delegating constructors (C++11)

### ① The problem
Several constructors doing the same common initialization (here: counting cars):

```cpp
Car()                          { ++totalCount; fuel = 0;      passengers = 0; }
Car(float amount)              { ++totalCount; fuel = amount; passengers = 0; }
Car(float amount, int pass)    { ++totalCount; fuel = amount; passengers = pass; }
```

Duplicated code → one constructor eventually gets it wrong.

### ② The fix: one constructor does the work, the others delegate

```cpp
Car::Car() : Car(0) {                       // delegate to Car(float)
    std::cout << "Car()\n";
}
Car::Car(float amount) : Car(amount, 0) {   // delegate to Car(float, int)
    std::cout << "Car(float)\n";
}
Car::Car(float amount, int pass) {          // the only one with the real logic
    ++totalCount;
    fuel = amount;
    passengers = pass;
    std::cout << "Car(float, int)\n";
}
```

### ③ The order, traced
`Car c;` prints (measured):

```
Car(float, int)
Car(float)
Car()
```

```
 Car()                 → before its body: delegate ─┐
   Car(float)          → before its body: delegate ─┼─┐
     Car(float, int)   → runs its body FIRST        │ │
   ◄── back: Car(float) body runs ──────────────────┘ │
 ◄── back: Car() body runs ───────────────────────────┘
```

The delegation target runs completely first, then each delegating constructor's body, in reverse.

### ④ Rules
- The delegation must be the **only** item in the member initializer list (`Car() : Car(0), speed(1)` is an error).
- The object counts as fully constructed once the target constructor finishes, so if a delegating body throws, the destructor runs.
- Don't delegate in a cycle (`A()` → `A(int)` → `A()`), which recurses forever.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Writing `Car(float)` and then using `Car c;` | Also write `Car()` or `Car() = default;` |
| Constructors repeating member initialization | Default member initializers / delegation |
| A destructor that doesn't release what the constructor acquired | Release every resource in `~Class()` |
| Calling the constructor like a function in another constructor's body (`Car(0);`) | That creates a temporary; use delegation in the initializer list |

## Summary

- Constructor: class name, no return type, overloadable, runs at creation.
- Destructor: `~Name()`, no parameters, one per class, runs at destruction, releases resources.
- Default constructor is generated only if you declare no constructor.
- C++11: default member initializers (in the class) and delegating constructors (`: Car(...)`).

---

## Check yourself

<details>
<summary>1. A class has only <code>Car(float)</code>. Does <code>std::vector&lt;Car&gt; v(10);</code> compile?</summary>

No. It needs to default-construct 10 cars, and there's no default constructor.

</details>

<details>
<summary>2. <code>int count{5};</code> as a member, and a constructor <code>Car() : count{1} {}</code>. What's <code>count</code>?</summary>

1. The member initializer list wins; the default initializer isn't used for that constructor.

</details>

<details>
<summary>3. Why can't destructors be overloaded?</summary>

They take no parameters, so there's nothing to tell overloads apart, and the compiler calls them automatically with no arguments.

</details>

## Interview questions

<details>
<summary>When does the compiler generate a default constructor?</summary>

When the class declares no constructors at all (and it's needed). Declaring any constructor, including a copy constructor, suppresses it. It's also defined as deleted if a member or base can't be default-constructed (e.g. a reference or `const` member without an initializer).

</details>

<details>
<summary>What is RAII?</summary>

Resource Acquisition Is Initialization: tie a resource's lifetime to an object. Acquire in the constructor, release in the destructor. Because destructors run automatically at scope exit (including during exceptions), resources can't leak. Smart pointers, `std::lock_guard`, `std::fstream` follow it.

</details>

<details>
<summary>What are delegating constructors? What's the execution order?</summary>

A constructor that calls another constructor of the same class in its member initializer list (`A() : A(0) {}`), to share initialization code. The target constructor runs completely (initializers and body) first, then the delegating constructor's body.

</details>

<details>
<summary>Default member initializers vs constructor initialization?</summary>

Default member initializers give a default for every constructor that doesn't initialize that member itself, avoiding duplication and forgotten members. A constructor's member initializer list overrides them. Use defaults for simple values, constructors for values that depend on arguments or need logic.

</details>

---

## Related
- [OOP Principles, Classes & Structs](01-OOP-Principles-Classes-and-Structs.md)
- [Static Members](04-Static-Members.md)
- [default and delete](06-default-and-delete.md)
- [Constructors & Destructors in Inheritance](../09-Object-Oriented-Programming/03-Constructors-and-Destructors-in-Inheritance.md)
