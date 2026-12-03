---
tags: [cpp, cpp/oop]
aliases: [Polymorphism, Virtual functions, Dynamic binding, Static binding, Runtime polymorphism]
course: "09 - Object Oriented Programming"
videos: "6. Project IV (Virtual Keyword) · 7. Project V (Virtual Mechanism, compile-time vs runtime)"
---

# Virtual Functions & Polymorphism

> [!TIP]
> **TL;DR**: Code that works with a **base pointer/reference** (`Account*`) can handle every child class. But by default the compiler picks the function from the **pointer's type** (static binding). Marking a function `virtual` makes the call go to the **real object's** function at runtime (dynamic binding). That's **runtime polymorphism**: one call, the right behavior for each type. It only works through pointers and references.

**Contents**
1. The problem: code tied to one concrete class
2. Fix 1: depend on the base class
3. New problem: the base version is called
4. Fix 2: the `virtual` keyword
5. Compile-time vs runtime polymorphism
6. Why only pointers and references
7. Rules

---

## Part 1: The problem: code tied to one concrete class

The bank app has a transaction module, represented by a function:

```cpp
#include "Checking.h"

void Transact(Checking* pAccount) {
    std::cout << "Initial balance: " << pAccount->GetBalance() << "\n";
    pAccount->Deposit(100);
    pAccount->AccumulateInterest();
    pAccount->Withdraw(170);
    std::cout << "Interest rate: " << pAccount->GetInterestRate() << "\n";
    std::cout << "Final balance: " << pAccount->GetBalance() << "\n";
}
```

Two problems:
1. It works **only** with `Checking`. A `Savings` account can't be passed.
2. It's **tightly coupled**: it includes `Checking.h`, so any change in `Checking` affects the transaction module.

```
  Transact ──depends on──► Checking        Savings ✗ can't be used
```

---

## Part 2: Fix 1: depend on the base class

A base pointer or reference can point to **any** child object (see [upcasting](08-Upcasting-Downcasting-and-Object-Slicing.md)). So take an `Account*`:

```cpp
#include "Account.h"                 // only the base

void Transact(Account* pAccount) { /* same body */ }

Savings  s("Bob", 100, 0.05f);
Checking c("Alice", 100);
Transact(&s);   // ✅ compiles
Transact(&c);   // ✅ compiles
```

```
                    ┌──────────┐
  Transact ───────► │ Account  │   knows only the base
                    └──────────┘
                     ▲        ▲
              ┌──────────┐ ┌─────────┐
              │ Savings  │ │Checking │   any child can be passed
              └──────────┘ └─────────┘
```

---

## Part 3: New problem: the base version is called

Run it with the `Savings` object:

```
Initial balance: 100
Interest rate: 0          ← should be 0.05
Final balance: 30         ← no interest was added
```

`Savings` re-implements `AccumulateInterest()` and `GetInterestRate()`, but `Account`'s versions ran.

### Why: static binding
For a normal (non-virtual) function, the compiler chooses the function **at compile time** from the **type of the pointer**:

```
 pAccount->AccumulateInterest();
     │
     │  compiler sees: pAccount is Account*
     ▼
 call Account::AccumulateInterest      ← fixed in the machine code
```

The compiler doesn't know, and doesn't care, that at runtime `pAccount` points to a `Savings`. In the debugger's disassembly you see a direct `call Account::AccumulateInterest`.

---

## Part 4: Fix 2: the `virtual` keyword

Mark the functions that children may re-implement as `virtual` in the base:

```cpp
class Account {
public:
    virtual void  AccumulateInterest() { }
    virtual void  Withdraw(float amount);
    virtual float GetInterestRate() const { return 0.0f; }
    void Deposit(float amount);          // same for all accounts → not virtual
    float GetBalance() const;            // not virtual
    virtual ~Account() = default;        // see note 06
};
```

Now the output is correct:

```
Initial balance: 100
Interest rate: 0.05
Final balance: 40          ← 200 + 5% interest = 210, minus 170
```

### What changed: dynamic binding
For a virtual function, the compiler **can't** know the target at compile time, so it generates code that **looks it up at runtime** from the object itself:

```
 pAccount->AccumulateInterest();
     │
     │  runtime: what object does pAccount point to? → a Savings
     ▼
 call Savings::AccumulateInterest
```

In the disassembly there's no direct call anymore, but an indirect call through a register (`call eax` / `call [rax+...]`). How that lookup works is the subject of [the next note](05-Virtual-Mechanism-vtable-and-vptr.md).

### This is polymorphism
**Polymorphism** = "many forms": you send the same message (`AccumulateInterest()`) to an object through its base type, and the **right behavior** happens for its real type.

The big benefit: `Transact` doesn't know any child class. Add a new `FixedDeposit` account next year, and `Transact` works with it **without being changed or recompiled**.

> [!NOTE]
> A function that overrides a virtual function is **virtual automatically**, even without the keyword. Mark overrides with [`override`](07-override-and-final.md) to make this visible and checked.

---

## Part 5: Compile-time vs runtime polymorphism

Polymorphism = several forms of a function. The question is **when** the right one is chosen.

| | Compile-time (static binding) | Runtime (dynamic binding) |
|---|---|---|
| Decided by | compiler, from the declared types | runtime, from the real object |
| Mechanisms | function overloading, operator overloading, templates | virtual functions |
| Cost | none: direct call, can be inlined | indirect call through the vtable, usually not inlined |
| Flexibility | all types known when compiling | new types can be added without recompiling users |

```cpp
// Compile-time: the compiler picks print(int) or print(double)
void print(int);
void print(double);
print(5);

// Runtime: the program picks Savings:: or Checking:: while running
Account* p = GetAccountFromUser();
p->AccumulateInterest();
```

---

## Part 6: Why only pointers and references

```cpp
Savings s("Bob", 100, 0.05f);

Account* p = &s;  p->GetInterestRate();   // 0.05 ✅ polymorphic
Account& r = s;   r.GetInterestRate();    // 0.05 ✅ polymorphic
Account  a = s;   a.GetInterestRate();    // 0    ❌ a is a NEW Account object
```

- A pointer/reference refers to the **original** `Savings` object, so the runtime lookup finds `Savings`'s functions.
- `Account a = s;` **copies** only the `Account` part into a new `Account` object (**object slicing**). `a` really is just an `Account`.

Full memory walkthrough: [Upcasting, Downcasting & Object Slicing](08-Upcasting-Downcasting-and-Object-Slicing.md).

---

## Part 7: Rules

1. `virtual` goes on the **declaration** in the class, not on an out-of-class definition.
2. To override, the child's function must have the **same name, parameters and `const`-ness**. Otherwise it's a new function that hides the base one. Use `override` to have the compiler check.
3. The return type must match (or be a pointer/reference to a derived class: a "covariant" return type).
4. Once virtual, always virtual down the hierarchy.
5. Constructors can't be virtual. Destructors of base classes **should** be ([note 06](06-Virtual-Destructor.md)).
6. Inside a constructor or destructor, virtual calls don't reach the child's version.

<details>
<summary><b>Extra: virtual functions and default arguments (classic trap)</b></summary>

Default arguments are chosen at **compile time** from the static type, even though the function body is chosen at runtime:

```cpp
class Account {
public:
    virtual void Print(int precision = 2) { std::cout << "Account " << precision << "\n"; }
};
class Savings : public Account {
public:
    void Print(int precision = 4) override { std::cout << "Savings " << precision << "\n"; }
};

Account* p = new Savings(...);
p->Print();      // "Savings 2"  ← Savings's body, Account's default argument!
```

Rule: never give an override a different default argument. Better: don't use default arguments on virtual functions.

</details>

<details>
<summary><b>Real scenarios (embedded / automotive)</b></summary>

- **Device drivers:** a boot manager holds `Device*` for CAN, display and camera, and calls `Init()` on each. Each driver implements `Init()` its own way.
- **Communication backends:** a diagnostics module calls `channel->Send(frame)` without knowing whether the channel is CAN, Ethernet (DoIP) or a mock used in tests.
- **Cluster screens:** each screen (`SpeedScreen`, `NavigationScreen`) overrides `Draw()`; the render loop calls `current->Draw()`.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Forgetting `virtual` in the base → base version runs through `Base*` | Mark overridable functions `virtual` |
| Signature slightly different (`int` vs `float`, missing `const`) → no override | Use `override` |
| Calling through an object copy → slicing, no polymorphism | Use pointer or reference |
| Different default arguments in base and override | Don't use defaults on virtual functions |

## Summary

- Depend on the **base** class so code works with every child.
- Non-virtual → **static binding** from the pointer type. Virtual → **dynamic binding** from the real object.
- Polymorphism lets you add new types without changing the code that uses them.
- Compile-time polymorphism: overloading, templates. Runtime: virtual functions.
- Only pointers and references preserve the real object.

---

## Check yourself

<details>
<summary>1. <code>Deposit</code> is not virtual, <code>Withdraw</code> is. <code>Account* p = &checking;</code>. Which versions run for <code>p->Deposit()</code> and <code>p->Withdraw()</code>?</summary>

`Account::Deposit` (static binding from `Account*`) and `Checking::Withdraw` (dynamic binding from the real object).

</details>

<details>
<summary>2. Why is <code>Transact(Account*)</code> better than <code>Transact(Checking*)</code>?</summary>

It works with every account type, including types written later, and it only depends on `Account.h`, so changes to child classes don't affect it.

</details>

<details>
<summary>3. Is function overloading polymorphism?</summary>

Yes, compile-time (static) polymorphism. The compiler picks the overload from the argument types.

</details>

## Interview questions

<details>
<summary>What is polymorphism in C++? What kinds exist?</summary>

The ability to use one interface for different types and get type-specific behavior. Compile-time (static) polymorphism: function/operator overloading and templates, resolved by the compiler. Runtime (dynamic) polymorphism: virtual functions called through base pointers or references, resolved at runtime via the vtable.

</details>

<details>
<summary>What is the difference between static and dynamic binding?</summary>

Static (early) binding: the function to call is fixed at compile time from the declared type; used for non-virtual functions and calls on objects. Dynamic (late) binding: the function is chosen at runtime from the object's real type; used for virtual functions called through a pointer or reference.

</details>

<details>
<summary>If the base function is virtual and the derived one doesn't say <code>virtual</code>, is it still virtual?</summary>

Yes. A function with the same signature as a base virtual function overrides it and is virtual automatically. Writing `override` is recommended so the compiler verifies it.

</details>

<details>
<summary>Why doesn't polymorphism work when you pass an object by value?</summary>

Passing by value creates a new object of the parameter's (base) type by copying only the base part: object slicing. The new object's vptr points to the base vtable, so the base functions are called.

</details>

<details>
<summary>What happens with default arguments in virtual functions?</summary>

The default argument is taken from the static type at compile time, while the body is chosen at runtime. Through a base pointer you get the derived body with the base's default value. Avoid different defaults in overrides.

</details>

<details>
<summary>What is the cost of a virtual function?</summary>

One vptr per object (4/8 bytes), one vtable per class, and an indirect call (load vptr, load function address, call) that the compiler usually can't inline. Usually small; matters in tight loops or very memory-constrained systems.

</details>

---

## Related
- [The Virtual Mechanism: vtable & vptr](05-Virtual-Mechanism-vtable-and-vptr.md)
- [override & final](07-override-and-final.md)
- [Upcasting, Downcasting & Object Slicing](08-Upcasting-Downcasting-and-Object-Slicing.md)
- [Abstract Classes & Interfaces](10-Abstract-Classes-and-Interfaces.md)
