# 📝 Solution: Java Imports

**Student Name:** [Hein Khant Lin]

**Date:** [2004-03-19]

---

## 1. Fully Qualified Type Name

### Compile and Run Commands

```bash
[javac Main.java]

[java Main]
```

### Program Output

```text
[Hello World]
```

---

## 2. Using `import`

### Import Declaration

```java
[import java.util.Scanner;]
```

### Program Output

```text
[Hello World]
```

### What Changed?

> [The program behavior did not change. Only the way the type name was written changed. Instead of writing the fully qualified name java.util.Scanner, we can use the simple name Scanner after importing it.]

---

## 3. Fully Qualified vs Simple Name

### Fully Qualified Name

```text
[java.util.Scanner]
```

### Simple Name

```text
[Scanner]
```

### Explanation

> [The fully qualified name includes the package name and the class name. The simple name only includes the class name. The import statement allows us to use the simple name instead of writing the full package name every time.]

---

## 4. What Does `import` Do?

**Selected Answer:** [ 2  ]

### Explanation

> [import allows us to use a class from another package by using its simple name instead of its fully qualified name. It does not copy or move the class into our project. It simply tells the compiler which type we want to refer to.]

---

## 5. `java.lang`

### `String`

```text
Package: [java.lang]
```

### `System`

```text
Package: [java.lang]
```

### Why Is No Explicit Import Required?

> [Classes in the java.lang package are automatically imported by Java. Therefore, we can use classes such as String and System without writing an explicit import statement.]

---

## 6. Same-Package Types

### Does `Main` Need to Import `Customer`?

> [No. If Main and Customer are in the same package, Main does not need to import Customer. Classes in the same package can normally refer to each other directly by their simple names.]

---

## 7. Complete Java File Structure

Given:

```java
package com.example.demo;

import java.util.Scanner;

public class Main {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
    }
}
```

### Package Declaration

> [package com.example.demo; tells Java that the Main class belongs to the com.example.demo package.]

### Import Declaration

> [import java.util.Scanner; allows the program to use the Scanner class by its simple name instead of writing java.util.Scanner every time.]

### Class Declaration

> [public class Main declares a public class named Main.]

### Main Method

> [public static void main(String[] args) is the main method where Java starts executing the program.]

### Statement

> [Scanner scanner = new Scanner(System.in); creates a Scanner object that can be used to read input from the keyboard.]

---

## 8. Final Mental Model

### `package`

> [package tells Java which package the class belongs to. It helps organize classes and prevents naming conflicts.]

### `import`

> [import allows us to use a class from another package by its simple name.]

### `class`

> [class declares a class, which is a structure used to define objects, data, and behavior.]

### `main`

> [main is the entry point of a Java application. The JVM starts the program by calling the main method.]

### Statements

> [Statements are instructions that tell the program what to do. For example, creating a Scanner object is a statement.]

---

## Final Reflection

Explain why the following two declarations refer to the same Java type:

```java
java.util.Scanner scanner;
```

and:

```java
import java.util.Scanner;

// ...

Scanner scanner;
```

> [Both declarations refer to the same Java type, java.util.Scanner. In the first example, the fully qualified name java.util.Scanner is written directly. In the second example, java.util.Scanner is imported first, so the simple name Scanner can be used. The import statement only provides a shorter way to refer to the type; it does not create a different class or copy the class.]