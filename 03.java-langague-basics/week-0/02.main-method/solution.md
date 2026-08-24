# 📝 Solution: Understanding the main Method

**Student Name:** Zay Moe Yan

**Date:** 2026-08-24

---

## 1. Application Entry Point

### Commands

```bash
javac Application.java

java Application
```

### Output

```text
Application started
Application finished
```

### Entry Point

> The `main` method serves as the entry point for the Java application. When the program is executed, the JVM looks for the `main` method to start the execution.

---

## 2. Parts of `main`

| Part            | Explanation |
|-----------------|-------------|
| `public`        | The method is accessible from anywhere. |
| `static`        | The method belongs to the class, not an instance. |
| `void`          | The method does not return any value. |
| `main`          | The name of the entry point method. |
| `String[] args` | The command-line arguments passed to the program. |

---

## 3. Class Without `main`

### Compile Result

```text
no errors
```

### Run Result

```text
Error: Main method not found in class Calculator, please define the main method as:
   public static void main(String[] args)
or a JavaFX application class must extend javafx.application.Application
```

### Does Every Class Need `main`?

> Not every class needs a `main` method. The `main` method is only required for classes that are intended to be executed.

### Valid Class vs Launchable Class

> A valid class is one that can be compiled without errors, while a launchable class is one that contains a `main` method and can be executed.

---

## 4. Multiple Entry Points

### `java First`

```text
First program
```

### `java Second`

```text
Second program
```

### Can a Project Contain Multiple `main` Methods?

> Yes, a project can contain multiple `main` methods, but only one `main` method is executed at a time, depending on which class is specified when running the program. Each class with a `main` method can serve as a separate entry point for the application.

---

## 5. Execution Flow

```text
java Application
       ↓
JVM Starts
       ↓
Application Class Is Loaded
       ↓
main() Is Selected
       ↓
Statements Execute
       ↓
Program Output
```

### Explanation

> The execution flow starts when the `java` command is invoked with the class name. The JVM loads the specified class, looks for the `main` method, and executes the statements within it, producing the program's output.

---

## 6. Reflection

**Why does every class not need a `main` method?**

> Every class does not need a `main` method because not all classes are intended to be executed directly and are defined as entry points. Some classes may serve as utility classes, data models, or components that are used by other classes.