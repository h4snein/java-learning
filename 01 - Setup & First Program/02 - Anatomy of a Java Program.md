# 🏗️ Anatomy of a Java Program

> Every Java program follows the same structural rules. Understanding why each part exists makes everything else click into place.

---

## The Smallest Building Block: Methods (Functions)

A **method** is a block of code that performs a specific task. Think of it like a button on a TV remote — each button does one thing.

Examples of what methods do:
- Send an email
- Convert pounds to kilograms
- Validate a user's input
- Calculate a mortgage payment

```java
void sendEmail() {
    // code to send an email
}
```

Parts of a method:
- `void` — the **return type** (void means it returns nothing)
- `sendEmail` — the **name** (descriptive, camelCase)
- `()` — **parentheses** for parameters (empty if none)
- `{}` — **curly braces** containing the actual code

---

## The Entry Point: `main`

Every Java program must have exactly one `main` method. This is where execution begins — Java looks for it first and runs everything inside it.

```java
public static void main(String[] args) {
    // Java starts executing here
}
```

- `public` — accessible from anywhere
- `static` — belongs to the class, not an instance (more on this later)
- `void` — doesn't return a value
- `main` — the magic name Java looks for
- `String[] args` — parameters for command-line input (ignore for now)

---

## The Container: Classes

Methods don't exist alone — they must live inside a **class**. A class is a container that groups related methods together.

Think of a supermarket: vegetables section, fruits section, cleaning products. Each section holds related items. Similarly, a class holds related methods.

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, Java!");
    }

    void sendEmail() {
        // another method in the same class
    }
}
```

- Classes use **PascalCase**: `Main`, `ShoppingCart`, `EmailService`
- Methods use **camelCase**: `main`, `sendEmail`, `calculateMortgage`

---

## The Organiser: Packages

As programs grow, you get hundreds of classes. **Packages** group related classes together — just like folders on your computer.

```java
package com.yourname;    // This class belongs to this package
```

**Convention:** the base package is the reverse of your domain name:
- Website: `codewithmosh.com` → Package: `com.codewithmosh`
- No website? Use `com.yourname` — it's just a namespace, not a real URL

---

## The Access Modifier: `public`

`public` means this class or method can be accessed from other classes. It's the most permissive access level.

Other modifiers exist (`private`, `protected`) — you'll learn them when studying OOP.

---

## Complete Minimal Program

```java
package com.yourname;       // 1. Package declaration

public class Main {         // 2. Class declaration (PascalCase)

    public static void main(String[] args) {   // 3. Entry point method
        System.out.println("Hello, Java!");    // 4. Statement (ends with ;)
    }
}
```

Every single part is required. Remove any one and the program won't work.

---

## How Java Compiles and Executes

```
Step 1: Compilation
  Main.java  →  javac compiler  →  Main.class (bytecode)

Step 2: Execution
  Main.class  →  JVM  →  Native machine code (runs on your OS)
```

- **JDK** (Java Development Kit) — contains `javac` compiler + JRE
- **JRE** (Java Runtime Environment) — contains the JVM
- **JVM** (Java Virtual Machine) — converts bytecode → native code for your OS

This is why Java is platform-independent: the bytecode is the same everywhere, the JVM handles the OS-specific translation.

---

## Statements End with `;`

Every statement in Java must end with a semicolon. This is the same as C# and C++.

```java
System.out.println("Hello!");   // ✅ correct
System.out.println("Hello!")    // ❌ missing semicolon — compile error
```

---

## Comments

Comments are notes for humans — the compiler ignores them completely.

```java
// This is a single-line comment

/*
   This is a
   multi-line comment
*/

System.out.println("Hello!"); // inline comment
```

Use comments to explain *why* code does something, not *what* it does (the code itself should show that).

---

## ✍️ Practice

1. Create a new Java project and write `Hello, [Your Name]!` to the console
2. Remove the `package` line — observe the warning
3. Remove the semicolon from a statement — observe the compile error
4. Add a comment above `main` explaining what the program does
5. Try the `sout` shortcut: type `sout` then press Tab

---

*Previous → [[01 - Installing JDK & IntelliJ]] | Next → [[01 - Variables]]*
