---
tags: [cpp, cpp/memory, cpp/smart-pointers]
aliases: [shared_ptr, std::shared_ptr, Shared ownership, Reference counting, Control block, use_count]
course: "07 - Memory Management Part II"
videos: "3. Sharing Pointers · 4. Sharing std::unique_ptr · 5. std::shared_ptr"
---

# `std::shared_ptr`

> [!TIP]
> **TL;DR**: When several objects need the same object and none of them is *the* owner, use `std::shared_ptr<T>`. It's **copyable**: each copy increments a **reference count** stored in a heap **control block**, each destruction decrements it, and the object is deleted when the count reaches **0** (the last owner leaves). A `shared_ptr` is two pointers (16 bytes: object + control block), and counting uses atomic operations. A `unique_ptr` can't be shared: moving it into the first sharer leaves the original empty. Start with `unique_ptr`; switch to `shared_ptr` when the compiler tells you you're copying.

**Contents**
1. The problem: a project shared by employees
2. Why `unique_ptr` can't do it
3. `shared_ptr`: shared ownership
4. In memory: the control block
5. The reference count, traced
6. The API and the cost

---

## Part 1: The problem: a project shared by employees

```
  Project ◄─────┬─────────┬─────────┐
               e1        e2        e3      several employees work on ONE project
```

```cpp
class Project {
    std::string m_Name;
public:
    void SetName(const std::string& name) { m_Name = name; }
    void ShowProjectDetails() const { std::cout << "[Project Name] " << m_Name << '\n'; }
};

class Employee {
    Project* m_pProject{};
public:
    void SetProject(Project* prj) { m_pProject = prj; }   // employees can change projects
    const Project* GetProject() const { return m_pProject; }
};

Project* prj = new Project{};
prj->SetName("Video Decoder");
Employee* e1 = new Employee{};  e1->SetProject(prj);
Employee* e2 = new Employee{};  e2->SetProject(prj);
// ...
delete e1; delete e2; delete prj;     // manual
```

Who deletes the project? Not `~Employee()`: the employee doesn't **own** it, other employees still use it. The code that created it must delete it, after every employee is done. That's hard to get right in real programs.

---

## Part 2: Why `unique_ptr` can't do it

Replacing `Project*` with `std::unique_ptr<Project>`:

```cpp
void Employee::SetProject(std::unique_ptr<Project>& prj) {
    m_pProject = prj;               // ❌ error: use of deleted function (copy assignment)
    m_pProject = std::move(prj);    // compiles...
}

auto prj = std::make_unique<Project>();
prj->SetName("Video Decoder");
e1->SetProject(prj);   // prj's object MOVED into e1 → prj is now EMPTY
e2->SetProject(prj);   // e2 gets an empty pointer
prj->ShowProjectDetails();   // 💥 crash: prj is null
```

```
 after e1->SetProject(prj):
 prj:  nullptr                   e1.m_pProject ──► Project{"Video Decoder"}
 e2.m_pProject: nullptr
```

A `unique_ptr` can only be **handed over**, never **shared**. The compiler pointing at copies of a `unique_ptr` is the signal that you need shared ownership.

---

## Part 3: `shared_ptr`: shared ownership

```cpp
class Employee {
    std::shared_ptr<Project> m_pProject{};
public:
    void SetProject(const std::shared_ptr<Project>& prj) { m_pProject = prj; }  // COPY: count +1
    const std::shared_ptr<Project>& GetProject() const { return m_pProject; }
};

auto prj = std::make_shared<Project>();
prj->SetName("Video Decoder");
auto e1 = std::make_shared<Employee>();  e1->SetProject(prj);
auto e2 = std::make_shared<Employee>();  e2->SetProject(prj);
auto e3 = std::make_shared<Employee>();  e3->SetProject(prj);
prj->ShowProjectDetails();     // ✅ still valid
std::cout << prj.use_count();  // 4: prj + 3 employees
// no delete anywhere
```

Don't `std::move` a `shared_ptr` you want to keep using: moving empties it, like `unique_ptr`.

---

## Part 4: In memory: the control block

```
   STACK                                  HEAP
 ┌───────────────────────────┐          ┌────────────────────────────────┐
 │ prj (shared_ptr, 16 bytes)│          │ CONTROL BLOCK                  │
 │   obj  ───────────────────┼───┐      │   strong count (use_count) = 4 │
 │   ctrl ───────────────────┼──►│      │   weak count               = 0 │
 └───────────────────────────┘   │      │   deleter, ...                 │
  e1.m_pProject ─ obj, ctrl ─────┤      ├────────────────────────────────┤
  e2.m_pProject ─ obj, ctrl ─────┤  └──►│ Project{"Video Decoder"}       │
  e3.m_pProject ─ obj, ctrl ─────┘      └────────────────────────────────┘
```

- `sizeof(std::shared_ptr<T>)` = **16** on 64-bit (measured): a pointer to the object + a pointer to the control block.
- The **control block** is shared by all copies and holds:
  - **strong count**: number of `shared_ptr` owners. Reaching 0 → the **object** is deleted.
  - **weak count**: number of [`weak_ptr`](03-weak_ptr-and-Circular-References.md) observers. When both reach 0, the **control block** is freed.
- `std::shared_ptr<Project> p(new Project)` makes **two** heap allocations (object, then a 24-byte control block); `std::make_shared` makes **one** (measured in [make functions](05-make_unique-and-make_shared.md)).

---

## Part 5: The reference count, traced

```cpp
{
    auto prj = std::make_shared<Project>();   // (1)
    {
        auto e1 = std::make_shared<Employee>();
        e1->SetProject(prj);                  // (2)
        auto copy = prj;                      // (3)
    }                                         // (4) e1 and copy destroyed
    prj.reset();                              // (5)
}
```

| Step | Owners | Strong count | Project |
|---|---|---|---|
| (1) | `prj` | 1 | alive |
| (2) copy into `e1->m_pProject` | `prj`, e1's member | 2 | alive |
| (3) `copy` | + `copy` | 3 | alive |
| (4) `copy` dies, `e1` dies (its member dies with it) | `prj` | 1 | alive |
| (5) `prj.reset()` | — | **0** | **deleted** |

- **Copy** a `shared_ptr` → count + 1 (the object isn't copied).
- **Destroy / reset / reassign** one → count − 1; if 0 → delete the object.
- **Move** one → count unchanged (one owner left, one arrived).

---

## Part 6: The API and the cost

Same pointer-like interface as `unique_ptr`:

```cpp
if (p) { ... }                  // owns something?
p->ShowProjectDetails();
p.get();                        // raw pointer, ownership unchanged
p.use_count();                  // current strong count (for debugging only)
p.reset();                      // this owner leaves: count -1, delete if 0
p.reset(new Project{});         // leave the old, become first owner of a new one
p = nullptr;                    // same as reset()
```

### Cost
- 16 bytes per `shared_ptr` + a control block per object.
- The count is changed with **atomic** instructions so it stays correct across threads: slower than a plain increment. Don't copy `shared_ptr`s needlessly:

```cpp
void Show(std::shared_ptr<Project> p);          // ❌ copy: atomic +1 on entry, -1 on exit
void Show(const std::shared_ptr<Project>& p);   // OK: no counting
void Show(const Project& p);                    // ✅ best if Show doesn't care about ownership
```

- Only the **count** is thread-safe; the **object** isn't. Two threads modifying the `Project` still need a mutex.

<details>
<summary><b>Extra: more pitfalls and conversions</b></summary>

**Two `shared_ptr`s created from the same raw pointer** each create their own control block, and each deletes the object:

```cpp
Project* raw = new Project;
std::shared_ptr<Project> a(raw);
std::shared_ptr<Project> b(raw);   // ❌ second control block → double delete later
auto c = a;                        // ✅ the right way to share
```

**A `shared_ptr` to `this`** inside a member function has the same problem. Inherit `std::enable_shared_from_this<T>` and call `shared_from_this()` (only valid if the object is already owned by a `shared_ptr`).

**`unique_ptr` → `shared_ptr` works, not the reverse:**

```cpp
std::unique_ptr<Project> u = std::make_unique<Project>();
std::shared_ptr<Project> s = std::move(u);   // ✅ one owner → shared owners
```

That's why factories usually return `unique_ptr`: callers can still convert.

</details>

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| `std::move`-ing a `shared_ptr` you still need | Copy it (or pass by `const&`) |
| Creating two `shared_ptr`s from one raw pointer | Create once (`make_shared`), then copy |
| `shared_ptr` everywhere "to be safe" | Default to `unique_ptr` |
| Passing `shared_ptr` by value just to read the object | `const T&` |
| Two objects holding `shared_ptr`s to each other | Leak: see [weak_ptr & cycles](03-weak_ptr-and-Circular-References.md) |

## Summary

- `shared_ptr`: copyable, reference-counted shared ownership; deleted when the last owner goes.
- 16 bytes (object + control block pointers); control block holds strong and weak counts.
- Copy +1, destroy/reset −1, move unchanged.
- Counting is atomic (thread-safe count, not thread-safe object) and costs time.
- If you can't decide: `unique_ptr` first; the compiler will complain if you need sharing.

---

## Check yourself

<details>
<summary>1. A project is set into 3 employees and <code>prj</code> is then reset. Is the project deleted?</summary>

No. The count goes from 4 to 3; it's deleted when the last employee releases it.

</details>

<details>
<summary>2. Why did the <code>unique_ptr</code> version crash on <code>prj->ShowProjectDetails()</code>?</summary>

`SetProject` moved the object out of `prj` into the first employee, leaving `prj` null; dereferencing a null pointer crashes.

</details>

<details>
<summary>3. What's in the control block?</summary>

The strong (owner) count, the weak count, and the deleter/allocator (and, with `make_shared`, the object itself).

</details>

## Interview questions

<details>
<summary>How does <code>shared_ptr</code> work internally?</summary>

Each `shared_ptr` holds a pointer to the object and a pointer to a shared control block containing a strong count, a weak count and the deleter. Copying increments the strong count atomically, destruction decrements it; at zero the deleter destroys the object. The control block is freed when both counts are zero.

</details>

<details>
<summary>When would you use <code>shared_ptr</code> instead of <code>unique_ptr</code>?</summary>

When an object's lifetime must be extended by several independent owners and no single owner clearly outlives the others: shared resources, caches, objects passed to asynchronous callbacks or threads. Otherwise use `unique_ptr`.

</details>

<details>
<summary>Is <code>shared_ptr</code> thread-safe?</summary>

The reference count is: copying and destroying different `shared_ptr` instances to the same object from different threads is safe. Accessing the same `shared_ptr` instance from several threads (one writing) isn't (use `std::atomic<std::shared_ptr>` in C++20), and the pointed-to object needs its own synchronization.

</details>

<details>
<summary>What happens if you create two <code>shared_ptr</code>s from the same raw pointer?</summary>

Two independent control blocks with count 1 each; both eventually delete the same object: double delete, undefined behavior. Create the first with `make_shared` and copy it, or use `enable_shared_from_this` for `this`.

</details>

---

## Related
- [unique_ptr](01-unique_ptr.md)
- [weak_ptr & Circular References](03-weak_ptr-and-Circular-References.md)
- [make_unique & make_shared](05-make_unique-and-make_shared.md)
