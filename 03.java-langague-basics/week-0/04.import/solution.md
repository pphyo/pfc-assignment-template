# 📝 Solution: Java Imports

**Student Name:** [Your Name]

**Date:** [YYYY-MM-DD]

---

## 1. Fully Qualified Type Name

### Compile and Run Commands

```bash
[ javac com/example/app/Main.java]

[java com.example.app.Main
Enter your name: Kyaw]
```

### Program Output

```text
[Enter your name: Kyaw
Hello, Kyaw]
```

---

## 2. Using `import`

### Import Declaration

```java
[Write the import declaration]
```

### Program Output

```text
[Enter your name: kyaw
Hello, kyaw]
```

### What Changed?

> [No,it didn't change and without import you must always write the fully qualified name.]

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

> [simple name is short , covenient and fully qualified name is longer , but unique and without import]

---

## 4. What Does `import` Do?

**Selected Answer:** [ 4]

### Explanation

> [Explain your choice.]

---

## 5. `java.lang`

### `String`

```text
Package: [java.lang.String]
```

### `System`

```text
Package: [java.lang.System]
```

### Why Is No Explicit Import Required?

> [java automatically imports the java.lang package]

---

## 6. Same-Package Types

### Does `Main` Need to Import `Customer`?

> [No , because they are in the same package.]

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

> [com.example.demo]

### Import Declaration

> [java.util.Scanner]

### Class Declaration

> [public class Main]

### Main Method

> [public static void main]

### Statement

> [Scanner scanner = new Scanner(System.in);]

---

## 8. Final Mental Model

### `package`

> [the package the class belongs to.]

### `import`

> [allow to use class from another package]

### `class`

> [What is being declared?]

### `main`

> [for execution]

### Statements

> [tell the program what to do.]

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

> [fully qualified name and short name]