---
tags: [cpp, cpp/oop]
aliases: [Constructor order, Destructor order, Inheriting constructors, using Base::Base, Calling base constructor]
course: "09 - Object Oriented Programming"
videos: "2. Inheritance & Access Modifiers · 4. Project II · 5. Project III (C++11 Inheriting Constructors)"
---

# Constructors & Destructors in Inheritance

> [!TIP]
> **TL;DR**: Constructors run **base → child**, destructors run **child → base**. The child passes arguments to the base constructor in its **member initializer list**; otherwise the base's *default* constructor is used (compile error if it doesn't exist). Constructors, the destructor and copy assignment aren't inherited the normal way, but since C++11 `using Base::Base;` lets a child **inherit the base constructors**.

**Contents**
1. Construction and destruction order
2. Calling the base constructor
3. What the child does not inherit
4. Inheriting constructors (C++11)

The examples use the course's bank project:

```cpp
class Account {
    std::string name;
    int accNo;
    static int generator;          // auto-generates account numbers
protected:
    float balance;
public:
    Account(const std::string& n, float b)
        : name(n), accNo(++generator), balance(b) {
        std::cout << "Account()\n";
    }
    ~Account() { std::cout << "~Account()\n"; }
};
int Account::generator = 1000;
```

---

## Part 1: Construction and destruction order

### ① The rule
- **Construction:** base first, then the child's members, then the child's constructor body.
- **Destruction:** the exact reverse: child first, base last.

### ② Example

```cpp
class Savings : public Account {
    float rate;
public:
    Savings(const std::string& n, float b, float r) : Account(n, b), rate(r) {
        std::cout << "Savings()\n";
    }
    ~Savings() { std::cout << "~Savings()\n"; }
};

int main() {
    Savings s("Bob", 100, 0.05f);
}
```

Output:

```
Account()
Savings()
~Savings()
~Account()
```

### ③ In memory: built from the bottom up

```
 Step 1: Account() runs         Step 2: rate initialized      Step 3: Savings() body runs
┌──────────────────────┐       ┌──────────────────────┐       ┌──────────────────────┐
│ name    = "Bob"      │       │ name    = "Bob"      │       │ name    = "Bob"      │
│ accNo   = 1001       │       │ accNo   = 1001       │       │ accNo   = 1001       │
│ balance = 100        │       │ balance = 100        │       │ balance = 100        │
├──────────────────────┤       ├──────────────────────┤       ├──────────────────────┤
│ rate    = ???        │       │ rate    = 0.05       │       │ rate    = 0.05       │
└──────────────────────┘       └──────────────────────┘       └──────────────────────┘
  base part ready                child members ready            fully constructed
```

### ④ Why this order
- The child's constructor may **use** base members (`balance`), so the base part must be ready first.
- The child's destructor may still use base members, so the base part must be destroyed **last**.

Like a building: foundation first, demolished last.

---

## Part 2: Calling the base constructor

### ① The problem
Suppose `Savings` initializes only its own member:

```cpp
Savings(const std::string& n, float b, float r) : rate(r) { }
```

Error:

```
error: no matching function for call to 'Account::Account()'
(MSVC: 'Account': no appropriate default constructor available)
```

If the child doesn't call a base constructor, the compiler calls the base's **default constructor**. `Account` only has `Account(string, float)`, so it fails.

### ② The fix: call it in the member initializer list

```cpp
Savings(const std::string& n, float b, float r)
    : Account(n, b),      // ① base part first
      rate(r)             // ② then own members
{ }
```

> [!NOTE]
> The base is always constructed first, **whatever order you write the list in**. Write the base first anyway so the code matches what happens (GCC/Clang warn with `-Wreorder` otherwise).

You **can't** call the base constructor from the body; by the time the body runs, the base part already exists:

```cpp
Savings(...) { Account(n, b); }   // ❌ creates a temporary Account and throws it away
```

---

## Part 3: What the child does not inherit

The course lists three special member functions that the child doesn't get from the base the normal way:

| Member function | What happens in the child |
|---|---|
| **Constructors** | Not inherited (unless `using Base::Base;`, Part 4). The child must have its own. |
| **Destructor** | Not inherited. The child always has its own (written or generated), and it **calls the base destructor automatically** at the end. |
| **Copy assignment** `operator=` | Technically inherited, but always **hidden** by the child's own (generated) `operator=`, which assigns the base part and then the child's members. |

> [!NOTE]
> The course says the assignment operator "is not inherited". Strictly it is inherited but immediately hidden, so in practice the effect is the same.

---

## Part 4: Inheriting constructors (C++11)

### ① The problem
In the course, `Checking` first had **no members of its own**, yet it still needed a constructor just to forward the arguments:

```cpp
class Checking : public Account {
public:
    Checking(const std::string& n, float b) : Account(n, b) { }   // only forwards
};
```

Boilerplate, repeated for every constructor of the base.

### ② The fix: `using Base::Base;`

```cpp
class Checking : public Account {
public:
    using Account::Account;      // inherit ALL of Account's constructors
};

Checking c("Alice", 500);        // ✅ works as if Checking(string, float) existed
```

The compiler **generates** a `Checking(const std::string&, float)` that calls `Account(n, b)`. In the debugger's disassembly you can see exactly that: a `Checking` constructor whose only job is calling the `Account` constructor.

### ③ The limits

- It works best when the child **adds no members**, or only members that have **default member initializers**:

```cpp
class Savings : public Account {
    float rate = 0.05f;          // default member initializer
public:
    using Account::Account;      // OK: rate gets 0.05f
};
```

  The course says inheriting constructors can't be used for `Savings`. That's true for its version, because `rate` must come from a constructor argument. With a fixed default as above, it works.
- The default, copy and move constructors are **not** inherited this way; the child gets its own as usual.
- You can still add extra constructors next to the inherited ones.

---

<details>
<summary><b>Extra: full order with members, and with several levels</b></summary>

For `class C : public B` where `B : public A`, and every class has members:

```
Construction:                    Destruction:
1. A's members, A's body         1. C's body, C's members
2. B's members, B's body         2. B's body, B's members
3. C's members, C's body         3. A's body, A's members
```

Members are constructed in the order they're **declared** in the class, never in initializer-list order. Destruction is always the exact reverse of construction.

</details>

<details>
<summary><b>Extra: why a constructor can't be virtual</b></summary>

A virtual call needs the object's [vptr](05-Virtual-Mechanism-vtable-and-vptr.md), and the vptr is **set by the constructor**. Before construction there's no vptr to look at, and the type to create is already known at the call site anyway (`new Savings(...)` names the type). To create objects whose type is chosen at runtime, use a **factory function** or a virtual `Clone()` member function.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Base has no default constructor, child doesn't call one | Call it in the initializer list: `: Account(n, b)` |
| Calling the base constructor inside the body | Only the initializer list can do it |
| Expecting inherited constructors to set the child's own members | Give those members default initializers, or write the constructor |
| Deleting a child through a base pointer without a virtual destructor | See [Virtual Destructor](06-Virtual-Destructor.md) |

## Summary

- Construction **base → members → body**. Destruction is the exact reverse.
- Pass arguments to the base in the **member initializer list**; otherwise the default constructor is used.
- Constructors and the destructor aren't inherited; copy assignment is hidden.
- `using Base::Base;` (C++11) generates forwarding constructors for you.

---

## Check yourself

<details>
<summary>1. What's printed by <code>{ Savings s("Bob", 100, 0.05f); }</code>?</summary>

```
Account()
Savings()
~Savings()
~Account()
```

</details>

<details>
<summary>2. <code>Checking</code> has <code>using Account::Account;</code> and a member <code>float minBalance;</code> with no initializer. What value does <code>minBalance</code> get from <code>Checking c("A", 100);</code>?</summary>

None: it's left uninitialized (garbage), because the inherited constructor only initializes the `Account` part. Give it a default (`float minBalance = 50;`) or write the constructor.

</details>

<details>
<summary>3. Why must the base be constructed before the child's members?</summary>

The child's members and constructor body may use base members. They must already be valid when the child's part is built.

</details>

## Interview questions

<details>
<summary>In what order are constructors and destructors called in an inheritance hierarchy?</summary>

Constructors: base classes first (in declaration order of the bases), then the derived class's members in declaration order, then the derived constructor body. Destructors run in exactly the reverse order. With virtual inheritance, virtual bases are constructed before everything else ([note 11](11-Multiple-and-Diamond-Inheritance.md)).

</details>

<details>
<summary>How do you pass arguments to a base class constructor?</summary>

In the derived constructor's member initializer list: `Derived(int x) : Base(x), member(...) {}`. If you don't, the base's default constructor is called, and compilation fails if there isn't one.

</details>

<details>
<summary>What are inheriting constructors?</summary>

A C++11 feature: `using Base::Base;` in the derived class makes the compiler generate derived constructors with the same parameters as the base's constructors, each forwarding to the matching base constructor. Default, copy and move constructors aren't inherited this way. The derived class's own members are initialized only by their default member initializers.

</details>

<details>
<summary>Can a constructor be virtual? Can it call virtual functions?</summary>

No, a constructor can't be virtual: virtual dispatch needs the vptr, which the constructor itself sets up, and the exact type is always known when creating an object. A constructor *can* call virtual functions, but they resolve to the **current** class's version (the one whose constructor is running), not the derived override, because the derived part doesn't exist yet. Calling a pure virtual one this way crashes ([note 10](10-Abstract-Classes-and-Interfaces.md)).

</details>

---

## Related
- [Inheritance & Composition](01-Inheritance-and-Composition.md)
- [Virtual Destructor](06-Virtual-Destructor.md)
- [The Virtual Mechanism: vtable & vptr](05-Virtual-Mechanism-vtable-and-vptr.md)
