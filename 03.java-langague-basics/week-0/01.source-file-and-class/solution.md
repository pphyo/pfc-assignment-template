# 📝 Solution: Java Source File and Class

**Student Name:** [KYAW ZAW LIN]

**Date:** [2026/08/24]

---

## 1. Create and Compile a Java Class

### Compile Command

```bash
[javac Hello.java]
```

### Files After Compilation

```text
[Hello.class]
```

### Questions

**1. New file created:**

> [Hello.class]

**2. Compiled file extension:**

> [.class]

**3. What does `.java` contain?**

> [human readable source code]

**4. What does `.class` contain conceptually?**

> [java byte code]

---

## 2. Run the Compiled Class

### Command

```bash
[java Hello.java]
```

### Output

```text
[Hello Java]
```

### Why `java Hello`?

> [.class is a compiled file]

---

## 3. Public Class and File Name

### Source File

```text
Demo.java
```

### Compile Result

```text
[Demo.java:1: error: class Hello is public, should be declared in a file named Hello.java]
```

### Explanation

> [not the same  public class name and source file name]

---

## 4. Non-Public Top-Level Class

### Compile Command

```bash
[javac Demo.java]
```

### Generated File

```text
[Hello.class]
```

### Explanation

> [file name must match the class name is only applies to public class]

---

## 5. Multiple Classes

### Generated Files

```text
[First.class]
[Second.class]
[Third.class]
```

### Does One Source File Always Produce One Class File?

> [one source file can produce multiple .class file]

---

## 6. Complete the Flow

```text
Hello.java
    ↓
javac Hello.java
    ↓
[Hello.class]
    ↓
java Hello
    ↓
[Hello]
    ↓
Program Output
```

### Explanation

> [Explain the complete compile-and-run flow in your own words.]