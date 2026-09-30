# 📝 Solution: Filesystem Navigation

**Student Name:** Min Aung Hla Oo
**Date:** 2026-08-12

---

## 1. Home Directory

Commands:

```bash
cd ~
pwd
```

### Output

```text
/home/administrator
```

### What Does `~` Represent?

> `~` represents the current user's home directory. For my user account, `~` represents `/home/administrator`.

### Why Verify with `pwd`?

> I use `pwd` to confirm the exact location of my current working directory after using `cd ~`.

---

## 2. Navigate into an Existing Directory

**Selected Directory:** Documents

**Command Used:**

```bash
cd ~/Documents
```

**Result of `pwd`:**

```text
/home/administrator/Documents
```

---

## 3. Parent Directory

Command:

```bash
cd ..
```

### What Does `..` Represent?

> `..` represents the parent directory of the current working directory. It allows me to move one level up in the filesystem tree.

### Location After Moving Back

```text
/home/administrator
```

---

## 4. Absolute Path Navigation

### My Home Directory

```text
/home/administrator
```

### Absolute `cd` Command Used

```bash
cd /home/administrator/Documents
```

### Why Is This an Absolute Path?

> This is an absolute path because it starts with `/`, which represents the root directory. It specifies the complete location of the `Documents` directory from the root of the filesystem.

---

## 5. Relative Path Navigation

### Relative `cd` Command Used

```bash
cd Documents
```

### Why Is This a Relative Path?

> This is a relative path because it does not start with `/`. It refers to the `Documents` directory relative to my current working directory.

---

## 6. Path Symbols

| Symbol | Meaning                       |
| ------ | ----------------------------- |
| `/`    | Root directory                |
| `~`    | Current user's home directory |
| `.`    | Current directory             |
| `..`   | Parent directory              |

### Difference Between `.` and `..`

> `.` represents the current directory, while `..` represents the parent directory. For example, `cd .` stays in the current directory, while `cd ..` moves one level up.

---

## 7. Navigation Challenge

Write the commands in the exact order you used them.

```bash
cd ~
pwd
cd Documents
pwd
cd ..
pwd
cd /home/administrator/Documents
pwd
```

### Final Location

```text
/home/administrator/Documents
```

### Short Reflection

> The `~` symbol was the most useful to me because it provides a quick way to navigate directly to my home directory without typing the complete absolute path. The `..` symbol is also useful because it allows me to move to the parent directory quickly.
