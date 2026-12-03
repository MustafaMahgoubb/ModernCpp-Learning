---
tags: [cpp, cpp/oop, cpp/cpp11]
aliases: [override, final, override specifier, final specifier]
course: "09 - Object Oriented Programming"
videos: "9. Project VIII (override & final specifiers, C++11)"
---

# `override` & `final` (C++11)

> [!TIP]
> **TL;DR**: `override` tells the compiler "this function **must** override a base virtual function"; if it doesn't (wrong signature, base not virtual), compilation fails. `final` on a **class** forbids inheriting from it. `final` on a **virtual function** forbids further overriding. Both turn silent bugs into compile errors.

| Specifier | Placed on | Meaning | Error if |
|---|---|---|---|
| `override` | member function | must override a base virtual function | nothing to override |
| `final` | class | can't be a base class | someone inherits from it |
| `final` | virtual member function | can't be overridden further | a child overrides it |

**Contents**
1. `override`: catching wrong signatures
2. `final` on a class
3. `final` on a virtual function
4. Rules and style

---

## Part 1: `override`: catching wrong signatures

### ① The problem
```cpp
class Document {
public:
    virtual void Serialize(float version) { std::cout << "Document::Serialize\n"; }
    virtual ~Document() = default;
};

class Text : public Document {
public:
    void Serialize(int version) { std::cout << "Text::Serialize\n"; }  // int, not float!
};

void Write(Document* doc) { doc->Serialize(1.2f); }

Text t;
Write(&t);      // prints "Document::Serialize" ❌
```

To override, the signature must be **exactly** the same. `Serialize(int)` is a **new, unrelated function** that only hides the base one. Through `Document*`, the base version runs. The compiler is happy, and the bug ships.

```
 Document's vtable              Text's vtable
┌──────────────────────────┐   ┌──────────────────────────┐
│ Document::Serialize      │   │ Document::Serialize      │ ← slot NOT replaced
└──────────────────────────┘   └──────────────────────────┘
                                 Text::Serialize(int) is not in any slot
```

### ② The fix

```cpp
class Text : public Document {
public:
    void Serialize(int version) override;     // ❌ compile error
};
```

```
GCC:  error: 'void Text::Serialize(int)' marked 'override', but does not override
MSVC: error C3668: 'Text::Serialize': method with override specifier 'override'
      did not override any base class methods
```

Fix the signature, and it works:

```cpp
void Serialize(float version) override;       // ✅ → "Text::Serialize"
```

`override` also catches:
- the base function **not being virtual** (nothing to override),
- a **missing `const`**: `float GetInterestRate() override` vs base `... const`,
- a **typo** in the name, or the base function renamed later.

---

## Part 2: `final` on a class

### ① The problem
The course's `Zip` class compresses and decompresses files:

```cpp
class Zip {
public:
    Zip(const std::string& file);
    ~Zip();                          // NOT virtual
    void Compress();
    void Decompress();
    void PrintStatistics();          // NOT virtual
};
```

Two reasons it shouldn't be inherited:
1. **Nothing is virtual**, so a child can't customize behavior (say, print statistics differently). Its redefinitions would be ignored through `Zip*`.
2. The **destructor isn't virtual**, so deleting a child through `Zip*` skips the child's destructor ([virtual destructor](06-Virtual-Destructor.md)).

### ② The fix

```cpp
class Zip final {        // nobody can inherit from Zip
    ...
};

class MyZip : public Zip { };   // ❌ compile error
```

```
GCC:  error: cannot derive from 'final' base 'Zip' in derived type 'MyZip'
MSVC: error C3246: 'MyZip': cannot inherit from 'Zip' as it has been declared as 'final'
```

Use `final` for any class that **isn't designed** to be a base.

---

## Part 3: `final` on a virtual function

`Text` overrides `Serialize`, and its author doesn't want deeper classes to change it:

```cpp
class Text : public Document {
public:
    void Serialize(float version) override final;   // last override allowed
};

class RichText : public Text {
public:
    void Serialize(float version) override;          // ❌ compile error
};
```

```
GCC:  error: virtual function 'virtual void RichText::Serialize(float)' overriding final function
MSVC: error C3248: 'Text::Serialize': function declared as 'final' cannot be overridden by 'RichText::Serialize'
```

`RichText` can still inherit from `Text` and override other functions; only `Serialize` is locked.

---

## Part 4: Rules and style

1. `override` and `final` go **after** the parameter list and `const`: `float GetRate() const override;`
2. Only in the declaration inside the class, not on an out-of-class definition.
3. They are **contextual** keywords: still usable as names elsewhere (`int final = 5;` compiles, but don't).
4. `final` on a function requires the function to be virtual.
5. Style (C++ Core Guidelines): write **one** of `virtual`, `override`, `final`:
   - `virtual` only on the **first** declaration in the base,
   - `override` on overrides,
   - `final` on overrides that end the chain (it already implies overriding).

```cpp
class Account {
public:
    virtual void  Withdraw(float);               // introduces the function
    virtual ~Account() = default;
};
class Checking : public Account {
public:
    void Withdraw(float) override;               // overrides
};
class StudentChecking final : public Checking {  // no further children
public:
    void Withdraw(float) override;
};
```

<details>
<summary><b>Extra: <code>final</code> can make code faster</b></summary>

When calling a virtual function through a pointer to a `final` class, or calling a `final` function, the compiler knows no other override can exist, so it can call it **directly** (devirtualization) and even inline it.

```cpp
StudentChecking* p = ...;
p->Withdraw(10);     // StudentChecking is final → direct call possible
```

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Override with a slightly different signature compiles silently | Always write `override` |
| Missing `const` in the override | `override` catches it |
| Inheriting from a class with a non-virtual destructor | Mark such classes `final` |
| Writing `virtual ... override` everywhere | Use just `override` on overrides |

## Summary

- `override`: the compiler checks you really override something.
- `final` class: can't be inherited.
- `final` function: can't be overridden further.
- Use `override` on **every** override. Use `final` on classes not designed for inheritance.

---

## Check yourself

<details>
<summary>1. Base: <code>virtual float GetInterestRate() const;</code> Child: <code>float GetInterestRate() override;</code>. What happens?</summary>

Compile error: without `const` it's a different signature, so it doesn't override anything. Without `override`, it would have compiled and silently hidden the base function.

</details>

<details>
<summary>2. Can you mark a non-virtual function <code>final</code>?</summary>

No. `final` on a member function is only allowed for virtual functions.

</details>

## Interview questions

<details>
<summary>Why use the <code>override</code> keyword?</summary>

It makes the compiler verify the function overrides a virtual base function. It catches signature mismatches (types, `const`, ref-qualifiers), typos, and base functions that aren't virtual or were renamed, which would otherwise create a new function silently and break polymorphism.

</details>

<details>
<summary>What does <code>final</code> do on a class and on a function?</summary>

On a class: no class may derive from it. On a virtual function: no derived class may override it further. Both document design intent and allow devirtualization.

</details>

<details>
<summary>When should a class be <code>final</code>?</summary>

When it isn't designed for inheritance: no virtual functions to customize, a non-virtual destructor, or invariants a child could break. Value types and concrete implementation classes are common candidates.

</details>

---

## Related
- [Virtual Functions & Polymorphism](04-Virtual-Functions-and-Polymorphism.md)
- [Virtual Destructor](06-Virtual-Destructor.md)
- [The Virtual Mechanism: vtable & vptr](05-Virtual-Mechanism-vtable-and-vptr.md)
