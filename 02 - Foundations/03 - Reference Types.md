# 🔗 Reference Types

> Unlike primitive types which store values directly, reference types store the **address** (reference) of an object in memory. This subtle difference has important consequences.

---

## Primitive vs Reference

| | Primitive | Reference |
|--|-----------|-----------|
| Stores | The actual value | The address of an object |
| Example | `int age = 30` | `Date now = new Date()` |
| Memory | Allocated automatically | Must use `new` operator |
| Members | None | Has methods and fields |
| Copying | Copies the value | Copies the reference (both point to same object) |

---

## Creating a Reference Type

Use the `new` operator to allocate memory for the object:

```java
import java.util.Date;

Date now = new Date();
System.out.println(now);   // prints current date and time
```

- `Date` is a **class** — a blueprint for creating date objects
- `new Date()` creates a new **instance** (object) of that class
- `now` holds the **address** of that object in memory, not the date value itself

---

## Objects Have Members

Reference types have **methods** (functions) and **fields** (variables) you can access with the dot operator:

```java
Date now = new Date();
long timeMs = now.getTime();    // method — returns milliseconds since 1970
System.out.println(timeMs);
```

Primitive types do NOT have members:
```java
int age = 30;
age.    // nothing useful here — primitives have no methods
```

---

## How Memory Works

```java
// Primitive: value stored directly at memory location
int x = 1;
int y = x;    // y gets a COPY of the value 1
x = 2;
// y is still 1 — they are independent
```

```java
// Reference: only the address is copied
Point p1 = new Point(1, 1);   // object at memory address 100
Point p2 = p1;                // p2 also points to address 100 — SAME OBJECT
p1.x = 2;
System.out.println(p2.x);    // 2 — both variables see the same change!
```

This is the critical difference. **Reference types are copied by reference**, not by value.

---

## The `Point` Example

```java
import java.awt.Point;

Point point1 = new Point(1, 1);
Point point2 = point1;          // both point to the SAME object

point1.x = 2;                   // modify through point1
System.out.println(point2.x);   // 2 — point2 also changed!
```

There is only one `Point` object in memory. `point1` and `point2` are just two labels pointing to the same location.

---

## Packages and `import`

Reference types are defined in **packages**. To use a type from a different package, you must import it:

```java
import java.util.Date;    // import the Date class from java.util package
```

IntelliJ adds this automatically when you type a class name and press Enter.

Some packages are automatically imported — notably `java.lang`, which contains `String`, `System`, `Math`, and others.

---

## Null — The Absence of a Reference

A reference variable that hasn't been assigned yet holds `null`:

```java
Date deadline = null;    // points to nothing
System.out.println(deadline);  // prints "null"
deadline.getTime();      // ❌ NullPointerException — no object to call methods on!
```

Always initialise reference variables before using them.

---

## ✍️ Practice

1. Create a `Date` object and print it
2. Create two `Point` objects set to `(1,1)`. Copy one into the other — modify `x` via the first and print both
3. Observe that the change appears in both — explain why
4. Declare `Date d = null;` and try calling `d.getTime()` — observe the NullPointerException

---

*Previous → [[02 - Primitive Types]] | Next → [[04 - Strings]]*
