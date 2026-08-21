# 📝 Solution: Understanding the `main` Method

**Student Name:** [Min Aung Hla Oo]
**Date:** [2026-08-19]

---

## 1. Application Entry Point

### Commands

```bash
javac Hello.java
java Hello
```

### Output

```text
Hello
```

### Entry Point

> The `main` method is the entry point of a Java application. When we run a class with the `java` command, the JVM looks for a valid `public static void main(String[] args)` method and starts execution from there.

---

## 2. Parts of `main`

| Part            | Explanation                                                                    |
| --------------- | ------------------------------------------------------------------------------ |
| `public`        | Makes the method accessible to the JVM from outside the class.                 |
| `static`        | Allows the JVM to call the method without creating an object of the class.     |
| `void`          | Means the method does not return a value.                                      |
| `main`          | The special method name that the JVM looks for as the application entry point. |
| `String[] args` | An array of strings used to receive command-line arguments.                    |

---

## 3. Class Without `main`

### Compile Result

```text
Compilation successful.
```

### Run Result

```text
Error: Main method not found in class Calculator,
please define the main method as:
   public static void main(String[] args)
```

### Does Every Class Need `main`?

> No. Every Java class does not need a `main` method. A class only needs `main` if it is intended to be directly launched as a Java application.

### Valid Class vs Launchable Class

> A valid Java class can be compiled without having a `main` method. However, a class that we want to launch directly using the `java` command must have a valid `public static void main(String[] args)` method.

---

## 4. Multiple Entry Points

### `java First`

```text
First class
```

### `java Second`

```text
Second class
```

### Can a Project Contain Multiple `main` Methods?

> Yes. A Java project can contain multiple classes, and each class can have its own `main` method. We can choose which class to run by specifying its class name with the `java` command. Only the `main` method of the class being launched is executed as the entry point.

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

> When we run `java Application`, the JVM starts and loads the `Application` class. It then looks for the `public static void main(String[] args)` method. After finding the `main` method, the JVM begins executing its statements from top to bottom. The statements produce the program's output.

---

## 6. Reflection

**Why does every class not need a `main` method?**

> Not every class is designed to be an independent application. Some classes are used as helper classes, model classes, utility classes, or libraries. These classes are normally used by other classes. Only a class that needs to be launched directly as a Java application requires a `main` method.
