---
tags: [cpp, cpp/templates, cpp/templates/function-templates]
aliases: [function template, template deduction, template instantiation]
course: "12 - Templates"
videos: "1. Introduction to Templates; 2. Template Argument Deduction & Instantiation"
---
# Function Templates & Instantiation
> [!TIP]
> **TL;DR**: A function template is a compile-time recipe for generating functions for particular types. The compiler deduces template arguments from function arguments when possible, checks that deductions agree, then instantiates the required specialization. Templates are not runtime polymorphism: the generated code is selected and formed during compilation.

**Contents**
1. Why templates exist
2. Deduction and explicit arguments
3. Instantiation triggers
4. Rules and implementation model

## Part 1: The problem — duplicated algorithms

A `Max(int, int)`, `Max(float, float)`, and `Max(double, double)` repeat the same algorithm. Overloads work, but every supported type needs another function. A function template expresses the algorithm once and leaves the type as a parameter.

```cpp
template <typename T>
T Max(T x, T y) {
    return x > y ? x : y;
}
```

`typename T` declares a type template parameter. In this context, `class T` means the same thing. `T` is substituted with a concrete type when the compiler forms a specialization.

## Part 2: Argument deduction

For `Max(2.0f, 3.0f)`, deduction obtains `T = float`; for `Max(2, 3)`, it obtains `T = int`. The template is a pattern; the instantiated functions are distinct functions with concrete parameter and return types.

```cpp
auto a = Max(2.0f, 3.0f); // T = float
auto b = Max(2, 3);       // T = int
```

Deduction examines each function argument corresponding to a deduced template parameter. If the same `T` is deduced inconsistently, deduction fails; the compiler does not silently convert one argument to make the deductions agree.

```cpp
// Max(1, 2.5);          // deduction conflict: int vs double
Max<double>(1, 2.5);     // explicitly request T = double
Max(1, static_cast<int>(2.5)); // both arguments deduce T = int
```

Explicit template arguments override deduction for the parameters explicitly supplied. They do not disable ordinary conversions after the function specialization has been selected.

## Part 3: When instantiation happens

A template specialization is generally instantiated when the program needs it. The course demonstrates these triggers:

- Calling a function template.
- Taking the address of a particular specialization.
- Explicit instantiation.
- Creating an explicit specialization (which supplies the specialized definition rather than asking the compiler to generate the primary-template body for that case).

```cpp
template <typename T>
T Max(T x, T y) { return x > y ? x : y; }

template int Max<int>(int, int); // explicit instantiation definition
```

A function pointer can also force a particular specialization to be needed:

```cpp
int (*maxInt)(int, int) = &Max<int>;
```

## Part 4: What the compiler is doing

Conceptually, the compiler substitutes the deduced arguments into the template pattern, checks the resulting declarations and expressions, and emits code when required. Implementations may share or merge machine code where permitted, so “one copy per type” is a useful teaching model, not a promise about binary layout.

Templates are commonly defined in headers because the compiler generally needs the definition at the point where an implicit specialization is instantiated. Separating a declaration into a header and hiding the definition in a `.cpp` file often causes unresolved or unavailable instantiations unless explicit instantiation is deliberately arranged.

> [!NOTE]
> The course uses assembly output to demonstrate generated specializations. Assembly names and exact emitted functions depend on compiler, optimization level, and ABI; do not treat a particular symbol spelling or number of machine-code copies as portable.

## Pitfalls

| Pitfall | Fix |
|---|---|
| Passing different types to parameters that deduce the same `T` | Convert deliberately or specify the template argument explicitly |
| Assuming templates are generated at runtime | Think compile-time specialization/instantiation |
| Hiding a template definition in a `.cpp` file | Put the definition in a header or use a deliberate explicit-instantiation strategy |
| Assuming every member/function body is always emitted | Only required specializations are instantiated; unused member functions may remain uninstantiated |

## Summary

- A function template describes a family of functions.
- Deduction maps call arguments to template parameters; conflicting deductions fail.
- Explicit template arguments can guide or override deduction.
- Instantiation happens when a specialization is required.
- Template definitions usually need to be visible where implicit instantiation occurs.

## Check yourself

<details><summary>Why does `Max(1, 2.0)` fail when both parameters use the same `T`?</summary>

The first argument deduces `T` as `int`, while the second deduces it as `double`. The deductions conflict; deduction does not insert a conversion to reconcile them.

</details>

<details><summary>Does taking a function template's address instantiate it?</summary>

Taking the address of a particular specialization makes that specialization required, so the compiler must provide it.

</details>

<details><summary>Why are template definitions usually in headers?</summary>

The compiler needs the definition when it implicitly instantiates a specialization in a translation unit.

</details>

## Interview questions

<details><summary>What is the difference between a template and an instantiated specialization?</summary>

The template is a parameterized compile-time pattern. An instantiated specialization is the concrete function or class formed for a particular set of template arguments.

</details>

<details><summary>What happens when template argument deduction conflicts?</summary>

Deduction fails for that candidate. The compiler does not generally perform conversions during deduction to force the arguments to agree. Explicit template arguments or deliberate conversions can resolve the issue.

</details>

<details><summary>What is explicit instantiation?</summary>

It is a directive that asks the compiler to instantiate a template for specified arguments, even when no ordinary call otherwise requires that specialization in that translation unit.

</details>

<details><summary>Why can a template declaration compile while a call later fails?</summary>

A template body is checked in dependent and non-dependent contexts under template rules. When instantiated, operations involving concrete types must also be valid; an unsupported operation can make that specialization ill-formed.

</details>

## Related

- [Explicit Specialization](02-Explicit-Specialization.md)
- [Non-Type Template Arguments](03-Non-Type-Template-Arguments.md)
- [Class Templates](06-Class-Templates.md)
