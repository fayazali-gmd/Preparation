# C# Interview Questions and Answers

A concise, independently rewritten question bank based on the C# fundamentals and OOP sections of the uploaded C# interview material. Language-version notes are current as of December 31, 2026.

## C# fundamentals

### 1. What is the difference between value types and reference types?
A value-type variable contains a value-type instance; assigning it copies the value. A reference-type variable contains a reference; assigning it copies the reference, so both variables may point to the same object. Do not assume all value types live on the stack—storage depends on context.

### 2. What is the difference between string and StringBuilder?
String is immutable: operations that change its contents create another string value. StringBuilder maintains a mutable buffer and is often more efficient for many incremental appends in a loop.

### 3. What are boxing and unboxing?
Boxing wraps a value-type value in an object/interface reference, creating a boxed object. Unboxing explicitly extracts the original value type. Repeated boxing can create allocations and GC pressure.

### 4. What is the difference between ref, out and in?
- ref: caller initializes the variable; method can read and modify it.
- out: caller need not initialize it; the method must assign it before returning normally.
- in: passes a readonly reference; method cannot assign through that parameter.

### 5. What are generics and why use them?
Generics allow types and methods to operate on type parameters. They improve compile-time type safety, reduce casts and avoid many boxing operations when used with value types.

### 6. What is the difference between IEnumerable, ICollection and IQueryable?
IEnumerable defines enumeration. ICollection adds collection members such as Count/Add/Remove. IQueryable represents a provider-backed query with an expression tree; a provider such as EF Core may translate supported query operations into SQL.

### 7. Does assigning a DbSet to IEnumerable always execute the query immediately?
No. Query execution generally occurs when the sequence is enumerated or materialized. Subsequent operators after AsEnumerable run in memory, and ToList/ToArray materialize results. Keep filtering in IQueryable as long as the provider can translate it.

### 8. Explain garbage collection generations.
Gen 0 contains new short-lived objects; survivors can be promoted to Gen 1 and then Gen 2. Gen 2 holds long-lived objects. Large Object Heap objects are collected with Gen 2. GC reclaims unreachable managed objects, not all external resources.

### 9. What is the difference between Dispose and a finalizer?
Dispose is deterministic cleanup via IDisposable. A finalizer is nondeterministic fallback cleanup run by the GC for unreachable finalizable objects. Prefer SafeHandle for native handles and implement Dispose correctly; do not rely on finalizer timing.

### 10. How does the using statement work?
A using statement/declaration ensures Dispose is called when control leaves the scope, including when an exception occurs. await using does the equivalent asynchronous cleanup for IAsyncDisposable.

### 11. What is an extension method?
A static method in a static class whose first parameter uses this. It adds instance-style call syntax to an existing type without modifying that type. C# 14 also adds broader extension-member syntax.

### 12. What are nullable value types and the null operators?
T? (or Nullable<T>) allows a value type to represent null. ?. performs conditional member access; ?? provides a fallback; ??= assigns only when the left side is null. C# 14 adds null-conditional assignment.

## OOP

### 13. What are the four pillars of OOP?
Encapsulation protects internal state, abstraction exposes essential behaviour, inheritance derives a type from a base type, and polymorphism allows a common contract to represent different implementations.

### 14. What is the difference between method overloading and overriding?
Overloading uses the same method name with different parameter lists and is resolved at compile time. Overriding supplies a derived implementation of an inherited virtual/abstract member and uses runtime dispatch.

### 15. What is the difference between an abstract class and an interface?
An abstract class can contain state, constructors and implemented/abstract members, and a class can inherit from only one class. A class can implement multiple interfaces; modern interfaces can also provide default implementations and other supported members.

### 16. What is the purpose of virtual, override and sealed?
virtual permits overriding. override provides the derived implementation. sealed on a class prevents inheritance; sealed override prevents further overriding of that member down the inheritance chain.

### 17. Explain public, private, protected, internal and protected internal.
public is accessible wherever the containing type is accessible; private is limited to the containing type; protected allows derived types; internal is assembly-wide; protected internal means same assembly OR a derived type in another assembly. private protected restricts derived access to the same assembly.

### 18. What is the difference between shallow copy and deep copy?
A shallow copy creates a new outer object but shares referenced child objects. A deep copy recursively creates independent copies according to a defined copy policy. MemberwiseClone is shallow.

### 19. What is the difference between a class and a struct?
A class is a reference type and supports class inheritance. A struct is a value type and can implement interfaces but cannot inherit from another class/struct. Structs are suited to small value-like data; they are not automatically faster.

### 20. What are the SOLID principles?
Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation and Dependency Inversion. They help structure maintainable code, but should guide design rather than become rigid rules.

## Modern C# and .NET

### 21. Which C# version is current?
As of December 31, 2026, C# 15 is the default language version for projects targeting .NET 11. C# 14 is the default for .NET 10. Match the language version to the target framework and SDK.

### 22. Name important C# 14 features.
Extension members, the field keyword, null-conditional assignment, implicit Span conversions, more partial members, expanded nameof support, lambda parameter modifiers and user-defined compound assignment operators.

### 23. Name important C# 15 features.
Collection expression arguments, union types, closed hierarchies, extension indexers, labeled break/continue, and non-virtual static interface members on older runtimes. Memory-safety features are preview-only.

### 24. Should a project set LangVersion to latest?
Usually not in a shared production repository. The latest value can vary with installed compilers. Prefer the default associated with the target framework, or specify an explicit version when there is a clear compatibility reason.

## Official references

- [What's new in C# 15](https://learn.microsoft.com/dotnet/csharp/whats-new)
- [C# language versioning](https://learn.microsoft.com/dotnet/csharp/language-reference/language-versioning)
- [Value types](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/value-types)
- [Garbage collection fundamentals](https://learn.microsoft.com/dotnet/standard/garbage-collection/fundamentals)
- [Dispose pattern](https://learn.microsoft.com/dotnet/standard/design-guidelines/dispose-pattern)
