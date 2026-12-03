---
tags: [cpp, cpp/basics, cpp/functions]
aliases: [Inline functions, inline, Macros, Function call overhead, Inlining]
course: "02 - Basic Language Facilities"
videos: "20. Inline Functions"
---

# Inline Functions vs Macros

> [!TIP]
> **TL;DR**: A function call has overhead (jump, return address, stack frame). **Macros** avoid it by text substitution, but that causes bugs: `SQUARE(val+1)` becomes `val+1*val+1`. An **inline function** asks the compiler to paste the body at the call site while keeping real function semantics (arguments evaluated once, type-checked, debuggable). `inline` is only a **request**; optimizing compilers inline small functions on their own anyway. In modern C++, `inline`'s guaranteed job is letting a function be **defined in a header** included by many files.

**Contents**
1. The cost of a function call
2. Macros: fast but dangerous
3. Inline functions
4. What really happens (assembly)
5. When the compiler won't inline
6. Macro vs inline function

---

## Part 1: The cost of a function call

```cpp
int Square(int x) { return x * x; }

int result = Square(val);
```

Calling `Square` costs more than the multiplication itself:

```
 caller                               Square
   │ put argument in place (reg/stack)
   │ save return address
   │ jump ───────────────────────────► set up stack frame
   │                                   x * x
   │ ◄──────────────────────────────── tear down frame, return
   │ continue
```

Negligible for most code, but in a hot loop running millions of times per second (trading systems, signal processing, an ISR), it adds up.

---

## Part 2: Macros: fast but dangerous

```cpp
#define SQUARE(x) x*x

int val = 5;
int r = SQUARE(val);      // → val*val           = 25  ✅
int s = SQUARE(val + 1);  // → val + 1*val + 1   = 11  ❌ expected 36
```

The **preprocessor** substitutes text before the compiler sees it, ignoring precedence. Parentheses help (`#define SQUARE(x) ((x)*(x))`) but not completely:

```cpp
int t = SQUARE(val++);    // → ((val++)*(val++)): val incremented TWICE, undefined behavior
```

Macros also have no type, no scope, no address, can't be stepped into in a debugger, and can't be member functions.

---

## Part 3: Inline functions

```cpp
inline int Square(int x) { return x * x; }

int s = Square(val + 1);  // 36 ✅
```

`inline` asks the compiler to **replace the call with the function's body**: no call overhead, like a macro, but with **function semantics**:
- `val + 1` is evaluated **once**, then passed,
- argument types are checked,
- it obeys scope and namespaces,
- it has an address (can be used through a [function pointer](12-Function-Pointers.md)),
- it can be a class member.

Inline functions are **defined in header files**, because the compiler needs the body at every call site to paste it.

---

## Part 4: What really happens (assembly)

```cpp
inline int Square(int x) { return x * x; }
int Compute(int val) { return Square(val + 1); }
```

Real GCC x86-64 output:

```asm
; g++ -O0 (no optimization, like a Debug build): NOT inlined
_Z7Computei:
    push  rbp
    mov   rbp, rsp
    ...
    add   eax, 1
    mov   edi, eax
    call  _Z6Squarei          ; ← a real call, despite 'inline'
    leave
    ret

; g++ -O2 (optimized, like a Release build): inlined
_Z7Computei:
    lea   eax, 1[rdi]         ; eax = val + 1
    imul  eax, eax            ; eax = eax * eax   ← Square's body, pasted in
    ret
```

With optimization off, nothing is inlined (the course enables "Inline Function Expansion" in Visual Studio's Debug settings to see it). With optimization on, the call disappears completely.

---

## Part 5: When the compiler won't inline

`inline` is a **request, not a command**. The compiler typically refuses when:
- the function is **large** (pasting it everywhere bloats the code),
- it's **recursive**,
- it's called through a **function pointer** (the target isn't known at compile time),
- optimization is off.

And modern compilers **inline functions that aren't marked `inline`** when they judge it beneficial (`-O2`, link-time optimization).

> [!IMPORTANT]
> **What `inline` reliably means today:** "this function may be defined in several translation units, and all definitions are the same." That exception to the One Definition Rule is what lets you put a function's body in a header included by many `.cpp` files without a *multiple definition* linker error. Functions defined inside a class body are implicitly `inline`. C++17 extends the same idea to `inline` variables.

Excessive inlining of large functions **increases binary size** (each call site gets a copy), which can hurt instruction-cache performance and matters on flash-limited microcontrollers. Keep `inline` for very small functions.

---

## Part 6: Macro vs inline function

| | Macro | Inline function |
|---|---|---|
| Expanded by | preprocessor (text) | compiler (code) |
| Argument evaluation | textual: may repeat, breaks precedence | once, like any function |
| Type checking | ❌ | ✅ |
| Scope / namespaces | ❌ | ✅ |
| Has an address | ❌ | ✅ |
| Multi-line bodies | awkward (`\` continuations) | natural |
| Class members | ❌ | ✅ |
| Debuggable | ❌ | ✅ (in non-optimized builds) |

**In C++, use inline functions (or `constexpr` functions) instead of function-like macros.** Macros remain useful for things functions can't do: include guards, conditional compilation (`#ifdef DEBUG`), `__FILE__`/`__LINE__` logging.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Function-like macros with expressions | Inline / `constexpr` function |
| Expecting `inline` to force inlining | It's a hint; check the optimized assembly |
| Non-inline function defined in a header included by several `.cpp` files | Mark it `inline` (or move the body to a `.cpp`) |
| Inlining large functions everywhere | Inline only tiny functions |

## Summary

- Calls have overhead; macros avoid it via unsafe text substitution.
- `inline` requests body substitution while keeping function semantics.
- The compiler decides: no inlining at `-O0`, and it may inline unmarked functions at `-O2`.
- `inline` reliably allows identical definitions in multiple files (headers).

---

## Check yourself

<details>
<summary>1. What does <code>#define SQUARE(x) x*x</code> produce for <code>SQUARE(2+3)</code>?</summary>

`2+3*2+3` = 11, not 25.

</details>

<details>
<summary>2. Can a recursive function be inlined?</summary>

Not fully (it would expand forever). Compilers may inline a few levels or turn tail recursion into a loop, but typically treat it as a normal call.

</details>

<details>
<summary>3. Why are inline functions defined in headers?</summary>

The compiler needs the body at each call site to substitute it, and each `.cpp` is compiled separately. `inline` also makes the repeated definitions legal for the linker.

</details>

## Interview questions

<details>
<summary>What is an inline function? Does <code>inline</code> guarantee inlining?</summary>

A function whose definition is marked `inline` (or defined in a class body), allowing it to be defined in multiple translation units and hinting that calls should be replaced by its body. It doesn't guarantee inlining: the compiler decides based on size, optimization level, recursion and whether the call is direct.

</details>

<details>
<summary>Why prefer inline functions over macros?</summary>

Inline functions evaluate arguments exactly once, are type-checked, respect scope and namespaces, can be members, have an address and can be debugged. Macros are textual, so they can evaluate arguments several times and break operator precedence.

</details>

<details>
<summary>What are the disadvantages of inlining?</summary>

Larger code (each call site gets a copy), possibly worse instruction-cache behavior, longer compile times, and any change to an inline function in a header requires recompiling every file that includes it.

</details>

<details>
<summary>Are member functions defined inside a class inline?</summary>

Yes, implicitly. That's why class definitions with function bodies can live in headers.

</details>

---

## Related
- [Functions Basics](04-Functions-Basics.md)
- [Function Pointers](12-Function-Pointers.md)
- [The const Qualifier](07-const-Qualifier.md)
