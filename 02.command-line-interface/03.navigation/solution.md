# 📝 Solution: Filesystem Navigation

**Student Name:** [Hein Khant Lin]
**Date:** [2004-03-19]

---

## 1. Home Directory

Commands:

```bash
cd ~
pwd
```

### Output

```text
[/home/user]
```

### What Does `~` Represent?

> [~ represents the user's Home Directory. The command cd ~ takes me directly to my Home Directory.]

### Why Verify with `pwd`?

> [I use pwd to verify my current location and confirm that I am in my Home Directory.]

---

## 2. Navigate into an Existing Directory

**Selected Directory:** [Downloads]

**Command Used:**

```bash
[Write your cd command here]
```

**Result of `pwd`:**

```text
[/home/user/Downloads]
```

---

## 3. Parent Directory

Command:

```bash
cd ..
```

### What Does `..` Represent?

> [.. represents the Parent Directory, which is the directory one level above the current directory.]

### Location After Moving Back

```text
[/home/user ]
```

---

## 4. Absolute Path Navigation

### My Home Directory

```text
[/home/user]
```

### Absolute `cd` Command Used

```bash
[cd /home/user]
```

### Why Is This an Absolute Path?

> [This is an absolute path because it starts from the Root Directory / and shows the complete path to my Home Directory.]

---

## 5. Relative Path Navigation

### Relative `cd` Command Used

```bash
[cd Downloads]
```

### Why Is This a Relative Path?

> [Downloads is a relative path because it does not start with /. It uses my current directory as the starting point.]

---

## 6. Path Symbols

| Symbol | Meaning  |
|--------|----------|
| `/`    | [Root Directory] |
| `~`    | [Home Directory] |
| `.`    | [Current Directory] |
| `..`   | [Parent Directory] |

### Difference Between `.` and `..`

> [. represents the current directory, so cd . keeps me in the same location. .. represents the parent directory, so cd .. moves me up one directory.]

---

## 7. Navigation Challenge

Write the commands in the exact order you used them.

```bash
[cd ~]
[pwd]
[cd Downloads]
[pwd]
[cd ..]
[pwd]
[cd /home/user/Downloads]
[pwd]
```

### Final Location

```text
[/home/user/Downloads]
```

### Short Reflection

Which navigation command or path symbol was the most useful to you, and why?

> [The .. symbol was the most useful to me because it allows me to quickly move back to the parent directory without typing the complete path. It makes navigating through directories easier and faster.]