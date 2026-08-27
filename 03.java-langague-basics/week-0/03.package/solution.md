# 📝 Solution: Java Packages

**Student Name:** [Hein Khant Lin]

**Date:** [2004-03-19]

---

## 1. Package Structure

### My Directory Structure

```text
[project
└── com
    └── example
        └── app
            └── Hello.java]
```

### Package Declaration

```java
[package com.example.app;]
```

---

## 2. Package and Directory Relationship

### Package Name

> [com.example.app]

### Directory Structure

> [com/example/app]

### Meaning of `.`

> [The dot (.) separates the levels of a package name. In the directory structure, each dot usually corresponds to a folder.]

---

## 3. Compilation

### Command Used

```bash
[javac -d . com/example/app/Hello.java]
```

### Generated Class Location

```text
[project/com/example/app/Hello.class]
```

---

## 4. Running the Class

### Command

```bash
[java com.example.app.Hello]
```

### Output

```text
[Hello World]
```

### Why Use the Fully Qualified Class Name?

> [The fully qualified class name includes both the package name and the class name. The JVM uses this information to find the correct class inside the package structure.]

---

## 5. Package as Namespace

Given:

```text
com.example.customer.User

com.example.admin.User
```

### Same Simple Name?

> [Yes. Both classes have the simple name User.]

### Same Fully Qualified Name?

> [No. Their fully qualified class names are different.]

### How Does the Package Prevent a Name Collision?

> [Packages act as namespaces. Even though both classes are named User, they belong to different packages. Therefore, Java can distinguish between com.example.customer.User and com.example.admin.User.]

---

## 6. Unnamed Package

> [When a Java source file does not contain a package declaration, the class belongs to the unnamed package. The class is not placed in a named package and can be compiled and run using its class name directly, depending on the directory and classpath.]

---

## 7. Mental Model

> [A package is used to organize related Java classes and acts as a namespace. The package name usually matches the directory structure. For example, the package com.example.app is normally organized as com/example/app. This structure makes projects easier to organize and allows classes with the same simple name to exist in different packages without causing a name conflict.]