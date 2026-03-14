# 🌿 If Statements

> If statements let programs make decisions. They execute different code depending on whether conditions are true or false.

---

## Basic If Statement

```java
int temperature = 32;

if (temperature > 30) {
    System.out.println("It's a hot day!");
    System.out.println("Drink plenty of water.");
}
```

- Curly braces `{}` define the **code block** to execute if the condition is true
- If there's only one statement, braces are optional (but recommended for clarity)

---

## If-Else

```java
if (temperature > 30) {
    System.out.println("Hot day!");
} else {
    System.out.println("Not a hot day.");
}
```

---

## If-Else If-Else

```java
if (temperature > 30) {
    System.out.println("Hot day!");
} else if (temperature > 20) {
    System.out.println("Nice day!");
} else {
    System.out.println("Cold day!");
}
```

**Important:** Only the first matching condition is executed. The rest are skipped.

---

## Simplifying Boolean Assignments

Avoid amateurish patterns:

```java
// ❌ Amateur: writing an if to assign a boolean
boolean hasHighIncome;
if (income > 100_000) {
    hasHighIncome = true;
} else {
    hasHighIncome = false;
}

// ✅ Professional: assign the boolean expression directly
boolean hasHighIncome = (income > 100_000);
```

The expression `income > 100_000` **already evaluates to true or false** — no if needed.

---

## Variable Scope in If Blocks

Variables declared inside an `if` block are scoped to that block:

```java
if (income > 100_000) {
    boolean hasHighIncome = true;   // scoped here
}
System.out.println(hasHighIncome);  // ❌ cannot resolve symbol
```

Declare the variable **before** the if block if you need it outside:

```java
boolean hasHighIncome = false;
if (income > 100_000) {
    hasHighIncome = true;
}
System.out.println(hasHighIncome);  // ✅
```

---

## Order Matters: Most Specific First

Put the most specific conditions at the top:

```java
// ❌ Wrong order — 15 matches the FIRST condition (fizz), never reaches fizzbuzz
if (number % 5 == 0) System.out.println("Fizz");
else if (number % 3 == 0) System.out.println("Buzz");
else if (number % 5 == 0 && number % 3 == 0) System.out.println("FizzBuzz");  // never reached

// ✅ Correct — most specific first
if (number % 5 == 0 && number % 3 == 0) System.out.println("FizzBuzz");
else if (number % 5 == 0) System.out.println("Fizz");
else if (number % 3 == 0) System.out.println("Buzz");
else System.out.println(number);
```

---

## ✍️ Practice

1. Write a temperature checker: > 30 = hot, > 20 = nice, else = cold
2. Simplify `if (x > 0) result = true; else result = false;` into one line
3. Write loan eligibility: income > 100K OR credit score > 700, AND no criminal record → print "Eligible" or "Not Eligible"
4. Trace through the FizzBuzz logic manually for numbers 5, 10, 15, and 7

---

*Previous → [[01 - Comparison & Logical Operators]] | Next → [[03 - Ternary & Switch Statements]]*
