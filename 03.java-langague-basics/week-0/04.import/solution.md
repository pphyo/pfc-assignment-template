# 📝 Solution: Java Imports

**Student Name:** Zay Moe Yan

**Date:** 2026-08-24

---

## 1. Fully Qualified Type Name

### Compile and Run Commands

```bash
javac Main.java

java Main
```

### Program Output

```text
Enter your name: Zay Moe Yan
Hello, Zay Moe Yan
```

---

## 2. Using `import`

### Import Declaration

```java
import java.util.Scanner;
```

### Program Output

```text
Enter your name: Zay Moe Yan
Hello, Zay Moe Yan
```

### What Changed?

> The program behavior did not change. Only the way the type name was written changed. Instead of using the fully qualified name `java.util.Scanner`, we can now use the simple name `Scanner` because of the import statement.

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

> The fully qualified name includes the package name along with the class name, while the simple name only includes the class name. 

---

## 4. What Does `import` Do?
Does `import`:

**Selected Answer:** 4. Allow a type from another package to be referred to by its simple name.

### Explanation

> The `import` statement allows a type from another package to be referred to by its simple name, rather than using the fully qualified name every time.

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

> The `java.lang` package is automatically imported by the Java compiler, so types like `String` and `System` can be used without needing an import statement.

---

## 6. Same-Package Types

### Does `Main` Need to Import `Customer`?

> No, the `Main` class does not need to import the `Customer` class because they are in the same package. Classes in the same package can access each other without needing an import statement.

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

> package com.example.demo;

### Import Declaration

> import java.util.Scanner;

### Class Declaration

> public class Main {
>     // class body
> }

### Main Method

> public static void main(String[] args) {
>     // method body
> }

### Statement

> Scanner scanner = new Scanner(System.in);

---

## 8. Final Mental Model

### `package`

> The `package` declaration specifies the namespace in which the class resides. It helps organize classes and avoid naming conflicts.

### `import`

> The `import` declaration allows a type from another package to be referred to by its simple name, rather than using the fully qualified name every time.

### `class`

> The `class` declaration defines a new class, specifying its name and body.

### `main`

> The `main` method serves as the entry point of the application. It is where the program starts executing.

### Statements

> Statements represent the actions that the program performs. They are executed sequentially within methods.

---

## Final Reflection

Explain why the following two declarations refer to the same Java type:

```java
public class Main {

    public static void main(String[] args) {
        java.util.Scanner scanner =
                new java.util.Scanner(System.in);

        System.out.print("Enter your age: ");

        int age = scanner.nextInt();

        System.out.println("You are " + age + " years old.");
    }
}
```

and:

```java
import java.util.Scanner;

public class Main {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Enter your age: ");

        int age = scanner.nextInt();

        System.out.println("You are " + age + " years old.");
    }
}
```

> Both declarations refer to the same Java type, `Scanner`, from the `java.util` package. In the first declaration, the fully qualified name `java.util.Scanner` is used, which specifies the exact location of the class. In the Second declaration, the `import` statement allows the use of the simple name `Scanner`, which is equivalent to the fully qualified name because it has been imported.