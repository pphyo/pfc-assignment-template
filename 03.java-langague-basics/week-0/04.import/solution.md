# 📝 Solution: Java Imports

**Student Name:** Min Aung Hla Oo
**Date:** 2026-08-21

---

## 1. Fully Qualified Type Name

### Compile and Run Commands

```bash
javac Main.java
java Main
```

### Program Output

```text
Scanner imported using fully qualified name.
```

---

## 2. Using `import`

### Import Declaration

```java
import java.util.Scanner;
```

### Program Output

```text
Scanner imported using import.
```

### What Changed?

> The program behavior does not change. The `import` declaration only allows us to use the simple name `Scanner` instead of writing the fully qualified name `java.util.Scanner`.

---

## 3. Fully Qualified vs Simple Name

### Fully Qualified Name

```text
java.util.Scanner
```

### Simple Name

```text
Scanner
```

### Explanation

> The fully qualified name contains both the package name and the class name. The simple name contains only the class name. An `import` declaration allows Java source code to use the simple name instead of repeatedly writing the fully qualified name.

---

## 4. What Does `import` Do?

**Selected Answer:** 2

### Explanation

> `import` allows a class to refer to a type by its simple name instead of using its fully qualified name every time. It does not copy the class into the program or change the package of the class.

---

## 5. `java.lang`

### `String`

```text
Package: java.lang
```

### `System`

```text
Package: java.lang
```

### Why Is No Explicit Import Required?

> Java automatically makes the types in the `java.lang` package available to every Java source file. Therefore, classes such as `String`, `System`, `Object`, and `Math` can be used without writing an explicit `import java.lang...` declaration.

---

## 6. Same-Package Types

### Does `Main` Need to Import `Customer`?

> No. If `Main` and `Customer` belong to the same package, `Main` can use `Customer` directly without an import statement. Types in the same package are automatically accessible by their simple names, subject to normal access-control rules.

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

> `package com.example.demo;` declares that the `Main` class belongs to the `com.example.demo` package.

### Import Declaration

> `import java.util.Scanner;` allows the program to use the simple name `Scanner` instead of `java.util.Scanner`.

### Class Declaration

> `public class Main` declares a public class named `Main`.

### Main Method

> `public static void main(String[] args)` is the entry point of the Java application. The JVM starts the program by calling this method.

### Statement

> `Scanner scanner = new Scanner(System.in);` creates a `Scanner` object that can be used to read input from the standard input stream.

---

## 8. Final Mental Model

### `package`

> It tells Java which package the class belongs to and provides a namespace for organizing types.

### `import`

> It allows a type from another package to be referred to by its simple name.

### `class`

> It declares a Java class, which defines a type that can contain fields, methods, constructors, and other members.

### `main`

> It is the standard entry point for a Java application.

### Statements

> Statements are instructions that tell the program what actions to perform.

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

> Both declarations refer to the same Java type: `java.util.Scanner`. In the first declaration, the fully qualified name is written directly, so Java knows exactly which `Scanner` type is being used. In the second declaration, `import java.util.Scanner;` tells the compiler that the simple name `Scanner` refers to `java.util.Scanner`. Therefore, the `import` changes how the type is written in the source code, not which type is being used.
