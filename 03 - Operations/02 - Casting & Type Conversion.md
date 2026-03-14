# 🔄 Casting & Type Conversion

> Sometimes you need to convert a value from one type to another — either automatically (implicit) or manually (explicit). Java has strict rules about when each applies.

---

## Implicit Casting (Automatic)

Happens automatically when there is **no risk of data loss** — moving from a smaller type to a larger type:

```
byte → short → int → long → float → double
```

```java
short x = 1;
int y = x + 2;      // short is automatically widened to int — no data loss
System.out.println(y);   // 3
```

Java silently creates an anonymous int copy of `x`, adds 2, and stores the result in `y`.

---

## Explicit Casting (Manual)

Required when moving from a **larger type to a smaller type** — there is a risk of data loss, so you must be explicit:

```java
double x = 1.1;
int y = (int) x;    // explicit cast — decimal part LOST
System.out.println(y);   // 1 (not 1.1!)
```

Syntax: `(targetType) value`

```java
double result = (double) 10 / 3;   // cast 10 to double → 3.3333
int rounded = (int) (Math.random() * 100);  // must cast whole expression
```

---

## String → Number Conversion

You **cannot** cast a string to a number directly — they are incompatible types. Use the wrapper class parse methods:

```java
// String to int
String s = "123";
int x = Integer.parseInt(s);    // 123

// String to double
String d = "1.99";
double price = Double.parseDouble(d);   // 1.99

// String to float
float f = Float.parseFloat("3.14");

// String to long
long l = Long.parseLong("9999999999");
```

**Why does this matter?** In every UI framework — Android, web forms, desktop apps — user input arrives as a String. You must parse it to a number to do math.

---

## Number → String Conversion

```java
int age = 30;
String s = String.valueOf(age);     // "30"
String s = Integer.toString(age);   // "30"
String s = "" + age;                // "30" — concatenation trick
```

---

## Common Casting Pitfalls

### 1. Casting only applies to the immediate value

```java
// WRONG: casts only Math.random(), not the whole expression
int x = (int) Math.random() * 100;   // always 0! (0.xx cast to int = 0, then * 100 = 0)

// CORRECT: cast the entire expression
int x = (int) (Math.random() * 100); // 0-99
```

### 2. `long` result from `Math.round()`

```java
long rounded = Math.round(3.7);     // returns long
int r = (int) Math.round(3.7);      // explicit cast needed for int
```

---

## Wrapper Classes

Every primitive type has a **wrapper class** in `java.lang`:

| Primitive | Wrapper Class |
|-----------|--------------|
| `byte` | `Byte` |
| `short` | `Short` |
| `int` | `Integer` |
| `long` | `Long` |
| `float` | `Float` |
| `double` | `Double` |
| `char` | `Character` |
| `boolean` | `Boolean` |

These wrapper classes provide utility methods like `parseInt`, `parseDouble`, `valueOf`, `toString`, `MIN_VALUE`, `MAX_VALUE`.

---

## ✍️ Practice

1. Declare `short x = 1` and add it to `int y = 2` — observe implicit casting
2. Declare `double d = 9.99` and cast it to `int` — observe the truncation
3. Parse the string `"42"` to an integer using `Integer.parseInt()` and add 8 to it
4. Try `Integer.parseInt("hello")` — observe the NumberFormatException

---

*Previous → [[01 - Arithmetic Expressions]] | Next → [[03 - The Math Class]]*
