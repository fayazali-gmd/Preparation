# C# Revision Handbook

Quick revision of C# fundamentals, OOP, SOLID and design patterns.

## Table of Contents

- [C# Fundamentals](#c-fundamentals)
- [OOP](#oop)
- [Overloading vs Overriding](#overloading-vs-overriding)
- [var vs dynamic](#var-vs-dynamic)
- [SOLID](#solid)
- [Design Patterns](#design-patterns)
- [Interview Questions](#interview-questions)

- [Value vs Reference Types](#value-vs-reference-types)
- [Strings, Boxing and Generics](#strings-boxing-and-generics)
- [ref / out / in](#ref--out--in)
- [GC and Resource Cleanup](#gc-and-resource-cleanup)
- [Latest Language Version](#latest-language-version)
- [Constructors and Initialization Order](#constructors-and-initialization-order)
- [Interview Q&A](Interview-QA.md)
- [Coding Programs](Programs.md)
---

## C# Fundamentals

| Term | Remember |
|---|---|
| Class | Defines data and behaviour for instances. |
| Object | Instance of a type. |
| Namespace | Groups related types. |
| Constructor | Initializes a new instance. |
| Property | Exposes data through accessors. |
| Access modifiers | public, private, protected, internal control visibility. |
| Static | Belongs to the type, not an instance. |
| Sealed | Restricts inheritance or further overriding. |
| Abstract | Incomplete type/member intended for derived implementation. |
| Virtual | Allows overriding in a derived class. |
| Override | Replaces inherited virtual/abstract behaviour. |
| Delegate | Type-safe method reference. |
| Event | Delegate-based publisher/subscriber notification. |
| Generic | Type parameter used to build reusable type-safe code. |
| Indexer | Enables index syntax on an object. |
| Extension method | Static method with this on its first parameter. |

## Exceptions and async

- **try/catch/finally:** Handle exceptions and perform cleanup.
- **Task:** Represents an asynchronous operation.
- **Task<T>:** Represents an asynchronous operation that returns a T value.
- **async/await:** Enables asynchronous code composition; await does not itself create a new thread.

## OOP

| Principle | Recall |
|---|---|
| Encapsulation | Protect internal state; expose controlled operations. |
| Abstraction | Expose essential behaviour, hide implementation detail. |
| Inheritance | Derive from a base type. |
| Polymorphism | Common contract can represent different implementations. |

An interface defines a contract. An abstract class can contain both implemented and abstract members.

## Overloading vs Overriding

| Feature | Overloading | Overriding |
|---|---|---|
| Meaning | Same name, different parameter list. | Derived implementation replaces inherited virtual behaviour. |
| Types | Usually same type/overload set. | Base and derived types. |
| Binding | Compile-time overload resolution. | Runtime virtual dispatch. |
| Keywords | No special keyword. | virtual/abstract in base; override in derived. |

Example:

    class Calculator
    {
        public int Add(int a, int b) => a + b;
        public int Add(int a, int b, int c) => a + b + c;
    }

## var vs dynamic

| var | dynamic |
|---|---|
| Compiler infers static type. | Member binding is deferred to runtime. |
| Compile-time type checking. | Many errors appear at runtime. |
| Inferred type remains fixed. | Can hold values of different runtime types. |
| Use when type is apparent. | Use only when late binding is required. |

    var number = 10;  // int
    dynamic value = 10;
    value = "hello";

## SOLID

- **S — Single Responsibility:** One focused responsibility / reason to change.
- **O — Open/Closed:** Open for extension, closed for modification.
- **L — Liskov Substitution:** Derived types preserve the base contract.
- **I — Interface Segregation:** Prefer small, focused interfaces.
- **D — Dependency Inversion:** Depend on abstractions, not concrete details.

## Design Patterns

| Pattern | Remember |
|---|---|
| Singleton | Shared single instance. |
| Factory Method | Encapsulates object creation. |
| Repository | Abstracts data access. |
| Strategy | Interchangeable algorithms. |
| Observer | Publish and notify subscribers. |
| Adapter | Makes incompatible interfaces work together. |
| Decorator | Adds behaviour by wrapping an object. |
| Command | Encapsulates an operation/request. |
| Mediator | Centralizes communication between components. |

Dependency Injection is a design technique, not an original Gang of Four pattern. A Singleton DI lifetime is not automatically the Singleton design pattern.

## Interview Questions

1. **What is the difference between a class and an object?**  
   A class defines a type's structure and behaviour; an object is an instance of that type.

2. **What is encapsulation?**  
   It protects internal state and exposes controlled operations through members.

3. **What is the difference between abstraction and encapsulation?**  
   Abstraction focuses on what a type exposes; encapsulation controls access to its internal state and implementation.

4. **What is polymorphism?**  
   It allows code to use a common base type or interface while different concrete types provide different behaviour.

5. **What is method overloading?**  
   Defining methods with the same name but different parameter lists.

6. **What is method overriding?**  
   Providing a derived implementation of an inherited virtual or abstract member.

7. **Does return type alone allow method overloading?**  
   No. The parameter list must distinguish the overload.

8. **What is the difference between var and dynamic?**  
   var uses compile-time type inference; dynamic defers member binding to runtime.

9. **What happens when a dynamic member does not exist?**  
   The code can compile but fail at runtime, commonly with RuntimeBinderException.

10. **What is an interface?**  
    A contract that types implement. Modern interfaces can also contain default implementations and other supported members.

11. **Can an abstract class contain implemented methods?**  
    Yes. It can contain state and both implemented and abstract members.

12. **What is the difference between virtual and override?**  
    virtual allows derived overriding; override supplies the derived implementation.

13. **What is the purpose of sealed?**  
    It prevents class inheritance or further overriding of a sealed override member.

14. **What is Dependency Inversion?**  
    High-level policy depends on abstractions rather than concrete low-level details.

15. **Is Dependency Injection a Gang of Four design pattern?**  
    No. It is a design technique/pattern for providing dependencies.



## Value vs Reference Types

| Value type | Reference type |
|---|---|
| Assignment copies the value. | Assignment copies the reference. |
| Examples: int, enum, struct. | Examples: class, string, array, delegate. |

**Memory note:** Value types are not always on the stack. They can be fields inside heap objects or elements inside arrays. Type category is about value/copy semantics, not a fixed memory location.

## Strings, Boxing and Generics

- string is immutable; repeated loop concatenation can allocate intermediate strings.
- StringBuilder is useful for many incremental appends; benchmark instead of assuming it is always better.
- Boxing wraps a value type in an object/interface and can allocate. Unboxing extracts the boxed value.
- Generic collections preserve type safety and avoid many boxing/casting costs of non-generic collections.

## ref / out / in

- ref: caller initializes; method can read/write.
- out: method must assign before normal return.
- in: readonly reference parameter; use for large structs only when measured.

## IEnumerable / ICollection / IQueryable

- IEnumerable<T>: enumeration contract.
- ICollection<T>: adds Count and collection mutation operations.
- IQueryable<T>: expression tree plus provider; translation and execution depend on the provider.
- A query typically executes when enumerated or materialized. AsEnumerable changes subsequent operators to LINQ-to-Objects but does not itself materialize.

## GC and Resource Cleanup

Gen 0 = new/short-lived objects; Gen 1 = buffer; Gen 2 = long-lived objects and full managed-generation collection; LOH is collected with Gen 2. Dispose/using performs deterministic cleanup. Finalizers are nondeterministic fallback; prefer SafeHandle for native handles. Use await using for IAsyncDisposable.

## Copy Semantics and Accessibility

MemberwiseClone is shallow; a deep copy explicitly copies the object graph. protected internal means same assembly OR derived type in another assembly. private protected means derived type in the same assembly.

## Latest Language Version

As of Dec 31, 2026, C# 15 is the default for .NET 11 (net11.0); C# 14 is the default for .NET 10 (net10.0). .NET 11 is STS; .NET 10 is LTS. The target framework determines the default language version.


## Constructors and Initialization Order

- Static constructor: runs once per type before first required use.
- Instance constructor: runs for each object.
- Static members belong to the type; instance members belong to an object.
- Base static initialization precedes derived static initialization.
- Base instance initialization and constructor run before derived instance initialization and constructor.

## Static vs Instance Access

A static method cannot directly access an instance field. Create an object to access it, or make the field static only when it truly represents shared type-level state.

## try / finally

finally executes when leaving the try/catch construct, whether or not an exception was handled. Use it for cleanup; prefer using for IDisposable resources.

## ref / out / in

- ref: caller initializes; method can read/write.
- out: method assigns before normal return.
- in: readonly by-reference parameter.

## Interview Quick Checks

- **Why does a static method fail to access a non-static field directly?** It has no current object instance.
- **How often does a static constructor run?** At most once per type in an application domain/load context.
- **What is deferred execution?** A LINQ query such as Where/Select runs when enumerated, not when the query variable is declared.

## DRY Principle

- **DRY:** Don't Repeat Yourself; keep one authoritative implementation of a shared rule.
- Extract genuinely shared validation/business logic into a reusable method or service.
- Avoid unnecessary abstractions for code that only looks similar but represents different rules.


## Singleton Pattern

- **Purpose:** Ensure one shared instance is created and reused.
- **Private constructor:** Prevents external object creation with `new`.
- **Static accessor:** Returns the shared instance.
- **Thread safety:** A simple `if (instance == null)` check is not thread-safe.
- **Modern C# option:** Use `Lazy<Singleton>`; its default initialization is thread-safe.
- **DI Singleton vs Singleton pattern:** DI lifetime gives one instance per service provider; a static Singleton is controlled by the type.


## Virtual Dispatch and Task.WhenAll

- **Base reference to derived object:** `A item = new B();` is valid.
- **Derived reference to base object:** `B item = new A();` is a compile-time error.
- **Virtual/override:** The runtime object type selects the overridden implementation.
- **Task.WhenAll:** Completes when every supplied task has completed.
- **Task.WhenAll with Task<T>:** Returns results in the same order as the input tasks.
- **When to use:** Start independent asynchronous operations, then await them together.
- **Failure:** The combined task faults if one or more supplied tasks fault; use try/catch when awaiting.


## CLR, IL, JIT, Class, Namespace and Assembly

- **CLR:** .NET execution environment; provides services such as garbage collection, exception handling and managed-code execution.
- **IL:** CPU-independent intermediate instructions produced by the C# compiler.
- **JIT:** Compiles IL into native machine code at runtime, commonly as methods are needed.
- **Execution flow:** C# source → compiler → IL + metadata in assembly → CLR/runtime → JIT → native code.
- **Class:** Reference type that defines object state and behaviour.
- **Namespace:** Logical grouping and naming scope for related types.
- **Assembly:** Compiled .NET deployment unit, commonly a DLL or EXE, containing metadata and types.
- **Can one assembly contain many namespaces?** Yes.
- **Can one namespace span multiple assemblies?** Yes.
- **Are namespace and assembly the same?** No; namespace is logical, assembly is a compiled unit.
- **Is JIT the only .NET compilation mode?** No; ReadyToRun and Native AOT are also available.
