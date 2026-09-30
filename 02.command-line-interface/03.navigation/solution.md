# 📝 Solution: Filesystem Navigation

**Student Name:** Bhone Myat Paing
**Date:** 2026-8-16

---

## 1. Home Directory

Commands:

```bash
cd ~
pwd
```

### Output

```text
C:\Users\chatg
```

### What Does `~` Represent?

> The current user's home directory.
### Why Verify with `pwd`?

> To verify and confirm that you have successfully navigated to the intended directory path.

---

## 2. Navigate into an Existing Directory

**Selected Directory:** recent

**Command Used:**

```bash
cd recent
```

**Result of `pwd`:**

```text
/mnt/c/Users/chatg/AppData/Roaming/Microsoft/Windows/Recent
```

---

## 3. Parent Directory

Command:

```bash
cd ..
```

### What Does `..` Represent?

> parent directory

### Location After Moving Back

```text
back to the perevious parent
```

---

## 4. Absolute Path Navigation

### My Home Directory

```text
[Paste your home directory absolute path here]
```

### Absolute `cd` Command Used

```bash
cd /Users/chatg

### Why Is This an Absolute Path?

> 
start with /
---

## 5. Relative Path Navigation

### Relative `cd` Command Used

```bash
cd recent
```

### Why Is This a Relative Path?

> It does not start from the root directory (⁠/⁠); instead, it resolves relative to the current working directory
---

## 6. Path Symbols

| Symbol | Meaning  |
|--------|----------|
| `/`    | root directory |
| `~`    | home directory |
| `.`    | current directory |
| `..`   | parent directory |

### Difference Between `.` and `..`

> current parent dir and previous parent dir

---

## 7. Navigation Challenge

Write the commands in the exact order you used them.

```bash
[cd]
[pwd]
[ls]
[cd recent]
[pwd]
[cd ..]
[pwd]
[clear]
```

### Final Location

```text
/mnt/c/Users/chatg
```

### Short Reflection

Which navigation command or path symbol was the most useful to you, and why?

> The ⁠~⁠ (tilde) symbol and ⁠cd ..⁠ command are the most useful. ⁠~⁠ provides an instant shortcut to jump back to the home directory from anywhere without typing long paths, while ⁠cd ..⁠ makes moving up the folder hierarchy fast and intuitive.