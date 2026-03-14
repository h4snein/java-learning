# ⌨️ Reading Input

> Java's `Scanner` class reads input from the user in the terminal. It can read whole lines, individual words, numbers, and more.

---

## Setting Up Scanner

```java
import java.util.Scanner;

Scanner scanner = new Scanner(System.in);
```

- `System.in` = the terminal's standard input stream
- Create the `Scanner` **once**, outside any loops

---

## Reading Different Types

```java
byte    b = scanner.nextByte();
short   s = scanner.nextShort();
int     i = scanner.nextInt();
long    l = scanner.nextLong();
float   f = scanner.nextFloat();
double  d = scanner.nextDouble();
boolean b = scanner.nextBoolean();
String  w = scanner.next();        // reads one word (stops at space)
String  l = scanner.nextLine();    // reads entire line (including spaces)
```

---

## Adding a Label

Use `System.out.print()` (not `println`) so the cursor stays on the same line:

```java
System.out.print("Age: ");
byte age = scanner.nextByte();
System.out.println("You are " + age);
```

---

## `next()` vs `nextLine()`

```java
// next() reads one token (one word — stops at whitespace)
System.out.print("Name: ");
String name = scanner.next();
// Input: "Mosh Hamedani" → name = "Mosh" (stops at space)

// nextLine() reads everything up to Enter
System.out.print("Name: ");
String name = scanner.nextLine();
// Input: "Mosh Hamedani" → name = "Mosh Hamedani"
```

Use `nextLine()` when you want to capture multi-word input.

---

## Trimming Whitespace

Users often accidentally type leading or trailing spaces. Always trim:

```java
String name = scanner.nextLine().trim();
```

---

## Input Validation with a Loop

Keep asking until the user provides a valid value:

```java
Scanner scanner = new Scanner(System.in);
int principal = 0;

while (true) {
    System.out.print("Principal ($1K - $1M): ");
    principal = scanner.nextInt();
    if (principal >= 1_000 && principal <= 1_000_000)
        break;
    System.out.println("Enter a value between 1,000 and 1,000,000.");
}
```

---

## Reading in a Loop (Quit on "quit")

```java
Scanner scanner = new Scanner(System.in);
String input = "";

while (true) {
    System.out.print("Input: ");
    input = scanner.next().toLowerCase();
    if (input.equals("quit"))
        break;
    System.out.println(input);
}
```

---

## ✍️ Practice

1. Write a program that asks for the user's name and age — print `"Hello, Alice! You are 28."`
2. Ask for two numbers and print their sum
3. Add input validation: keep asking until the user enters a number between 1 and 100
4. Write a loop that echoes back whatever the user types until they type `"exit"`

---

*Previous → [[04 - Formatting Numbers]] | Next → [[01 - Comparison & Logical Operators]]*
