---
tags: [cpp, cpp/oop, cpp/internals]
aliases: [Multiple inheritance, Diamond problem, Diamond inheritance, Virtual inheritance, Virtual base class]
course: "09 - Object Oriented Programming"
videos: "14. Multiple (Diamond) Inheritance"
---

# Multiple & Diamond Inheritance, Virtual Inheritance

> [!TIP]
> **TL;DR**: A class can inherit from several classes (**multiple inheritance**). If two parents share a grandparent (**diamond**), normal inheritance gives the child **two copies** of the grandparent: its constructor runs twice and its members become ambiguous. **Virtual inheritance** (`class B : virtual public A`) makes all paths share **one** copy. The **most-derived** class then constructs that shared base, first. Cost: extra hidden pointers and indirect access.

**Contents**
1. Multiple inheritance (two parents)
2. The diamond problem
3. The fix: virtual inheritance
4. How it works in memory
5. Who constructs the shared base
6. Summary

The course's example is a stream library:

```
            ┌──────────┐
            │  Stream  │   file name, common stream operations
            └──────────┘
             ▲        ▲
   ┌──────────────┐  ┌─────────────┐
   │ OutputStream │  │ InputStream │   writing / reading
   └──────────────┘  └─────────────┘
             ▲        ▲
            ┌──────────┐
            │ IOStream │   reading AND writing
            └──────────┘
```

---

## Part 1: Multiple inheritance (two parents)

### ① Syntax

```cpp
class IOStream : public OutputStream, public InputStream { ... };
```

The child gets the members of **both** parents. Base parts are laid out one after another, in the order they're listed.

### ② First problem: name clash
If both parents have a member with the same name, using it is ambiguous:

```cpp
io.Flush();                    // ❌ ambiguous if both parents have Flush()
io.OutputStream::Flush();      // ✅ name the parent explicitly
```

Better: give `IOStream` its own `Flush()` that decides once (for example, calling both).

Multiple inheritance from **unrelated** classes, especially interfaces, works fine. The real trouble starts with a shared grandparent.

---

## Part 2: The diamond problem

```cpp
class Stream {
    std::string fileName;
public:
    Stream(const std::string& f) : fileName(f) { std::cout << "Stream()\n"; }
    ~Stream() { std::cout << "~Stream()\n"; }
    const std::string& GetFileName() const { return fileName; }
};

class OutputStream : public Stream {
    std::ostream& out;
public:
    OutputStream(std::ostream& o, const std::string& f) : Stream(f), out(o) {
        std::cout << "OutputStream()\n";
    }
    // operator<< for writing...
};

class InputStream : public Stream {
    std::istream& in;
public:
    InputStream(std::istream& i, const std::string& f) : Stream(f), in(i) {
        std::cout << "InputStream()\n";
    }
    // operator>> for reading...
};

class IOStream : public OutputStream, public InputStream {
public:
    IOStream(const std::string& f)
        : OutputStream(std::cout, f), InputStream(std::cin, f) {
        std::cout << "IOStream()\n";
    }
};
```

### What you meant vs what you got

```
   What you meant                      What C++ builds

        ┌────────┐                ┌────────┐      ┌────────┐
        │ Stream │                │ Stream │      │ Stream │
        └────────┘                └────────┘      └────────┘
         ▲      ▲                     ▲               ▲
  ┌────────┐ ┌───────┐          ┌──────────┐     ┌─────────┐
  │ Output │ │ Input │          │  Output  │     │  Input  │
  └────────┘ └───────┘          └──────────┘     └─────────┘
         ▲      ▲                       ▲         ▲
       ┌──────────┐                    ┌──────────┐
       │ IOStream │                    │ IOStream │
       └──────────┘                    └──────────┘
```

Normal inheritance means "I contain a full copy of my parent". Each parent contains a `Stream`, so `IOStream` contains **two**.

### In memory (GCC/Clang 64-bit, 80 bytes)

```
 IOStream
 offset
   0 ┌──────────────────────────┐ ┐
     │ fileName  (Stream #1)    │ │ OutputStream part
  32 │ out                      │ │
  40 ├──────────────────────────┤ ┘ ┐
     │ fileName  (Stream #2)    │   │ InputStream part
  72 │ in                       │   │
  80 └──────────────────────────┘   ┘
```

### The problems

**① The constructor runs twice:**

```
Stream()
OutputStream()
Stream()          ← again!
InputStream()
IOStream()
```

If `Stream()` opened the file, it's now opened twice: undefined results.

**② Members are ambiguous:**

```cpp
io.GetFileName();              // ❌ error: request for member 'GetFileName' is ambiguous
                               //    (MSVC: ambiguous access of 'GetFileName')
```

**③ The two copies can disagree:** changing one copy's file name leaves the other unchanged. One stream, two names.

**④ It can't be treated as one `Stream`:**

```cpp
Stream* s = &io;               // ❌ ambiguous: which Stream part?
```

Qualifying every access (`io.OutputStream::GetFileName()`) silences the compiler but doesn't fix the design. We want **one** `Stream`.

---

## Part 3: The fix: virtual inheritance

Add `virtual` where the **middle** classes inherit from the shared base:

```cpp
class OutputStream : virtual public Stream { ... };
class InputStream  : virtual public Stream { ... };
class IOStream     : public OutputStream, public InputStream { ... };   // unchanged
```

`virtual public Stream` means: *"I need a Stream, but if other classes in the final object also need one, we share a single copy."* The middle classes must agree to share **in advance**; the keyword goes on them, not on `IOStream`.

Compiling now gives a new error:

```
error: no matching function for call to 'Stream::Stream()'
(MSVC: 'Stream': no appropriate default constructor available)
```

because with virtual inheritance **`IOStream` itself** must construct the `Stream` (Part 5):

```cpp
IOStream(const std::string& f)
    : Stream(f),                              // ← the most-derived class builds the shared base
      OutputStream(std::cout, f),
      InputStream(std::cin, f) {
    std::cout << "IOStream()\n";
}
```

Output:

```
Stream()          ← once
OutputStream()
InputStream()
IOStream()
```

All four problems are gone: one constructor call, `io.GetFileName()` is unambiguous, one file name, and `Stream* s = &io;` works.

---

## Part 4: How it works in memory

### The compiler's new problem
Where is the `Stream` part relative to the `OutputStream` part? It depends on the object:

```
 standalone OutputStream (48 bytes)       IOStream (64 bytes)
 offset                                   offset
   0 ┌────────────────────┐                 0 ┌────────────────────┐ ┐
     │ hidden pointer     │                   │ hidden pointer #1  │ │ OutputStream
   8 │ out                │                 8 │ out                │ │ part
  16 ├────────────────────┤                16 ├────────────────────┤ ┘ ┐
     │ fileName (Stream)  │                   │ hidden pointer #2  │   │ InputStream
  48 └────────────────────┘                24 │ in                 │   │ part
                                           32 ├────────────────────┤   ┘
     Stream at +16 from OutputStream          │ fileName (Stream)  │ ← the ONE shared Stream
                                           64 └────────────────────┘
                                              Stream at +32 from OutputStream part
                                              Stream at +16 from InputStream part
```

| Starting from | Distance to the `Stream` part |
|---|---|
| a standalone `OutputStream` | **+16** |
| the `OutputStream` part of an `IOStream` | **+32** |
| the `InputStream` part of an `IOStream` | **+16** |

A function like `void Log(OutputStream& os) { os.GetFileName(); }` is compiled **once** but must work for both cases. A fixed offset is impossible.

### The solution: look up the offset at runtime
Each part that inherits virtually gets a **hidden pointer** to a table holding the **offset to the shared base**:

```
 IOStream @ 0x7000
 0x7000 ┌────────────────────┐        table for "OutputStream inside IOStream"
        │ hidden ptr #1 ─────┼──────► ┌───────────────────────┐
        │ out                │        │ Stream offset = +32   │
        ├────────────────────┤        └───────────────────────┘
 0x7010 │ hidden ptr #2 ─────┼──────► ┌───────────────────────┐
        │ in                 │        │ Stream offset = +16   │   0x7010 + 16 = 0x7020
        ├────────────────────┤        └───────────────────────┘
 0x7020 │ fileName           │ ◄── both parts reach the SAME Stream
        └────────────────────┘
```

`os.GetFileName()` through an `OutputStream&` then does: read the hidden pointer → read the offset → add it → that's the `Stream` part → call `GetFileName` on it. The same compiled code works for standalone and embedded `OutputStream`s, because **each object carries its own map** to its shared base.

> [!NOTE]
> The course says the virtual pointer "points to the instance of Stream". More precisely it points to a **table of offsets**, not to the Stream itself. MSVC calls it the *virtual base pointer* (`vbptr`) pointing to a `vbtable`; GCC/Clang store the offset in the regular vtable and use the normal vptr. Same idea.

### The price

| | Non-virtual diamond | Virtual inheritance |
|---|---|---|
| Copies of `Stream` | 2 | **1** |
| `sizeof(IOStream)` (64-bit) | 80 | 64 here (saves a 32-byte string, adds two 8-byte pointers) |
| Access to `Stream` members through a parent | direct, fixed offset | **indirect** (load pointer, load offset, add) |
| Downcast from `Stream*` | `static_cast` allowed | `static_cast` **not allowed**; needs `dynamic_cast` (and a polymorphic `Stream`) |

Use virtual inheritance only where a diamond really exists.

---

## Part 5: Who constructs the shared base

### The problem
`OutputStream` calls `Stream(f)` and `InputStream` calls `Stream(f)`. There's only one `Stream`. Which call wins?

### The rule
With virtual inheritance, **the most-derived class** (the one actually being created) constructs the virtual base, **before anything else**. The middle classes' calls to `Stream(...)` are **skipped** when they're part of a bigger object.

```
 IOStream io("data.txt");

 1. Stream(f)               ← called by IOStream, FIRST (virtual bases first)
 2. OutputStream(...)       ← its Stream(f) call is skipped
 3. InputStream(...)        ← its Stream(f) call is skipped
 4. IOStream body
```

Destruction is the reverse, and `~Stream()` runs once, last:

```
~IOStream()
~InputStream()
~OutputStream()
~Stream()
```

The middle classes' calls are **not** always ignored: create an `OutputStream` on its own, and it is the most-derived class, so its `Stream(f)` call is used.

If the most-derived class doesn't call the virtual base's constructor, the **default** constructor is used, and if there isn't one, it's a compile error (the error we hit in Part 3). That forces you to decide.

<details>
<summary><b>Real scenario: the standard library does exactly this</b></summary>

`std::iostream` is a real diamond with virtual inheritance:

```cpp
class basic_ios { ... };                                      // shared state: stream buffer, flags
class basic_istream : virtual public basic_ios { ... };
class basic_ostream : virtual public basic_ios { ... };
class basic_iostream : public basic_istream, public basic_ostream { ... };
```

A `std::fstream` opened for reading and writing has **one** stream buffer and **one** set of error flags, shared by its reading and writing sides.

</details>

<details>
<summary><b>Design note: avoiding the diamond</b></summary>

- **Interfaces** (only pure virtual functions, no data) can be inherited many times without problems: there's no data to duplicate ([Abstract Classes & Interfaces](10-Abstract-Classes-and-Interfaces.md)).
- **Composition** often fits better: an `IOStream` that *has* a reader and a writer sharing one file object.
- Use virtual inheritance when the shared base really holds state that must exist once.

</details>

---

## Part 6: Summary

| Stage | Problem | Cause | Solution |
|---|---|---|---|
| Two parents | name clash | both parents have the member | qualify (`A::f()`) or define it in the child |
| Diamond | constructor twice, ambiguous members, two copies, ambiguous upcast | each parent contains its own copy of the grandparent | `virtual` inheritance in the middle classes |
| Virtual inheritance | shared base at a different offset in different objects | no fixed layout possible | hidden pointer → table with the offset |
| Construction | two parents want to construct the shared base | only one copy exists | the most-derived class constructs it, first |

---

## Check yourself

<details>
<summary>1. Where does the <code>virtual</code> keyword go to fix the Stream diamond?</summary>

On the middle classes: `class OutputStream : virtual public Stream` and `class InputStream : virtual public Stream`. Not on `IOStream`.

</details>

<details>
<summary>2. With virtual inheritance, <code>OutputStream</code>'s constructor calls <code>Stream("a.txt")</code> and <code>IOStream</code>'s calls <code>Stream("b.txt")</code>. What's the file name of an <code>IOStream</code>?</summary>

`"b.txt"`. The most-derived class constructs the virtual base; the call in `OutputStream` is skipped.

</details>

<details>
<summary>3. Why can't the compiler use a fixed offset to reach a virtual base?</summary>

The virtual base's position relative to the middle class differs between a standalone middle-class object and one embedded in a larger object. Code compiled once must handle both, so the offset is stored per object and read at runtime.

</details>

## Interview questions

<details>
<summary>What is the diamond problem?</summary>

When a class inherits from two classes that both inherit from a common base, normal inheritance gives it two separate copies of that base. The base constructor runs twice, accessing base members is ambiguous, the copies can diverge, and converting to the base type is ambiguous.

</details>

<details>
<summary>How does virtual inheritance solve it, and how is it implemented?</summary>

Declaring the middle classes with `virtual public Base` makes all virtual-inheritance paths share a single base subobject. Since its position relative to each middle class varies, each middle part stores a hidden pointer to a table containing the offset to the shared base (vbptr/vbtable on MSVC, the vtable on GCC/Clang); accessing the base goes through that offset.

</details>

<details>
<summary>Who calls the constructor of a virtual base class?</summary>

The most-derived class, before any non-virtual bases are constructed. Calls to the virtual base's constructor in intermediate classes are ignored when they're part of a more-derived object. If the most-derived class doesn't call it explicitly, the default constructor is used.

</details>

<details>
<summary>What does virtual inheritance cost?</summary>

Extra hidden pointers in objects, indirect access to virtual-base members through an offset lookup, more complex construction rules, and `static_cast` from the virtual base to a derived class is not allowed (`dynamic_cast` is needed).

</details>

<details>
<summary>Give a real example of virtual inheritance.</summary>

The standard iostreams: `basic_istream` and `basic_ostream` both inherit virtually from `basic_ios`, and `basic_iostream` inherits from both, so a read/write stream has one buffer and one set of state flags.

</details>

---

## Related
- [Inheritance & Composition](01-Inheritance-and-Composition.md)
- [Constructors & Destructors in Inheritance](03-Constructors-and-Destructors-in-Inheritance.md)
- [The Virtual Mechanism: vtable & vptr](05-Virtual-Mechanism-vtable-and-vptr.md)
- [Abstract Classes & Interfaces](10-Abstract-Classes-and-Interfaces.md)
