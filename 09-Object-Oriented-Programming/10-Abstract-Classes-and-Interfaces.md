---
tags: [cpp, cpp/oop]
aliases: [Abstract class, Pure virtual function, Interface, Pure specifier, "= 0"]
course: "09 - Object Oriented Programming"
videos: "13. Abstract Class"
---

# Abstract Classes & Interfaces

> [!TIP]
> **TL;DR**: A **pure virtual function** (`virtual void f() = 0;`) has no implementation in the base and **must** be overridden. A class with at least one is **abstract**: it can't be instantiated, only used through pointers/references. An **interface** is an abstract class with only pure virtual functions (and a virtual destructor), no data: a pure **contract**. Code that depends on an interface instead of a concrete class can swap hardware, test with fakes, and accept new types without changes.

| Concept | Definition |
|---|---|
| **Pure virtual function** | virtual function with `= 0`: "derived classes **must** implement this" |
| **Abstract class** | has ≥ 1 pure virtual function; can't create objects of it |
| **Interface** | abstract class with **only** pure virtual functions, no data |

**Contents**
1. The problem
2. Pure virtual functions
3. Abstract classes
4. Interfaces
5. Real scenarios
6. Pitfalls

---

## Part 1: The problem

The course's document hierarchy: `Document` has a virtual `Serialize()` that children override to save their data.

```cpp
class Document {
public:
    virtual void Serialize(float version) { std::cout << "Document::Serialize\n"; }
    virtual ~Document() = default;
};

class Text : public Document {
public:
    void Serialize(float version) override { std::cout << "Text::Serialize\n"; }
};

class XML : public Document {
    // forgot to override Serialize
};

void Write(Document* doc) { doc->Serialize(1.1f); }

XML xml;
Write(&xml);     // "Document::Serialize" → the XML data is NOT saved
```

Two problems:
1. **The client can't tell** anything went wrong. It called `Serialize()` and got a default that doesn't know XML.
2. **Children aren't forced** to override. Forgetting compiles fine.

Also: what would a plain `Document` object even mean? It has nothing to serialize.

---

## Part 2: Pure virtual functions

### ① What it is
Replace the body with `= 0` (the **pure specifier**):

```cpp
class Document {
public:
    virtual void Serialize(float version) = 0;   // pure virtual
    virtual ~Document() = default;
};
```

Meaning: *"Every document can serialize, but `Document` itself has no implementation. Each child must provide one."*

### ② Effect

```cpp
XML xml;     // ❌ error: cannot declare variable 'xml' to be of abstract type 'XML'
             //    (MSVC: 'XML': cannot instantiate abstract class)
```

Both problems become **compile errors**. Fix `XML`:

```cpp
class XML : public Document {
public:
    void Serialize(float version) override { std::cout << "XML::Serialize\n"; }
};
Write(&xml);     // "XML::Serialize" ✅
```

### ③ In memory
The class still gets a vtable **slot** for the function, but it holds a special error handler instead of a real function: `__cxa_pure_virtual` (GCC/Clang) or `_purecall` (MSVC), which aborts the program.

```
 Document's vtable                        XML's vtable
┌───────────────────────────────────┐    ┌───────────────────────────────┐
│ Serialize → __cxa_pure_virtual ⚠ │    │ Serialize → XML::Serialize ✅ │
│ ~Document                         │    │ ~XML                          │
└───────────────────────────────────┘    └───────────────────────────────┘
```

> [!NOTE]
> The course says pure virtual functions "do not have an entry in the vtable but still define the layout". In practice the **slot exists** (that's how the layout is defined) and points to the error handler. Normal code can never reach it, because no object of an abstract type can exist. The one exception is shown in Pitfalls.

A pure virtual function costs **nothing extra**: it's a normal virtual function plus the rule "you must override it".

---

## Part 3: Abstract classes

### ① Rules
- A class with **at least one** pure virtual function is **abstract**.
- ❌ You can't create objects of it: `Document d;`, `new Document` don't compile.
- ✅ You can have **pointers and references** to it, pointing at any child object.
- ✅ It can have **anything else**: data members, constructors, normal functions, other virtual functions, static members.
- A child that doesn't override **every** pure virtual function is **also abstract**.

### ② Example: shared code + required parts

```cpp
class Document {
protected:
    std::string fileName;
    int version = 1;
public:
    explicit Document(std::string name) : fileName(std::move(name)) {}
    virtual ~Document() = default;

    virtual void Serialize(float version) = 0;    // differs per format → pure virtual
    virtual void Print() const { std::cout << fileName << "\n"; }   // default, may override
    const std::string& GetName() const { return fileName; }          // same for all
};
```

**What goes where:**
- Behavior that **differs** per type, with no sensible default → pure virtual
- Behavior with a **sensible default** → virtual with a body
- Behavior that's the **same** for all → normal function
- Data every type has → member of the abstract class

### ③ Layered completion

```cpp
class Device {
public:
    virtual void Init() = 0;
    virtual void Shutdown() = 0;
    virtual ~Device() = default;
};
class Motor : public Device {
public:
    void Init() override { }             // Shutdown still missing → Motor is abstract
};
class StepperMotor : public Motor {
public:
    void Shutdown() override { }         // everything implemented → concrete
};

Motor m;          // ❌ abstract
StepperMotor s;   // ✅
```

---

## Part 4: Interfaces

### ① What it is
C++ has no `interface` keyword. By convention, an **interface** is an abstract class with:
- **only** pure virtual functions,
- **no** data members,
- a **public virtual destructor**.

```cpp
class ISerializable {                       // the "I" prefix is a common convention
public:
    virtual ~ISerializable() = default;
    virtual void Serialize(float version) = 0;
    virtual void Deserialize(float version) = 0;
};
```

It describes **what** a type can do, never **how**. Through pure virtual functions it creates a **contract** with clients: any object behind an `ISerializable*` is guaranteed to implement these operations.

### ② In memory: an interface adds only a vptr

```
 XML object (implements ISerializable)
┌──────────────────────────┐
│ vptr → XML's vtable      │  ← the only thing the interface adds
├──────────────────────────┤
│ XML's own data           │
└──────────────────────────┘
```

### ③ Several interfaces: the safe kind of multiple inheritance
Interfaces have **no data**, so implementing several can't duplicate members (the [diamond problem](11-Multiple-and-Diamond-Inheritance.md) is about shared *data*):

```cpp
class IPrintable { public: virtual void Print() const = 0; virtual ~IPrintable() = default; };

class XML : public ISerializable, public IPrintable {
public:
    void Serialize(float) override   { }
    void Deserialize(float) override { }
    void Print() const override      { }
};
```

### Comparison

| | Concrete class | Abstract class | Interface |
|---|---|---|---|
| Pure virtual functions | none | at least 1 | all |
| Data members | ✅ | ✅ | ❌ |
| Functions with code | ✅ | ✅ | ❌ (except the destructor) |
| Create objects | ✅ | ❌ | ❌ |
| Purpose | a real thing | partial base with shared code | pure contract |

---

## Part 5: Real scenarios

The core idea: **code depends on the contract, not on a concrete class.**

### Hardware abstraction + testing without hardware

```cpp
class ITempSensor {
public:
    virtual ~ITempSensor() = default;
    virtual float ReadCelsius() = 0;
};

class Tmp117Sensor : public ITempSensor {        // real chip over I2C
    int i2cFd;
public:
    explicit Tmp117Sensor(int fd) : i2cFd(fd) {}
    float ReadCelsius() override {
        int16_t raw = ReadRegister(i2cFd, 0x00);
        return raw * 0.0078125f;                 // TMP117: 7.8125 m°C per bit
    }
};

class FakeTempSensor : public ITempSensor {      // for unit tests on a PC
    float value;
public:
    explicit FakeTempSensor(float v) : value(v) {}
    float ReadCelsius() override { return value; }
};

class FanController {                            // knows nothing about I2C
    ITempSensor& sensor;
public:
    explicit FanController(ITempSensor& s) : sensor(s) {}
    bool ShouldRunFan() { return sensor.ReadCelsius() > 70.0f; }
};

FakeTempSensor hot(85.0f);
assert(FanController(hot).ShouldRunFan());       // tested in milliseconds, no board needed
```

```
              ┌───────────────┐
              │ FanController │
              └───────┬───────┘
                      │ depends only on
              ┌───────▼───────┐
              │  ITempSensor  │
              └───────┬───────┘
         ┌────────────┼────────────┐
  ┌──────────────┐ ┌──────────┐ ┌────────────────┐
  │ Tmp117Sensor │ │NtcSensor │ │ FakeTempSensor │
  └──────────────┘ └──────────┘ └────────────────┘
```

A new sensor chip = one new class. `FanController` doesn't change.

<details>
<summary><b>More scenarios: plugins, callbacks, fixed procedures, real-world APIs</b></summary>

**Handling many devices uniformly:**

```cpp
class IDevice {
public:
    virtual ~IDevice() = default;
    virtual bool Init() = 0;
    virtual const char* Name() const = 0;
};

std::vector<std::unique_ptr<IDevice>> devices;   // CanBus, Display, Camera...
for (auto& d : devices)
    if (!d->Init()) std::cout << d->Name() << " failed\n";
```

**Callbacks (observer pattern):** the module that receives the speed from CAN doesn't know who listens.

```cpp
class ISpeedListener {
public:
    virtual ~ISpeedListener() = default;
    virtual void OnSpeedChanged(int kmh) = 0;
};

class VehicleData {
    std::vector<ISpeedListener*> listeners;
public:
    void Subscribe(ISpeedListener* l) { listeners.push_back(l); }
    void OnCanFrame(int kmh) { for (auto* l : listeners) l->OnSpeedChanged(kmh); }
};
// ClusterDisplay and SpeedWarning each implement ISpeedListener
```

**Fixed procedure, variable steps (template method):** an *abstract class* (not a pure interface) fixes the order; children fill in the steps.

```cpp
class Peripheral {
public:
    virtual ~Peripheral() = default;
    bool Start() {                   // NOT virtual: nobody can change the order
        PowerOn();
        return Configure() && SelfTest();
    }
protected:
    void PowerOn() { /* same for all */ }
    virtual bool Configure() = 0;
    virtual bool SelfTest()  = 0;
};
```

**You've seen these in real systems:**
- Linux kernel: `struct file_operations` is a hand-written interface in C (a table of function pointers each driver fills in).
- Android HAL/AIDL: the framework talks to interfaces like `IVehicle`; vendors implement them.
- Qt: `QAbstractItemModel` is an abstract class; implement `rowCount()`, `data()`... and any view can show your data.

</details>

---

## Pitfalls

**1. Forgetting the virtual destructor in an interface** → deleting through `ITempSensor*` skips the real destructor ([note 06](06-Virtual-Destructor.md)).

**2. Calling a pure virtual function during construction/destruction:**

```cpp
class Document {
public:
    Document() { Init(); }
    void Init() { Serialize(1.0f); }        // indirect call, so the compiler can't warn
    virtual void Serialize(float) = 0;
};
class Text : public Document { void Serialize(float) override {} };

Text t;
```

```
pure virtual method called
terminate called without an active exception
Aborted
```

While `Document()` runs, the vptr points to **`Document`'s** vtable, so the call reaches the `__cxa_pure_virtual` slot. This is the only way to hit that slot.

**3. Missing `override`** → a typo creates a new function, the class stays abstract, and the error message points at the place you create the object, not the typo. Always use `override`.

<details>
<summary><b>Extra: a pure virtual function can have a body</b></summary>

The function stays pure (the class stays abstract, children must override), but children can call the base version explicitly:

```cpp
class Document {
public:
    virtual void Serialize(float version) = 0;
};
void Document::Serialize(float version) {          // defined outside the class
    std::cout << "[header v" << version << "] ";
}

class Text : public Document {
public:
    void Serialize(float version) override {
        Document::Serialize(version);              // reuse the default part
        std::cout << "text data\n";
    }
};
```

Not common. The main use is a **pure virtual destructor** (`virtual ~Base() = 0;`), which **must** have a body because every derived destructor calls it.

</details>

---

## Summary

- `= 0` makes a virtual function **pure**: no implementation, must be overridden.
- ≥ 1 pure virtual function → **abstract**: no objects, only pointers/references; may still have data and code.
- Only pure virtual functions, no data, virtual destructor → **interface**: a contract.
- Depend on interfaces to swap implementations, test with fakes, and add types without changing callers.

---

## Check yourself

<details>
<summary>1. A child overrides 2 of its base's 3 pure virtual functions. Can you create it?</summary>

No, it's still abstract. All pure virtual functions must be overridden somewhere in the chain before a class is concrete.

</details>

<details>
<summary>2. Can an abstract class have a constructor? Why would it?</summary>

Yes. It can't be called to create a standalone object, but derived constructors call it to initialize the abstract class's data members.

</details>

<details>
<summary>3. What's the difference between an abstract class and an interface?</summary>

An abstract class can have data and implemented functions (shared code). An interface (by convention) has only pure virtual functions and a virtual destructor: no data, no implementation.

</details>

## Interview questions

<details>
<summary>What is a pure virtual function? What is an abstract class?</summary>

A pure virtual function is declared with `= 0` and has no required implementation in its class; derived classes must override it. A class with at least one pure virtual function (declared or inherited and not overridden) is abstract: it can't be instantiated, but pointers and references to it can refer to derived objects.

</details>

<details>
<summary>How do you create an interface in C++?</summary>

An abstract class with only public pure virtual functions, no data members, and a public virtual (usually defaulted) destructor. Classes implement it with public inheritance and `override`.

</details>

<details>
<summary>Can a pure virtual function have an implementation?</summary>

Yes. Define it outside the class. The class stays abstract and derived classes must still override, but they can call it with a qualified name (`Base::f()`). A pure virtual destructor must always have a definition.

</details>

<details>
<summary>What happens if a pure virtual function is called?</summary>

Normally impossible, because no object of an abstract type exists. It can happen during construction or destruction of the base (via an indirect call), when the vptr points to the base vtable: the slot holds `__cxa_pure_virtual`/`_purecall`, which terminates the program with "pure virtual method called".

</details>

<details>
<summary>Why use interfaces? Give a practical example.</summary>

To decouple code from concrete implementations (dependency inversion). Example: business logic depends on `ITempSensor`; production uses an I2C driver, tests use a fake, and replacing the sensor chip only means adding a class. Same idea for plugins, callbacks/listeners and hardware abstraction layers.

</details>

<details>
<summary>Abstract class vs interface: when to use which?</summary>

Interface when implementations share nothing but the operations (HAL, callbacks, mocks). Abstract class when they also share data, helper code, or a fixed procedure (template method). An abstract class constrains children more; an interface allows a class to implement several contracts safely.

</details>

---

## Related
- [Virtual Functions & Polymorphism](04-Virtual-Functions-and-Polymorphism.md)
- [The Virtual Mechanism: vtable & vptr](05-Virtual-Mechanism-vtable-and-vptr.md)
- [Virtual Destructor](06-Virtual-Destructor.md)
- [Multiple & Diamond Inheritance](11-Multiple-and-Diamond-Inheritance.md)
