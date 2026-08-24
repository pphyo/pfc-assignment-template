# 📝 Solution: Understanding the main Method

**Student Name:** [linn thant soe ]

**Date:** [2026-08-24]

---

## 1. Application Entry Point

### Commands

```bash
[javac Application.java]

[java Application]
```

### Output

```text
[Application started
Application finished]
```

### Entry Point

> [main method]

---

## 2. Parts of `main`

| Part            | Explanation |
|-----------------|-------------|
| `public`        | [Allows Java to access the method from outside the class.]    |
| `static`        | [allow java to call main ]    |
| `void`          | [no return value ]    |
| `main`          | [the essential method to run java]    |
| `String[] args` | [arrays string with argument]    |

---

## 3. Class Without `main`

### Compile Result

```text
[that is complie]
```

### Run Result

```text
[Error: Main method not found in class Calculator]
```

### Does Every Class Need `main`?

> [no every class doesn't need main because that is ok for only one main method ]

### Valid Class vs Launchable Class

> [valid java class are the class without main  but that can't run . Launchable class is   launched directly with java class name.]

---

## 4. Multiple Entry Points

### `java First`

```text
[First program]
```

### `java Second`

```text
[Second program]
```

### Can a Project Contain Multiple `main` Methods?

> [a project contain multiple 'main; methods that is not allowed and we got errror]

---

## 5. Execution Flow

```text
java Application
       ↓
JVM Starts
       ↓
Application Class Is Loaded
       ↓
main() Is Selected
       ↓
Statements Execute
       ↓
Program Output
```

### Explanation

> [java Application and we complie that and jvm starts and then application class is load and main method is excute that time innside main method the system.out.println excute and get output]

---

## 6. Reflection

**Why does every class not need a `main` method?**

> [evey calss not need a main method beacause only one method launch with java is enough and that method is main method .]