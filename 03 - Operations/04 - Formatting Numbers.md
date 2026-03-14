# 💰 Formatting Numbers

> Raw numbers like `1234567.891` aren't user-friendly. Java's `NumberFormat` class formats them as currency, percentages, or localised numbers.

---

## The `NumberFormat` Class

`NumberFormat` is in the `java.text` package:

```java
import java.text.NumberFormat;
```

It is an **abstract class** — you can't use `new NumberFormat()`. Instead, use its static factory methods to get a pre-configured instance.

---

## Factory Methods

| Method | Returns |
|--------|---------|
| `NumberFormat.getCurrencyInstance()` | Format as currency (`$1,234.57`) |
| `NumberFormat.getPercentInstance()` | Format as percentage (`10%`) |
| `NumberFormat.getNumberInstance()` | Format with thousands separator (`1,234,567`) |

---

## Formatting as Currency

```java
import java.text.NumberFormat;

NumberFormat currency = NumberFormat.getCurrencyInstance();
String formatted = currency.format(1_234_567.891);
System.out.println(formatted);   // $1,234,567.89
```

- Adds currency symbol (`$` for US locale)
- Inserts commas every 3 digits
- Rounds to 2 decimal places

---

## Formatting as Percentage

```java
NumberFormat percent = NumberFormat.getPercentInstance();
String formatted = percent.format(0.1);
System.out.println(formatted);   // 10%
```

Pass the decimal form (`0.1`) — `NumberFormat` converts it to `10%` automatically.

---

## Method Chaining

Since `getCurrencyInstance()` returns a `NumberFormat` object, you can chain directly to `.format()` without a variable:

```java
String result = NumberFormat.getCurrencyInstance().format(1_234_567.891);
System.out.println(result);   // $1,234,567.89
```

This is cleaner when you only need the formatted value once.

---

## Using in the Mortgage Calculator

```java
double mortgage = /* calculation */;

String formattedMortgage = NumberFormat.getCurrencyInstance().format(mortgage);
System.out.println("Monthly payment: " + formattedMortgage);
// Monthly payment: $1,073.64
```

---

## ✍️ Practice

1. Format `9_999_999.99` as currency — observe the output
2. Format `0.075` as a percentage — observe the output
3. Use method chaining: `NumberFormat.getCurrencyInstance().format(value)` in a single line
4. Format a negative number as currency — what does it look like?

---

*Previous → [[03 - The Math Class]] | Next → [[05 - Reading Input]]*
