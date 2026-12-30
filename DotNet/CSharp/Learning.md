# C# Learning Handbook

Core C# language concepts and object-oriented programming notes based on the supplied study material.

## Table of Contents

- [C# Fundamentals](#c-fundamentals)
- [Object-Oriented Programming](#object-oriented-programming)
- [Method Overloading and Overriding](#method-overloading-and-overriding)
- [var and dynamic](#var-and-dynamic)
- [SOLID Principles](#solid-principles)
- [Common Design Patterns](#common-design-patterns)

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

