# 📝 Solution: Filesystem Navigation

**Student Name:** Zay Moe Yan
**Date:** 2026-08-19

---

## 1. Home Directory

Commands:

```bash
cd ~
pwd
```

### Output

```text
/Users/username
```

### What Does `~` Represent?

>  `~` Represent our home directory.

### Why Verify with `pwd`?

> `pwd` useful after changing directories because it shows us the current working directory of absolute path.

---

## 2. Navigate into an Existing Directory

**Selected Directory:** Desktop

**Command Used:**

```bash
cd Desktop 
```

**Result of `pwd`:**

```text
/Users/username/Desktop
```

---

## 3. Parent Directory

Command:

```bash
cd ..
```

### What Does `..` Represent?

> `..` Represents our parent directory.

### Location After Moving Back

```text
/Users/username
```

---

## 4. Absolute Path Navigation

### My Home Directory

```text
/Users/username
```

### Absolute `cd` Command Used

```bash
cd /Users/username
```

### Why Is This an Absolute Path?

> It is an absolute path because it starts directly from the root directory (/). It provides the full, complete address to the target folder.

---

## 5. Relative Path Navigation

### Relative `cd` Command Used

```bash
cd Desktop 
```

### Why Is This a Relative Path?

> It is a relative path because it does not start with a leading slash (/). Instead of starting from the root of the system, it relies on our current working directory.

---

## 6. Path Symbols

| Symbol | Meaning  |
|--------|----------|
| `/`    | [the root directory] |
| `~`    | [our home directory] |
| `.`    | [our current directory] |
| `..`   | [our parent directory] |

### Difference Between `.` and `..`

> `.` refers to the current directory. It represents our exact current location. `..` refers to the parent directory and is used to run scripts or reference files right where we are. It represents the folder one level up in the hierarchy and is used to move backward or access files outside our current folder.

---

## 7. Navigation Challenge

Write the commands in the exact order you used them.

```bash
cd ~
pwd
ls
cd Desktop
pwd
cd ..
pwd
clear
```

### Final Location

```text
/Users/username
```

### Short Reflection

Which navigation command or path symbol was the most useful to you, and why?

> The ~ symbol was the most useful because it acts as an instant shortcut back to my home directory from anywhere in the filesystem, saving time and preventing me from getting lost in deep folder structures.