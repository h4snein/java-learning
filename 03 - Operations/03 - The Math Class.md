# 📐 The Math Class

> Java's built-in `Math` class provides methods for common mathematical operations — rounding, absolute values, powers, square roots, random numbers, and more.

---

## No Import Needed

`Math` lives in `java.lang`, which is automatically imported. Just use it directly.

```java
Math.round(1.7);   // works without any import
```

---

## Key Math Methods

### `round()` — Round to nearest integer

```java
int rounded = (int) Math.round(1.5);   // 2
int rounded = (int) Math.round(1.4);   // 1
```

Note: `Math.round(double)` returns a `long`, so cast to `int` if needed.

### `ceil()` — Round up (ceiling)

```java
int ceiling = (int) Math.ceil(1.1);    // 2
int ceiling = (int) Math.ceil(1.9);    // 2
```

### `floor()` — Round down

```java
int floor = (int) Math.floor(1.9);    // 1
int floor = (int) Math.floor(1.1);    // 1
```

### `abs()` — Absolute value

```java
int abs = Math.abs(-10);   // 10
```

### `max()` and `min()`

```java
int bigger  = Math.max(5, 10);   // 10
int smaller = Math.min(5, 10);   // 5
```

### `pow()` — Power / exponent

```java
double result = Math.pow(2, 10);   // 1024.0 (2 to the power of 10)
double result = Math.pow(1.05, 30);  // used in mortgage calculation
```

### `sqrt()` — Square root

```java
double root = Math.sqrt(16);   // 4.0
```

### `random()` — Random number between 0.0 and 1.0

```java
double r = Math.random();              // e.g. 0.4728...
int random0to99 = (int)(Math.random() * 100);   // 0 to 99
int random1to100 = (int)(Math.random() * 100) + 1;  // 1 to 100
```

> Always cast the whole expression, not just `Math.random()`.

---

## Math Constants

```java
Math.PI    // 3.141592653589793
Math.E     // 2.718281828459045
```

---

## Practical Example: Mortgage Formula

The mortgage calculator uses `Math.pow()`:

```java
double monthlyInterest = annualInterest / PERCENT / MONTHS_IN_YEAR;
int numberOfPayments = years * MONTHS_IN_YEAR;

double mortgage = principal
    * (monthlyInterest * Math.pow(1 + monthlyInterest, numberOfPayments))
    / (Math.pow(1 + monthlyInterest, numberOfPayments) - 1);
```

---

## ✍️ Practice

1. Use `Math.pow(2, 8)` — what is 2⁸?
2. Generate 5 random integers between 1 and 10
3. Calculate the ceiling and floor of `7.3` and `7.9`
4. Find the larger of `Math.PI` and `3.14` using `Math.max()`

---

*Previous → [[02 - Casting & Type Conversion]] | Next → [[04 - Formatting Numbers]]*
