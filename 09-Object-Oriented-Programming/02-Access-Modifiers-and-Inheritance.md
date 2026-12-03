---
tags: [cpp, cpp/oop]
aliases: [Access modifiers, protected, Public inheritance, Private inheritance, Protected inheritance]
course: "09 - Object Oriented Programming"
videos: "2. Inheritance & Access Modifiers · 4. Project II (making balance protected)"
---

# Access Modifiers in Inheritance

> [!TIP]
> **TL;DR**: Members are `private` (class only), `protected` (class + children) or `public` (everyone). The **inheritance** modifier (`: public Base`) sets the **maximum** access the inherited members get in the child. Base `private` members are inherited (they take memory) but are **never** accessible in the child. Default inheritance is `private` for `class`, `public` for `struct`. Almost always use `public`.

**Contents**
1. The three member access levels
2. The inheritance modifier: what happens to each member
3. Private members are inherited, just not accessible
4. Default inheritance: `class` vs `struct`
5. `protected` in practice
6. When private/protected inheritance is used

---

## Part 1: The three member access levels

```cpp
class Base {
private:   int a;   // only Base's own member functions (and friends)
public:    int b;   // everyone
protected: int c;   // Base + classes derived from it
};
```

| Who tries to access | `private` | `protected` | `public` |
|---|---|---|---|
| Base's own member functions | ✅ | ✅ | ✅ |
| Derived class's member functions | ❌ | ✅ | ✅ |
| Outside code (`main`, other classes) | ❌ | ❌ | ✅ |

`protected` = "private to the outside world, but open **inside the hierarchy**."

---

## Part 2: The inheritance modifier

```cpp
class Child : public    Base { };   // public inheritance
class Child : protected Base { };   // protected inheritance
class Child : private   Base { };   // private inheritance
```

The modifier works like a **ceiling**: inherited members keep their access, but nothing can be more open than the ceiling.

| Member in `Base` | `: public Base` | `: protected Base` | `: private Base` |
|---|---|---|---|
| `public` | public | **protected** | **private** |
| `protected` | protected | protected | **private** |
| `private` | not accessible | not accessible | not accessible |

What changes is who can use the inherited members **through the child**:

```cpp
class Child : private Base {
    void test() {
        b = 1;   // ✅ inside Child: b is now private-in-Child, still usable here
        c = 2;   // ✅
        a = 3;   // ❌ Base's private: never accessible
    }
};

Child ch;
ch.b = 1;        // ❌ outside: b became private through private inheritance
```

With `: public Base`, `ch.b = 1;` would compile.

---

## Part 3: Private members are inherited, just not accessible

> [!NOTE]
> The course says base private members are "inherited as private members" of the child. More precisely: they **are part of the child object** (they occupy memory, and base functions use them), but the child's code **can't name them at all**. They're not "private of the child"; they're private of the base.

```cpp
class A {
    int x;              // private
    int y;              // private
public:
    void SetX(int v) { x = v; }
};

class B : public A {
    int z;
public:
    void f() {
        // x = 1;       // ❌ not accessible
        SetX(1);        // ✅ go through A's public interface
    }
};
```

```
 B object (sizeof(B) == 12)
┌──────────────┐
│ x            │ ┐ A part: present in memory,
│ y            │ ┘ hidden from B's code
├──────────────┤
│ z            │   B's own member
└──────────────┘
```

`sizeof(B)` includes `x` and `y`. Access control is a **compile-time** rule only; it doesn't change the layout.

---

## Part 4: Default inheritance: `class` vs `struct`

If you omit the modifier, the default comes from the **child's** keyword:

```cpp
class  Child1 : Base { };   // = private Base
struct Child2 : Base { };   // = public  Base
```

It doesn't matter whether `Base` was declared with `class` or `struct`.

> [!WARNING]
> `class Savings : Account { };` silently makes the inheritance **private**. Then `Account* p = &savings;` fails to compile outside `Savings`. Always write `public` explicitly.

---

## Part 5: `protected` in practice

In the course project, `Savings::AccumulateInterest()` must update the balance, but `balance` was `private` in `Account`:

```cpp
void Savings::AccumulateInterest() {
    balance += balance * rate;     // ❌ while balance is private in Account
}
```

The fix used in the course: make `balance` **protected** in `Account`:

```cpp
class Account {
    std::string name;
    int accNo;
protected:
    float balance;          // children can modify it, outside code can't
public:
    ...
};
```

<details>
<summary><b>Design note: protected data vs protected functions</b></summary>

Protected **data** works, but every child can now change `balance` in any way, including breaking rules the base enforces (for example, making it negative). If the base later renames or changes `balance`, every child breaks.

A tighter option keeps the data private and exposes a **protected function** that enforces the rules:

```cpp
class Account {
    float balance;
protected:
    void AddToBalance(float amount) {     // the base keeps control
        if (amount > 0) balance += amount;
    }
};

void Savings::AccumulateInterest() {
    AddToBalance(GetBalance() * rate);
}
```

Rule of thumb: **data private, functions protected** when only children should use them.

</details>

---

## Part 6: When private/protected inheritance is used

| Inheritance | Meaning | Can outside code do `Base* p = &child`? |
|---|---|---|
| `public` | **is-a**: the child is usable as a base | ✅ |
| `protected` | implemented-in-terms-of, visible to grandchildren | ❌ (only inside the hierarchy) |
| `private` | **implemented-in-terms-of**: the base is an internal detail | ❌ (only inside the child) |

Private inheritance is an alternative to [composition](01-Inheritance-and-Composition.md): the child *uses* the base's implementation without telling the world it *is* one.

```cpp
class Stack : private std::vector<int> {   // Stack is NOT a vector to the outside
public:
    void push(int v) { push_back(v); }
    int  pop()       { int v = back(); pop_back(); return v; }
    using std::vector<int>::size;          // selectively re-expose one function
};

Stack s;
s.push(1);
s.insert(s.begin(), 5);   // ❌ insert isn't accessible: a stack can't insert in the middle
```

In practice composition (`std::vector<int> data;` as a member) is usually clearer. Private inheritance is mainly used when the child must override a virtual function of the base, or to benefit from the empty base optimization.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| `class D : B` → private by accident | Always write `public` |
| Expecting the child to access base `private` members | Use base public/protected functions, or make them `protected` |
| Making all data `protected` "just in case" | Keep data private; add protected functions where needed |

## Summary

- `private` → class only. `protected` → class + children. `public` → everyone.
- The inheritance modifier is a **ceiling** on inherited access.
- Base private members are physically in the child but never accessible to its code.
- Default: `class` → private inheritance, `struct` → public.
- `public` inheritance = is-a. `private` inheritance = implemented-in-terms-of.

---

## Check yourself

<details>
<summary>1. <code>class D : protected B</code>, and <code>B</code> has <code>public: void f();</code>. Can <code>main</code> call <code>d.f()</code>? Can <code>D</code>'s member functions?</summary>

`main`: no, `f` is protected in `D`. `D`'s functions: yes. Classes derived from `D`: also yes.

</details>

<details>
<summary>2. Does <code>sizeof(Derived)</code> include the base's private members?</summary>

Yes. They're part of the object; only access to their names is blocked.

</details>

<details>
<summary>3. <code>struct S : Base {}</code> where Base is a class. Public or private inheritance?</summary>

Public. The default depends on the derived class's keyword (`struct` → public).

</details>

## Interview questions

<details>
<summary>What is the difference between <code>private</code> and <code>protected</code> members?</summary>

Both are hidden from outside code. `protected` members are also accessible in derived classes; `private` members are accessible only in the class itself (and its friends).

</details>

<details>
<summary>What is private inheritance and when would you use it instead of composition?</summary>

Private inheritance makes all inherited public/protected members private in the child and hides the base relationship from outside code (you can't convert `Derived*` to `Base*` outside the class). It models "implemented-in-terms-of". Prefer composition in general; use private inheritance when you need to override a virtual function of the helper class, need access to its protected members, or want the empty base optimization.

</details>

<details>
<summary>Are private members of the base class inherited?</summary>

Yes, they are part of every derived object and take memory, and base member functions still use them. But derived class code can't access them by name.

</details>

<details>
<summary>Why is protected data considered a design smell?</summary>

It exposes implementation details to every current and future derived class, so the base can't enforce its invariants or change its representation without breaking children. Keeping data private and offering protected member functions keeps control in the base.

</details>

---

## Related
- [Inheritance & Composition](01-Inheritance-and-Composition.md)
- [Constructors & Destructors in Inheritance](03-Constructors-and-Destructors-in-Inheritance.md)
- [Upcasting, Downcasting & Object Slicing](08-Upcasting-Downcasting-and-Object-Slicing.md)
