---
title: "Why Is Composition Preferred Over Inheritance in OOP?"
toc: true
date: 2026-06-30
tags: ["java", "oop"]
description: "OOP has a famous principle: composition over inheritance. Why is composition often preferred? Let's talk it through in simple terms."
aliases: ["/posts/kenapa-composition-lebih-disukai-daripada-inheritance-dalam-oop/"]
---

## Introduction

In object-oriented programming (OOP), there are two common ways to reuse code
from one class in another: **inheritance** and **composition**.

There is a very well-known design principle: **"composition over inheritance"**,
meaning favor composition over inheritance. Why? First, let's understand the
difference between the two.

## Inheritance: The "is-a" Relationship

Inheritance is used when a class **is** a kind of another class. For example, a
`Cat` **is an** `Animal`, so `Cat` inherits the traits of `Animal`.

> **Analogy:** A child inherits traits from their parents. `extends` in Java
> means "pass down traits".

```java
class Animal {
    void breathe() {
        System.out.println("Breathing...");
    }
}

class Cat extends Animal {   // Cat "is-a" Animal
    void meow() {
        System.out.println("Meow!");
    }
}
```

Trouble starts when people force inheritance where the relationship is not true.
For example `Car extends Engine`, even though a car is **not** an engine; it
**has** an engine.

## Composition: The "has-a" Relationship

Composition is used when a class **contains** another class as one of its parts.
A car **has** an engine, so an `Engine` object is placed inside `Car`.

> **Analogy:** A computer "has" a processor, RAM, and an SSD. The computer does
> not "inherit" a processor; it is assembled from those components.

```java
class Engine {
    void start() {
        System.out.println("Engine started");
    }
}

class Car {
    private Engine engine = new Engine();   // Car "has-a" Engine

    void start() {
        engine.start();   // delegate the work to the component
    }
}
```

## Why Is Composition Preferred?

### 1. Flexibility

With composition we can **change behavior while the program is running** (at
*runtime*) just by swapping components. For example, a car can get a petrol or an
electric engine without changing the `Car` class.

```java
interface Engine {
    void start();
}

class PetrolEngine implements Engine {
    public void start() { System.out.println("Petrol engine roars"); }
}

class ElectricEngine implements Engine {
    public void start() { System.out.println("Electric engine hums"); }
}

class Car {
    private Engine engine;

    Car(Engine engine) {     // the engine is chosen when the object is created
        this.engine = engine;
    }

    void start() {
        engine.start();
    }
}

// Just pick the engine:
Car tesla = new Car(new ElectricEngine());
Car avanza = new Car(new PetrolEngine());
```

### 2. Loose Coupling

A class no longer depends heavily on another class's internals. `Car` only needs
to know that `Engine` has a `start()` method, without caring how the engine works
inside.

### 3. Avoiding Inheritance Problems

Deeply layered inheritance can cause problems, one of them being the **diamond
problem**: the confusion that arises when a class inherits from two "parents"
that have the same method. Java even **forbids** inheriting from multiple classes
to avoid this. Composition has no such problem.

### 4. Better Encapsulation

Composition hides components inside the class and exposes only what is really
needed. Inheritance tends to expose the parent's "insides" to its children, which
blurs the boundaries.

### 5. Code Reuse

We can **assemble** small components to produce a variety of behaviors. The same
components (`Engine`, `GPS`, `Radio`) can be reused across many different classes.

### 6. Easier to Maintain

As long as a component's "contract" (*interface*) does not change, changes inside
the component will not break the classes that use it. This makes maintenance much
safer than with tightly bound inheritance.

## Summary

| Aspect | Inheritance | Composition |
|---|---|---|
| Relationship | "is-a" | "has-a" |
| Coupling | Tight | Loose |
| Changing behavior at *runtime* | Hard | Easy (swap components) |
| *Diamond problem* risk | Yes | No |
| Maintenance | More fragile | Safer |

## Conclusion

Inheritance is not a bad thing; it is still useful when the **"is-a"**
relationship truly fits. But in most cases, **composition** gives a design that is
more flexible, loosely coupled, and easier to maintain.

The rule of thumb: **use composition as your default**, and use inheritance only
when an object really **is** a kind of another object.
