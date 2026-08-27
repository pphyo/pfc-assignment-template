# 📝 Solution: Java Source File and Class

**Student Name:** [Hein Khant Lin]

**Date:** [2004-03-19]

---

## 1. Create and Compile a Java Class

### Compile Command

```bash
[javac Hello.java]
```

### Files After Compilation

```text
[Hello.java
Hello.class]
```

### Questions

**1. New file created:**

> [Hello.class]

**2. Compiled file extension:**

> [.class]

**3. What does `.java` contain?**

> [.java]

**4. What does `.class` contain conceptually?**

> [.class]

---

## 2. Run the Compiled Class

### Command

```bash
[java Hello]
```

### Output

```text
[The java command requires the class name, not the file name. The JVM automatically looks for the corresponding Hello.class file. Therefore, we write java Hello instead of java Hello.class.]
```

### Why `java Hello`?

> [Explain why the class name is supplied instead of `Hello.class`.]

---

## 3. Public Class and File Name

### Source File

```text
Demo.java
```


public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}

### Compile Result

```text
[Demo.java:1: error: class Hello is public, should be declared in a file named Hello.java
public class Hello {
       ^
1 error]
```

### Explanation

> [Explain why `public class Hello` conflicts with `Demo.java`.]

In Java, a public top-level class must have the same name as its source file. Since the class is named Hello, the file must be named Hello.java. Using public class Hello inside Demo.java causes a compilation error.

## 4. Non-Public Top-Level Class


class Hello {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}

### Compile Command

```bash
[javac Demo.java]
```

### Generated File

```text
[Hello.class]
```

### Explanation

> [Explain what this experiment demonstrates.]

This experiment demonstrates that a non-public top-level class does not have to have the same name as the source file. The file can be named Demo.java, while the non-public class inside it can be named Hello.

## 5. Multiple Classes

### Generated Files

```text
[class Hello {
}]
[class Student {
}]
[class Teacher {
}]
```

Hello.class
Student.class
Teacher.class

### Does One Source File Always Produce One Class File?

> [No. One .java source file can contain multiple classes. When compiled, Java can generate a separate .class file for each top-level class.]

---

## 6. Complete the Flow

```text
Hello.java
    ↓
javac Hello.java
    ↓
[Hello.class
]
    ↓
java Hello
    ↓
[JVM executes the bytecode
]
    ↓
Program Output
```

### Explanation

> [Sure — based on the Java explanation above, here is a completed version you can use. You may need to adjust the **actual file names or output** if your experiment used different names.

## 1. Create and Compile a Java Class

### Compile Command

```bash
javac Hello.java
```

### Files After Compilation

```text
Hello.java
Hello.class
```

### Questions

**1. New file created:**

> `Hello.class`

**2. Compiled file extension:**

> `.class`

**3. What does `.java` contain?**

> A `.java` file contains the Java source code written by the programmer in a human-readable form.

**4. What does `.class` contain conceptually?**

> A `.class` file contains compiled Java bytecode. The JVM reads and executes this bytecode.

---

## 2. Run the Compiled Class

### Command

```bash
java Hello
```

### Output

```text
Hello World
```

### Why `java Hello`?

> The `java` command requires the class name, not the file name. The JVM automatically looks for the corresponding `Hello.class` file. Therefore, we write `java Hello` instead of `java Hello.class`.

---

## 3. Public Class and File Name

### Source File

```text
Demo.java
```


```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
```

### Compile Result

```text
Demo.java:1: error: class Hello is public, should be declared in a file named Hello.java
public class Hello {
       ^
1 error
```

### Explanation

> In Java, a `public` top-level class must have the same name as its source file. Since the class is named `Hello`, the file must be named `Hello.java`. Using `public class Hello` inside `Demo.java` causes a compilation error.

---

## 4. Non-Public Top-Level Class

For example, if `Demo.java` contains:

```java
class Hello {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
```

### Compile Command

```bash
javac Demo.java
```

### Generated File

```text
Hello.class
```

### Explanation

> This experiment demonstrates that a non-public top-level class does not have to have the same name as the source file. The file can be named `Demo.java`, while the non-public class inside it can be named `Hello`.

---

## 5. Multiple Classes

For example, if one source file contains three classes:

```java
class Hello {
}

class Student {
}

class Teacher {
}
```

### Generated Files

```text
Hello.class
Student.class
Teacher.class
```

### Does One Source File Always Produce One Class File?

> No. One `.java` source file can contain multiple classes. When compiled, Java can generate a separate `.class` file for each top-level class.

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

JVM executes the bytecode

    ↓

Program Output
```

### Explanation

> First, the programmer writes Java source code in `Hello.java`. Next, the `javac` compiler compiles the source code and creates `Hello.class`, which contains Java bytecode. Then, the command `java Hello` starts the Java Virtual Machine (JVM) and tells it to load the `Hello` class. The JVM executes the bytecode, and the result is displayed as the program output.
]