# ➕ Arithmetic Expressions

> Java uses the same arithmetic operators as math, with a few important differences worth knowing — especially around integer division and operator precedence.

---

## Basic Arithmetic Operators

```java
int result;

result = 10 + 3;    // 13  — addition
result = 10 - 3;    // 7   — subtraction
result = 10 * 3;    // 30  — multiplication
result = 10 / 3;    // 3   — integer division (truncates decimal!)
result = 10 % 3;    // 1   — modulus (remainder)
```

---

## Integer Division

When both operands are integers, Java returns an integer — the decimal part is **truncated**, not rounded:

```java
int result = 10 / 3;    // 3 (not 3.33)
```

To get a floating-point result, at least one operand must be a `double` or `float`:

```java
double result = (double) 10 / 3;   // 3.3333...
```

---

## Increment and Decrement

```java
int x = 1;

x++;   // x becomes 2 (postfix increment)
++x;   // x becomes 3 (prefix increment)
x--;   // x becomes 2 (postfix decrement)

// Same result when used alone — difference matters in expressions:
int y = x++;   // y = current x, THEN x increments
int y = ++x;   // x increments FIRST, THEN y = new x
```

---

## Compound Assignment Operators

Shorthand for `x = x + something`:

```java
x += 2;   // x = x + 2
x -= 2;   // x = x - 2
x *= 2;   // x = x * 2
x /= 2;   // x = x / 2
x %= 2;   // x = x % 2
```

---

## Operator Precedence

Multiplication and division happen **before** addition and subtraction — same as in maths:

```java
int result = 10 + 3 * 2;   // = 10 + 6 = 16 (NOT 26)
```

Use parentheses to force a different order:

```java
int result = (10 + 3) * 2;   // = 13 * 2 = 26
```

**Order:** Parentheses `()` → `*` `/` `%` → `+` `-`

---

## Modulus (Remainder) — Practical Uses

The `%` operator returns the remainder of division:

```java
10 % 5 == 0   // 10 is divisible by 5
11 % 5 == 1   // 11 is NOT divisible by 5
15 % 3 == 0   // divisible by 3
```

Common uses:
- Check if a number is even: `n % 2 == 0`
- Check divisibility: `n % 5 == 0`
- Wrap around a range: `index % arrayLength`
- FizzBuzz logic!

---

## ✍️ Practice

1. Calculate `(100 + 3 * 2) / 7` — what is the result? Now add parentheses to get a different result
2. Write `x += 3` and show it's equivalent to `x = x + 3`
3. Use `%` to check if numbers 1–20 are even or odd
4. What is `7 / 2`? What is `(double) 7 / 2`? Print both and explain the difference

---

*Previous → [[05 - Arrays]] | Next → [[02 - Casting & Type Conversion]]*
