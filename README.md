# ☕ Java Learning Path — From Zero to Mortgage Calculator

> A structured, beginner-friendly training plan to take you from absolute zero to writing real Java programs including a working Mortgage Calculator. 

---

## 🗺️ How This Vault Is Organised

```
Java Learning/
├── README.md                              ← You are here
├── 00 - Why Java/
│   └── Java Overview & Use Cases.md
├── 01 - Setup & First Program/
│   ├── 01 - Installing JDK & IntelliJ.md
│   └── 02 - Anatomy of a Java Program.md
├── 02 - Foundations/
│   ├── 01 - Variables.md
│   ├── 02 - Primitive Types.md
│   ├── 03 - Reference Types.md
│   ├── 04 - Strings.md
│   └── 05 - Arrays.md
├── 03 - Operations/
│   ├── 01 - Arithmetic Expressions.md
│   ├── 02 - Casting & Type Conversion.md
│   ├── 03 - The Math Class.md
│   ├── 04 - Formatting Numbers.md
│   └── 05 - Reading Input.md
├── 04 - Control Flow/
│   ├── 01 - Comparison & Logical Operators.md
│   ├── 02 - If Statements.md
│   ├── 03 - Ternary & Switch Statements.md
│   └── 04 - Loops.md
├── 05 - Clean Code/
│   └── 01 - Clean Coding Principles.md
├── 06 - Projects/
│   ├── Project 01 - Mortgage Calculator.md
│   └── Project 02 - FizzBuzz.md
└── 07 - What's Next/
    └── Java Roadmap & Career Paths.md
```

---

## 🎯 Learning Objectives

By the end of this vault you will be able to:

- [ ] Explain how Java code compiles and executes (JDK, bytecode, JVM)
- [ ] Understand Java program structure (package, class, method, main)
- [ ] Declare and use all primitive types (byte, short, int, long, float, double, char, boolean)
- [ ] Understand the difference between primitive and reference types
- [ ] Work with Strings and their key methods
- [ ] Create and manipulate arrays (1D and 2D)
- [ ] Write arithmetic expressions with correct operator precedence
- [ ] Perform implicit and explicit type casting
- [ ] Use the Math and NumberFormat classes
- [ ] Read input from the user with Scanner
- [ ] Build decision logic with if/else, ternary, and switch
- [ ] Write for, while, do-while, and for-each loops
- [ ] Apply clean code principles: meaningful names, constants, no magic numbers
- [ ] Build a working Mortgage Calculator with input validation

---

## 📅 Suggested Weekly Schedule

| Week | Focus | Folder |
|------|-------|--------|
| Week 1 | Why Java + Setup + Program Structure | `00` + `01` |
| Week 2 | Variables, Primitive & Reference Types | `02` (01–03) |
| Week 3 | Strings + Arrays | `02` (04–05) |
| Week 4 | Arithmetic, Casting, Math, I/O | `03` |
| Week 5 | Control Flow: Operators + If/Switch | `04` (01–03) |
| Week 6 | Loops + Clean Code | `04` (04) + `05` |
| Week 7 | Projects | `06` |

---

## ⚡ Quick-Start (Day 1)

1. Download JDK from [oracle.com](https://www.oracle.com/java/technologies/downloads/)
2. Download IntelliJ IDEA Community Edition (free) from [jetbrains.com](https://www.jetbrains.com/idea/)
3. Create a new project → select Java → use command-line app template
4. In `Main.java`, type:

```java
package com.yourname;

public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, Java World!");
    }
}
```

5. Press `Ctrl+R` (Mac) or click ▶ — you just ran Java! 🎉

---

## 🔑 Core Concepts Cheatsheet

### Program Structure
```java
package com.yourname;          // Package declaration

public class Main {            // Class — container for methods
    public static void main(String[] args) {   // Entry point
        System.out.println("Hello!");
    }
}
```

### Variables & Types
```java
byte age = 30;
int viewsCount = 1_234_567;
long largeNumber = 3_000_000_000L;
float price = 10.99F;
double pi = 3.14159;
char letter = 'A';
boolean isEligible = true;
String message = "Hello, World!";
```

### Arrays
```java
int[] numbers = {2, 3, 5, 1, 4};
Arrays.sort(numbers);
System.out.println(Arrays.toString(numbers));
```

### If Statement
```java
if (temperature > 30) {
    System.out.println("Hot day!");
} else if (temperature > 20) {
    System.out.println("Nice day!");
} else {
    System.out.println("Cold day!");
}
```

### For Loop
```java
for (int i = 0; i < 5; i++) {
    System.out.println("Hello " + i);
}
```

### While Loop
```java
Scanner scanner = new Scanner(System.in);
while (true) {
    String input = scanner.next().toLowerCase();
    if (input.equals("quit")) break;
    System.out.println(input);
}
```

---

## 💬 Mantras to Code By

> *"Any fool can write code that a computer can understand. Good programmers write code that humans can understand." — Martin Fowler*

> *"Write once, run anywhere — Java's JVM makes this possible on Windows, Mac, and Linux."*

> *"Always use meaningful, descriptive variable names. Never use v, x1, or m1."*

> *"Avoid magic numbers. Use named constants to explain what your numbers mean."*

> *"Don't repeat yourself (DRY). If you're writing the same code twice, extract it into a method."*

---

## 🔗 Resources

- [oracle.com/java](https://www.oracle.com/java/) — Official Java downloads
- [docs.oracle.com/javase](https://docs.oracle.com/javase/tutorial/) — Official Java tutorials
- [IntelliJ IDEA](https://www.jetbrains.com/idea/) — Best Java IDE (free Community edition)
- [Codewith Mosh](https://codewithmosh.com) — Full Java series by the course instructor
- [Java API Docs](https://docs.oracle.com/en/java/javase/17/docs/api/) — Full standard library reference

---

