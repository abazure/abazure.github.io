---
title: "Programming Paradigms Supported by Java"
toc: true
date: 2026-06-23
tags: ["java", "programming"]
description: "Java is more than just an object-oriented language. Get to know six programming paradigms Java supports, with simple examples."
aliases: ["/posts/paradigma-pemrograman-yang-didukung-java/"]
---

## Introduction

When people hear the word **Java**, the first thing that usually comes to mind is
*Object-Oriented Programming* (OOP). In fact, Java is a **multi-paradigm**
language, meaning it supports several styles of writing programs at once.

A **programming paradigm** is a "point of view" or style for structuring a
program. It is like cooking: some people follow a recipe step by step, while
others prefer to prepare all the ingredients in neat bowls first. The goal is the
same (a finished dish), but the approach is different.

Here are six paradigms Java supports.

## 1. Object-Oriented Programming (OOP)

This is Java's main paradigm. Here a program is built from **objects**, which
combine data and behavior. OOP has four pillars: *abstraction* (hiding detail),
*inheritance*, *encapsulation* (wrapping), and *polymorphism* (taking many forms).

> **Analogy:** Imagine a cake mold (*class*) that can be used to make many cakes
> (*objects*). Every cake has the same shape, but each can have a different
> flavor.

```java
class Animal {
    void makeSound() {
        System.out.println("An animal makes a sound");
    }
}

class Cat extends Animal {   // inheritance
    @Override
    void makeSound() {
        System.out.println("Meow!");
    }
}
```

## 2. Imperative Programming

In the **imperative** paradigm, we tell the computer **step by step** what to do
to change the program's *state*. It usually relies on statements such as loops
and conditionals.

> **Analogy:** Like giving someone instructions: "take a glass, fill it with
> water, then drink."

```java
int total = 0;
for (int i = 1; i <= 5; i++) {
    total = total + i;   // change the value of 'total' step by step
}
System.out.println(total); // 15
```

## 3. Procedural Programming

The **procedural** paradigm is part of the imperative style, but the code is
grouped into **procedures** or **functions/methods**. These functions process the
data and control the program flow.

> **Analogy:** Instead of writing one long recipe, we break it into several named
> steps, for example an `add()` _function_.

```java
static int add(int a, int b) {
    return a + b;
}

public static void main(String[] args) {
    System.out.println(add(3, 4)); // 7
}
```

## 4. Concurrent Programming

Java has built-in support for **concurrent programming**, which means running
several tasks **at the same time** (*multithreading*). This keeps a program
responsive, for example downloading a file while the UI stays clickable.

Java provides many tools for this in the `java.util.concurrent` package.

> **Analogy:** Like a kitchen with several chefs cooking different orders at the
> same time, instead of one chef doing everything in sequence.

```java
Thread thread = new Thread(() -> {
    System.out.println("Running in a separate thread");
});
thread.start();
```

## 5. Functional Programming

Since **Java 8**, Java has supported **functional programming**. Here we treat
functions as "first-class citizens" that can be stored and passed around like
ordinary data. The features include *lambda expressions*, the *Stream API*, and
*functional interfaces*.

> **Analogy:** Like handing a recipe to an automatic machine that then processes
> the list of ingredients without us managing the loop by hand.

```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5);

int evenSum = numbers.stream()
        .filter(n -> n % 2 == 0)   // keep the even ones
        .mapToInt(n -> n)
        .sum();

System.out.println(evenSum); // 6
```

## 6. Generic Programming

With **generics**, Java lets us write classes and methods that work safely with
**many data types**. The goal is reusable code without giving up *type safety*.

> **Analogy:** Like a storage box that can be labeled "books only" or "shoes
> only". The contents differ, but the box is the same and we will not put things
> in the wrong one.

```java
List<String> names = new ArrayList<>();   // Strings only
names.add("Alice");
// names.add(123);  // <- rejected at compile time, safe!
```

## Summary

| Paradigm | Core Idea |
|---|---|
| **OOP** | Programs are built from objects (data + behavior) |
| **Imperative** | Step-by-step commands that change *state* |
| **Procedural** | Code grouped into functions/procedures |
| **Concurrent** | Running many tasks at the same time |
| **Functional** | Functions as data, using lambdas and Streams |
| **Generic** | Type-safe code for many data types |

## Conclusion

Java is often known as an OOP language, but it can do far more than that. By
supporting six paradigms at once (OOP, imperative, procedural, concurrent,
functional, and generic), Java gives us the freedom to pick the style that best
fits each problem.

Understanding these paradigms makes us more flexible *programmers*: we know when
to use objects, when a simple function is enough, and when to use the power of
functional programming.
