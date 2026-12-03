---
tags: [cpp, cpp/oop, cpp/internals]
aliases: [vtable, vptr, Virtual table, Virtual pointer, Virtual mechanism, Dynamic dispatch]
course: "09 - Object Oriented Programming"
videos: "7. Project V (Virtual Mechanism 1) · 8. Project VI (Virtual Mechanism 2)"
---

# The Virtual Mechanism: vtable & vptr

> [!TIP]
> **TL;DR**: For each class with virtual functions, the compiler builds a **vtable**: an array of function pointers, one slot per virtual function. Each object gets a hidden member, the **vptr**, pointing to its class's vtable. The constructor sets the vptr. A virtual call = *read the vptr → read slot N → call that address*. Cost: one pointer per object (+4 bytes on 32-bit, +8 on 64-bit), one table per class, one indirect call.

**Contents**
1. The two pieces: vtable and vptr
2. The vtable of a base class
3. The vtable of a derived class
4. The object in memory
5. Who sets the vptr
6. A virtual call, step by step (with real assembly)
7. The cost

Classes used (from the course project):

```cpp
class Account {
    std::string name;
    int accNo;
protected:
    float balance;
public:
    void Deposit(float amount);                  // NOT virtual
    virtual void  AccumulateInterest();          // slot 0
    virtual void  Withdraw(float amount);        // slot 1
    virtual float GetInterestRate() const;       // slot 2
    virtual ~Account();
};

class Savings : public Account {
    float rate;
public:
    void  AccumulateInterest() override;         // replaces slot 0
    float GetInterestRate() const override;      // replaces slot 2
    // Withdraw NOT overridden
};
```

---

## Part 1: The two pieces

| Piece | What it is | How many | Where it lives |
|---|---|---|---|
| **vtable** (virtual table) | array of addresses of the class's virtual functions | **one per class** | read-only data (`.rodata`), created at compile time |
| **vptr** (virtual pointer) | hidden member holding the address of a vtable | **one per object** | inside the object (usually at offset 0) |

Non-virtual functions like `Deposit` **never** appear in a vtable. They're called directly.

---

## Part 2: The vtable of `Account`

The compiler puts each virtual function in a **slot**, in declaration order:

```
 Account's vtable
 slot  offset (64-bit)
┌────┬────────┬──────────────────────────────────┐
│ 0  │  +0    │ &Account::AccumulateInterest     │
│ 1  │  +8    │ &Account::Withdraw               │
│ 2  │  +16   │ &Account::GetInterestRate        │
│ 3  │  ...   │ &Account::~Account               │
└────┴────────┴──────────────────────────────────┘
```

The offset is `slot × pointer size`: 8 bytes per slot on 64-bit, 4 on 32-bit. The course runs 32-bit Visual Studio, so it shows offsets 0, 4, 8.

---

## Part 3: The vtable of `Savings`

`Savings` gets its **own** vtable with the **same slot layout**. Each slot holds the version that applies to `Savings`:

```
 Account's vtable                       Savings's vtable
┌────┬─────────────────────────────┐   ┌────┬─────────────────────────────┐
│ 0  │ Account::AccumulateInterest │   │ 0  │ Savings::AccumulateInterest │ ← overridden
│ 1  │ Account::Withdraw           │   │ 1  │ Account::Withdraw           │ ← inherited
│ 2  │ Account::GetInterestRate    │   │ 2  │ Savings::GetInterestRate    │ ← overridden
│ 3  │ Account::~Account           │   │ 3  │ Savings::~Savings           │
└────┴─────────────────────────────┘   └────┴─────────────────────────────┘
```

Key points:
- **Overridden** functions → the slot points to the child's version.
- **Not overridden** (`Withdraw`) → the slot is **copied** from the base. That's how a virtual function is "inherited".
- **Same slot numbers** in every class of the hierarchy. That's what lets code compiled for `Account*` use slot 1 for `Withdraw` on any child.
- A new virtual function added in `Savings` would get a new slot **after** the base's slots.

---

## Part 4: The object in memory

The compiler adds the vptr as a hidden member (GCC/Clang 64-bit, measured with `sizeof`):

```
 Account object (48 bytes)               Savings object (56 bytes)
 offset                                  offset
   0 ┌──────────────────────┐              0 ┌──────────────────────┐ ┐
     │ vptr (hidden)        │                │ vptr → Savings vt    │ │
   8 ├──────────────────────┤              8 ├──────────────────────┤ │
     │ name (std::string)   │                │ name                 │ │ Account
  40 ├──────────────────────┤             40 ├──────────────────────┤ │ part
     │ accNo                │                │ accNo                │ │
  44 ├──────────────────────┤             44 ├──────────────────────┤ │
     │ balance              │                │ balance              │ │
  48 └──────────────────────┘             48 ├──────────────────────┤ ┘
                                             │ rate                 │
                                          52 │ padding              │
                                          56 └──────────────────────┘
```

**Proving it with `sizeof`** (the course's experiment):

| | 32-bit (course, MSVC) | 64-bit (GCC/Clang) |
|---|---|---|
| `Account` without any `virtual` | 36 | 40 |
| `Account` with virtual functions | 40 (**+4**) | 48 (**+8**) |

Adding virtual functions adds exactly **one pointer**, no matter how many virtual functions there are. The functions live in the shared vtable, not in the object.

---

## Part 5: Who sets the vptr

**The constructors.** The compiler inserts "set vptr to *my* class's vtable" at the start of **every** constructor in the hierarchy. For `new Savings(...)`:

```
 1. Account() runs:  vptr = &Account vtable     (for now the object "is" an Account)
 2. Savings() runs:  vptr = &Savings vtable     (overwritten: now it's a Savings)
```

```
 after step 1                          after step 2
┌──────────────────────────┐          ┌──────────────────────────┐
│ vptr → Account's vtable  │   ──►    │ vptr → Savings's vtable  │
│ name, accNo, balance     │          │ name, accNo, balance     │
│ rate = ???               │          │ rate = 0.05              │
└──────────────────────────┘          └──────────────────────────┘
```

Consequences:
- While `Account()` runs, virtual calls go to `Account`'s versions: the `Savings` part doesn't exist yet.
- Destructors do the reverse: `~Savings()` runs, then the vptr is set back to `Account`'s vtable for `~Account()`.
- A **copy** constructor also sets the vptr to its own class. That's why `Account a = savings;` gets `Account`'s vtable ([object slicing](08-Upcasting-Downcasting-and-Object-Slicing.md)).

---

## Part 6: A virtual call, step by step

```cpp
void Transact(Account* pAccount) {
    pAccount->Deposit(100);            // non-virtual
    pAccount->AccumulateInterest();    // virtual, slot 0
    pAccount->Withdraw(170);           // virtual, slot 1
    pAccount->GetInterestRate();       // virtual, slot 2
}
```

Real GCC x86-64 output (`g++ -O1 -S -masm=intel`), `rbx` = `pAccount`:

```asm
call   Account::Deposit             ; non-virtual → direct call, address known at compile time

mov    rax, QWORD PTR [rbx]         ; ① rax = vptr          (read 8 bytes at object offset 0)
call   [QWORD PTR [rax]]            ; ② call slot 0 (+0)    → AccumulateInterest

mov    rax, QWORD PTR [rbx]         ; ① rax = vptr
call   [QWORD PTR 8[rax]]           ; ② call slot 1 (+8)    → Withdraw

mov    rax, QWORD PTR [rbx]         ; ① rax = vptr
call   [QWORD PTR 16[rax]]          ; ② call slot 2 (+16)   → GetInterestRate
```

Following `pAccount->Withdraw(170)` when `pAccount` points to a `Savings` at `0x7000`:

```
 pAccount = 0x7000
     │
     ▼ ① read the vptr at offset 0
 0x7000 ┌──────────────────┐
        │ vptr = 0x40C0 ───┼──┐
        │ ...              │  │
        └──────────────────┘  │
                              ▼ ② read slot 1 (+8)
            Savings's vtable @ 0x40C0
            ┌───────────────────────────────┐
     +0     │ Savings::AccumulateInterest   │
     +8     │ Account::Withdraw  ───────────┼──► ③ call it, with this = 0x7000
     +16    │ Savings::GetInterestRate      │
            └───────────────────────────────┘
```

The **same machine code** works for every account type. Only the vptr inside the object differs. In the debugger, stepping into the `AccumulateInterest` call lands in `Savings::AccumulateInterest`; stepping into `Withdraw` lands in `Account::Withdraw`, because `Savings` inherited that slot.

---

## Part 7: The cost

| Cost | Size |
|---|---|
| Memory per object | one pointer (4 / 8 bytes) |
| Memory per class | one vtable (one pointer per virtual function, plus type info) |
| Per call | two memory reads + an indirect call |
| Optimization | indirect calls usually can't be **inlined** |

Usually negligible. It matters in very hot loops (millions of calls), on tiny microcontrollers, or for objects you create in huge numbers.

<details>
<summary><b>Extra: what the real vtable also contains (GCC/Clang)</b></summary>

The vptr doesn't point to the start of the vtable block. Before slot 0 there are two more entries:

```
           ┌────────────────────────────┐
  [-2]     │ offset-to-top              │  used for multiple inheritance & dynamic_cast
  [-1]     │ &typeinfo for Savings      │  used by typeid and dynamic_cast (RTTI)
  vptr ─►  │ slot 0 ...                 │
           └────────────────────────────┘
```

Also, GCC/Clang emit **two** destructor slots for each virtual destructor (one that only destroys, one that destroys and frees memory for `delete`). MSVC uses one destructor slot with a flag. See [RTTI: typeid & dynamic_cast](09-RTTI-typeid-and-dynamic_cast.md).

</details>

<details>
<summary><b>Extra: devirtualization (when the compiler skips the vtable)</b></summary>

If the compiler can **prove** the exact type, it calls the function directly and may inline it:

```cpp
Savings s(...);
s.GetInterestRate();        // object, not pointer → exact type known → direct call

Account* p = new Savings(...);
p->GetInterestRate();       // may still be devirtualized if the optimizer sees the new
```

Marking a class or function [`final`](07-override-and-final.md) also helps: a call through `Savings*` to a `final` function can't go anywhere else, so it can be direct.

</details>

<details>
<summary><b>Extra: C does this by hand (Linux kernel)</b></summary>

C has no virtual functions, so the kernel builds the same thing manually: `struct file_operations` is a table of function pointers (`.open`, `.read`, `.write`...). Each driver fills its own table, and each open file points to its driver's table. That's a vtable and a vptr, written by hand.

</details>

---

## Pitfalls

| Pitfall | Why |
|---|---|
| Calling a virtual function in a constructor/destructor and expecting the child's version | The vptr points to the current class's vtable during construction/destruction |
| `memset(this, 0, sizeof(*this))` or `memcpy` on a polymorphic object | Overwrites the vptr → crash on the next virtual call |
| Assuming "more virtual functions = bigger objects" | Objects hold one vptr; the vtable is shared per class |

## Summary

- **vtable**: one per class, array of virtual function addresses, same slot layout across the hierarchy.
- **vptr**: one per object, hidden, set by each constructor to its own class's vtable.
- Overridden function → slot points to the child's version; not overridden → slot copied from base.
- Virtual call = load vptr → load slot → indirect call. Non-virtual call = direct call.
- Cost: +1 pointer per object, 1 table per class, indirect call.

---

## Check yourself

<details>
<summary>1. A class has 10 virtual functions. How much bigger is each object than without them (64-bit)?</summary>

8 bytes: one vptr. The 10 addresses are in the vtable, shared by all objects of the class.

</details>

<details>
<summary>2. <code>Savings</code> doesn't override <code>Withdraw</code>. What's in slot 1 of <code>Savings</code>'s vtable?</summary>

The address of `Account::Withdraw`, copied from the base's vtable.

</details>

<details>
<summary>3. Why does every class in the hierarchy use the same slot number for <code>Withdraw</code>?</summary>

Code compiled with only `Account*` knowledge hard-codes "slot 1" for `Withdraw`. It must find the right function in any child's vtable at that same slot.

</details>

## Interview questions

<details>
<summary>How are virtual functions implemented?</summary>

Usually with vtables and vptrs (the standard doesn't mandate it, but every major compiler does this). Each polymorphic class has a vtable of function pointers; each object has a hidden vptr to its class's vtable, set in the constructors. A virtual call loads the vptr, loads the function address from a fixed slot and calls it indirectly.

</details>

<details>
<summary>When is the vptr initialized? What does that mean for virtual calls in constructors?</summary>

In each constructor, before the constructor body runs, the vptr is set to that constructor's class's vtable. While a base constructor runs, the vptr points to the base vtable, so virtual calls reach the base version, never the derived one.

</details>

<details>
<summary>Is there one vtable per object or per class? One vptr per object or per class?</summary>

One vtable per class (shared, read-only). One vptr per object (more than one with multiple inheritance: one per polymorphic base part).

</details>

<details>
<summary>Why can't virtual calls be inlined usually?</summary>

The target is only known at runtime, so the compiler can't paste the body in at the call site. It can if it proves the dynamic type (devirtualization), for example when calling on an object directly or through a `final` class.

</details>

---

## Related
- [Virtual Functions & Polymorphism](04-Virtual-Functions-and-Polymorphism.md)
- [Virtual Destructor](06-Virtual-Destructor.md)
- [Upcasting, Downcasting & Object Slicing](08-Upcasting-Downcasting-and-Object-Slicing.md)
- [RTTI: typeid & dynamic_cast](09-RTTI-typeid-and-dynamic_cast.md)
