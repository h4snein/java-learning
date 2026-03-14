# 🔢 Primitive Types

> Java has 8 built-in primitive types for storing simple values: numbers, characters, and booleans. Choosing the right type saves memory and prevents errors.

---

## The 8 Primitive Types

| Type | Size | Range | Use For |
|------|------|-------|---------|
| `byte` | 1 byte | -128 to 127 | Small numbers (age, score) |
| `short` | 2 bytes | -32,768 to 32,767 | Medium numbers |
| `int` | 4 bytes | -2 billion to 2 billion | Most whole numbers |
| `long` | 8 bytes | Very large numbers | View counts, timestamps |
| `float` | 4 bytes | Decimal numbers (less precision) | Simple decimals |
| `double` | 8 bytes | Decimal numbers (more precision) | Most decimals |
| `char` | 2 bytes | Single character | Letters, symbols |
| `boolean` | — | `true` or `false` | Yes/no flags |

---

## Whole Number Types

```java
byte age = 30;               // one byte is enough for age (max 127)
short population = 30_000;   // two bytes
int viewsCount = 1_234_567;  // four bytes — most common for whole numbers
long largeNumber = 3_000_000_000L;  // must add L suffix for longs
```

> **Underscore tip:** Use `_` as a digit separator for readability — just like commas in documents. `1_000_000` is clearer than `1000000`.

> **Long suffix:** Java treats numeric literals as `int` by default. For a value too large for `int`, add `L` (uppercase preferred — lowercase `l` looks like `1`).

---

## Decimal Number Types

```java
float price = 10.99F;       // must add F suffix — Java defaults to double
double precise = 3.14159;   // default for decimals — no suffix needed
```

> **Float suffix:** Java defaults decimal literals to `double`. Add `F` suffix when declaring a `float`.

```java
float price = 10.99;    // ❌ compile error: incompatible types (double cannot fit in float)
float price = 10.99F;   // ✅ correct
```

---

## Characters

```java
char letter = 'A';     // single quotes — single character only
char digit  = '9';     // this is the CHARACTER '9', not the number 9
```

- Always surround single characters with **single quotes** `''`
- **Double quotes** `""` are for strings (multiple characters)
- `char` supports international characters because it's 2 bytes (Unicode)

---

## Booleans

```java
boolean isEligible = true;
boolean hasAccount = false;
```

Only two values: `true` or `false`. Used for flags, conditions, and decisions.

---

## Choosing the Right Type

| Scenario | Recommended Type |
|----------|----------------|
| Someone's age | `byte` |
| Price of a product | `double` or `float` |
| Number of YouTube views | `int` or `long` |
| Is someone logged in? | `boolean` |
| A single letter | `char` |
| User's annual salary | `int` or `long` |

Don't always default to `int` and `double`. Choose the smallest type that fits your data — it makes your intent clearer.

---

## Reserved Keywords

All these type names are **reserved keywords** in Java — you cannot use them as variable names:

`byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean`, `void`, `public`, `static`, `class`, `final`, `if`, `else`, `for`, `while`, `return`, `new`, `true`, `false`, `null`, ...

---

## ✍️ Practice

1. Declare a variable for each of the 8 primitive types with sensible values
2. Try storing `3_000_000_000` in an `int` — observe the error, then fix it with `long`
3. Try `float price = 10.99;` without the `F` — observe the error, then fix it
4. Print the value of each variable with `System.out.println()`

---

*Previous → [[01 - Variables]] | Next → [[03 - Reference Types]]*
