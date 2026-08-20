# 📝 Solution: Filesystem Navigation

**Student Name:** [Linn Thant Soe]
**Date:** [2026-08-20]

---

## 1. Home Directory

Commands:

```bash
cd ~
pwd
```

### Output

```text
[LAPTOP-K89TU86F:~#]
```

### What Does `~` Represent?

> [That represents my home directory ]

### Why Verify with `pwd`?

> [Because pwd can show my current location.]

---

## 2. Navigate into an Existing Directory

**Selected Directory:** [ pfpAssigiment]

**Command Used:**

```bash
[LAPTOP-K89TU86F:/mnt/host/d# cd pfpAssigiment]
```

**Result of `pwd`:**

```text
[/mnt/host/d/pfpAssigiment#]
```

---

## 3. Parent Directory

Command:

```bash
cd ..
```

### What Does `..` Represent?

> [.. mean go back to our parent direcotory or file ]

### Location After Moving Back

```text
[/mnt/host/d]
```

---

## 4. Absolute Path Navigation

### My Home Directory

```text
[/root]
```

### Absolute `cd` Command Used

```bash
[ cd /mnt/host/d]
```

### Why Is This an Absolute Path?

> [that is absolute path because that start with '/' root .]

---

## 5. Relative Path Navigation

### Relative `cd` Command Used

```bash
[cd mnt/host/d/task]
```

### Why Is This a Relative Path?

> [This is a relative path because it does not start with / and that show to move that task part.]

---

## 6. Path Symbols

| Symbol | Meaning  |
|--------|----------|
| `/`    | [root directory] |
| `~`    | [home directory] |
| `.`    | [current directory] |
| `..`   | [parent directory] |

### Difference Between `.` and `..`

> [. means current direcotry and don't move any but .. move to parent directory]

---

## 7. Navigation Challenge

Write the commands in the exact order you used them.

```bash
[cd ~]
[pwd]
[ls]
[cd mnt/host/d/task]
[pwd]
[cd ..]
[pwd]
[clear]
```

### Final Location

```text
[/mnt/host/d]
```

### Short Reflection

Which navigation command or path symbol was the most useful to you, and why?

> [ls is the most useful to me beacause i don't remember that data in that directory and which directory are there .]