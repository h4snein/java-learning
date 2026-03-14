# 📝 Strings

> Strings are sequences of characters — text. They're the most commonly used reference type in Java and come with dozens of built-in methods.

---

## Creating Strings

```java
// Shorthand (preferred)
String message = "Hello, World!";

// Full reference type syntax (redundant — avoid)
String message = new String("Hello, World!");
```

Even though `String` is a reference type, Java provides a shorthand because strings are used so often.

---

## String Concatenation

Use `+` to join strings:

```java
String message = "Hello, World!";
System.out.println(message + "!!");   // Hello, World!!!
System.out.println("Name: " + name + ", Age: " + age);
```

When concatenating a string with a non-string (like an int), Java automatically converts the number to a string.

---

## Strings Are Immutable

**Strings cannot be changed after creation.** Any method that "modifies" a string actually returns a *new* string:

```java
String original = "  Hello, World!  ";
String trimmed = original.trim();       // returns a new string

System.out.println(original);   // "  Hello, World!  " — unchanged
System.out.println(trimmed);    // "Hello, World!"
```

---

## Key String Methods

```java
String msg = "Hello, World!";

// Length
msg.length()              // 13

// Check contents
msg.startsWith("Hello")   // true
msg.endsWith("!!")        // false
msg.contains("World")     // true
msg.indexOf("o")          // 4 (index of first 'o')
msg.indexOf("xyz")        // -1 (not found)

// Transform (return new strings)
msg.toUpperCase()         // "HELLO, WORLD!"
msg.toLowerCase()         // "hello, world!"
msg.replace("!", ".")     // "Hello, World."
msg.trim()                // removes leading/trailing whitespace

// Extract
msg.substring(7)          // "World!"
msg.substring(7, 12)      // "World"
```

---

## Escape Characters

Some characters can't be typed directly inside a string — use escape sequences:

| Escape | Meaning | Example |
|--------|---------|---------|
| `\"` | Double quote | `"He said \"hi\""` |
| `\\` | Backslash | `"C:\\Windows\\System32"` |
| `\n` | New line | `"Line1\nLine2"` |
| `\t` | Tab | `"Name:\tAlice"` |

```java
System.out.println("Hello \"World\"");
// Output: Hello "World"

System.out.println("C:\\Users\\Alice\\Documents");
// Output: C:\Users\Alice\Documents

System.out.println("Line 1\nLine 2");
// Output:
// Line 1
// Line 2
```

---

## Comparing Strings

**Never use `==` to compare strings** — it compares memory addresses, not content:

```java
String a = "hello";
String b = "hello";

a == b          // might be true or false — unreliable
a.equals(b)     // ✅ always true — compares content
```

Always use `.equals()` (or `.equalsIgnoreCase()` for case-insensitive comparison):

```java
String input = scanner.nextLine().toLowerCase();
if (input.equals("quit")) {
    break;
}
```

---

## Method Chaining

Call multiple methods in a row — each returns a new string:

```java
String result = scanner.nextLine().trim().toLowerCase();
// Reads → removes whitespace → converts to lowercase
```

---

## ✍️ Practice

1. Create a string with your full name — print its `length()`
2. Check if it `startsWith("A")` and `contains("e")`
3. Call `toUpperCase()` and `trim()` — print both results, confirm original is unchanged
4. Build a string with a double quote and a backslash inside it
5. Try `"hello" == "hello"` vs `"hello".equals("hello")` — print both

---

*Previous → [[03 - Reference Types]] | Next → [[05 - Arrays]]*
