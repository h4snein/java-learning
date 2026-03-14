# ❓ Ternary & Switch Statements

> The ternary operator is a concise one-line alternative to simple if-else. Switch statements cleanly handle multiple discrete values.

---

## Ternary Operator

The ternary operator condenses a simple if-else into one line:

```
condition ? valueIfTrue : valueIfFalse
```

```java
// If statement version (verbose)
String className;
if (income > 100_000)
    className = "First";
else
    className = "Economy";

// Ternary version (professional, clean)
String className = income > 100_000 ? "First" : "Economy";
```

Use ternary for **simple, single-value assignments**. For complex logic with multiple lines, use a full if-else.

---

## More Ternary Examples

```java
int age = 20;
String category = age >= 18 ? "Adult" : "Minor";

boolean isEven = (number % 2 == 0) ? true : false;
// Even simpler:
boolean isEven = (number % 2 == 0);   // boolean expression directly
```

---

## Switch Statement

Use `switch` when you have **one variable** with several distinct cases:

```java
String role = "admin";

switch (role) {
    case "admin":
        System.out.println("You are an admin.");
        break;
    case "moderator":
        System.out.println("You are a moderator.");
        break;
    default:
        System.out.println("You are a guest.");
}
```

- `case "value":` — matches when the variable equals that value
- `break` — jumps out of the switch block after the matching case
- `default` — executes if no case matches (like `else`)

---

## Why `break` Is Important

Without `break`, Java **falls through** to the next case:

```java
String role = "admin";

switch (role) {
    case "admin":
        System.out.println("Admin");
        // ← no break! falls through to next case
    case "moderator":
        System.out.println("Moderator");   // ALSO executes!
        break;
    default:
        System.out.println("Guest");
}
// Output: Admin, Moderator
```

Always include `break` unless fall-through is intentional.

---

## What Types Can Switch Use?

- `byte`, `short`, `int`, `char`
- `String` (since Java 7)
- **NOT** `long`, `float`, `double`, `boolean`

---

## If vs Switch — When to Use Which

| Use If when... | Use Switch when... |
|----------------|-------------------|
| Ranges: `x > 10 && x < 20` | Single variable with exact values |
| Complex boolean expressions | Many discrete cases for one variable |
| Multiple different variables | Cleaner alternative to many `else if`s |

---

## ✍️ Practice

1. Use the ternary operator to assign `"Pass"` or `"Fail"` based on a score ≥ 50
2. Write a `switch` for days of the week: Monday–Friday prints "Weekday", Saturday–Sunday prints "Weekend"
3. Deliberately omit a `break` in a switch — observe the fall-through behaviour
4. Rewrite one of your if-else chains as a switch (where applicable)

---

*Previous → [[02 - If Statements]] | Next → [[04 - Loops]]*
