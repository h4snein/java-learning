# ⚖️ Comparison & Logical Operators

> Comparison operators evaluate relationships between values. Logical operators combine multiple conditions. Together they form the foundation of all decision-making in Java.

---

## Comparison Operators

These produce a `boolean` result (`true` or `false`):

| Operator | Meaning | Example | Result |
|----------|---------|---------|--------|
| `==` | Equal to | `x == y` | true if x equals y |
| `!=` | Not equal | `x != y` | true if x ≠ y |
| `>` | Greater than | `x > y` | true if x > y |
| `>=` | Greater than or equal | `x >= y` | true if x ≥ y |
| `<` | Less than | `x < y` | true if x < y |
| `<=` | Less than or equal | `x <= y` | true if x ≤ y |

```java
int x = 1, y = 1;
System.out.println(x == y);   // true
System.out.println(x != y);   // false
System.out.println(x > y);    // false
System.out.println(x <= y);   // true
```

> **⚠️ Don't confuse `=` (assignment) with `==` (equality)**

---

## Boolean Expressions

An expression that produces a `boolean` value:

```java
boolean isHot = temperature > 30;
boolean isAdult = age >= 18;
boolean hasAccount = true;
```

---

## Logical Operators

Combine multiple boolean expressions:

### `&&` — Logical AND (both must be true)

```java
boolean isWarm = temperature > 20 && temperature < 30;
// true only if BOTH conditions are true
```

### `||` — Logical OR (at least one must be true)

```java
boolean isEligible = hasHighIncome || hasGoodCredit;
// true if EITHER condition is true
```

### `!` — Logical NOT (reverse)

```java
boolean noCriminalRecord = !hasCriminalRecord;
// true if hasCriminalRecord is false
```

---

## Real-World Rule Example

"An applicant is eligible for a loan if they have high income OR good credit, AND they have no criminal record":

```java
boolean isEligible = (hasHighIncome || hasGoodCredit) && !hasCriminalRecord;
```

Parentheses clarify the intended precedence — always use them when combining `&&` and `||`.

---

## Short-Circuit Evaluation

Java is smart — it stops evaluating as soon as it knows the result:

- `&&`: if the left side is `false`, the right side is **skipped** (can never be true)
- `||`: if the left side is `true`, the right side is **skipped** (already true)

```java
// If hasHighIncome is true, hasGoodCredit is never checked
boolean isEligible = hasHighIncome || hasGoodCredit;
```

---

## Comparing Strings

**Never use `==` for strings** — it compares memory addresses:

```java
String input = "hello";
input == "hello"            // unreliable — may be true or false
input.equals("hello")       // ✅ always correct — compares content
input.equalsIgnoreCase("HELLO")  // ✅ case-insensitive
```

---

## ✍️ Practice

1. Declare `x = 5` and `y = 10` — print the result of `x > y`, `x == y`, `x != y`
2. Write a condition: temperature is between 20 and 30 (inclusive)
3. Write a loan eligibility check: high income OR good credit, AND no criminal record
4. Check if a string `input` equals `"quit"` (case-insensitive)

---

*Previous → [[05 - Reading Input]] | Next → [[02 - If Statements]]*
