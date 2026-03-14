# 📦 Variables

> Variables temporarily store data in computer memory. Instead of repeating a value in 100 places, you give it a name once and reference that name everywhere.

---

## What Is a Variable?

A variable is a named memory location that holds a value. You declare it with a type, a name, and an initial value.

```java
int age = 30;
```

- `int` — the **type** (integer — whole numbers)
- `age` — the **name** (identifier)
- `=` — the **assignment operator**
- `30` — the **initial value**

This stores the number 30 in memory and labels that location `age`.

---

## Declaring and Initialising

```java
int age = 30;                    // declare and initialise in one line
System.out.println(age);         // prints: 30

age = 35;                        // change the value later
System.out.println(age);         // prints: 35
```

You **must** initialise (assign a value to) a variable before reading it.

---

## Multiple Variables

```java
// Each variable on its own line — recommended
int myAge = 30;
int herAge = 25;

// Copy one variable's value into another
herAge = myAge;
System.out.println(herAge);  // 30
```

Technically you can declare multiple variables on one line (`int x = 1, y = 2;`) but this is **not recommended** — it makes code harder to read.

---

## Naming Convention: camelCase

Java uses **camelCase** for variable names:
- First word all lowercase
- Every subsequent word starts with a capital letter

```java
int myAge = 30;              // ✅ camelCase
int viewsCount = 1000000;    // ✅ camelCase
int annual_interest = 5;     // ❌ avoid underscores for variables
int a = 30;                  // ❌ meaningless name
```

**Always use meaningful, descriptive names.** A variable named `v` or `x1` tells nobody — including future-you — what it holds.

---

## Constants: `final`

If a value should never change after initialisation, declare it as `final`:

```java
final float PI = 3.14F;
PI = 3.15F;   // ❌ compile error: cannot assign a value to final variable PI
```

**Convention for constants:** ALL_UPPERCASE with underscores:

```java
final int MONTHS_IN_YEAR = 12;
final int PERCENT = 100;
```

Use constants to **replace magic numbers** — raw numbers with no explanation:

```java
// ❌ Magic numbers — what does 12 mean here?
double monthlyInterest = annualRate / 12 / 100;

// ✅ Self-explanatory with constants
double monthlyInterest = annualRate / MONTHS_IN_YEAR / PERCENT;
```

---

## Variable Scope

A variable declared inside a code block `{}` is only accessible within that block:

```java
if (income > 100_000) {
    boolean hasHighIncome = true;   // scoped to this if block
}
System.out.println(hasHighIncome);  // ❌ compile error — out of scope
```

Declare the variable **outside** the block if you need it beyond it:

```java
boolean hasHighIncome = false;      // declared outside
if (income > 100_000) {
    hasHighIncome = true;           // assigned inside
}
System.out.println(hasHighIncome);  // ✅ accessible here
```

---

## ✍️ Practice

1. Declare `byte age`, `int viewsCount`, and `boolean isActive` — print all three
2. Copy the value of one variable into another — print both
3. Try declaring a variable without a value and printing it — observe the error
4. Declare a `final` constant `MAX_SCORE = 100` and try changing it — observe the error

---

*Previous → [[02 - Anatomy of a Java Program]] | Next → [[02 - Primitive Types]]*
