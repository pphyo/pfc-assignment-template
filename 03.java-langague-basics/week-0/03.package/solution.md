# 📝 Solution: Java Packages

**Student Name:** Zay Moe Yan

**Date:** 2026-08-24

---

## 1. Package Structure

### My Directory Structure

```text
src/
└── com/
    └── example/
        └── app/
            └── Main.java
```

### Package Declaration

```java
package com.example.app;
```

---

## 2. Package and Directory Relationship

### Package Name

> com.example.app

### Directory Structure

> com/example/app

### Meaning of `.`

> The `.` in the package name represents the directory hierarchy. For example, `com.example.app` corresponds to the directory path `com/example/app`.

---

## 3. Compilation

### Command Used

```bash
javac com/example/app/Main.java 
```

### Generated Class Location

```text
com/example/app/Main.class
```

---

## 4. Running the Class

### Command

```bash
java com.example.app.Main
```

### Output

```text
Hello from com.example.app
```

### Why Use the Fully Qualified Class Name?

> The fully qualified class name specifies the exact location of the class within the package hierarchy, ensuring that the JVM can find and run the correct class.

---

## 5. Package as Namespace

Given:

```text
com.example.customer.User

com.example.admin.User
```

### Same Simple Name?

> Yes, both classes have the same simple name: `User`.

### Same Fully Qualified Name?

> No, they have different fully qualified names: `com.example.customer.User` and `com.example.admin.User`.

### How Does the Package Prevent a Name Collision?

> The package structure acts as a namespace, allowing classes with the same simple name to coexist without conflict. By organizing classes into different packages, each class can be uniquely identified by its fully qualified name, preventing naming collisions.

---

## 6. Unnamed Package

> When no package declaration exists, the class belongs to the unnamed package. Classes in the unnamed package cannot be imported by classes in named packages.

---

## 7. Mental Model

> This mental model helps understand how packages organize code, provide namespaces, and relate to the directory structure.