---
tags: [cpp, cpp/classes]
aliases: [this pointer, this, const member functions, const objects, mutable]
course: "04 - Classes & Objects"
videos: "6. this Pointer · 7. Constant Member Functions"
---

# The `this` Pointer & `const` Member Functions

> [!TIP]
> **TL;DR**: Every (non-static) member function receives a hidden parameter, **`this`**: the address of the object it was called on. That's how one shared function body works on many objects; `speed++` really means `this->speed++`. Use `this` explicitly to disambiguate names, pass the current object (`*this`), or return it for chaining. A **`const` member function** (`void Dashboard() const;`) makes `this` a pointer to const, so it can't modify members; `const` objects can call only `const` functions. Mark every function that doesn't change the object `const`.

**Contents**
1. The problem: one function, many objects
2. The hidden parameter, in memory and assembly
3. When to write `this` explicitly
4. `const` member functions
5. `const` objects

---

## Part 1: The problem: one function, many objects

```cpp
Car car1, car2;
car1.Accelerate();
car2.Accelerate();
```

There's only **one** `Car::Accelerate` in the program (objects don't contain functions: see [Classes](01-OOP-Principles-Classes-and-Structs.md)). How does it know which car's `speed` to change?

---

## Part 2: The hidden parameter, in memory and assembly

The compiler passes the object's address as an extra, invisible argument:

```cpp
// what you write                      // what the compiler effectively does
void Car::Accelerate() {               void Car_Accelerate(Car* const this) {
    speed++;                               this->speed++;
}                                      }
car1.Accelerate();                     Car_Accelerate(&car1);
car2.Accelerate();                     Car_Accelerate(&car2);
```

```
 car1 @ 0x1000          car2 @ 0x2000            Car::Accelerate (one copy)
┌─────────────┐        ┌─────────────┐          ┌──────────────────────────┐
│ speed = 1   │        │ speed = 0   │          │ this->speed++            │
└─────────────┘        └─────────────┘          └──────────────────────────┘
 car1.Accelerate() → this = 0x1000 → modifies car1
 car2.Accelerate() → this = 0x2000 → modifies car2
```

Real GCC x86-64 output for `void Accelerate() { speed++; }` (`-O0`):

```asm
_ZN3Car10AccelerateEv:
    mov  QWORD PTR -8[rbp], rdi    ; save 'this' (arrives in rdi, the 1st argument register)
    mov  rax, QWORD PTR -8[rbp]    ; rax = this
    mov  eax, DWORD PTR [rax]      ; eax = this->speed
    lea  edx, 1[rax]               ; edx = speed + 1
    mov  rax, QWORD PTR -8[rbp]
    mov  DWORD PTR [rax], edx      ; this->speed = edx
```

> [!NOTE]
> The course shows 32-bit MSVC, where `this` is passed in the **`ecx`** register (the `thiscall` convention: `lea ecx, [car]` before each call). On 64-bit Linux it's simply the first argument, in **`rdi`**; on ARM64, `x0`.

`this` is a **prvalue**: you can't assign to it (`this = nullptr;` is an error). [Static member functions](04-Static-Members.md) have no `this` at all.

---

## Part 3: When to write `this` explicitly

Usually never: `speed` already means `this->speed`. Three cases need it:

### ① A parameter hides a member

```cpp
void Car::AddPassengers(int passengers) {
    passengers = passengers;          // ❌ assigns the parameter to itself
    this->passengers = passengers;    // ✅ member = parameter
}
```

(Many codebases avoid the problem by naming members `m_passengers` or `passengers_`.)

### ② Passing the current object to another function

```cpp
void Foo(const Car& car);

void Car::Accelerate() {
    ...
    Foo(*this);        // this is a pointer; *this is the object
}
```

### ③ Returning the current object (chaining)

```cpp
class Car {
public:
    Car& SetFuel(float f)  { fuel = f;  return *this; }
    Car& SetSpeed(float s) { speed = s; return *this; }
};

car.SetFuel(10).SetSpeed(60);     // each call returns the same car
```

The assignment operator and prefix `++` return `*this` the same way ([Section 06](../06-Operator-Overloading/README.md)).

---

## Part 4: `const` member functions

### ① What it is
`const` after the parameter list, in **both** declaration and definition:

```cpp
class Car {
public:
    void Dashboard() const;           // promises not to modify the object
};

void Car::Dashboard() const {
    std::cout << fuel << " " << speed << "\n";
    speed = 0;                        // ❌ error: assignment of member 'Car::speed' in read-only object
}
```

### ② How it works: `const` applies to `*this`

```
 normal member function:   this is  Car* const        → *this modifiable
 const member function:    this is  const Car* const  → *this read-only
```

Since every member access is `this->member`, all members become read-only inside. For the same reason, a `const` function can call only other `const` member functions (they're called through the `const` `this`).

### ③ Rule
**Mark every member function that doesn't modify the object as `const`**: getters, printers, calculations.

<details>
<summary><b>Extra: <code>mutable</code> and overloading on <code>const</code></b></summary>

`mutable` members may change even in `const` functions. Use it for internal details that don't affect the object's observable state (caches, mutexes, counters):

```cpp
class Sensor {
    mutable int readCount = 0;
    mutable std::mutex mtx;
public:
    float Read() const {
        std::lock_guard<std::mutex> lock(mtx);   // locking modifies the mutex
        ++readCount;
        return value;
    }
};
```

A function can be overloaded on `const`; the compiler picks by the object's constness:

```cpp
class Buffer {
public:
    char&       At(int i)       { return data[i]; }   // non-const objects: writable
    const char& At(int i) const { return data[i]; }   // const objects: read-only
};
```

That's how `std::vector::operator[]` returns a modifiable element for a normal vector and a read-only one for a `const` vector.

</details>

---

## Part 5: `const` objects

```cpp
const Car car;          // (needs a constructor that initializes it)
car.Accelerate();       // ❌ error: passing 'const Car' as 'this' argument discards qualifiers
car.Dashboard();        // ✅ only if Dashboard() is const
```

You meet `const` objects constantly through **`const` references**:

```cpp
void Print(const Car& car) {
    car.Dashboard();    // compiles only if Dashboard() is a const member function
}
```

If you forget `const` on read-only functions, your class becomes unusable with `const Car&`, which is how most functions receive objects.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Parameter with the same name as a member, assigned to itself | `this->x = x;` or rename |
| Read-only member function without `const` → can't be called on `const&` | Add `const` (declaration and definition) |
| `const` in the declaration but not the definition | It must be in both: they're different signatures |
| Using `mutable` to cheat on real state | Only for caches, locks, counters |

## Summary

- `this` = address of the calling object, passed invisibly (`rdi` on x86-64, `ecx` on 32-bit MSVC).
- Use it explicitly for name conflicts, passing `*this`, and returning `*this`.
- `const` member function → `this` points to const → no modification, only `const` calls.
- `const` objects / `const&` can only call `const` member functions.

---

## Check yourself

<details>
<summary>1. What's the type of <code>this</code> inside <code>void Car::Dashboard() const</code>?</summary>

`const Car*` (a prvalue that can't be reassigned).

</details>

<details>
<summary>2. <code>GetSpeed()</code> isn't marked <code>const</code>. Why does <code>void Show(const Car& c) { c.GetSpeed(); }</code> fail?</summary>

`c` is const, so `this` would be `const Car*`, but a non-const member function needs a `Car*`. Discarding `const` isn't allowed.

</details>

<details>
<summary>3. Can a const member function modify a member through a pointer member, like <code>*ptr = 5;</code>?</summary>

Yes. `const` makes the pointer member itself const (`int* const`), not what it points to. The compiler allows it, though it may break the logical constness of the object.

</details>

## Interview questions

<details>
<summary>What is the <code>this</code> pointer?</summary>

A hidden parameter of every non-static member function holding the address of the object the function was called on. Member accesses use it implicitly. Its type is `X*` (or `const X*` in const member functions) and it can't be reassigned. Static member functions don't have it.

</details>

<details>
<summary>What is a const member function? Why use it?</summary>

A member function declared with `const` after its parameters; inside it `this` points to const, so it can't modify non-mutable members or call non-const members. It documents that the function is read-only and is required for calling the function on const objects or through const references.

</details>

<details>
<summary>What does <code>mutable</code> do?</summary>

Allows a data member to be modified even inside const member functions or in const objects. Used for implementation details that don't change the object's logical state: caches, lazy evaluation, mutexes, statistics.

</details>

<details>
<summary>Why return <code>*this</code> by reference from setters or <code>operator=</code>?</summary>

To allow chaining (`a.SetX(1).SetY(2)`, `a = b = c`) without copying the object.

</details>

---

## Related
- [OOP Principles, Classes & Structs](01-OOP-Principles-Classes-and-Structs.md)
- [Static Members](04-Static-Members.md)
- [The const Qualifier](../02-Basic-Language-Facilities/07-const-Qualifier.md)
