---
tags: [cpp, cpp/operators]
aliases: [Global operator overloads, Non-member operators, operator<<, operator>>, Insertion operator, Extraction operator, Function call operator, operator(), Function objects, Functors, friend]
course: "06 - Operator Overloading"
videos: "3. Operator Overloading – Part III (Global Overloads) · 4. Operator Overloading – Part IV (Friend Keyword)"
---

# Global Overloads, Stream Operators, `operator()` & `friend`

> [!TIP]
> **TL;DR**: A member operator needs **your object on the left**. So `a + 5` can be a member, but `5 + a` must be a **global** function: `operator+(int, const Integer&)`. The same applies to `std::cout << a`: the left operand is `std::ostream`, a class you can't edit, so `operator<<` is global, takes `std::ostream&` and returns it for chaining (likewise `operator>>` with `std::istream&`). `operator()` makes an object callable like a function: a **function object** (functor). A global operator that needs private members can be declared a **`friend`**: use sparingly, since it bypasses encapsulation.

**Contents**
1. The problem: primitive on the left
2. Global operator functions
3. `operator<<` and `operator>>`
4. `operator()`: function objects
5. `friend`

---

## Part 1: The problem: primitive on the left

```cpp
Integer a(1);
Integer sum1 = a + 5;   // ✅ a.operator+(Integer(5)): 5 converted via Integer(int)
Integer sum2 = 5 + a;   // ❌ error: no match for 'operator+' (operand types are 'int' and 'Integer')
```

`a + 5` works because `a` is on the left (it calls the member) and `5` is converted to an `Integer` through the constructor `Integer(int)` ([Type Conversions](06-Type-Conversions.md)). For `5 + a`, the compiler would need `5.operator+(a)`, and `int` has no member functions.

> **Rule:** if the **first operand** can be a primitive (or a class you don't own), the operator must be a **global function**.

---

## Part 2: Global operator functions

```cpp
Integer operator+(int x, const Integer& y) {
    Integer temp;
    temp.SetValue(x + y.GetValue());
    return temp;
}

Integer sum2 = 5 + a;     // ✅ operator+(5, a)
```

All operands are explicit parameters: two for a binary operator.

---

## Part 3: `operator<<` and `operator>>`

### Printing directly

```cpp
std::cout << sum.GetValue();   // works
std::cout << sum;              // ❌ error: no match for 'operator<<' (std::ostream and Integer)
```

`operator<<` for `int`, `double`, `char*`... is defined by the standard library. For `Integer`, write one. It can't be a member of `std::ostream` (not your class), and as a member of `Integer` it would require `sum << std::cout`. So: **global**.

```cpp
std::ostream& operator<<(std::ostream& out, const Integer& a) {
    out << a.GetValue();
    return out;                  // return the stream for chaining
}

std::cout << sum << std::endl;
```

- `std::ostream&` **not const**: writing changes the stream's state.
- **Returned by reference**: it's the caller's stream, not a local. Streams can't be copied anyway.

### How chaining works

```
 std::cout << sum << std::endl;

 ((std::cout << sum) << std::endl)
   operator<<(std::cout, sum)    → returns std::cout
   std::cout << std::endl        → the library's operator for manipulators
```

### Reading directly

```cpp
std::istream& operator>>(std::istream& input, Integer& a) {   // Integer& NOT const: we modify it
    int x;
    input >> x;
    a.SetValue(x);
    return input;
}

Integer a;
std::cin >> a;
std::cout << a;
```

---

## Part 4: `operator()`: function objects

Overloading the **function call operator** makes an object callable with `()` syntax:

```cpp
class Integer {
public:
    void operator()() const {               // any parameters and return type you like
        std::cout << *m_pInt << std::endl;
    }
};

Integer a(7);
a();          // looks like a function call → a.operator()() → prints 7
```

`operator()` can take any number of parameters and can be overloaded. Objects with it are called **function objects** or **functors**. Unlike plain functions they can **hold state** between calls:

```cpp
struct Counter {
    int count = 0;
    void operator()(int value) { if (value > 50) ++count; }
};

Counter c;
for (int v : {10, 60, 70}) c(v);
std::cout << c.count;     // 2
```

They're used heavily as callbacks for STL algorithms (custom comparisons, predicates); covered with templates and lambdas later in the course. A lambda is a compiler-generated functor.

---

## Part 5: `friend`

### ① The problem
A global operator can only use the class's **public** interface. Without `SetValue`, `operator>>` can't set the value:

```cpp
std::istream& operator>>(std::istream& input, Integer& a) {
    int x;
    input >> x;
    *a.m_pInt = x;     // ❌ error: 'int* Integer::m_pInt' is private within this context
    return input;
}
```

### ② The fix: declare it a friend inside the class

```cpp
class Integer {
    int* m_pInt;
public:
    friend std::istream& operator>>(std::istream& input, Integer& a);   // grants access
};
```

- The `friend` declaration goes **inside** the class (any section; access modifiers don't apply to it).
- Without the `friend` keyword, that declaration would declare a **member** function instead.
- A friend isn't a member: no `this`, called like a normal function.

### ③ Friend classes

```cpp
class Integer {
    friend class Printer;    // every member function of Printer can access Integer's privates
};
```

### ④ Use with care
`friend` breaks encapsulation: the class can no longer change its private members without affecting the friends. The course's advice: use friends only as a **last resort**. Typical legitimate uses: stream operators and symmetric binary operators that need internals, or tightly coupled helper classes (an iterator for its container, a unit test).

> [!NOTE]
> Friendship is **not inherited, not transitive, and not mutual**: a friend of `Integer` isn't a friend of classes derived from `Integer`; a friend of a friend has no access; `Integer` gets no access to `Printer`'s privates.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| `5 + a` with only a member `operator+` | Add a global `operator+(int, const Integer&)` |
| `operator<<` as a member of your class | Must be global (left operand is the stream) |
| `const std::ostream&` parameter | Non-const: writing modifies the stream |
| Not returning the stream | Return it by reference for chaining |
| `operator>>` taking `const Integer&` | Non-const: it writes into the object |
| Making everything a friend | Prefer the public interface |

## Summary

- Left operand isn't your class → the operator must be global.
- `operator<<(std::ostream&, const T&)` and `operator>>(std::istream&, T&)`: global, return the stream by reference.
- `operator()` makes callable objects (functors) that can hold state.
- `friend` gives a function or class access to private members; it breaks encapsulation, so keep it rare.

---

## Check yourself

<details>
<summary>1. Why can't <code>operator&lt;&lt;</code> for printing be a member of <code>Integer</code>?</summary>

A member operator's left operand is the object itself, so the call would have to be written `sum << std::cout`.

</details>

<details>
<summary>2. Does <code>a + 5</code> need a global function?</summary>

No. `a` is on the left, so the member `operator+` is used and `5` is converted to `Integer` through the converting constructor.

</details>

<details>
<summary>3. What's the advantage of a functor over a function pointer?</summary>

It can carry state (member variables), and its call can be inlined because its type is known at compile time.

</details>

## Interview questions

<details>
<summary>When must an operator be overloaded as a non-member function?</summary>

When the left operand isn't an object of your class: a primitive (`5 + a`), or a type you can't modify (`std::ostream` in `cout << a`). Also preferred for symmetric operators so implicit conversions work on both sides.

</details>

<details>
<summary>Which operators must be members?</summary>

`=`, `()`, `[]`, `->` (and conversion operators). They can't be global functions.

</details>

<details>
<summary>What is a friend function? Does it violate encapsulation?</summary>

A non-member function declared with `friend` inside a class, giving it access to private and protected members. It does weaken encapsulation, since it depends on internals, but in a controlled way decided by the class author. Common uses: stream operators and operators needing internal access.

</details>

<details>
<summary>What is a function object (functor)?</summary>

An object of a class that overloads `operator()`, so it can be called like a function. Functors can hold state and be passed to algorithms; since their type is known at compile time, calls are easily inlined. Lambdas are compiler-generated functors.

</details>

---

## Related
- [Operator Overloading Basics](01-Operator-Overloading-Basics.md)
- [Type Conversions](06-Type-Conversions.md)
- [Operator Overloading Rules](05-Operator-Overloading-Rules.md)
- [Primitive Types & Basic I/O](../02-Basic-Language-Facilities/02-Primitive-Types-Variables-and-IO.md)
