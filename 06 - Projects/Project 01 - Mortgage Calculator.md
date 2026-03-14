# 🏦 Project 01 — Mortgage Calculator

> Your first real Java project. Build a program that reads loan details from the user and calculates monthly mortgage payments — with full input validation. This brings together everything you've learned.

---

## 🎯 What You'll Build

A command-line program that:
1. Asks for the **principal** (loan amount: $1,000 – $1,000,000)
2. Asks for the **annual interest rate** (1% – 30%)
3. Asks for the **loan period** in years (1 – 30)
4. Calculates the **monthly mortgage payment**
5. Displays the result formatted as **currency**
6. Validates every input — keeps asking until a valid value is entered

**Example session:**
```
Principal ($1K - $1M): 100000
Annual Interest Rate (1-30): 3.92
Period (Years) (1-30): 30
Monthly Payments: $473.28
```

---

## 📋 Concepts Used

- `final` constants (`MONTHS_IN_YEAR`, `PERCENT`)
- `byte`, `int`, `float` variable types
- `Scanner` for reading user input
- `Math.pow()` for exponentiation
- `NumberFormat.getCurrencyInstance()` for formatting output
- `while (true)` + `break` for input validation loops
- Variable scope — declaring outside the loop

---

## 📐 The Mortgage Formula

```
             P × r(1+r)ⁿ
Mortgage = ─────────────────
              (1+r)ⁿ - 1
```

Where:
- `P` = Principal (loan amount)
- `r` = Monthly interest rate = annual rate ÷ 100 ÷ 12
- `n` = Number of payments = years × 12

---

## 🏗️ Starter Template

```java
package com.yourname;

import java.text.NumberFormat;
import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        final int MONTHS_IN_YEAR = 12;
        final int PERCENT = 100;

        Scanner scanner = new Scanner(System.in);

        // TODO: Read principal (1000 – 1,000,000) with validation
        int principal = 0;

        // TODO: Read annual interest rate (1 – 30) with validation
        float annualInterest = 0;

        // TODO: Read period in years (1 – 30) with validation
        byte years = 0;

        // TODO: Calculate monthly interest and number of payments
        // TODO: Calculate mortgage using the formula
        // TODO: Format and print result as currency
    }
}
```

---

## ✅ Full Solution

```java
package com.yourname;

import java.text.NumberFormat;
import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        final int MONTHS_IN_YEAR = 12;
        final int PERCENT = 100;

        Scanner scanner = new Scanner(System.in);

        // --- Read Principal ---
        int principal = 0;
        while (true) {
            System.out.print("Principal ($1K - $1M): ");
            principal = scanner.nextInt();
            if (principal >= 1_000 && principal <= 1_000_000)
                break;
            System.out.println("Enter a value between 1,000 and 1,000,000.");
        }

        // --- Read Annual Interest Rate ---
        float annualInterest = 0;
        while (true) {
            System.out.print("Annual Interest Rate (1-30): ");
            annualInterest = scanner.nextFloat();
            if (annualInterest > 0 && annualInterest <= 30)
                break;
            System.out.println("Enter a value greater than 0 and less than or equal to 30.");
        }

        // --- Read Period in Years ---
        byte years = 0;
        while (true) {
            System.out.print("Period (Years) (1-30): ");
            years = scanner.nextByte();
            if (years >= 1 && years <= 30)
                break;
            System.out.println("Enter a value between 1 and 30.");
        }

        // --- Calculate ---
        double monthlyInterest = annualInterest / PERCENT / MONTHS_IN_YEAR;
        int numberOfPayments = years * MONTHS_IN_YEAR;

        double mortgage = principal
                * (monthlyInterest * Math.pow(1 + monthlyInterest, numberOfPayments))
                / (Math.pow(1 + monthlyInterest, numberOfPayments) - 1);

        // --- Display ---
        String mortgageFormatted = NumberFormat.getCurrencyInstance().format(mortgage);
        System.out.println("Monthly Payments: " + mortgageFormatted);
    }
}
```

---

## Test Cases

| Principal | Rate | Years | Expected Monthly Payment |
|-----------|------|-------|--------------------------|
| 100,000 | 3.92 | 30 | ~$473.28 |
| 500,000 | 5.00 | 25 | ~$2,923.45 |
| 1,000,000 | 2.50 | 15 | ~$6,671.85 |

---

## 🔥 Stretch Challenges

- [ ] Extract input-reading logic into a `readNumber(prompt, min, max)` helper method
- [ ] Print a full **amortization schedule** showing balance remaining after each payment
- [ ] Add a check: if the user enters a non-numeric value (e.g. `"abc"`), catch the exception and prompt again
- [ ] Allow the user to run multiple calculations without restarting the program

---

## ✅ Completion Checklist

- [ ] Program compiles and runs without errors
- [ ] All three inputs are validated correctly
- [ ] Invalid input re-prompts the user (not crash)
- [ ] Calculation matches expected test values
- [ ] Result displayed as currency with `$` sign and commas
- [ ] No magic numbers — constants used throughout
- [ ] All variable names are meaningful and descriptive
- [ ] At least one stretch challenge completed

---

*Previous → [[01 - Clean Coding Principles]] | Next → [[Project 02 - FizzBuzz]]*
