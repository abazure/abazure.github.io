---
title: "Shallow Copy vs Deep Copy in Java: What Is the Difference?"
toc: true
date: 2026-07-07
tags: ["java", "oop"]
description: "Copying objects in Java is not as simple as it looks. Learn the difference between shallow and deep copy, with examples and the pitfalls that often cause bugs."
---

## Introduction

Copying an object sounds trivial: just make a copy and you are done. But in Java,
"copying" can mean three very different things, and if you pick the wrong one you
can get a confusing bug: changing one object also changes its "copy".

It all comes down to one thing: in Java, an object variable stores a
**reference** (the address of the object in memory), not the object itself. Let's
go through them one by one.

## The First Trap: Assignment Is Not Copying

Many beginners think `=` copies an object. In fact `=` only copies the
**reference**. The two variables end up pointing to the same object.

> **Analogy:** Think of a document in Google Docs. If you share the *link* with a
> friend, you both open the same file. When your friend edits it, you see the
> change. That is not copying, that is sharing a link.

```java
class Point {
    int x;
    int y;
}

Point a = new Point();
a.x = 10;

Point b = a;      // copies only the reference, not the object
b.x = 99;

System.out.println(a.x);   // 99, it changed too!
```

Because `a` and `b` point to the same object, a change made through `b` is also
visible through `a`. That is why we need a way to really copy.

## Shallow Copy: Copying Only the "Outer Skin"

A **shallow copy** creates a new object and then copies the value of every field
from the old one. The catch: if a field is itself another object (a reference),
only the reference is copied, not the object behind it. So the new and old objects
still **share** the same inner object.

> **Analogy:** You photocopy an invitation that has a QR code leading to a
> WhatsApp group. The photocopy is indeed a new sheet, but its QR code still leads
> to the same group. Change the group and both invitations are affected.

```java
class Address {
    String city;

    Address(String city) {
        this.city = city;
    }
}

class Person {
    String name;
    Address address;      // an object, not a primitive

    Person(String name, Address address) {
        this.name = name;
        this.address = address;
    }

    // shallow copy through a copy constructor
    Person(Person other) {
        this.name = other.name;
        this.address = other.address;   // copies only the address reference
    }
}
```

Let's see the effect:

```java
Address address = new Address("Jakarta");
Person original = new Person("Roni", address);

Person copy = new Person(original);   // shallow copy
copy.address.city = "Bandung";        // change it through the copy

System.out.println(original.address.city);  // "Bandung" -> changed too!
```

The `name` field, a `String`, is copied safely, but `address` is not. Both still
point to the same `Address` object.

## Deep Copy: Copying All the Way Down

A **deep copy** copies an object along with **every object inside it**,
recursively. The result is fully independent: changing the copy never touches the
original.

> **Analogy:** Instead of photocopying an invitation whose QR code leads to the
> old group, you make a new invitation **and** a new group just for it. Now the
> two are completely separate.

How: while copying, also create a new object for every field that is an object.

```java
class Person {
    String name;
    Address address;

    Person(String name, Address address) {
        this.name = name;
        this.address = address;
    }

    // deep copy: address gets a new object
    Person(Person other) {
        this.name = other.name;
        this.address = new Address(other.address.city);   // new Address object
    }
}
```

Now the result is different:

```java
Address address = new Address("Jakarta");
Person original = new Person("Roni", address);

Person copy = new Person(original);   // deep copy
copy.address.city = "Bandung";

System.out.println(original.address.city);  // "Jakarta" -> safe, unchanged!
```

## Watch Out for Collections

The same trap shows up with `List`, `Map`, and other collections. Creating a new
`List` from an old one is not necessarily a deep copy, because the elements inside
may still be the same objects.

```java
List<Address> original = new ArrayList<>();
original.add(new Address("Jakarta"));

// shallow: a new list, but the elements are the same Address objects
List<Address> shallow = new ArrayList<>(original);
shallow.get(0).city = "Bandung";
System.out.println(original.get(0).city);  // "Bandung" -> changed too

// deep: every element gets a new copy
List<Address> deep = new ArrayList<>();
for (Address a : original) {
    deep.add(new Address(a.city));
}
```

## Summary

| Method | New object? | Inner objects |
|---|---|---|
| Assignment (`=`) | No | Shared (same reference) |
| Shallow copy | Yes | Shared (same reference) |
| Deep copy | Yes | Copied too (independent) |

## Conclusion

The key to understanding object copying in Java is realizing that an object
variable stores a reference, not the object. So:

- Use a **shallow copy** if the inner objects are *immutable* (such as `String` or
  `Integer`), or if you deliberately want to share data.
- Use a **deep copy** when the copy must be fully independent and safe to modify
  without affecting the original.

Choosing wrongly between the two is one of the slipperiest sources of bugs in
Java. So every time you copy an object, ask yourself: is the outer skin enough, or
do I need to go all the way down?
