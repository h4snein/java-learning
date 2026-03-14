# 🔁 Loops

> Loops execute a block of code repeatedly. Java has four types: `for`, `while`, `do-while`, and `for-each`. Each suits different situations.

---

## Why Loops?

Without loops — repeating code manually:
```java
System.out.println("Hello 1");
System.out.println("Hello 2");
System.out.println("Hello 3");
System.out.println("Hello 4");
System.out.println("Hello 5");
```

With a loop:
```java
for (int i = 1; i <= 5; i++)
    System.out.println("Hello " + i);
```

---

## 1. For Loop — When You Know the Count

```java
for (int i = 0; i < 5; i++) {
    System.out.println("Hello " + i);
}
```

Three parts inside `()`:
- `int i = 0` — initialise counter
- `i < 5` — condition (loop runs while true)
- `i++` — increment after each iteration

```java
// Count up: 0 1 2 3 4
for (int i = 0; i < 5; i++)
    System.out.println(i);

// Count down: 5 4 3 2 1
for (int i = 5; i > 0; i--)
    System.out.println(i);

// Count up, human-friendly (1-5)
for (int i = 1; i <= 5; i++)
    System.out.println(i);
```

---

## 2. While Loop — When You Don't Know the Count

Use when the number of repetitions depends on a condition that changes at runtime:

```java
int i = 5;
while (i > 0) {
    System.out.println(i);
    i--;
}
```

**Best use case:** loop until the user types "quit":

```java
Scanner scanner = new Scanner(System.in);

while (true) {
    System.out.print("Input: ");
    String input = scanner.next().toLowerCase();
    if (input.equals("quit"))
        break;
    System.out.println(input);
}
```

---

## 3. Do-While Loop — Always Executes at Least Once

The condition is checked **after** the first execution:

```java
Scanner scanner = new Scanner(System.in);
String input;

do {
    System.out.print("Input (type 'quit' to exit): ");
    input = scanner.next().toLowerCase();
    System.out.println(input);
} while (!input.equals("quit"));
```

- `while` loop: check condition **first** — may never execute
- `do-while` loop: check condition **last** — always executes at least once

> In practice, `do-while` is rarely used. Prefer `while` in most situations.

---

## 4. For-Each Loop — Iterate Over Arrays/Collections

Cleaner syntax for iterating over every element:

```java
String[] fruits = {"Apple", "Mango", "Orange"};

// For-each (simpler)
for (String fruit : fruits) {
    System.out.println(fruit);
}

// Equivalent for loop
for (int i = 0; i < fruits.length; i++) {
    System.out.println(fruits[i]);
}
```

**For-each limitations:**
- Always iterates **forward only** — can't go in reverse
- No access to the **index** of the current element
- If you need the index or reverse iteration, use a regular `for` loop

---

## Break and Continue

### `break` — Exit the loop immediately

```java
while (true) {
    String input = scanner.next();
    if (input.equals("quit"))
        break;   // jumps out of the loop entirely
    System.out.println(input);
}
```

### `continue` — Skip to the next iteration

```java
while (true) {
    String input = scanner.next().toLowerCase();
    if (input.equals("pass"))
        continue;   // skip printing, go back to top of loop
    if (input.equals("quit"))
        break;
    System.out.println(input);
}
```

---

## Infinite Loop Pattern

A very common professional technique — loop forever, break out when you're done:

```java
while (true) {
    // ... get input or do work ...
    if (conditionToStop)
        break;
}
```

> ⚠️ Always ensure there's a `break` or a reachable exit condition. An infinite loop without an exit will consume 100% CPU and hang your program.

---

## Choosing the Right Loop

| Situation | Best Loop |
|-----------|-----------|
| Known number of repetitions | `for` |
| Unknown repetitions, check first | `while` |
| Must execute at least once | `do-while` |
| Iterate over every item in an array | `for-each` |
| Loop until user says quit | `while (true)` + `break` |

---

## ✍️ Practice

1. Print all even numbers from 2 to 20 using a `for` loop
2. Print numbers from 10 to 1 (countdown) using a `for` loop
3. Write a `while` loop that echoes input until the user types `"stop"`
4. Iterate over a `String[]` of colours using `for-each` and print each
5. Skip the word `"skip"` using `continue` in a loop

---

*Previous → [[03 - Ternary & Switch Statements]] | Next → [[01 - Clean Coding Principles]]*
