# 📝 Solution: Java Packages

**Student Name:** Min Aung Hla Oo
**Date:** 2026-08-21

---

## 1. Package Structure

### My Directory Structure

```text
JavaPackages/
└── src/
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

> `com.example.app`

### Directory Structure

> `com/example/app/`

The directory structure matches the package name. Each dot (`.`) in the package name represents a directory level.

### Meaning of `.`

> The `.` separates the different levels of a package name. For example, `com.example.app` corresponds to the directories `com/example/app/`.

---

## 3. Compilation

### Command Used

```bash
javac -d out src/com/example/app/Main.java
```

### Generated Class Location

```text
out/
└── com/
    └── example/
        └── app/
            └── Main.class
```

---

## 4. Running the Class

### Command

```bash
java -cp out com.example.app.Main
```

### Output

```text
Hello from Java Package!
```

### Why Use the Fully Qualified Class Name?

> Because `Main` belongs to the `com.example.app` package, Java needs the fully qualified class name `com.example.app.Main` to identify the class correctly.

---

## 5. Package as Namespace

Given:

```text
com.example.customer.User

com.example.admin.User
```

### Same Simple Name?

> Yes. Both classes have the simple name `User`.

### Same Fully Qualified Name?

> No. Their fully qualified names are different:
>
> - `com.example.customer.User`
> - `com.example.admin.User`

### How Does the Package Prevent a Name Collision?

> Packages act as namespaces. They allow classes with the same simple name to exist in different packages without causing a name collision. Java distinguishes them using their fully qualified names.

---

## 6. Unnamed Package

> When no package declaration exists, the class belongs to the unnamed (default) package. The class can be compiled and run without a package name, but using the unnamed package is generally discouraged for larger applications because it makes organization and reuse more difficult.

---

## 7. Mental Model

> A **package** is a way of grouping and organizing Java classes. It also works like a **namespace**, allowing classes with the same simple name to coexist as long as they are in different packages.
>
> The **directory structure** normally mirrors the package structure. For example:
>
> `com.example.app`
>
> corresponds to:
>
> `com/example/app/`
>
> Therefore, a useful mental model is:
>
> **Package → Namespace → Directory Organization**
>
> Packages organize Java classes, namespaces prevent naming conflicts, and directories provide a physical structure for the source and compiled files.
