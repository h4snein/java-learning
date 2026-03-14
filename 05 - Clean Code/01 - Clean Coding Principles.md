# ✨ Clean Coding Principles

> "Any fool can write code that a computer can understand. Good programmers write code that humans can understand." — Martin Fowler

Clean code is not just about making it work — it's about making it readable, maintainable, and professional. This is what separates great programmers from average ones.

---

## 1. Use Meaningful, Descriptive Names

Name every variable, method, and class to clearly describe its purpose. Never use single letters or meaningless abbreviations:

```java
// ❌ Cryptic — what do these mean?
int v = 30;
int mi = annualInterest / 100 / 12;
float m = p * (r * Math.pow(1 + r, n)) / (Math.pow(1 + r, n) - 1);

// ✅ Self-documenting
int age = 30;
double monthlyInterest = annualInterest / PERCENT / MONTHS_IN_YEAR;
double mortgage = principal * (monthlyInterest * ...) / (...);
```

**Rule of thumb:** someone else reading your code should understand what a variable holds without needing a comment to explain it.

---

## 2. No Magic Numbers

A "magic number" is a raw number with no explanation. Replace every magic number with a named constant:

```java
// ❌ What does 12 mean? What does 100 mean?
double monthlyInterest = annualRate / 100 / 12;
int numberOfPayments = years * 12;

// ✅ Crystal clear
final int MONTHS_IN_YEAR = 12;
final int PERCENT = 100;

double monthlyInterest = annualRate / PERCENT / MONTHS_IN_YEAR;
int numberOfPayments = years * MONTHS_IN_YEAR;
```

Every magic number you leave in code is a question future readers will have to answer. Don't make them guess.

---

## 3. One Variable Per Line

Declare each variable on its own line — never cram multiple declarations together:

```java
// ❌ Ugly and hard to read
int a = 1, b = 2, c = 3;

// ✅ Clean and clear
int a = 1;
int b = 2;
int c = 3;
```

---

## 4. Avoid Unnecessary If Statements

When assigning a boolean, don't write an if-else — assign the expression directly:

```java
// ❌ Amateur — writing an if to set a boolean
boolean hasHighIncome;
if (income > 100_000)
    hasHighIncome = true;
else
    hasHighIncome = false;

// ✅ Professional
boolean hasHighIncome = (income > 100_000);
```

The expression already evaluates to `true` or `false` — there's no need for the if.

---

## 5. Keep Methods Short and Focused

Each method should do **one thing only**. Long methods that do many things are hard to read, test, and maintain:

```java
// ❌ One giant main() doing everything
public static void main(String[] args) {
    // 50 lines of reading input, validating, calculating, formatting...
}

// ✅ Split into focused methods
public static void main(String[] args) {
    int principal = readPrincipal();
    float annualInterest = readAnnualInterest();
    byte years = readYears();
    double mortgage = calculateMortgage(principal, annualInterest, years);
    printMortgage(mortgage);
}
```

When someone reads `main`, they understand what the program does at a glance. They can then dive into each method for details.

---

## 6. Use `final` for Constants

If a value should never change, declare it `final`. This communicates intent to other developers:

```java
final int MONTHS_IN_YEAR = 12;
MONTHS_IN_YEAR = 13;   // ❌ compile error — the compiler protects you
```

---

## 7. Avoid Deep Nesting

Deeply nested if-else blocks are hard to follow. Prefer a flat structure:

```java
// ❌ Nested — harder to read
if (number % 5 == 0) {
    if (number % 3 == 0) {
        System.out.println("FizzBuzz");
    } else {
        System.out.println("Fizz");
    }
}

// ✅ Flat — easier to read (most specific condition first)
if (number % 5 == 0 && number % 3 == 0)
    System.out.println("FizzBuzz");
else if (number % 5 == 0)
    System.out.println("Fizz");
else if (number % 3 == 0)
    System.out.println("Buzz");
else
    System.out.println(number);
```

---

## 8. Consistent Formatting

- Java uses `{` on the **same line** as the method/class declaration (not a new line)
- Indent with 4 spaces (IntelliJ does this automatically)
- Use **camelCase** for variables and methods: `myAge`, `calculateMortgage`
- Use **PascalCase** for classes: `Main`, `MortgageCalculator`
- Use **ALL_CAPS** for constants: `MONTHS_IN_YEAR`, `MAX_SCORE`

---

## 9. DRY — Don't Repeat Yourself

If you find yourself writing the same logic in two places, extract it into a method:

```java
// ❌ Logic duplicated
while (true) {
    System.out.print("Principal: ");
    principal = scanner.nextInt();
    if (principal >= 1_000 && principal <= 1_000_000) break;
    System.out.println("Try again.");
}

while (true) {
    System.out.print("Annual interest: ");
    annualInterest = scanner.nextFloat();
    if (annualInterest > 0 && annualInterest <= 30) break;
    System.out.println("Try again.");
}

// ✅ Extract into a reusable method
int readNumber(String prompt, int min, int max) { ... }
```

---

## Summary Checklist

- [ ] Every variable has a meaningful name
- [ ] No magic numbers — all raw values replaced with constants
- [ ] No redundant if-else for boolean assignments
- [ ] Each method does one thing
- [ ] No deep nesting
- [ ] No repeated code — DRY principle applied
- [ ] Consistent formatting and naming conventions followed

---

*Previous → [[04 - Loops]] | Next → [[Project 01 - Mortgage Calculator]]*
