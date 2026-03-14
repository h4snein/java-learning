# 🔢 Project 02 — FizzBuzz

> A classic programming interview question. Simple enough to build in minutes, rich enough to teach you about operator precedence, condition ordering, and the DRY principle.

---

## 🎯 What You'll Build

A program that reads a number from the user and prints:
- `"Fizz"` if divisible by 5
- `"Buzz"` if divisible by 3
- `"FizzBuzz"` if divisible by both 5 and 3
- The number itself if divisible by neither

**Example runs:**
```
Number: 5    → Fizz
Number: 10   → Fizz
Number: 9    → Buzz
Number: 15   → FizzBuzz
Number: 7    → 7
Number: 2    → 2
```

---

## 📋 Concepts Used

- `Scanner` for reading input
- `%` modulus operator (check divisibility)
- `&&` logical AND
- if / else if / else
- Condition ordering (most specific first)

---

## 🏗️ Starter Template

```java
package com.yourname;

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Number: ");
        int number = scanner.nextInt();

        // TODO: Check divisibility by 5 AND 3 (FizzBuzz) — MOST SPECIFIC FIRST
        // TODO: Check divisibility by 5 only (Fizz)
        // TODO: Check divisibility by 3 only (Buzz)
        // TODO: Otherwise print the number
    }
}
```

---

## ✅ Full Solution

```java
package com.yourname;

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Number: ");
        int number = scanner.nextInt();

        if (number % 5 == 0 && number % 3 == 0)
            System.out.println("FizzBuzz");
        else if (number % 5 == 0)
            System.out.println("Fizz");
        else if (number % 3 == 0)
            System.out.println("Buzz");
        else
            System.out.println(number);
    }
}
```

---

## ⚠️ The Common Mistake

**Wrong order — FizzBuzz never prints:**
```java
if (number % 5 == 0)              // 15 matches here first → prints "Fizz"
    System.out.println("Fizz");
else if (number % 3 == 0)
    System.out.println("Buzz");
else if (number % 5 == 0 && number % 3 == 0)  // NEVER REACHED
    System.out.println("FizzBuzz");
```

Always put the **most specific condition first**. Since 15 is divisible by both 5 and 3, that combined check must come before either individual check.

---

## 🔥 Stretch Challenges

- [ ] Loop from 1 to 100 and print FizzBuzz for all numbers
- [ ] Let the user choose the two divisors (instead of hardcoded 5 and 3)
- [ ] Count how many "Fizz", "Buzz", and "FizzBuzz" values appear from 1 to 100
- [ ] Extend to three conditions: add "Bazz" for multiples of 7, "FizzBazz" for 5 & 7, etc.

---

## ✅ Completion Checklist

- [ ] `5` → `Fizz`
- [ ] `9` → `Buzz`
- [ ] `15` → `FizzBuzz`
- [ ] `7` → `7`
- [ ] `30` → `FizzBuzz`
- [ ] At least one stretch challenge completed

---

*Previous → [[Project 01 - Mortgage Calculator]] | Next → [[Java Roadmap & Career Paths]]*
