---
tags: [cpp, cpp/oop, cpp/internals]
aliases: [Upcasting, Downcasting, Object slicing, Slicing, static_cast downcast]
course: "09 - Object Oriented Programming"
videos: "10. Project VIII (Object Slicing, upcast & downcast)"
---

# Upcasting, Downcasting & Object Slicing

> [!TIP]
> **TL;DR**: **Upcasting** (child → base) is implicit and always safe; through a pointer/reference it keeps the real object, so polymorphism works. Upcasting **by value** creates a new base object containing only the base part: **object slicing**. **Downcasting** (base → child) needs an explicit cast and is only correct if the object really is that child; `static_cast` doesn't check, so a wrong downcast silently reads the wrong memory. Use [`dynamic_cast`](09-RTTI-typeid-and-dynamic_cast.md) when you're not sure.

```
              ┌──────────┐
              │ Account  │
              └──────────┘
        ▲ UPCAST      │ DOWNCAST
        │ implicit    │ explicit cast
        │ always OK   ▼ OK only if the object really is that type
   ┌──────────┐   ┌──────────┐
   │ Savings  │   │ Checking │
   └──────────┘   └──────────┘
```

**Contents**
1. Setup: what each object holds
2. Upcasting through a pointer or reference
3. Upcasting by value: object slicing, step by step
4. Downcasting
5. A wrong downcast, traced in memory

---

## Part 1: Setup: what each object holds

```cpp
class Account {                      // has virtual functions → has a vptr
    std::string name; int accNo;
protected:
    float balance;
public:
    virtual float GetInterestRate() const { return 0; }
    virtual ~Account() = default;
};
class Savings : public Account {
    float rate;                      // own member
public:
    float GetInterestRate() const override { return rate; }
};
class Checking : public Account {
    float minBalance;                // own member
public:
    float GetMinimumBalance() const { return minBalance; }   // only Checking has it
};
```

Sizes measured with GCC/Clang 64-bit (the course uses 32-bit MSVC: 40 and 44 bytes):

```
 Account (48 bytes)          Savings (56 bytes)          Checking (56 bytes)
  0 ┌─────────────┐           0 ┌─────────────┐ ┐         0 ┌─────────────┐ ┐
    │ vptr        │             │ vptr        │ │           │ vptr        │ │
  8 │ name        │           8 │ name        │ │ Account 8 │ name        │ │ Account
 40 │ accNo       │          40 │ accNo       │ │ part   40 │ accNo       │ │ part
 44 │ balance     │          44 │ balance     │ │        44 │ balance     │ │
 48 └─────────────┘          48 ├─────────────┤ ┘        48 ├─────────────┤ ┘
                                │ rate        │             │ minBalance  │
                             52 │ padding     │          52 │ padding     │
                             56 └─────────────┘          56 └─────────────┘
```

Two facts the rest of the note depends on:
1. Every child object **starts with a complete `Account` part** at offset 0.
2. `rate` and `minBalance` are both at **offset 48**, both `float`. (Part 5 shows why that matters.)

---

## Part 2: Upcasting through a pointer or reference

```cpp
Checking c("Alice", 500, 50);
Account* p = &c;      // upcast: implicit, no cast written
Account& r = c;       // upcast: implicit
```

```
  p = 0x7000 (Account*)
      │
      ▼
 0x7000 ┌───────────────────────┐ ┐
        │ vptr → Checking vt    │ │ what p "sees":
        │ name, accNo, balance  │ │ an Account
        ├───────────────────────┤ ┘
        │ minBalance = 50       │   still there, but not visible through p's type
        └───────────────────────┘
```

- **Nothing is copied**, no constructor runs. `p` holds the **same address** as `&c`.
- Only the **static type** changes. Through `p` you can use only the `Account` interface:

```cpp
p->GetBalance();          // ✅ Account member
p->Withdraw(10);          // ✅ virtual → Checking::Withdraw (real object, real vptr)
p->GetMinimumBalance();   // ❌ compile error: Account has no such member
```

**Why it's implicit and safe:** every `Checking` *is an* `Account` and really contains a valid `Account` part. It can't go wrong.

---

## Part 3: Upcasting by value: object slicing

```cpp
Savings s("Bob", 100, 0.05f);
Account a = s;               // ← copy into a NEW Account object
a.GetInterestRate();         // 0, not 0.05
```

### What happens, step by step

**① The compiler picks `Account`'s copy constructor**, `Account(const Account& other)`. The parameter binds to the **`Account` part** of `s` (no copy yet; `other` sees only `vptr`, `name`, `accNo`, `balance`).

**② It reserves `sizeof(Account)` = 48 bytes for `a`.** The size comes from the declared type at compile time. There's no room for `rate`.

**③ The copy constructor runs:**
- sets `a`'s vptr to **`Account`'s** vtable (constructors always set their own class's vtable; the vptr is **never** copied),
- copies `name`, `accNo`, `balance`,
- `rate` isn't an `Account` member, so it's not copied.

```
 s (Savings, 56 bytes)                       a (Account, 48 bytes)
┌─────────────────────────┐                 ┌─────────────────────────┐
│ vptr → Savings vt       │        ✗        │ vptr → Account vt       │ ← set by constructor
│ name     = "Bob"        │ ──────────────► │ name     = "Bob"        │
│ accNo    = 1001         │ ──────────────► │ accNo    = 1001         │
│ balance  = 100          │ ──────────────► │ balance  = 100          │
├─────────────────────────┤                 └─────────────────────────┘
│ rate     = 0.05         │   ✂ sliced off
└─────────────────────────┘
```

**④ `a.GetInterestRate()`**: `a` is an `Account` object, its type is exactly known, and its vptr points to `Account`'s vtable anyway → `Account::GetInterestRate` → `0`.

> [!NOTE]
> The course explains slicing as "the compiler removes the extra part so the copy doesn't overwrite memory after the base object". The underlying reason: `a` is a fixed-size `Account`, and the `Account` copy constructor only knows `Account`'s members. If the vptr *were* copied, `Savings::GetInterestRate` would read `rate` at offset 48 of `a`, past its end. Setting the vptr from the constructor keeps every object consistent with its real data.

### Where slicing happens without you noticing

```cpp
void Print(Account acc);              // ❌ by value: slices every child
void Print(const Account& acc);       // ✅ by reference: keeps the real object

std::vector<Account> v;
v.push_back(savings);                 // ❌ stores a sliced copy

std::vector<std::unique_ptr<Account>> v2;
v2.push_back(std::make_unique<Savings>(...));   // ✅ stores pointers to real objects

catch (std::exception e)              // ❌ slices derived exceptions
catch (const std::exception& e)       // ✅
```

---

## Part 4: Downcasting

```cpp
void Transact(Account* p) {
    Checking* pc = p;                         // ❌ compile error
    Checking* pc = static_cast<Checking*>(p); // ✅ compiles (the course uses (Checking*)p)
    pc->GetMinimumBalance();
}
```

The compiler refuses the implicit version because **not every `Account` is a `Checking`**; it could be a `Savings`. Writing the cast means "trust me, I know it's a Checking".

**`static_cast` does no runtime check.** With single inheritance it just keeps the address and changes the type. If you're right, it works. If you're wrong...

---

## Part 5: A wrong downcast, traced in memory

In the course (video 11), `Transact` blindly downcasts to `Checking*` and prints the minimum balance. With a `Savings` object passed in, it prints:

```
Minimum balance of checking: 0.05
```

`0.05` is the **interest rate**. Here's why:

```
 pc = static_cast<Checking*>(p)       // p actually points to a Savings
 pc->GetMinimumBalance()              // reads the float at offset 48

 0x7000 ┌──────────────────────┐
        │ vptr → Savings vt    │
        │ name, accNo, balance │
     48 ├──────────────────────┤
        │ rate = 0.05          │ ◄── GetMinimumBalance() reads "minBalance" here
        └──────────────────────┘      → gets the bits of rate → 0.05
```

`GetMinimumBalance()` is a normal function that reads "the float at offset 48". It doesn't know or check what's really there. Here the layouts happened to line up, so you got a plausible wrong number. With other types you get garbage, corrupted data on writes, or a crash. All of it is **undefined behavior**.

**The fix:** check the real type first, with [`typeid` or `dynamic_cast`](09-RTTI-typeid-and-dynamic_cast.md):

```cpp
if (Checking* pc = dynamic_cast<Checking*>(p)) {   // nullptr if not a Checking
    std::cout << pc->GetMinimumBalance();
}
```

<details>
<summary><b>Extra: C-style casts vs C++ casts</b></summary>

The course writes `(Checking*)p`. A C-style cast tries `const_cast`, `static_cast`, then `reinterpret_cast`, silently. For related classes it acts as `static_cast`, but:
- if the classes are **unrelated** or only forward-declared, it becomes `reinterpret_cast` (just reuses the bits), with no error,
- it's hard to search for in code.

Prefer the named casts: `static_cast` (related types, no check), `dynamic_cast` (checked), `reinterpret_cast` (raw bits, rarely needed), `const_cast` (remove `const`).

</details>

<details>
<summary><b>Extra: with multiple inheritance, casts change the address</b></summary>

With two bases, only one can be at offset 0. Converting to the second base **adds an offset**:

```cpp
class Logger { public: virtual void Log(); int level; };
class AuditedSavings : public Savings, public Logger { };

AuditedSavings x;
Savings* a = &x;    // same address as &x
Logger*  b = &x;    // &x + 56: points at the Logger part
```

`static_cast` and `dynamic_cast` apply the offset correctly in both directions. `reinterpret_cast` and wrong C-style casts don't, so every member would be read from the wrong place. See [Multiple & Diamond Inheritance](11-Multiple-and-Diamond-Inheritance.md).

</details>

---

## Summary

| | Upcast (pointer/ref) | Upcast (by value) | Downcast `static_cast` | Downcast `dynamic_cast` |
|---|---|---|---|---|
| Direction | child → base | child → base | base → child | base → child |
| Written | implicit | implicit | explicit | explicit |
| Copies the object? | no | **yes: slicing** | no | no |
| Polymorphism kept? | ✅ | ❌ | — | — |
| Checked? | not needed | not needed | ❌ | ✅ at runtime |
| If wrong | can't be wrong | data lost | undefined behavior | `nullptr` / `std::bad_cast` |

---

## Check yourself

<details>
<summary>1. <code>void Log(Account acc) { acc.GetInterestRate(); }</code> called with a <code>Savings</code>. Which function runs and why?</summary>

`Account::GetInterestRate`. `acc` is a new `Account` built by the copy constructor (slicing); its vptr points to `Account`'s vtable.

</details>

<details>
<summary>2. Why does upcasting not need a cast, but downcasting does?</summary>

Every child object contains a valid base part, so upcasting is always correct. A base pointer might point to any child (or a plain base), so downcasting can be wrong; the explicit cast makes you take responsibility.

</details>

<details>
<summary>3. In the course, a wrong downcast printed <code>0.05</code> as a minimum balance. Where did that number come from?</summary>

From `Savings::rate`. `Checking::minBalance` and `Savings::rate` are at the same offset with the same type, so reading "minBalance" from a `Savings` object read `rate`.

</details>

## Interview questions

<details>
<summary>What is object slicing? How do you avoid it?</summary>

Copying a derived object into a base object by value: only the base part is copied and the base copy constructor sets the base vptr, so derived data and behavior are lost. Avoid it by passing and storing polymorphic objects by reference or pointer (smart pointers in containers), catching exceptions by reference, and optionally deleting the base's copy operations or making the base abstract.

</details>

<details>
<summary>What is the difference between upcasting and downcasting?</summary>

Upcasting converts a derived pointer/reference to a base one: implicit and always safe. Downcasting converts base to derived: requires an explicit cast and is only valid if the object's real type is that derived class (or derived from it). `static_cast` assumes it; `dynamic_cast` checks it.

</details>

<details>
<summary>When is <code>static_cast</code> acceptable for downcasting?</summary>

When the real type is guaranteed by the design (for example, checked earlier, or the CRTP pattern where the base knows the derived type). It costs nothing at runtime, but a wrong cast is undefined behavior.

</details>

<details>
<summary>Why should exceptions be caught by reference?</summary>

Catching by value slices the thrown derived exception into the base type, losing its data and overridden `what()`. It also makes an unnecessary copy.

</details>

---

## Related
- [Virtual Functions & Polymorphism](04-Virtual-Functions-and-Polymorphism.md)
- [The Virtual Mechanism: vtable & vptr](05-Virtual-Mechanism-vtable-and-vptr.md)
- [RTTI: typeid & dynamic_cast](09-RTTI-typeid-and-dynamic_cast.md)
- [Multiple & Diamond Inheritance](11-Multiple-and-Diamond-Inheritance.md)
