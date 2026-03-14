# 🛠️ Installing JDK & IntelliJ

> You need two things: the JDK (which contains the compiler and runtime) and IntelliJ IDEA (the IDE where you write code). Both are free.

---

## What You Need

| Tool | Purpose |
|------|---------|
| **JDK** (Java Development Kit) | Compiler (`javac`), runtime (`java`), standard libraries |
| **IntelliJ IDEA Community** | Write, run, and debug Java code (free IDE) |

---

## Step 1: Install the JDK

1. Search for **"JDK download"** or go to [oracle.com/java/technologies/downloads](https://www.oracle.com/java/technologies/downloads/)
2. Select **Java SE** (Standard Edition)
3. Choose your OS: Windows `.exe`, Mac `.dmg`, Linux `.tar.gz`
4. Accept the license agreement and download
5. Run the installer — click through the wizard, enter your password if prompted
6. Done — Java is now installed on your machine

> Verify with: open a terminal and type `java -version`. You should see something like `java version "17.0.9"`.

---

## Step 2: Install IntelliJ IDEA

1. Search for **"IntelliJ download"** or go to [jetbrains.com/idea](https://www.jetbrains.com/idea/)
2. Download the **Community Edition** — it's completely free and more than enough for this course
3. Mac: drag the app to Applications folder
4. Windows: run the installer and follow the wizard
5. Launch IntelliJ

---

## Step 3: Create Your First Project

1. On the Welcome screen, click **New Project**
2. On the left, select **Java**
3. Make sure **Project SDK** shows the JDK you installed — if not, click the dropdown and select it
4. Click **Next**
5. Check **"Create project from template"** → select **Command Line App**
6. Click **Next**
7. Give your project a name: `HelloWorld`
8. Set the **Base Package**: use `com.yourname` (e.g. `com.alice`) — this is just a namespace
9. Click **Finish**

IntelliJ creates `Main.java` with some boilerplate code.

---

## Understanding the Project Structure

```
HelloWorld/
├── src/
│   └── com/yourname/
│       └── Main.java        ← Your source code lives here
└── out/
    └── production/
        └── HelloWorld/
            └── com/yourname/
                └── Main.class   ← Compiled bytecode (auto-generated)
```

- `src/` = your source code (`.java` files)
- `out/` = compiled bytecode (`.class` files) — IntelliJ manages this automatically

---

## Running Your First Program

IntelliJ auto-generates this in `Main.java`:

```java
package com.yourname;

public class Main {
    public static void main(String[] args) {
        // write your code here
        System.out.println("Hello World");
    }
}
```

To run it:
- Click the **▶ green triangle** next to `main` on the left margin
- Or press `Ctrl + R` on Mac / `Shift + F10` on Windows

You'll see `Hello World` in the output panel at the bottom.

---

## Two Ways to Run Java (Under the Hood)

### Via IntelliJ (automatic)
IntelliJ handles compilation and execution for you. One click.

### Via Terminal (manual)
```bash
# Compile .java to .class bytecode
javac Main.java

# Run the bytecode (from the src/ directory)
java com.yourname.Main
```

IntelliJ does both steps automatically — it calls `javac` then `java` behind the scenes.

---

## Key IntelliJ Shortcuts

| Action | Mac | Windows |
|--------|-----|---------|
| Run program | `Ctrl + R` | `Shift + F10` |
| Auto-complete | `Tab` | `Tab` |
| Rename variable | `Shift + F6` | `Shift + F6` |
| Quick fix / suggestion | `Alt + Enter` | `Alt + Enter` |
| Format code | `Cmd + Alt + L` | `Ctrl + Alt + L` |
| Find in file | `Cmd + F` | `Ctrl + F` |

---

## ✍️ Practice

1. Install JDK and verify with `java -version` in terminal
2. Install IntelliJ and create the HelloWorld project
3. Replace `"Hello World"` with your own name — run it
4. Try typing `sout` then pressing `Tab` — IntelliJ generates `System.out.println()` for you

---

*Previous → [[Java Overview & Use Cases]] | Next → [[02 - Anatomy of a Java Program]]*
