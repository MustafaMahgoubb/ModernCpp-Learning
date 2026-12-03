---
tags: [cpp, cpp/move-semantics, cpp/cpp11]
aliases: [Lvalue, Rvalue, Rvalue reference, "&&", Temporaries, Value categories]
course: "05 - Move Semantics"
videos: "1. L-values, R-values & R-value References (C++11)"
---

# Lvalues, Rvalues & Rvalue References (C++11)

> [!TIP]
> **TL;DR**: An **lvalue** has a name/identity and persists beyond the expression (variables, `++x`, functions returning `T&`). An **rvalue** is a **temporary** that disappears at the end of the expression (literals, `x + y`, functions returning by value). C++11 adds **rvalue references** `T&&`, which bind **only to rvalues**. Their purpose: overload a function separately for temporaries, so that code can **steal** a temporary's resources instead of copying them (**move semantics**).

**Contents**
1. Lvalues and rvalues
2. Which expressions give which
3. Lvalue references and rvalue references
4. Overloading on value category: detecting temporaries

---

## Part 1: Lvalues and rvalues

```cpp
int x = 10;
int y = 5;
int z = 8;
```

| | Lvalue | Rvalue |
|---|---|---|
| Has a name / address you can take | ✅ `x`, `&x` | ❌ `10`, `&10` is an error |
| Lifetime | beyond the expression | ends at the end of the full expression (`;`) |
| Can be on the left of `=` (if not `const`) | ✅ `x = 3;` | ❌ `10 = 3;` |
| Examples | variables, `*ptr`, `arr[i]`, `++x` | literals, `x + y`, `x++`, `Add(1, 2)` returning by value |

The names come from "left/right side of assignment", but the real distinction is **identity and lifetime**: can this thing be referred to again after this expression?

---

## Part 2: Which expressions give which

```cpp
int Add(int a, int b) { return a + b; }   // returns by VALUE   → rvalue
int& Transform(int& x) { x *= x; return x; }  // returns by REFERENCE → lvalue

x + y;            // rvalue: a temporary result, gone after the ;
++x;              // lvalue: x itself (incremented), so  ++x = 6;  compiles
x++;              // rvalue: a copy of the OLD value
Add(3, 1) = 7;    // ❌ error: can't assign to an rvalue
Transform(x) = 7; // ✅ assigns to x through the returned reference
```

---

## Part 3: Lvalue references and rvalue references

### Lvalue references (`T&`): bind to lvalues

```cpp
int& ref1 = x;              // ✅
int& ref2 = Transform(x);   // ✅ returns an lvalue
int& ref3 = 3;              // ❌ error: cannot bind non-const lvalue reference to an rvalue
const int& ref4 = 3;        // ✅ special rule: const lvalue refs bind to anything
```

### Rvalue references (`T&&`, C++11): bind only to rvalues

```cpp
int&& r1 = 10;              // ✅ literal
int&& r2 = Add(5, 8);       // ✅ temporary returned by value
int&& r3 = 7 + 2;           // ✅ temporary from an expression
int&& r4 = x;               // ❌ error: cannot bind rvalue reference to lvalue 'x'
```

```
 int&& r2 = Add(5, 8);

 r2 ──► ┌─────────────────┐
        │ temporary: 13   │   would have died at ';', but binding it to a
        └─────────────────┘   reference extends its lifetime to r2's scope
```

| Reference | Binds to lvalues | Binds to rvalues |
|---|---|---|
| `T&` | ✅ | ❌ |
| `const T&` | ✅ | ✅ |
| `T&&` | ❌ | ✅ |

> [!IMPORTANT]
> A **named** rvalue reference is itself an **lvalue**: `r2` has a name and can be used again. `int&& r5 = r2;` doesn't compile. This is why [`std::move`](05-std-move.md) is needed inside move constructors.

---

## Part 4: Overloading on value category: detecting temporaries

```cpp
void Print(int& x)        { std::cout << "Print(int&)\n"; }
void Print(const int& x)  { std::cout << "Print(const int&)\n"; }
void Print(int&& x)       { std::cout << "Print(int&&)\n"; }

int x = 10;
Print(x);    // Print(int&)        lvalue → best match T&
Print(3);    // Print(int&&)       rvalue → T&& preferred over const T&
```

Without the `int&&` overload, `Print(3)` would call `Print(const int&)` (the only one that accepts a temporary). **When both exist, an rvalue prefers `T&&`.**

That's the whole trick of move semantics: the compiler tells you, through overload resolution, **"this argument is a temporary that nobody will use again"**. For a temporary object owning heap memory, you can take its memory instead of copying it. See [Move Semantics](02-Move-Semantics-and-Move-Constructor.md).

```
 Copy(const T& src)   ← called for lvalues: src is still used later → must COPY
 Move(T&& src)        ← called for rvalues: src is about to die → may STEAL
```

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Expecting `T&&` to bind to a variable | Use `std::move(var)` if you mean to give it away |
| Thinking a named `T&&` parameter is an rvalue | Inside the function it's an lvalue; `std::move` it to pass it on as an rvalue |
| Returning a reference to a local/temporary | Return by value |
| Confusing `T&&` in templates (`template<class T> f(T&&)`) with rvalue references | That's a *forwarding reference* (binds to both); different rules |

## Summary

- Lvalue: named, persists. Rvalue: temporary, dies at the end of the expression.
- Return by value → rvalue; return by reference → lvalue. `++x` lvalue, `x++` rvalue.
- `T&` binds lvalues, `const T&` binds both, `T&&` binds only rvalues.
- Overloading on `T&&` lets code detect temporaries → basis of move semantics.

---

## Check yourself

<details>
<summary>1. Lvalue or rvalue: <code>x</code>, <code>5</code>, <code>x + 1</code>, <code>++x</code>, <code>x++</code>, <code>*p</code>, <code>std::string("hi")</code>?</summary>

Lvalues: `x`, `++x`, `*p`. Rvalues: `5`, `x + 1`, `x++`, `std::string("hi")`.

</details>

<details>
<summary>2. Which overload does <code>Print(Add(1, 2))</code> call if all three <code>Print</code> versions exist?</summary>

`Print(int&&)`: `Add` returns by value, an rvalue.

</details>

<details>
<summary>3. <code>void f(int&& r) { int&& s = r; }</code>: does it compile?</summary>

No. `r` is a named variable, so an lvalue; an rvalue reference can't bind to it. `int&& s = std::move(r);` works.

</details>

## Interview questions

<details>
<summary>What's the difference between an lvalue and an rvalue?</summary>

An lvalue designates an object with identity that persists beyond the expression (you can take its address). An rvalue is a temporary value or an object about to expire, without a persistent identity. Modern C++ refines this into lvalues, xvalues and prvalues (glvalue = lvalue + xvalue, rvalue = xvalue + prvalue).

</details>

<details>
<summary>What is an rvalue reference and why was it added?</summary>

A reference declared with `&&` that binds only to rvalues. It lets functions (especially constructors and assignment operators) overload on whether the argument is a temporary, enabling move semantics: transferring resources from objects that are about to be destroyed instead of copying them. It also enables perfect forwarding in templates.

</details>

<details>
<summary>Why can a <code>const T&</code> bind to a temporary?</summary>

To allow functions taking `const T&` to accept literals and temporaries. Binding extends the temporary's lifetime to the reference's, and `const` prevents pointless modification of a value that's about to disappear.

</details>

<details>
<summary>Is a named rvalue reference an lvalue or an rvalue?</summary>

An lvalue: it has a name and can be used multiple times. To treat it as an rvalue again (e.g. to move from it), apply `std::move`.

</details>

---

## Related
- [Move Semantics & the Move Constructor](02-Move-Semantics-and-Move-Constructor.md)
- [std::move](05-std-move.md)
- [References](../02-Basic-Language-Facilities/06-References.md)
- [The const Qualifier](../02-Basic-Language-Facilities/07-const-Qualifier.md)
