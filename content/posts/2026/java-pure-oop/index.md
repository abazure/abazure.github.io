---
title: "Java Is Not a Pure OOP Language! Here Is the Proof"
date: 2026-05-15
tags: ["java", "oop"]
description: "Java is synonymous with OOP, but is it really a pure object-oriented language? The answer is no. Here is why, in plain language."
aliases: ["/posts/ternyata-java-bukanlah-bahasa-oop-murni-ini-buktinya/"]
---

## Introduction

Java is closely associated with **Object-Oriented Programming** (OOP). No wonder
many people assume Java is a **pure** object-oriented language (*pure OOP*). The
reality: **Java is not a pure OOP language.**

What does "pure" mean? A language is called pure OOP if **everything is an
object**, even numbers, and every operation happens through a _method_ on an
object. Java is not entirely like that.

Let's look at the reasons.

## 1. Primitive Types Are Not Objects

Java has **primitive types** such as `int`, `boolean`, `char`, and `double`.
These values are **not objects**. They are stored directly as raw data, not as
instances of a class.

```java
int number = 10;        // primitive, not an object
Integer boxed = 20;     // object (wrapper class)
```

## 2. Static Members

`static` members (variables or methods) **belong to the class, not to an
object**. That means we can use them **without creating an object** first. This
strays a little from the pure OOP idea, where everything should go through an
object.

```java
class MathUtil {
    static int square(int n) {
        return n * n;
    }
}

MathUtil.square(5);   // called without 'new MathUtil()'
```

## 3. Procedural Constructs

Java has statements such as loops (`for`, `while`) and conditionals (`if`,
`switch`) that stand on their own, **outside any object context**. This is a
trait of the **procedural** style, not of pure objects.

```java
for (int i = 0; i < 3; i++) {
    System.out.println(i);   // a plain loop, not done through an object
}
```

## 4. No Multiple Class Inheritance

Java **does not allow** a class to inherit from more than one class at once (to
avoid confusion such as the *diamond problem*). Instead, Java only permits
multiple inheritance through **interfaces**.

```java
// class Child extends Parent1, Parent2 { }   // <- NOT allowed

class Child extends Parent implements Skill1, Skill2 { }  // one class + many interfaces
```

## 5. Built-in Operators for Primitives

Operations on primitive types use **built-in operators** such as `+`, `-`, and
`*`, not method calls on objects. In pure OOP languages, even addition is really
a "message" sent to an object.

```java
int sum = 3 + 4;     // uses the '+' operator, not 3.add(4)
```

## So Which Languages Are Pure OOP?

Some languages considered **purely object-oriented** are:

- **Smalltalk**
- **Ruby**
- **Eiffel**
- **Self**
- **Newspeak**

In these languages even the number `3` is an object, and `3 + 4` really means
"send the message `+` with the argument `4` to the object `3`".

## Summary

| Java Trait | Why It Is Not Pure OOP |
|---|---|
| Primitive types (`int`, `boolean`) | Not objects |
| `static` members | Belong to the class, not an object |
| `for`, `if`, `while` | Procedural constructs |
| `+`, `-`, `*` operators | Not object methods |
| Single inheritance | Multiple inheritance only through interfaces |

## Conclusion

Java is a **strongly object-oriented** language, but **not a pure OOP** one. It
deliberately mixes OOP with procedural elements and primitive types for the sake
of **performance** and **ease of use**.

So if someone asks "Is Java pure OOP?", the answer is: **no**.
