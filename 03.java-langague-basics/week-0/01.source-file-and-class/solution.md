# 📝 Solution: Java Source File and Class

**Student Name:** Zay Moe Yan

**Date:** 2026-08-24

---

## 1. Create and Compile a Java Class

### Compile Command

```bash
javac Hello.java
```

### Files After Compilation

```text
Hello.class
```

### Questions

**1. New file created:**

> Hello.class

**2. Compiled file extension:**

> .class

**3. What does `.java` contain?**

> Java code

**4. What does `.class` contain conceptually?**

> Byte code

---

## 2. Run the Compiled Class

### Command

```bash
java Hello
```

### Output

```text
Hello Java
```

### Why `java Hello`?

> Because JVM can only run the file with the ".class" extension.

---

## 3. Public Class and File Name

### Source File

```text
Demo.java
```

### Compile Result

```text
Demo.java:1: error: class Hello is public, should be declared in a file named Hello.java
public class Hello {
       ^
1 error
```

### Explanation

> In Java, a public class must be declared in a file with the same name as the class. Therefore, if we have a public class named `Hello`, it must be in a file named `Hello.java`. If we try to compile a public class in a file with a different name (like `Demo.java`), we will get a compilation error.

---

## 4. Non-Public Top-Level Class

### Compile Command

```bash
javac Demo.java 
```

### Generated File

```text
Hello.class
```

### Explanation

> In the case of a non-public top-level class, the name of the file does not need to match the class name. Therefore, we can have a class named `Hello` in a file named `Demo.java`, and it will compile successfully, generating `Hello.class`.

---

## 5. Multiple Classes

### Generated Files

```text
First.class
Second.class
Third.class
```

### Does One Source File Always Produce One Class File?

> No, one source file can produce multiple class files if it contains multiple top-level classes.

---

## 6. Complete the Flow

```text
Hello.java
    ↓
javac Hello.java
    ↓
Hello.class
    ↓
java Hello
    ↓
Hello Java
    ↓
Program Output
```

### Explanation

> The flow demonstrates the process of writing a Java program, compiling it, and running it. The source file `Hello.java` is compiled into a bytecode file `Hello.class`, which can then be executed by the Java Virtual Machine (JVM) using the command `java Hello`, resulting in the output "Hello Java".