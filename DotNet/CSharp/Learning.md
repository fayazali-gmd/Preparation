# C# Learning Handbook

Core C# language concepts and object-oriented programming notes based on the supplied study material.

## Table of Contents

- [C# Fundamentals](#c-fundamentals)
- [Object-Oriented Programming](#object-oriented-programming)
- [Method Overloading and Overriding](#method-overloading-and-overriding)
- [var and dynamic](#var-and-dynamic)
- [SOLID Principles](#solid-principles)
- [Common Design Patterns](#common-design-patterns)

- [Value and Reference Types](#value-types-and-reference-types)
- [Strings and StringBuilder](#strings-and-stringbuilder)
- [Boxing and Unboxing](#boxing-and-unboxing)
- [ref, out and in](#ref-out-and-in)
- [Generics and Collection Interfaces](#generics-and-collection-interfaces)
- [Garbage Collection](#garbage-collection-and-generations)
- [Dispose and Finalizers](#idisposable-dispose-finalizers-and-using)
- [Current C# / .NET Features](#current-c-and-net-versions)
- [Shallow Copy and Deep Copy](#shallow-copy-and-deep-copy)
- [Access Modifiers](#access-modifiers)
- [Static and Instance Constructors](#static-and-instance-constructors)
- [Static and Instance Members](#static-members-and-instance-members)
- [Constructor Initialization Order](#constructor-and-field-initialization-order-in-inheritance)
- [try, catch and finally](#try-catch-and-finally-execution)
- [Interview Q&A](Interview-QA.md)
- [Coding Programs](Programs.md)
---

## C# Fundamentals

| Concept | Explanation |
|---|---|
| Class | A type definition that describes data and behaviour. |
| Object | An instance of a class. |
| Namespace | A logical container that groups related types. |
| Variable | A named storage location or binding for a value. |
| Data type | Defines the kind of value and the operations available for it. |
| Method | A member that performs an operation. |
| Constructor | Initializes a new instance of a class or struct. |
| Property | A member that exposes data through get/set accessors. |
| Access modifier | Controls visibility, such as public, private, protected and internal. |
| Static | Belongs to the type rather than a particular instance. |
| Sealed | Prevents a class from being inherited or a virtual member from being further overridden, depending on where it is used. |
| Virtual | Allows a method or property to be overridden in a derived class. |
| Override | Supplies a derived implementation of an inherited virtual or abstract member. |
| Abstract | Declares a class or member that is incomplete and intended for derived implementation. |
| Nullable value type | Allows a value type to also represent null, for example int?. |
| Delegate | A type-safe reference to one or more methods with a compatible signature. |
| Event | A publisher/subscriber notification mechanism built on delegates. |
| Generic | Defines types or methods with type parameters. |
| Indexer | Lets an object be accessed using index syntax. |
| Extension method | Adds method-call syntax to an existing type without modifying that type. |

### Constructor example

    public class Product
    {
        public string Name { get; }

        public Product(string name)
        {
            Name = name;
        }
    }

    var product = new Product("Laptop");

## Exception Handling and Asynchronous Programming

### Exception handling

Exceptions represent errors or exceptional conditions during program execution.

    try
    {
        int value = int.Parse(input);
    }
    catch (FormatException ex)
    {
        Console.WriteLine(ex.Message);
    }
    finally
    {
        // Cleanup that must run whether an exception occurred or not.
    }

- try contains code that may throw.
- catch handles a matching exception type.
- finally runs during normal completion or exception handling, commonly for cleanup.
- Prefer catching specific exception types and do not silently swallow errors.

### Task and async/await

Task represents an asynchronous operation. async and await make asynchronous code easier to compose without blocking the calling thread while an awaited operation is incomplete.

    public async Task<string> LoadAsync(HttpClient http)
    {
        string result = await http.GetStringAsync("/api/data");
        return result;
    }

- async marks a method or lambda as asynchronous and enables await within it.
- await asynchronously waits for a task to complete; it does not mean a new thread is created.
- Task<T> represents an asynchronous operation that produces a result of type T.
- Task represents an asynchronous operation without a result.

## Object-Oriented Programming

### Four core principles

| Principle | Explanation |
|---|---|
| Encapsulation | Protects internal state and exposes controlled operations through members. |
| Abstraction | Exposes essential behaviour while hiding implementation details. |
| Inheritance | Derives a type from a base type to reuse or specialize behaviour. |
| Polymorphism | Allows a common contract or base type to represent different implementations. |

### Interface

An interface describes a contract that implementing types must satisfy.

    public interface INotifier
    {
        void Send(string message);
    }

    public class EmailNotifier : INotifier
    {
        public void Send(string message)
        {
            Console.WriteLine(message);
        }
    }

Interfaces can also include default implementations and other supported members in modern C#. Avoid saying interfaces can never contain method bodies.

### Abstract class

An abstract class cannot be instantiated directly. It can contain implemented members, state and abstract members that derived classes must implement.

    public abstract class Animal
    {
        public abstract void Speak();

        public void Sleep()
        {
            Console.WriteLine("Sleeping");
        }
    }

## Method Overloading and Overriding

### Method overloading

Overloading uses the same method name with different parameter lists. The compiler selects the applicable overload based on the arguments.

    public class Calculator
    {
        public int Add(int a, int b)
        {
            return a + b;
        }

        public int Add(int a, int b, int c)
        {
            return a + b + c;
        }
    }

The return type alone cannot distinguish overloads.

### Method overriding

Overriding replaces inherited virtual or abstract behaviour in a derived class. The implementation is selected at runtime based on the actual object type.

    public class Animal
    {
        public virtual void Speak()
        {
            Console.WriteLine("Animal sound");
        }
    }

    public class Dog : Animal
    {
        public override void Speak()
        {
            Console.WriteLine("Bark");
        }
    }

    Animal animal = new Dog();
    animal.Speak(); // Bark

### Comparison

| Feature | Overloading | Overriding |
|---|---|---|
| Purpose | Same method name with different parameter lists. | Specialize inherited virtual/abstract behaviour. |
| Relationship | Usually within the same type or inherited overload set. | Base and derived types. |
| Signature | Parameter list must differ. | Must match the overridden member's signature (subject to language rules). |
| Keywords | No special keyword required. | Uses virtual/abstract in base and override in derived type. |
| Binding | Compile-time overload resolution. | Runtime virtual dispatch. |

## var and dynamic

### var

The compiler infers a local variable's static type from its initializer.

    var number = 10; // inferred as int
    // number = "text"; // Compile-time error

- Type inference happens at compile time.
- The inferred type remains fixed.
- var is not the same as dynamic.
- var normally requires an initializer for local-variable declarations.

### dynamic

The compiler defers member binding and many type checks to runtime.

    dynamic value = 10;
    value = "hello"; // Allowed
    Console.WriteLine(value.Length);

The variable is declared as dynamic, so operations on it are resolved at runtime. An invalid member call may compile but fail with a RuntimeBinderException when executed.

### Comparison

| Feature | var | dynamic |
|---|---|---|
| Type determination | Compiler infers a static type at compile time. | Binding is deferred to runtime. |
| Type safety | Compile-time checking continues using inferred type. | Many checks happen at runtime. |
| Reassignment | Must remain compatible with inferred type. | Can hold values of different runtime types. |
| IntelliSense | Based on inferred static type. | More limited because binding is dynamic. |
| Common use | Clear local declarations where type is apparent. | Interop or genuinely dynamic object shapes. |

Use var for local type inference when it improves readability. Use dynamic only when late binding is required; it can introduce runtime errors and additional overhead.

## SOLID Principles

SOLID is a set of five object-oriented design principles.

### S — Single Responsibility Principle

A class should have one focused responsibility and one primary reason to change.

### O — Open/Closed Principle

Software entities should be open for extension but closed for modification. Prefer extension points and composition over repeatedly editing stable code for each new behaviour.

### L — Liskov Substitution Principle

A derived type should be usable wherever its base type is expected without breaking the correctness promised by the base contract.

### I — Interface Segregation Principle

Clients should not be forced to depend on methods they do not use. Prefer small, focused interfaces.

### D — Dependency Inversion Principle

High-level policy should depend on abstractions rather than concrete low-level implementation details.

## Common Design Patterns

Design patterns are reusable approaches to recurring design problems. They are not mandatory structures; choose them when they solve a real design need.

| Pattern | Purpose | Example use |
|---|---|---|
| Singleton | Ensures a single shared instance is used. | Shared in-process coordinator with controlled state. |
| Factory Method | Encapsulates creation decisions. | Choose a parser based on input type. |
| Repository | Provides an abstraction over data access. | Separate application logic from persistence queries. |
| Strategy | Encapsulates interchangeable algorithms. | Select a pricing or validation strategy. |
| Observer | Notifies subscribers when an event occurs. | Domain event or notification subscriptions. |
| Adapter | Makes one interface usable through another interface. | Integrate a legacy service. |
| Decorator | Wraps an object to add behaviour without changing its core implementation. | Add caching or logging around a service. |
| Command | Represents an operation as an object. | Queue, log or retry a request. |
| Mediator | Centralizes communication between collaborating components. | Reduce direct dependencies between handlers/components. |

**Important distinctions:**
- A Singleton design pattern is not the same thing as registering a service with a Singleton lifetime in dependency injection.
- Dependency Injection is a design technique/pattern; it is not one of the original Gang of Four design patterns.
- Avoid treating a database connection or DbContext as a general-purpose Singleton. Their lifetimes and concurrency requirements must be respected.

## Value Types and Reference Types

A value-type variable contains its value; assignment copies that value. A reference-type variable contains a reference; assignment copies the reference, so two variables can point to the same object.

| Value type | Reference type |
|---|---|
| int, bool, enum, struct, record struct | class, string, array, delegate |
| Assignment copies the value. | Assignment copies the reference. |

**Memory correction:** Value types are not always stored on the stack. A struct field can be stored inline inside a heap object; a struct array stores its elements inline in the array object; locals may be held in registers or optimized by the JIT. Type category describes copy semantics, not a fixed memory location.

### Class vs struct

A class is a reference type and supports class inheritance. A struct is a value type and can implement interfaces but cannot derive from another class/struct. Structs are useful for small value-like data; they are not automatically faster. Prefer immutable/readonly struct designs when appropriate.

## Strings and StringBuilder

string is immutable. Repeated concatenation in a large loop can allocate intermediate strings. StringBuilder is useful for many incremental appends; fixed/small concatenations can be optimized by the compiler/runtime.

~~~csharp
using System.Text;
var builder = new StringBuilder();
for (int i = 0; i < 10_000; i++)
    builder.Append(i);
string result = builder.ToString();
~~~

## Boxing and Unboxing

- Boxing converts a value type to object or an implemented interface reference, creating a boxed object containing a copy.
- Unboxing explicitly extracts the value; the cast must match the boxed type.
- Generic collections avoid many boxing operations associated with non-generic collections.

## ref, out and in

| Modifier | Caller initialization | Behaviour |
|---|---|---|
| ref | Required | Method can read and modify the variable. |
| out | Not required | Method must assign it before returning normally. |
| in | Required | Read-only by-reference parameter. |

The in modifier can help with large structs when measured, but it is not a guaranteed speed optimization.

## Generics and Collection Interfaces

| Interface | Contract |
|---|---|
| IEnumerable<T> | Enumerates a sequence; does not expose collection mutation methods. |
| ICollection<T> | Adds Count, Add, Remove, Clear and Contains. |
| IReadOnlyCollection<T> | Count and enumeration without mutation operations. |
| IList<T> | Ordered, index-based access and mutation. |
| IQueryable<T> | Provider-backed query with an expression tree and query provider. |

IQueryable can allow a provider such as EF Core to translate supported expressions into SQL. Query execution generally occurs during enumeration or materialization (ToList, First, etc.). AsEnumerable changes subsequent LINQ operators to LINQ-to-Objects but does not itself materialize. IQueryable does not guarantee efficient translation; check generated SQL and execution plans.

~~~csharp
IQueryable<Employee> query = db.Employees
    .Where(e => e.Salary > 50_000);

// Query is executed when materialized.
List<Employee> employees = await query.ToListAsync();
~~~

## Garbage Collection and Generations

.NET GC reclaims unreachable managed objects. It does not replace deterministic disposal of external resources.

| Generation | Typical contents |
|---|---|
| Gen 0 | New, short-lived objects; collected most frequently. |
| Gen 1 | Survivors from Gen 0; buffer between short- and long-lived objects. |
| Gen 2 | Long-lived objects; a Gen 2 collection is a full collection of managed generations. |
| Large Object Heap | Large allocations, commonly arrays around 85,000 bytes or larger; collected with Gen 2. |

Objects are promoted when they survive collections. A local variable is not itself a “Gen 0 object”; generations describe managed-heap objects.

## IDisposable, Dispose, Finalizers and using

Dispose provides deterministic cleanup through IDisposable. A finalizer is nondeterministic fallback cleanup for types that directly own unmanaged resources. Prefer SafeHandle for native handles rather than writing a finalizer yourself. using/using var ensures Dispose on scope exit; await using awaits IAsyncDisposable cleanup.

~~~csharp
using var stream = File.OpenRead(path);
// Dispose runs when the scope exits, including exceptional exits.
~~~

A finalizer is not a replacement for Dispose and its execution time is not predictable.

## Extension Methods and Null Operators

Traditional extension methods are static methods in a static class, with this on the first parameter. C# 14 adds broader extension-member syntax.

Nullable value types use T? (Nullable<T>). The ?. operator performs conditional member access, ?? supplies a fallback, and ??= assigns only when the left side is null. C# 14 also supports null-conditional assignment.

~~~csharp
int? age = null;
int displayAge = age ?? 18;
Employee? employee = null;
string? department = employee?.DepartmentName ?? "Unassigned";
~~~

## Shallow Copy and Deep Copy

A shallow copy creates a new outer object but shares referenced child objects. A deep copy creates independent copies according to an explicit copying policy. MemberwiseClone is shallow. ICloneable does not specify whether a clone must be shallow or deep.

## Access Modifiers

| Modifier | Accessibility |
|---|---|
| public | Any code that can access the containing type. |
| private | Containing type only (subject to nested-type rules). |
| protected | Containing type and derived types. |
| internal | Same assembly. |
| protected internal | Same assembly OR derived types in another assembly. |
| private protected | Derived types in the same assembly. |

## Current C# and .NET Versions

As of **December 31, 2026**, .NET 11 is generally available and uses C# 15 by default for net11.0 projects; .NET 10 is LTS and uses C# 14 by default for net10.0 projects. SDK/target framework determine the default language version. Avoid LangVersion=latest in shared production builds because compiler versions can differ between machines.

### C# 14 highlights
- Extension members, including extension properties and static extension members.
- field keyword for field-backed properties.
- Null-conditional assignment.
- Implicit conversions involving Span<T> and ReadOnlySpan<T>.
- More partial members, expanded nameof support, lambda parameter modifiers and user-defined compound assignment operators.

### C# 15 highlights
- Collection expression arguments, union types and closed hierarchies.
- Extension indexers and labeled break/continue.
- Non-virtual static interface members on older runtimes.
- Memory-safety features; the memory-safety feature set is preview-only.

Do not use C# 15 syntax in a project targeting .NET 10 or an older TFM without checking language/runtime compatibility.

### Official references
- [What's new in C# 15](https://learn.microsoft.com/dotnet/csharp/whats-new)
- [C# language versioning](https://learn.microsoft.com/dotnet/csharp/language-reference/language-versioning)
- [Value types](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/value-types)
- [Garbage collection fundamentals](https://learn.microsoft.com/dotnet/standard/garbage-collection/fundamentals)
- [Dispose pattern](https://learn.microsoft.com/dotnet/standard/design-guidelines/dispose-pattern)


## Static and Instance Constructors

A **static constructor** initializes static state for a type. It runs automatically at most once per type, before the type is first used in a way that requires initialization. It has no access modifier, takes no parameters and cannot be called directly.

An **instance constructor** runs whenever an object is created. It initializes that object's instance state.

```csharp
public class Counter
{
    public static int Total;
    public int Value;

    static Counter()
    {
        Total = 2;
        Console.WriteLine("Static constructor");
    }

    public Counter()
    {
        Value = 10;
        Console.WriteLine("Instance constructor");
    }
}
```

- Static fields belong to the type and are shared by instances.
- Instance fields belong to each object.
- A static constructor runs once; an instance constructor runs for each created object.
- When an explicit static constructor exists, it runs before the first instance is created or static member is accessed.

## Static Members and Instance Members

A static method or field belongs to the type. An instance method or field belongs to an object.

```csharp
class Program
{
    private int value = 10;

    static void Main()
    {
        var program = new Program();
        Console.WriteLine(program.value); // Access through an object
    }
}
```

A static method cannot directly access an instance member because it has no implicit object instance. Create an object or make the member static if shared type-level state is intended.

## Constructor and Field Initialization Order in Inheritance

When a derived object is first created, the relevant static initialization runs before instance construction. Base type static initialization occurs before derived type static initialization. For instance construction, base instance field initializers and the base constructor execute before derived instance field initializers and the derived constructor.

Typical output for the Base/Derived initializer example:

```text
Static Base
Static Derived
Instance Base
Ctor Base
Instance Derived
Ctor Derived
```

## try, catch and finally Execution

- The try block contains code that may throw.
- A matching catch block handles an exception.
- finally runs when control leaves the try/catch construct, including when an exception is handled or propagates (subject to process termination/runtime failure).
- finally is commonly used for cleanup; prefer using/await using for disposable resources.

## ref, out and in Parameters

```csharp
static void Update(ref int value)
{
    value = 20;
}

int number = 10;
Update(ref number);
Console.WriteLine(number); // 20
```

ref passes a variable by reference and allows the method to read and modify it. The caller must initialize it before the call. out also passes by reference, but the method must assign it before returning normally. in passes a readonly reference.


## DRY Principle

**DRY** means **Don't Repeat Yourself**. Keep each piece of business logic or knowledge in one clear, reusable place rather than copying the same logic into multiple methods or classes.

For example, if email validation is needed by both profile updates and confirmation-email workflows, put the validation rule in one reusable validator and call it from both workflows. A rule change then has one implementation to update.

Avoid over-abstraction: two similar-looking code blocks are not always the same business rule. Extract shared logic when it represents the same responsibility and is likely to evolve together.


### Singleton pattern

The **Singleton** pattern ensures that a class exposes one shared instance and controls how that instance is created.

The original example uses a private constructor and a static `GetInstance()` method. The idea is correct, but a plain null check is **not thread-safe**: two threads could both see `instance == null` and create separate objects. Also, C# uses `class`, not `Class`, and statements need semicolons.

**Recommended C# implementation using Lazy<T>:**

```csharp
public sealed class Singleton
{
    private static readonly Lazy<Singleton> instance =
        new Lazy<Singleton>(() => new Singleton());

    private Singleton()
    {
    }

    public static Singleton GetInstance()
    {
        return instance.Value;
    }
}
```

**Usage:**

```csharp
Singleton first = Singleton.GetInstance();
Singleton second = Singleton.GetInstance();

Console.WriteLine(ReferenceEquals(first, second)); // True
```

**Output:**

```text
True
```

**Logic:**
- `private Singleton()` prevents callers from creating an object with `new`.
- `static readonly Lazy<Singleton>` holds the one lazily created instance.
- `GetInstance()` returns the same instance every time.
- `Lazy<T>` uses thread-safe initialization by default.

**Interview note:** In modern .NET applications, prefer registering a service with the DI container's Singleton lifetime when application-wide sharing is needed. A DI singleton is scoped to the service provider/container, whereas a classic static Singleton is controlled by the type itself. Avoid storing request-specific or mutable user data in a shared singleton.


## Virtual Method Dispatch: Base Reference and Derived Object

A base-class reference can point to a derived-class object. When a virtual method is called, the **overridden implementation on the actual object type** runs.

```csharp
class Program
{
    static void Main()
    {
        A obj = new B();
        obj.Show();

        // B obj1 = new A(); // Compile-time error
        A obj2 = new A();
        obj2.Show();
    }
}

class A
{
    public virtual void Show()
    {
        Console.WriteLine("A.Show()");
    }
}

class B : A
{
    public override void Show()
    {
        Console.WriteLine("B.Show()");
    }
}
```

**Output:**

```text
B.Show()
A.Show()
```

**Why?**
- `A obj = new B();` is valid: a derived object can be stored in a base-class reference.
- `obj.Show()` prints `B.Show()` because virtual dispatch uses the runtime object type.
- `B obj1 = new A();` is invalid: a base-class object is not automatically a derived-class object.
- `A obj2 = new A();` calls the base implementation.

**Interview takeaway:** Reference type controls which members are accessible at compile time; runtime object type determines the overridden virtual implementation.

## Task.WhenAll

`Task.WhenAll` creates a task that completes when **all supplied tasks** have completed. It is useful when independent asynchronous operations can run concurrently.

```csharp
static async Task Main()
{
    Task<int> task1 = GetNumberAsync(2);
    Task<int> task2 = GetNumberAsync(3);

    int[] results = await Task.WhenAll(task1, task2);

    Console.WriteLine(string.Join(", ", results));
}

static async Task<int> GetNumberAsync(int number)
{
    await Task.Delay(500);
    return number * 10;
}
```

**Output:**

```text
20, 30
```

**Key points:**
- Both operations are started before awaiting the combined task.
- `Task.WhenAll` does not create a thread for each task; asynchronous I/O can progress without blocking the calling thread.
- For `Task<T>` inputs, the result is an array of results in the same order as the input tasks.
- If one or more tasks fail, the combined task faults after all supplied tasks finish; handle the exception with `try/catch`.
- Use it for independent work. If one operation depends on another, await them in the required sequence.


## CLR, IL, JIT, Classes, Namespaces and Assemblies

### What is CLR?

The **Common Language Runtime (CLR)** is the execution environment for managed .NET applications. It provides services such as memory management and garbage collection, exception handling, type safety, and support for executing managed code.

### How C# code runs

A simplified execution flow:

1. You write C# source code in `.cs` files.
2. The C# compiler compiles the source into **Intermediate Language (IL)** and metadata, usually stored in a .NET assembly such as a `.dll` or `.exe`.
3. When the application runs, the CLR loads the assembly and its runtime uses a **Just-in-Time (JIT) compiler** to compile IL into native machine code for the current environment.
4. The processor executes the native machine code.

```text
C# source code (.cs)
        |
        v
C# compiler
        |
        v
IL + metadata (assembly: .dll / .exe)
        |
        v
CLR loads and manages execution
        |
        v
JIT compiler
        |
        v
Native machine code
        |
        v
Processor executes
```

**Important corrections:**
- IL is CPU-independent, which supports portability across supported .NET environments. The required .NET runtime and compatible dependencies must still be available.
- The CLR does not simply compile the entire application to native code in one step. JIT compilation commonly compiles methods as they are needed.
- .NET also supports other deployment and compilation modes, such as ReadyToRun and Native AOT; JIT is the common runtime model, not the only one.

### What is a class?

A **class** is a reference type that defines the data and behaviour of objects. It can contain fields, properties, methods, constructors, events and nested types.

```csharp
public class Employee
{
    // Data / state
    public string Name { get; set; }
    public int Age { get; set; }

    // Behaviour
    public void Introduce()
    {
        Console.WriteLine($"I am {Name} and I am {Age} years old.");
    }
}

var employee = new Employee
{
    Name = "Asha",
    Age = 30
};

employee.Introduce();
```

**Output:**

```text
I am Asha and I am 30 years old.
```

- **State:** Data held by an object, such as Name and Age.
- **Behaviour:** Operations provided by the class, such as Introduce().
- **Object:** A runtime instance created from a class.

### What is a namespace?

A **namespace** is a logical naming and organization mechanism for types such as classes, interfaces, structs and enums. It helps group related types and prevents naming conflicts in larger applications.

```csharp
namespace MyApp.Employees
{
    public class Employee
    {
        public string Name { get; set; }
    }
}

namespace MyApp.Payroll
{
    public class SalaryCalculator
    {
        public decimal Calculate(decimal monthlySalary)
        {
            return monthlySalary * 12;
        }
    }
}
```

You can refer to a type using its fully qualified name, or import its namespace with a `using` directive.

**Remember:** A namespace is a logical organization in code; it is not necessarily a separate physical file or assembly.

### What is an assembly?

An **assembly** is a compiled and deployable unit in .NET. It commonly has a `.dll` or `.exe` extension and contains IL or native code (depending on compilation mode), metadata and, optionally, resources.

- An assembly can contain multiple namespaces and types.
- A namespace can contain types that are spread across multiple assemblies.
- Assemblies are important for deployment, versioning, loading and defining type identity.
- A project commonly builds into an assembly, but the project name, namespace and assembly name do not have to be identical.

### Class vs Namespace vs Assembly

| Term | Meaning | Example |
|---|---|---|
| Class | Defines the state and behaviour of objects. | `Employee` |
| Namespace | Logically groups related types and avoids naming conflicts. | `MyApp.Employees` |
| Assembly | Compiled .NET unit containing types, metadata and possibly resources. | `MyApp.dll` |

**Interview summary:** A class defines objects, a namespace organizes types logically, and an assembly is a compiled deployment unit that can contain multiple namespaces and types.
