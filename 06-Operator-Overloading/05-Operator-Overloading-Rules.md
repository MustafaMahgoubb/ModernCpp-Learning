---
tags: [cpp, cpp/operators]
aliases: [Operator overloading rules, Non-overloadable operators, Short-circuit evaluation, operator&&]
course: "06 - Operator Overloading"
videos: "7. Operator Overloading – Part VII (Rules)"
---

# Operator Overloading Rules

> [!TIP]
> **TL;DR**: Overloading changes what an operator **does**, never how it's **parsed**: precedence, associativity and number of operands stay fixed. Overloaded `&&`, `||` and `,` **lose short-circuiting** (they become function calls that evaluate both sides). Operator functions are non-static (except `new`/`delete`, which are implicitly static). At least one operand must be a user-defined type. A primitive left operand → global function. `.` `.*` `::` `?:` `sizeof` and the named casts can't be overloaded. No new operators can be invented. Keep the conventional meaning.

**Contents**
1. The basic behavior never changes
2. Non-static, except `new` and `delete`
3. At least one user-defined operand
4. Primitive on the left → global function
5. Operators you can't overload
6. No new operators
7. Keep the conventional meaning

Examples use a small 2D vector type:

```cpp
class Vec2 {
public:
    int x, y;
    Vec2(int x = 0, int y = 0) : x(x), y(y) {}
};
```

---

## Part 1: The basic behavior never changes

### ① Precedence
`*` still binds tighter than `+` for your type:

```cpp
Vec2 operator+(const Vec2& a, const Vec2& b) { return {a.x + b.x, a.y + b.y}; }
Vec2 operator*(const Vec2& a, int k)         { return {a.x * k, a.y * k}; }

Vec2 a{1, 2}, b{3, 4};
Vec2 r = a + b * 2;     // a + (b * 2) = {7, 10}, NOT (a + b) * 2
```

### ② Number of operands (arity)
A binary operator stays binary:

```cpp
Vec2 operator/(const Vec2&, const Vec2&, const Vec2&);   // ❌ error: too many parameters
```

Operators with both forms (`-`, `+`, `*`, `&`) can be overloaded in either or both:

```cpp
Vec2 operator-(const Vec2& a)                { return {-a.x, -a.y}; }            // unary:  -a
Vec2 operator-(const Vec2& a, const Vec2& b) { return {a.x - b.x, a.y - b.y}; }  // binary: a - b
```

### ③ Associativity (grouping)
Operators of the same kind group the same way as for built-in types: `10 - 3 - 2` is `(10 - 3) - 2`, and `a + b + c` is `operator+(operator+(a, b), c)`. Your function can't change that.

### ④ ⚠️ Short-circuiting is lost for `&&`, `||` and `,`
The built-in `&&` is **lazy**: if the left side is `false`, the right side **isn't evaluated**:

```cpp
int* p = nullptr;
if (p != nullptr && *p > 5) { }    // safe: *p is never evaluated
```

An overloaded operator is **just a function**. `a && b` becomes `operator&&(a, b)`, and a function call evaluates **all its arguments first**:

```cpp
struct Flag { bool value; };
bool operator&&(const Flag& a, const Flag& b) { return a.value && b.value; }

Flag MakeFalse() { std::cout << "MakeFalse called\n"; return {false}; }
Flag MakeTrue()  { std::cout << "MakeTrue called\n";  return {true}; }

bool r = MakeFalse() && MakeTrue();
// MakeFalse called
// MakeTrue called      ← ran although the result was already known to be false
```

Code like `ptrIsValid(p) && readValue(p)` would then call `readValue` with an invalid pointer. **Don't overload `&&`, `||` or `,`.**

> [!NOTE]
> Since C++17, overloaded operators that have a defined evaluation order for built-ins (`<<`, `>>`, `=`, `[]`, `->*`, `&&`, `||`, `,`) evaluate their operands in that same left-to-right order. But `&&` and `||` still evaluate **both** operands: short-circuiting can't be reproduced by a function.

---

## Part 2: Non-static, except `new` and `delete`

A member operator works on an object through `this`, so it can't be `static`:

```cpp
class Vec2 {
public:
    Vec2 operator+(const Vec2& o) const { return {x + o.x, y + o.y}; }   // ✅
    // static Vec2 operator+(const Vec2& o);                             // ❌
};
```

`operator new` and `operator delete` run **before** the object exists or **after** it's gone, so there's no `this`: as members they're **implicitly static**. Overload them to control allocation, e.g. a fixed pool instead of the heap (common in embedded code):

```cpp
class Message {
    static char pool[1024];
    static std::size_t used;
public:
    static void* operator new(std::size_t size) {     // 'static' implied even if omitted
        void* p = pool + used;
        used += size;
        return p;
    }
    static void operator delete(void*) noexcept { }   // pool: nothing to free individually
};

Message* m = new Message;    // uses the pool, not malloc
```

> [!NOTE]
> C++23 also allows `static operator()` and `static operator[]` (useful for stateless function objects). The course predates that.

---

## Part 3: At least one user-defined operand

You can't change what `int + int` means:

```cpp
int  operator+(int a, int b) { return a - b; }        // ❌ error: must have a class or enum parameter
Vec2 operator+(const Vec2& a, int k) { ... }          // ✅ Vec2 is user-defined
```

Applies to unary operators too: `operator-(int)` is illegal, `operator-(Vec2)` is fine.

---

## Part 4: Primitive on the left → global function

A member operator always has the object on the **left**: `a * 2` → `a.operator*(2)`. For `2 * a` the compiler would need `2.operator*(a)`, impossible for `int`:

```cpp
class Vec2 {
public:
    Vec2 operator*(int k) const { return {x * k, y * k}; }   // v * 3
};
Vec2 operator*(int k, const Vec2& v) { return v * k; }      // 3 * v: must be global

Vec2 v{1, 2};
Vec2 r1 = v * 3;   // member
Vec2 r2 = 3 * v;   // global
```

The same reason makes `operator<<` for `std::cout` global ([Global Overloads](03-Global-Overloads-Stream-Operators-and-friend.md)).

The reverse rule: **`=`, `()`, `[]`, `->`** must be **members**.

---

## Part 5: Operators you can't overload

| Operator | Name | Why it's protected |
|---|---|---|
| `.` | member access | you could never reach the object's real members again |
| `.*` | pointer-to-member access | same reason as `.` |
| `::` | scope resolution | works on names at compile time, not on values |
| `?:` | conditional (ternary) | evaluates only one branch; a function would evaluate both |
| `sizeof`, `alignof`, `typeid` | | compile-time facts about types |
| `static_cast`, `dynamic_cast`, `const_cast`, `reinterpret_cast` | named casts | the type system depends on them |

> [!NOTE]
> Two clarifications on the course's list:
> - **`#`** (and `##`) aren't C++ operators. They're **preprocessor** tokens (stringizing, token pasting), handled before compilation.
> - The named **casts** can't be overloaded, but a class **can** define **conversion operators** (`operator int()`), which `static_cast` then uses: see [Type Conversions](06-Type-Conversions.md).

`->`, `[]`, `()`, `=`, `new`/`delete`, `<<`, `>>`, `,` **can** be overloaded; that's how smart pointers, containers and functors work.

---

## Part 6: No new operators

Only operators that already exist can be overloaded:

```cpp
Vec2 operator**(const Vec2& a, int p);   // ❌ error: ** is not a C++ operator
```

`a ** 2` would even parse as `a * (*2)`. For an operation with no operator, write a named function:

```cpp
Vec2 Pow(const Vec2& a, int p);          // ✅
```

---

## Part 7: Keep the conventional meaning

The compiler won't stop you, but readers expect `+` to add:

```cpp
Inventory operator+(Inventory inv, Item i) { inv.Remove(i); return inv; }   // ❌ legal, terrible
Inventory operator+(Inventory inv, Item i) { inv.Add(i);    return inv; }   // ✅
```

Conventions to follow:

```cpp
// == and != agree
bool operator==(const Vec2& a, const Vec2& b) { return a.x == b.x && a.y == b.y; }
bool operator!=(const Vec2& a, const Vec2& b) { return !(a == b); }

// += modifies and returns *this; + returns a new object, built from +=
Vec2& Vec2::operator+=(const Vec2& o) { x += o.x; y += o.y; return *this; }
Vec2 operator+(Vec2 a, const Vec2& b) { return a += b; }

// [] gives element access; () calls; -> and * give pointer-like access
```

Test: if the meaning of `a + b` isn't obvious to someone who's never seen your class, use a named function.

---

## Summary

| Rule | In short |
|---|---|
| Behavior | precedence, arity, associativity fixed; `&&` `||` `,` lose short-circuit/sequencing semantics |
| static | operator functions non-static; `new`/`delete` implicitly static |
| Operands | at least one class/enum type |
| Placement | primitive/foreign type on the left → global; `= () [] ->` → member |
| Forbidden | `.` `.*` `::` `?:` `sizeof` `typeid` named casts |
| New operators | not possible: use named functions |
| Meaning | keep the conventional one |

---

## Check yourself

<details>
<summary>1. For <code>Vec2</code>, what does <code>a + b * c</code> compute if both operators are overloaded?</summary>

`a + (b * c)`: precedence doesn't change.

</details>

<details>
<summary>2. Why is overloading <code>&&</code> dangerous?</summary>

The overload is a function call, so both operands are always evaluated; code relying on short-circuiting (null checks, guarded calls) breaks silently.

</details>

<details>
<summary>3. Can you overload <code>operator+</code> for two <code>double</code>s?</summary>

No. At least one operand must be a class or enum type.

</details>

## Interview questions

<details>
<summary>Which operators cannot be overloaded?</summary>

`.`, `.*`, `::`, `?:`, `sizeof`, `alignof`, `typeid`, and the named casts (`static_cast` etc.). Preprocessor `#`/`##` aren't operators.

</details>

<details>
<summary>Which operators must be overloaded as member functions?</summary>

Assignment `=`, function call `()`, subscript `[]`, member access `->`, and conversion operators.

</details>

<details>
<summary>Why shouldn't you overload <code>&&</code>, <code>||</code> or the comma operator?</summary>

Their built-in versions have special evaluation rules (short-circuiting, guaranteed sequencing). Overloads are ordinary function calls: both operands are always evaluated, which breaks code that relies on short-circuiting and surprises readers.

</details>

<details>
<summary>Does operator overloading change precedence?</summary>

No. Precedence, associativity and arity are fixed by the grammar for each operator symbol; overloading only provides the implementation.

</details>

---

## Related
- [Operator Overloading Basics](01-Operator-Overloading-Basics.md)
- [Global Overloads, Stream Operators & friend](03-Global-Overloads-Stream-Operators-and-friend.md)
- [Type Conversions](06-Type-Conversions.md)
