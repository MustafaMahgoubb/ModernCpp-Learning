---
tags: [cpp, cpp/move-semantics]
aliases: [Copy elision, RVO, NRVO, Return value optimization, Named return value optimization, Guaranteed copy elision, -fno-elide-constructors]
course: "05 - Move Semantics"
videos: "5. Copy Elision"
---

# Copy Elision (RVO & NRVO)

> [!TIP]
> **TL;DR**: **Copy elision** means the compiler **builds the object directly in its final location**, skipping the temporary and the copy/move that would otherwise happen. Cases: initializing from a temporary (`Integer a = 3;`), **RVO** (returning a temporary: `return Integer(x);`) and **NRVO** (returning a named local: `return temp;`). Since **C++17**, elision of temporaries (RVO) is **guaranteed**, even if the class can't be copied or moved; NRVO is still optional but done by all major compilers in optimized builds. Result: returning objects by value is cheap. Write `return local;`, never `return std::move(local);`.

**Contents**
1. The problem: temporaries everywhere
2. What elision does
3. The three cases, measured
4. C++17: guaranteed copy elision
5. What it means for your code

The class logs every constructor call; the full `Integer` (Rule of 5) is from the [previous notes](02-Move-Semantics-and-Move-Constructor.md).

---

## Part 1: The problem: temporaries everywhere

On paper, these lines create extra objects:

```cpp
Integer a = 3;                 // build a temporary Integer(3), then copy/move it into a

Integer Add(int x, int y) {
    Integer temp(x + y);       // build temp
    return temp;               // copy/move temp into the return value
}
Integer b = Add(3, 5);         // copy/move the return value into b
```

Up to three constructions for one value, and three destructions.

---

## Part 2: What elision does

> **elide** (verb): to omit, leave out. **Elision** (noun): the act of omitting.

The compiler **omits** the intermediate objects and constructs the value **directly in the destination's memory**:

```
 WITHOUT elision                                 WITH elision

 Add's frame          main's frame               Add's frame        main's frame
┌─────────────┐     ┌──────────────┐            ┌─────────────┐    ┌──────────────┐
│ temp        │─mv─►│ return slot  │─mv─► b     │             │    │ b            │ ← temp is built
└─────────────┘     └──────────────┘            └─────────────┘    └──────────────┘   right HERE
 3 objects, 2 moves                              1 object, 0 moves
```

The caller passes the address of `b` to `Add` (a hidden pointer, much like `this`), and `Add` constructs `temp` at that address.

---

## Part 3: The three cases, measured

```cpp
Integer a = 3;                                                     // ① init from temporary
Integer Add(int x, int y)    { Integer temp(x + y); return temp; } // ② NRVO (named)
Integer AddRVO(int x, int y) { return Integer(x + y); }            // ③ RVO (unnamed)
```

GCC's `-fno-elide-constructors` flag turns optional elision off (Visual Studio can't, which is why the course switches to Linux). Measured output, destructor lines removed:

| Case | C++11, no elision | C++11, default | C++17, no elision | C++17, default |
|---|---|---|---|---|
| ① `Integer a = 3;` | `Integer(int)` `Integer(Integer&&)` | `Integer(int)` | `Integer(int)` | `Integer(int)` |
| ② NRVO `return temp;` | `Integer(int)` `Integer(Integer&&)` `Integer(Integer&&)` | `Integer(int)` | `Integer(int)` `Integer(Integer&&)` | `Integer(int)` |
| ③ RVO `return Integer(...)` | `Integer(int)` `Integer(Integer&&)` `Integer(Integer&&)` | `Integer(int)` | `Integer(int)` | `Integer(int)` |

What the table shows:
- By default, all three need only **one constructor call**.
- Without elision, **moves** appear (not copies) because `Integer` has a move constructor, and the returned local is treated as an rvalue. The course calls this "move elision" when the omitted operation is a move.
- In **C++17**, cases ① and ③ stay at one call **even with elision disabled**: that's guaranteed elision. Only ② (NRVO) can still be turned off.

> [!NOTE]
> The course runs this on a pre-C++17 standard and observes Visual Studio's Debug build doing NRVO-free returns (a move for `temp`) while Release elides everything. Behavior in Debug builds depends on the compiler; Release builds of all major compilers perform NRVO in simple cases.

---

## Part 4: C++17: guaranteed copy elision

Before C++17, elision was an **optional optimization**: the copy/move constructor still had to **exist and be accessible**, even if never called. C++17 changed the rules: a prvalue (temporary) used to initialize an object of the same type **is never materialized as a separate object**. There is no copy/move to elide, so none is needed:

```cpp
struct NoMove {
    NoMove(int) {}
    NoMove(const NoMove&) = delete;
    NoMove(NoMove&&) = delete;
};
NoMove Make() { return NoMove(3); }

NoMove a = NoMove(3);    // C++14: ❌ error: use of deleted function 'NoMove::NoMove(NoMove&&)'
NoMove b = Make();       // C++17: ✅ compiles, no copy or move involved
```

This lets factory functions return non-copyable, non-movable types (e.g. objects containing `std::mutex` or `std::atomic`).

| | Before C++17 | C++17 and later |
|---|---|---|
| RVO / init from temporary | optional, copy/move ctor must exist | **guaranteed**, no ctor needed |
| NRVO | optional | still optional (but universal in practice) |

---

## Part 5: What it means for your code

1. **Return objects by value.** Don't use output parameters (`void Add(int, int, Integer& out)`) for performance; elision (or at worst a move) makes by-value returns cheap.
2. **Don't write `return std::move(local);`.** It turns the return expression into an rvalue reference, which **disables NRVO** and forces a move. Plain `return local;` is elided, and if not, the local is moved automatically. (GCC warns: `-Wpessimizing-move`.)
3. **Prefer `return T(...);`** (RVO, guaranteed) over creating a named local when you just build and return.
4. **Don't rely on side effects in copy/move constructors** (logging, counting): they may or may not run.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| `return std::move(local);` | `return local;` |
| Output parameters "for speed" | Return by value |
| Counting on copy-constructor side effects | Elision may remove them |
| NRVO with several possible return objects (`if (x) return a; else return b;`) | Elision often impossible → a move happens; that's fine if moves are cheap |

## Summary

- Elision = build the object in its final place, skipping temporaries and their copies/moves.
- RVO (unnamed temporary) and initialization from temporaries: guaranteed since C++17.
- NRVO (named local): optional, done by all major optimizing compilers.
- Return by value; never `std::move` a returned local.

---

## Check yourself

<details>
<summary>1. With C++17 and default flags, how many constructors run for <code>Integer b = Add(3, 5);</code> (NRVO version)?</summary>

One: `Integer(int)` for `temp`, built directly in `b`.

</details>

<details>
<summary>2. Why does <code>return std::move(temp);</code> make things slower?</summary>

NRVO only applies when returning a local variable by name. `std::move(temp)` is an expression of type `Integer&&`, so the compiler must move-construct the return value: one extra move.

</details>

<details>
<summary>3. Can a function return a type whose copy and move constructors are deleted?</summary>

Since C++17, yes, if it returns a prvalue (`return T(...)`); guaranteed elision means no copy/move is needed. Returning a named local of such a type still doesn't compile.

</details>

## Interview questions

<details>
<summary>What is copy elision? RVO vs NRVO?</summary>

An optimization (mandatory in some cases since C++17) where the compiler constructs an object directly in its destination, omitting intermediate copies/moves. RVO: returning an unnamed temporary (`return T(args);`), guaranteed in C++17. NRVO: returning a named local variable, permitted but not required.

</details>

<details>
<summary>What changed in C++17 regarding copy elision?</summary>

Prvalues are no longer materialized as temporaries when they initialize an object of the same type: they directly initialize the target. So RVO and initialization from temporaries are guaranteed, and the type doesn't need an accessible copy or move constructor.

</details>

<details>
<summary>If NRVO doesn't happen, is the returned local copied?</summary>

No, if the type is movable: a local variable in a return statement is treated as an rvalue first, so the move constructor is used. Only if it isn't movable is it copied.

</details>

<details>
<summary>Why shouldn't constructors have important side effects?</summary>

Copy/move constructors may be elided, so side effects (logging, counters, resource registration) may not happen, and whether they do depends on the compiler, flags and standard version.

</details>

---

## Related
- [Move Semantics & the Move Constructor](02-Move-Semantics-and-Move-Constructor.md)
- [std::move](05-std-move.md)
- [Rule of 5 & Rule of 0](03-Rule-of-5-and-Rule-of-0.md)
