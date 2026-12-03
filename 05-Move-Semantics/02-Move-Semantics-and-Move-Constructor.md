---
tags: [cpp, cpp/move-semantics, cpp/cpp11]
aliases: [Move semantics, Move constructor, Copy semantics, Stealing resources, noexcept move]
course: "05 - Move Semantics"
videos: "2. Move Semantics – Basics · 3. Move Semantics – Implementation"
---

# Move Semantics & the Move Constructor (C++11)

> [!TIP]
> **TL;DR**: Copying an object that owns heap memory means allocating and copying (a **deep copy**): expensive. When the source is a **temporary** that's about to be destroyed, that work is wasted. **Move semantics** instead **steals** the source's resource: copy its pointer, then set the source's pointer to `nullptr` so its destructor frees nothing. A **move constructor** `Integer(Integer&& obj)` is chosen automatically for rvalues. Mark it `noexcept`, or containers like `std::vector` will still copy.

**Contents**
1. The problem: copying temporaries
2. Copy semantics vs move semantics, in memory
3. Writing the move constructor
4. Seeing it run
5. `noexcept`: why it matters

---

## Part 1: The problem: copying temporaries

```cpp
Integer Add(const Integer& a, const Integer& b) {
    Integer temp;
    temp.SetValue(a.GetValue() + b.GetValue());
    return temp;                  // returned by value → a copy of temp is made for the caller
}

a.SetValue(Add(a, b).GetValue());
```

`temp` dies right after `return`. Its copy is a temporary that dies at the end of the statement. Yet with only a copy constructor, each of those copies **allocates new memory and copies the value**, only for the original to be freed immediately after.

---

## Part 2: Copy semantics vs move semantics, in memory

The object: `v` (a plain value) and `ptr` (owns a heap block).

### Copy (deep copy): source stays usable

```
 obj1                         heap                 obj2 (new)
┌──────────────┐            ┌──────┐             ┌──────────────┐
│ v   = 3      │ ── copy ─► │      │             │ v   = 3      │
│ ptr = 0xA0 ──┼──────────► │  5   │ 0xA0        │ ptr = 0xB0 ──┼──► ┌──────┐
└──────────────┘            └──────┘             └──────────────┘    │  5   │ 0xB0  ← NEW allocation
                                                                     └──────┘        + copy of data
```

### Move: source is about to die, take its resource

```
 BEFORE                                         AFTER
 obj1 (temporary)          heap                 obj1 (temporary)         obj2 (new)
┌──────────────┐         ┌──────┐              ┌──────────────┐         ┌──────────────┐
│ v   = 3      │         │  5   │ 0xA0         │ v   = 3      │         │ v   = 3      │
│ ptr = 0xA0 ──┼───────► └──────┘              │ ptr = nullptr│         │ ptr = 0xA0 ──┼──► ┌──────┐
└──────────────┘                               └──────────────┘         └──────────────┘    │  5   │
                                                 its destructor: delete nullptr → nothing   └──────┘
                                                                                             same block,
                                                                                             no allocation
```

Step 1 is just a **shallow copy** of the pointer. Step 2, **nulling the source**, is what makes it safe: otherwise both destructors would free `0xA0` (the double free from the [Rule of 3](../04-Classes-and-Objects/05-Copy-Constructor-and-Rule-of-3.md) note).

| | Copy | Move |
|---|---|---|
| Source after the operation | unchanged | valid but "empty" (here: null pointer) |
| New allocation | ✅ | ❌ |
| Copies the data | ✅ (all of it) | ❌ (only the pointer) |
| Cost | proportional to the data size | constant, a few instructions |
| Used for | lvalues (source still needed) | rvalues (source about to die) |

---

## Part 3: Writing the move constructor

```cpp
class Integer {
    int* m_pInt;
public:
    Integer(const Integer& obj) {             // copy constructor: lvalues
        std::cout << "Integer(const Integer&)\n";
        m_pInt = new int(*obj.m_pInt);        // deep copy
    }
    Integer(Integer&& obj) noexcept {         // move constructor: rvalues
        std::cout << "Integer(Integer&&)\n";
        m_pInt = obj.m_pInt;                  // ① steal the resource
        obj.m_pInt = nullptr;                 // ② leave the source empty but valid
    }
    ~Integer() { delete m_pInt; }             // delete nullptr is a safe no-op
};
```

- The parameter is `Integer&&` (not `const`: we must modify the source to null its pointer).
- Overload resolution does the choosing: rvalue argument → move constructor; lvalue → copy constructor ([previous note](01-Lvalues-Rvalues-and-Rvalue-References.md)).
- After a move, the source must still be **destructible and assignable**. The standard library's rule for its own types: "valid but unspecified state".
- The matching **move assignment operator** (`Integer& operator=(Integer&&)`) is covered in [Section 06](../06-Operator-Overloading/README.md).

---

## Part 4: Seeing it run

`Integer a(1), b(3); a.SetValue(Add(a, b).GetValue());`, measured with GCC:

```
 with -fno-elide-constructors          default (elision on)
 Integer(int)          a               Integer(int)      a
 Integer(int)          b               Integer(int)      b
 Integer()             temp            Integer()         temp (built directly in the caller's slot)
 Integer(Integer&&)    returned copy   ~Integer() ...
 ~Integer() ...
```

- The course first shows `Integer(const Integer&)` at the return (before writing the move constructor). After adding it, the same line becomes `Integer(Integer&&)`: no allocation.
- With default settings the compiler removes even the move (**copy elision / NRVO**), so you may not see it. See [Copy Elision](04-Copy-Elision.md). Moves matter wherever elision can't apply: `std::move`, containers, assignment, swapping, returning one of several objects.

---

## Part 5: `noexcept`: why it matters

When a `std::vector` grows, it must transfer elements to a new buffer. If a **move** throws halfway, the old buffer is already partly gutted and the vector can't restore itself. So the vector **only moves if the move constructor is `noexcept`**; otherwise it copies (safe, slow). Measured:

```cpp
struct A { A(A&&)          { } };    // move without noexcept
struct B { B(B&&) noexcept { } };    // move with noexcept

// push_back that triggers a reallocation, existing elements transferred:
A grow: move copy copy               ← the 2 old elements were COPIED
B grow: move move move               ← the 2 old elements were MOVED
```

> [!IMPORTANT]
> Mark move constructors and move assignment operators **`noexcept`** (they usually just swap pointers and can't fail). The course's implementation omits it; the version above includes it.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Forgetting to null the source → double free | `obj.m_pInt = nullptr;` |
| `const Integer&&` parameter | Can't modify the source → useless; use `Integer&&` |
| Move constructor without `noexcept` | Add `noexcept`, or containers copy instead |
| Reading a moved-from object as if it still had its value | Only destroy, assign or reinitialize it |
| Writing a move constructor for a class with no resources | Not needed: the generated one (member-wise move) is enough |

## Summary

- Deep copying temporaries wastes allocations.
- Move = shallow-copy the resource handle, then reset the source.
- Move constructor `T(T&&) noexcept` is chosen automatically for rvalues.
- Moved-from objects must stay destructible/assignable.
- `noexcept` lets `std::vector` move instead of copy on growth.

---

## Check yourself

<details>
<summary>1. Why is the parameter <code>Integer&&</code> and not <code>const Integer&&</code>?</summary>

The move constructor must modify the source (set its pointer to null). A const parameter would forbid that.

</details>

<details>
<summary>2. What happens if the move constructor doesn't set <code>obj.m_pInt = nullptr</code>?</summary>

Both objects own the same block; when the temporary dies it frees it, leaving the new object dangling, and later a double free.

</details>

<details>
<summary>3. Is moving an <code>int</code> faster than copying it?</summary>

No. For types without external resources, a move is the same as a copy. Moves help when an object owns something (heap memory, file handle) that can be transferred by copying a handle.

</details>

## Interview questions

<details>
<summary>What is move semantics?</summary>

Transferring resources from an object that's no longer needed (an rvalue) to another object instead of duplicating them. Implemented by move constructors and move assignment operators taking `T&&`, which copy the resource handles and leave the source in a valid, empty state. It makes returning, passing and storing large objects cheap.

</details>

<details>
<summary>What state is a moved-from object in?</summary>

Valid but unspecified (for standard library types): you can destroy it, assign a new value to it, or call functions without preconditions (like `clear()`), but you shouldn't rely on its value. For your own types, you define it; usually "empty".

</details>

<details>
<summary>Why should move constructors be <code>noexcept</code>?</summary>

Standard containers provide the strong exception guarantee on reallocation. They only use moves if the move constructor can't throw (`std::move_if_noexcept`); otherwise they copy. A `noexcept` move lets them move, which is much faster.

</details>

<details>
<summary>When does the compiler call the move constructor instead of the copy constructor?</summary>

When the source is an rvalue: a temporary, a function returning by value (if not elided), an expression cast with `std::move`, or a local variable in a `return` statement (implicitly treated as an rvalue).

</details>

---

## Related
- [Lvalues, Rvalues & Rvalue References](01-Lvalues-Rvalues-and-Rvalue-References.md)
- [Rule of 5 & Rule of 0](03-Rule-of-5-and-Rule-of-0.md)
- [Copy Elision](04-Copy-Elision.md)
- [std::move](05-std-move.md)
