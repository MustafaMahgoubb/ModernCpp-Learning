---
tags: [cpp, cpp/oop]
aliases: [Virtual destructor, virtual ~Base]
course: "09 - Object Oriented Programming"
videos: "8. Project VI (Virtual Mechanism 2: destructors and delete through a base pointer)"
---

# Virtual Destructor

> [!TIP]
> **TL;DR**: `delete basePtr;` calls the destructor chosen from the **pointer's type**, unless the destructor is `virtual`. Without it, deleting a child through a base pointer skips the child's destructor (formally **undefined behavior**; in practice leaks and half-destroyed objects). Rule: **any class meant to be used polymorphically needs a virtual destructor.**

**Contents**
1. The problem
2. Why it happens
3. The fix
4. The rule, and when you don't need it

---

## Part 1: The problem

With log statements in the constructors and destructors:

```cpp
class Account {
public:
    Account()  { std::cout << "Account()\n"; }
    ~Account() { std::cout << "~Account()\n"; }       // NOT virtual
    virtual void AccumulateInterest() { }
};

class Savings : public Account {
public:
    Savings()  { std::cout << "Savings()\n"; }
    ~Savings() { std::cout << "~Savings()\n"; }
};
```

| Code | Output |
|---|---|
| `{ Savings s; }` | `Account()` `Savings()` `~Savings()` `~Account()` ✅ |
| `Savings* p = new Savings; delete p;` | `Account()` `Savings()` `~Savings()` `~Account()` ✅ |
| `Account* p = new Savings; delete p;` | `Account()` `Savings()` `~Account()` ❌ **`~Savings()` missing** |

The third case is the normal way polymorphic objects are used, and it's the one that breaks.

---

## Part 2: Why it happens

`delete p` does two things: call the destructor, then free the memory. Choosing the destructor follows the same rule as any function: **non-virtual → static binding** from the pointer's type.

```
 delete p;            p is Account*  → compiler emits: call Account::~Account
                                                       (disassembly: a direct call)

 heap object (really a Savings)
┌──────────────────────────┐
│ Account part             │ ← destroyed by ~Account()
├──────────────────────────┤
│ Savings part             │ ← ~Savings() NEVER runs
│  e.g. a buffer, a file,  │   → its resources leak
│  a mutex...              │
└──────────────────────────┘
```

If `Savings` owned memory, a file handle or a lock, its destructor would have released them. Now they leak. Officially the behavior is undefined, so worse things can happen too.

---

## Part 3: The fix

```cpp
class Account {
public:
    virtual ~Account() { std::cout << "~Account()\n"; }
    // or simply:  virtual ~Account() = default;
};
```

Now the destructor has a [vtable](05-Virtual-Mechanism-vtable-and-vptr.md) slot. `delete p` reads the vptr, finds `Savings::~Savings`, runs it, and `~Savings` automatically calls `~Account` at its end:

```
 delete p
   │ vptr → Savings's vtable → destructor slot
   ▼
 ~Savings()   → frees the Savings part
   │ (automatic, at the end)
   ▼
 ~Account()   → frees the Account part
   │
   ▼
 memory released
```

Output: `Account()` `Savings()` `~Savings()` `~Account()` ✅

The child's destructor is virtual automatically; there's no need to write `virtual` again (writing `~Savings() override` is allowed and makes it explicit).

---

## Part 4: The rule, and when you don't need it

| Class | Destructor |
|---|---|
| Has any virtual function / is meant as a base / is an interface | **`public` and `virtual`** |
| Is a base, but must never be deleted through a base pointer | `protected` and non-virtual (deleting via `Base*` then won't compile) |
| Isn't meant to be inherited at all | Non-virtual, and mark the class [`final`](07-override-and-final.md) |

> [!TIP]
> GCC/Clang warn about this with `-Wdelete-non-virtual-dtor` (part of `-Wall`) and `-Wnon-virtual-dtor`.

<details>
<summary><b>Extra: smart pointers have the same problem (mostly)</b></summary>

```cpp
std::unique_ptr<Account> p = std::make_unique<Savings>();
// when p dies: delete through Account* → needs virtual ~Account()
```

`std::shared_ptr` is a special case: `std::shared_ptr<Account> p = std::make_shared<Savings>();` stores a deleter for the **real** type when created, so `~Savings` runs even without a virtual destructor. Don't rely on that: the moment someone uses `unique_ptr` or a raw `delete`, it breaks again.

</details>

<details>
<summary><b>Real scenario</b></summary>

A `CameraDriver : public Device` owns a DMA buffer and a file descriptor, freed in `~CameraDriver()`. The boot manager stores devices as `std::vector<std::unique_ptr<Device>>`. If `~Device()` isn't virtual, shutting down frees only the `Device` part: the DMA buffer leaks and the device file stays open, so the next start fails with "device busy".

</details>

---

## Summary

- `delete basePtr` without a virtual destructor calls only the base destructor → leak, undefined behavior.
- `virtual ~Base()` puts the destructor in the vtable, so the real type's destructor runs, then the base's.
- Polymorphic base → public virtual destructor. Not a base → `final`.

---

## Check yourself

<details>
<summary>1. <code>Account</code> has virtual functions but a non-virtual destructor. <code>std::vector&lt;std::unique_ptr&lt;Account&gt;&gt;</code> holds <code>Savings</code> objects. What happens when the vector is destroyed?</summary>

Each `unique_ptr` deletes through `Account*`, so only `~Account()` runs: undefined behavior, `Savings` resources leak.

</details>

<details>
<summary>2. Does <code>~Savings()</code> need the <code>virtual</code> keyword if <code>~Account()</code> is virtual?</summary>

No, it's virtual automatically. Adding `override` is fine and documents it.

</details>

## Interview questions

<details>
<summary>Why should a base class destructor be virtual?</summary>

So that deleting a derived object through a base pointer calls the derived destructor first and then the base destructor. Without it, only the base destructor is called (static binding), which is undefined behavior and typically leaks the derived part's resources.

</details>

<details>
<summary>Should every class have a virtual destructor?</summary>

No. It adds a vptr to classes that may not need one. Use it for classes designed to be used polymorphically (any class with virtual functions, interfaces). Value types and classes not meant to be inherited shouldn't have one; mark those `final`.

</details>

<details>
<summary>Can a destructor be pure virtual?</summary>

Yes: `virtual ~Base() = 0;`. It makes the class abstract, but it **must still have a definition** (`Base::~Base() {}`), because every derived destructor calls it. Useful when a class should be abstract but has no other pure virtual function.

</details>

<details>
<summary>What happens if you call a virtual function inside a destructor?</summary>

The base destructor runs after the derived part is already destroyed, and the vptr has been set back to the base's vtable, so the call reaches the base version, not the derived one.

</details>

---

## Related
- [Constructors & Destructors in Inheritance](03-Constructors-and-Destructors-in-Inheritance.md)
- [The Virtual Mechanism: vtable & vptr](05-Virtual-Mechanism-vtable-and-vptr.md)
- [override & final](07-override-and-final.md)
