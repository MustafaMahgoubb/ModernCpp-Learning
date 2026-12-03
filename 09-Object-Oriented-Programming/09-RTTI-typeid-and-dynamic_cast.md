---
tags: [cpp, cpp/oop, cpp/internals]
aliases: [RTTI, typeid, dynamic_cast, type_info, bad_cast, Run-time type information]
course: "09 - Object Oriented Programming"
videos: "11. Project IX (typeid operator) · 12. Project X (dynamic_cast operator)"
---

# RTTI: `typeid` & `dynamic_cast`

> [!TIP]
> **TL;DR**: **RTTI** (Run-Time Type Information) lets a program ask an object's real type at runtime. `typeid(*p)` returns a `std::type_info` you can compare (`==`) or print (`.name()`). `dynamic_cast<D*>(p)` downcasts **safely**: it returns `nullptr` (pointers) or throws `std::bad_cast` (references) if the object isn't a `D`. Both need the base to be **polymorphic** (have a virtual function), both cost runtime work, and both are usually a sign a virtual function is missing.

**Contents**
1. The problem: blind downcasts
2. `typeid`
3. Checking the type before casting
4. `dynamic_cast`
5. How RTTI works in memory
6. Cost, and the better design

---

## Part 1: The problem: blind downcasts

`Checking` got a `minBalance` member and a `GetMinimumBalance()` function. `Transact(Account*)` wants to print the minimum balance, but only `Checking` has it, so it downcasts:

```cpp
void Transact(Account* pAccount) {
    Checking* pChecking = static_cast<Checking*>(pAccount);    // blind
    std::cout << "Minimum balance: " << pChecking->GetMinimumBalance() << "\n";
}
Transact(&savings);    // prints 0.05 (Savings's interest rate!) → undefined behavior
```

Why it prints `0.05` is traced in [Upcasting, Downcasting & Object Slicing](08-Upcasting-Downcasting-and-Object-Slicing.md). We need to **check the real type** before casting.

> [!NOTE]
> Notice also the design cost: `Transact` now includes `Checking.h` and knows about a child class again, which is the coupling we removed with [polymorphism](04-Virtual-Functions-and-Polymorphism.md). Part 6 comes back to this.

---

## Part 2: `typeid`

### ① What it is
An operator (header `<typeinfo>`) that returns a `const std::type_info&` describing a type or an expression's type.

```cpp
#include <typeinfo>

int i = 5;  float f = 1.5f;
Savings s("Bob", 100, 0.05f);
Account* p = &s;

typeid(i).name();      // "int"
typeid(f).name();      // "float"
typeid(s).name();      // "class Savings"
typeid(p).name();      // "class Account *"   ← the POINTER's type
typeid(*p).name();     // "class Savings"     ← the OBJECT's real type
```

| Expression | MSVC `.name()` (course) | GCC/Clang `.name()` |
|---|---|---|
| `typeid(int)` | `int` | `i` |
| `typeid(s)` | `class Savings` | `7Savings` |
| `typeid(p)` | `class Account *` | `P7Account` |

> [!NOTE]
> `.name()` is **implementation-defined**. GCC/Clang return the *mangled* name; turn it readable with `c++filt -t 7Savings` or `abi::__cxa_demangle`. Never compare `name()` strings; compare `type_info` objects with `==`.

### ② Static vs dynamic: when is `typeid` evaluated?

| Operand | Evaluated | Result |
|---|---|---|
| a type, a non-polymorphic object, a pointer | **compile time** | the declared type |
| a **dereferenced pointer/reference to a polymorphic type** (`*p`) | **runtime** | the object's real type |

So `typeid(p)` is always `Account*`, but `typeid(*p)` follows the object. If `p` is `nullptr`, `typeid(*p)` throws `std::bad_typeid`.

### ③ Comparing types

```cpp
if (typeid(*p) == typeid(Savings))
    std::cout << "p points to a Savings object\n";
else
    std::cout << "p does not point to a Savings object\n";
```

---

## Part 3: Checking the type before casting

```cpp
void Transact(Account* pAccount) {
    if (typeid(*pAccount) == typeid(Checking)) {
        Checking* pChecking = static_cast<Checking*>(pAccount);     // now safe
        std::cout << "Minimum balance: " << pChecking->GetMinimumBalance() << "\n";
    }
    ...
}
```

With a `Savings` object, that block is skipped. ✅

> [!WARNING]
> `typeid ==` is an **exact** match. If you later add `class StudentChecking : public Checking`, a `StudentChecking` object fails the test even though it *is a* `Checking`. `dynamic_cast` handles that correctly.

---

## Part 4: `dynamic_cast`

### ① With pointers: returns `nullptr` on failure

Check and cast in one step:

```cpp
void Transact(Account* pAccount) {
    if (Checking* pChecking = dynamic_cast<Checking*>(pAccount)) {
        std::cout << "Minimum balance: " << pChecking->GetMinimumBalance() << "\n";
    }
}
```

| Real object | `dynamic_cast<Checking*>(p)` |
|---|---|
| `Checking` | valid pointer |
| `StudentChecking` (derived from Checking) | valid pointer ✅ (typeid `==` would fail) |
| `Savings` | `nullptr` |
| plain `Account` | `nullptr` |

### ② With references: throws `std::bad_cast` on failure

A reference can't be null, so failure is reported with an exception:

```cpp
void Transact(Account& account) {
    Checking& checking = dynamic_cast<Checking&>(account);   // throws if not a Checking
    std::cout << "Minimum balance: " << checking.GetMinimumBalance() << "\n";
}

int main() {
    Savings s("Bob", 100, 0.05f);
    try {
        Transact(s);
    } catch (const std::exception& ex) {      // std::bad_cast derives from std::exception
        std::cout << "Exception: " << ex.what() << "\n";     // GCC: "std::bad_cast"
    }
}
```

(Exceptions are covered in Section 10.)

### ③ Requirement
The source type must be **polymorphic** (at least one virtual function). Otherwise:

```cpp
struct Plain { int x; };
struct Child : Plain { };
Plain* p = new Child;
dynamic_cast<Child*>(p);   // ❌ compile error: 'Plain' is not polymorphic
```

---

## Part 5: How RTTI works in memory

For every polymorphic class, the compiler stores a `type_info` object and puts a pointer to it **in the vtable**, just before slot 0 (GCC/Clang layout; MSVC is similar):

```
 Savings object                     Savings's vtable
┌────────────────────┐            ┌─────────────────────────────────┐
│ vptr ──────────────┼──┐  [-2]   │ offset-to-top = 0               │
│ name, accNo, ...   │  │  [-1]   │ &typeinfo(Savings) ─────────────┼──► type_info "Savings"
│ rate               │  └─► [0]   │ Savings::AccumulateInterest     │     + list of its bases
└────────────────────┘            │ ...                             │       (→ Account)
                                  └─────────────────────────────────┘
```

**`typeid(*p)`**: read the vptr → read `vtable[-1]` → that's the real type's `type_info`. Two loads.

**`dynamic_cast<Checking*>(p)`**:
1. Read the vptr → `vtable[-1]` → `type_info` of the real type.
2. Use `offset-to-top` to find the start of the full object (matters with multiple inheritance).
3. Is the real type `Checking`, or does its base list contain `Checking` (walking the hierarchy)?
4. Yes → return the (adjusted) address. No → `nullptr` / throw `std::bad_cast`.

Step 3 can walk the whole hierarchy and compare type info, which is why `dynamic_cast` is **slower** than `typeid`, and much slower than `static_cast` (which costs nothing).

This also explains the "must be polymorphic" rule: no virtual function → no vptr → nowhere to find the type at runtime.

---

## Part 6: Cost, and the better design

**Costs:**
- A `type_info` object and its name string per polymorphic class (extra binary size).
- Runtime work for each `typeid`/`dynamic_cast`.
- Many embedded and game projects disable RTTI (`-fno-rtti`) to save flash; then `typeid` and checked `dynamic_cast` don't compile at all.

**The bigger issue is design.** "If it's a Checking, do X" means the calling code knows every child class, and every new account type may need another `if`. Polymorphism is designed to avoid exactly that.

```cpp
// ❌ type checks in the caller
if (auto c = dynamic_cast<Checking*>(p))      { /* minimum-balance rule */ }
else if (auto s = dynamic_cast<Savings*>(p))  { /* interest rule */ }

// ✅ ask the object; each class implements its own rule
class Account {
public:
    virtual bool CanWithdraw(float amount) const { return amount <= balance; }
};
class Checking : public Account {
public:
    bool CanWithdraw(float amount) const override { return balance - amount >= minBalance; }
};

if (p->CanWithdraw(170)) p->Withdraw(170);   // no casts, works for future types
```

> [!TIP]
> Use RTTI when you genuinely can't add a virtual function: the base class is in a library you don't own, you're at a plugin boundary, or for debugging/logging (`typeid(*p).name()`).

---

## Summary

| | `typeid(*p) == typeid(T)` | `dynamic_cast<T*>(p)` | `dynamic_cast<T&>(r)` |
|---|---|---|---|
| Answers | "is it **exactly** T?" | "is it a T (or derived)?" + gives a pointer | same, gives a reference |
| On failure | `false` | `nullptr` | throws `std::bad_cast` |
| Derived-from-T objects | ❌ not matched | ✅ matched | ✅ matched |
| Speed | fast (two loads) | slower (hierarchy walk) | slower |
| Needs | polymorphic type for runtime result | polymorphic source type | polymorphic source type |

---

## Check yourself

<details>
<summary>1. <code>Account* p = &savings;</code> What do <code>typeid(p)</code> and <code>typeid(*p)</code> describe?</summary>

`typeid(p)` → `Account*` (static, the pointer's type). `typeid(*p)` → `Savings` (runtime, the object's real type, because `Account` is polymorphic).

</details>

<details>
<summary>2. Why can't <code>dynamic_cast&lt;Checking&&gt;(acc)</code> return null?</summary>

References can't be null, so on failure it throws `std::bad_cast`.

</details>

<details>
<summary>3. Remove every <code>virtual</code> from <code>Account</code>. What happens to <code>dynamic_cast&lt;Checking*&gt;(p)</code> and to <code>typeid(*p)</code>?</summary>

`dynamic_cast` no longer compiles (source not polymorphic). `typeid(*p)` compiles but is evaluated at compile time and always says `Account`.

</details>

## Interview questions

<details>
<summary>What is RTTI?</summary>

Run-Time Type Information: the mechanism that lets a program query an object's dynamic type, through `typeid` and `dynamic_cast`. It only works for polymorphic types; compilers store a `type_info` pointer in each class's vtable.

</details>

<details>
<summary>Difference between <code>static_cast</code> and <code>dynamic_cast</code> for downcasting?</summary>

`static_cast` is resolved at compile time, does no check and costs nothing; a wrong cast is undefined behavior. `dynamic_cast` checks the object's real type at runtime using RTTI, returning `nullptr` or throwing `std::bad_cast` on failure; it requires a polymorphic type and is slower.

</details>

<details>
<summary>How does <code>dynamic_cast</code> work internally?</summary>

It follows the object's vptr to the vtable, reads the `type_info` of the most-derived type (and the offset-to-top to find the full object), then checks whether the target type is that type or one of its bases, walking the class hierarchy information. If found it returns the correctly adjusted pointer.

</details>

<details>
<summary>Why is frequent use of <code>dynamic_cast</code> considered a design smell?</summary>

It means calling code branches on concrete types, so it must know and be updated for every derived class, which defeats polymorphism and the open/closed principle. Usually the behavior should be a virtual function implemented by each class.

</details>

<details>
<summary>What does <code>-fno-rtti</code> do?</summary>

It disables RTTI generation: no `type_info` data for polymorphic classes. With GCC, every `typeid` and every `dynamic_cast` that needs a runtime check (downcasts, cross-casts) becomes a compile error; casts the compiler can resolve statically, like upcasts, still work. It reduces binary size, which is why some embedded projects use it.

</details>

---

## Related
- [Upcasting, Downcasting & Object Slicing](08-Upcasting-Downcasting-and-Object-Slicing.md)
- [The Virtual Mechanism: vtable & vptr](05-Virtual-Mechanism-vtable-and-vptr.md)
- [Virtual Functions & Polymorphism](04-Virtual-Functions-and-Polymorphism.md)
