# Creational Design Patterns in Java

## Student Information

| Field | Information |
|---|---|
| Student Name | **Mehejabin Jannat Mourin** |
| Student ID / Roll | **IT24062** |
| Department | Information and Communication Technology (ICT) |
| University | Mawlana Bhashani Science and Technology University (MBSTU) |
| Course Title | Software Engineering and Project Management |
| Course Code | ICT3106 |
| Programming Language | Java 17 or later |

---

## 1. Introduction

A **design pattern** is a reusable approach to a common software design problem. It describes a way to organize classes and objects; it is not a complete application that can be copied without understanding.

**Creational design patterns** deal with object creation. They help separate the code that uses an object from the details of how that object is created.

### Why are they useful?

- Reduce unnecessary dependency on concrete classes.
- Make object creation easier to change and maintain.
- Support reuse and flexible application design.
- Help manage complex object construction.

## 2. The Five Creational Design Patterns

| Pattern | Main purpose | Simple example |
|---|---|---|
| Singleton | Keep one shared instance of a class | Application settings |
| Factory Method | Let subclasses decide which product to create | Notification service |
| Abstract Factory | Create related objects from one family | Windows or macOS UI components |
| Builder | Construct an object step by step | A user profile with optional fields |
| Prototype | Create a new object by copying an existing one | Copying a prepared shape |

---

## 3. Singleton Pattern

### Concept
Singleton ensures that a class provides one shared instance and a common access point to it. A private constructor prevents outside code from directly creating another instance.

### Java example

See [`SingletonExample.java`](src/SingletonExample.java).

### Advantages
- Provides controlled access to a shared instance.
- Avoids unnecessary duplicate instances.
- Can be initialized only when first needed.

### Limitations
- Global access can make testing harder.
- Shared mutable state needs careful handling.

### Suitable use cases
Application configuration or a shared service when one instance is genuinely required.

---

## 4. Factory Method Pattern

### Concept
Factory Method defines a creation method in a creator class. Subclasses override that method to decide which concrete product should be returned.

### Java example

See [`FactoryMethodExample.java`](src/FactoryMethodExample.java).

### Advantages
- Client code can depend on an interface instead of a concrete class.
- New product types can be introduced with new creator classes.

### Limitations
- Additional product types may require additional creator subclasses.
- The class structure can become larger.

### Suitable use cases
Notification systems, plugin systems, and frameworks that allow subclasses to select products.

---

## 5. Abstract Factory Pattern

### Concept
Abstract Factory provides an interface for creating a family of related objects. The client uses the factory interface without depending on the concrete product classes.

### Java example

See [`AbstractFactoryExample.java`](src/AbstractFactoryExample.java).

### Advantages
- Keeps related products compatible.
- Makes it easier to switch between product families.
- Hides concrete product creation from the client.

### Limitations
- Introduces several interfaces and classes.
- Adding a new product type may require updating every concrete factory.

### Suitable use cases
Cross-platform user interfaces where each platform has its own matching buttons, checkboxes, and other components.

---

## 6. Builder Pattern

### Concept
Builder separates the construction of a complex object from the final object itself. It allows an object to be configured step by step, especially when it has optional fields.

### Java example

See [`BuilderExample.java`](src/BuilderExample.java).

### Advantages
- Makes object creation easier to read.
- Avoids constructors with many parameters.
- Can validate values before creating the final object.

### Limitations
- Requires an additional builder class.
- May be unnecessary for objects with only a few simple fields.

### Suitable use cases
Creating user profiles, configuration objects, documents, or HTTP requests with optional settings.

---

## 7. Prototype Pattern

### Concept
Prototype creates a new object by copying an existing object. It is useful when preparing a new object from scratch would be repetitive or expensive.

### Java example

See [`PrototypeExample.java`](src/PrototypeExample.java).

### Advantages
- Reuses an already configured object as a starting point.
- Reduces repeated initialization.
- Can create objects without depending on their concrete creation process.

### Limitations
- Copying nested mutable objects requires care.
- Shallow copies may unintentionally share internal objects.

### Suitable use cases
Copying prepared shapes, game objects, templates, or preconfigured application objects.

---

## 8. Comparison and Selection Guide

| Requirement | Pattern to consider |
|---|---|
| Exactly one shared instance is needed | Singleton |
| A subclass should select a product | Factory Method |
| Several related products must be created together | Abstract Factory |
| An object has many optional fields or construction steps | Builder |
| A new object should be made from an existing one | Prototype |

### Key differences

- **Factory Method** usually delegates the creation of one product to a creator subclass.
- **Abstract Factory** creates a family of related product types.
- **Builder** focuses on the steps used to construct one complex object.
- **Prototype** focuses on copying an existing object.
- **Singleton** controls the number of instances.

A design pattern should be used when it solves a real design problem. Using a pattern unnecessarily can make a small program more complicated.

---

## 9. How to Compile and Run

Install JDK 17 or later. Open a terminal in the project folder and run one example at a time:

```bash
javac src/SingletonExample.java
java -cp src SingletonExample
```

Replace `SingletonExample` with `FactoryMethodExample`, `AbstractFactoryExample`, `BuilderExample`, or `PrototypeExample` to run another example.

## 10. Conclusion

Creational design patterns provide different ways to control and organize object creation. Singleton manages a shared instance, Factory Method delegates product selection, Abstract Factory creates related product families, Builder supports step-by-step construction, and Prototype creates objects through copying. Understanding their differences helps developers choose a suitable solution instead of making object creation unnecessarily complex.

## References

1. Gamma, E., Helm, R., Johnson, R., and Vlissides, J. *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley, 1994.
2. Freeman, E. and Robson, E. *Head First Design Patterns*, 2nd ed. O'Reilly, 2020.
3. Bloch, J. *Effective Java*, 3rd ed. Addison-Wesley, 2018.
4. Refactoring.Guru, [Creational Design Patterns](https://refactoring.guru/design-patterns/creational-patterns).
5. Oracle, [Java SE Documentation](https://docs.oracle.com/en/java/).
6. Adapted for study from the reference repository: [Anom-27/Creational-Design-Pattern](https://github.com/Anom-27/Creational-Design-Pattern).

---

**Academic note:** This is an adapted study version for learning. Review the examples, run the programs, and make sure you can explain each pattern in your own words before submitting or presenting the work.
