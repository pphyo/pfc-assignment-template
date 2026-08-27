# 📝 Solution: Understanding the main Method

**Student Name:** [Hein Khant Lin]

**Date:** [2004-03-19]

---

## 1. Application Entry Point

### Commands

```bash
[javac Application.java
java Application]

[run command]
```

### Output

```text
[Application started]
```

### Entry Point

> [The main method is the entry point of a traditional Java application. When the program starts, the JVM looks for and executes the main method.]

---

## 2. Parts of `main`

| Part            | Explanation |
|-----------------|-------------|
| `public`        | [Allows the JVM to access the main method.]    |
| `static`        | [Allows the method to run without creating an object of the class.]    |
| `void`          | [Means the method does not return a value.]    |
| `main`          | [The name of the method used as the program entry point.]    |
| `String[] args` | [Stores command-line arguments passed to the program.]    |

---

## 3. Class Without `main`

### Compile Result

```text
[Compilation successful. Calculator.class was created.]
```

### Run Result

```text
[Error: Main method not found in class Calculator]
```

### Does Every Class Need `main`?

> [No. Every class does not need a main method.]

### Valid Class vs Launchable Class

> [A valid class can compile successfully even without a main method. However, a class cannot be launched directly as a traditional Java application unless it has a valid entry point.]

---

## 4. Multiple Entry Points

### `java First`

```text
[This is the First class]
```

### `java Second`

```text
[This is the Second class]
```

### Can a Project Contain Multiple `main` Methods?

> [Yes. A Java project can contain multiple classes with their own main methods. Each class can be run separately by specifying its class name with the java command.]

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

> [First, the java Application command starts the Java Virtual Machine (JVM). The JVM loads the Application class and looks for its main method. After finding the main method, it executes the statements inside it. Finally, the result is displayed as the program output.]

---

## 6. Reflection

**Why does every class not need a `main` method?**

> [Not every class is designed to start a program. Some classes are used to store data, perform calculations, or provide methods that are used by other classes. Usually, only the class used as the starting point of the application needs a main method.]