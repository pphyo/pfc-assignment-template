# 📝 Solution: Java Source File and Class

**Student Name:** [Linn Thant Soe]

**Date:** [2026-08-24]

---

## 1. Create and Compile a Java Class

### Compile Command

```bash
[javac Hello.java]
```

### Files After Compilation

```text
[after compliation  the class file of Hello.java]
```

### Questions

**1. New file created:**

> [Hello.class]

**2. Compiled file extension:**

> [Answer]

**3. What does `.java` contain?**

> [.java file contain our main source code .]

**4. What does `.class` contain conceptually?**

> [.class contains bytecode of that java where jvm can excute]

---

## 2. Run the Compiled Class

### Command

```bash
[java Hello]
```

### Output

```text
[Hello Java]
```

### Why `java Hello`?

> [because in java we can run  the main method name so that not .class file case .]

---

## 3. Public Class and File Name

### Source File

```text
Demo.java
```

### Compile Result

```text
[demo.java:1: error: class Hello is public, should be declared in a file named Hello.java
public class Hello ]
```

### Explanation

> [becuase top-level class must have the same name as source file.]

---

## 4. Non-Public Top-Level Class

### Compile Command

```bash
[javac demo.java]
```

### Generated File

```text
[Hello.class]
```

### Explanation

> [ no-public top level classes the source file name don't match with the class name ]

---

## 5. Multiple Classes

### Generated Files

```text
[First.class]
[Second.class]
[Third.class]
```

### Does One Source File Always Produce One Class File?

> [no ,one source file always procude one class file  we create class method tht complies classfile]

---

## 6. Complete the Flow

```text
Hello.java
    ↓
javac Hello.java
    ↓
[answer]
    ↓
java Hello
    ↓
[answer]
    ↓
Program Output
```

### Explanation

> [Hello.java we build that java file and complie that javac Hello.java and  that code class file and jvm excute that class file and when we run java Hello we got our source code .]