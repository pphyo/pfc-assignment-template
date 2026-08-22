# 📝 Solution: Files, Content, Search, and Pipelines

**Student Name:** [Kyaw Zaw Lin]
**Date:** [2026/08/21]

---

## 1. Practice Workspace

### Commands Used

```bash
[ cd Documents]
[ mkdir cli-assignment-04]
[ mkdir cli-assignment-04/logs]
[ mkdir cli-assignment-04/backups]
[ mkdir cli-assignment-04/notes]
```

### `pwd` Output

```text
[/home/kyawg/Documents/cli-assignment-04]
```

### Directory Contents

```text
[Paste or describe your ls output here]
```

---

## 2. Create and Manage Files

Write the commands in the exact order you used them.

```bash
[touch notes.txt]

[cp notes.txt backups/notes.txt]

[cp notes.txt temp-notes.txt]

[mv temp-notes.txt notes]

[mv notes.txt old-notes.txt]

[touch delete-me.txt]

[rm delete-me.txt]
```

### Final Check

```bash
[ls]
```

### Observation

> [cp is copy and mv is move ]

---

## 3. Writing Content with `echo`

### Commands Used

```bash
[ echo "Command Line Notes" > notes.txt]

[ echo "pwd shows the current directory
ls lists files and directories
cd changes the current directory
grep searches for matching lines
" >> notes.txt]
```

### `notes.txt` Content

```text
[ cat notes.txt
Command Line Notes
pwd shows the current directory
ls lists files and directories
cd changes the current directory
grep searches for matching lines]
```

### (a) What Does `>` Do?

> [write a file]

### (b) What Does `>>` Do?

> [append to a file]

### (c) What Happens When `>` Is Used on an Existing File?

> [overwrite a file,already exits contents are replaced]

---

## 4. Sample Log File

### Commands Used

```bash
[echo "" > application.log]

[echo "" >> applications.log]
```

### Verification

Command:

```bash
cat logs/application.log
```

Output:

```text
[cat logs/application.log
INFO Application started
INFO Database connected
WARN Memory usage is high
ERROR Payment service unavailable
INFO Retrying payment
ERROR Payment retry failed
WARN Disk space is low
INFO Application stopped]
```

---

## 5. Inspecting File Content

### (a) First 3 Lines

Command:

```bash
[head -n3 logs/application.log]
```

Output:

```text
[INFO Application started
INFO Database connected
WARN Memory usage is high]
```

---

### (b) Last 3 Lines

Command:

```bash
[tail -n3 logs/application.log]
```

Output:

```text
[ERROR Payment retry failed
WARN Disk space is low
INFO Application stopped]
```

---

### (c) Using `less`

Command:

```bash
[less logs/application.log]
```

Search expression:

```text
[/ERROR]
```

Next match key:

```text
[Write the key here]
```

Exit key:

```text
[q]
```

### Short Explanation

What is the advantage of using `less` instead of `cat` for a very large file?

> [view large file easy]

---

## 6. Searching with `grep`

### (a) ERROR Lines

Command:

```bash
[ grep -R "ERROR" logs/application.log]
```

Output:

```text
[ERROR Payment service unavailable
ERROR Payment retry failed]
```

---

### (b) WARN Lines

Command:

```bash
[grep -R "WARN" logs/application.log]
```

Output:

```text
[WARN Memory usage is high
WARN Disk space is low]
```

---

### (c) ERROR Lines with Line Numbers

Command:

```bash
[grep -n "ERROR" logs/application.log]
```

Output:

```text
[4:ERROR Payment service unavailable
6:ERROR Payment retry failed]
```

---

### (d) Count INFO Lines

Command:

```bash
[grep -c "INFO" logs/application.log]
```

Output:

```text
[4]
```

---

## 7. Redirecting Search Results

### Redirect ERROR Lines

Command:

```bash
[grep -R "ERROR" logs/application.log > errors.txt]
```

### Initial `errors.txt`

```text
[ERROR Payment service unavailable
ERROR Payment retry failed]
```

---

### Append WARN Lines

Command:

```bash
[ grep -R "WARN" logs/application.log >> errors.txt]
```

### Final `errors.txt`

```text
[RROR Payment service unavailable
ERROR Payment retry failed
WARN Memory usage is high
WARN Disk space is low]
```

### Explanation

Why did you use `>>` instead of `>` for the WARN lines?

> [append]

---

## 8. Pipelines

### Task A — Find `.txt` Entries

Command:

```bash
[la -la | grep ".txt"]
```

Output:

```text
[-rw-r--r-- 1 kyawg kyawg  110 Aug 22 19:26 errors.txt
-rw-r--r-- 1 kyawg kyawg  149 Aug 21 21:39 notes.txt
-rw-r--r-- 1 kyawg kyawg    0 Aug 21 21:26 old-notes.txt
]
```

---

### Task B — `cat` and `grep`

Command:

```bash
[cat logs/application.log | grep "E
RROR"]
```

Output:

```text
[ERROR Payment service unavailable
ERROR Payment retry failed]
```

### Shorter Version

```bash
[grep "ERROR" logs/application.log]
```

### Why Is `cat` Not Required Here?

> [grep can read a file directly]

---

## 9. Final Challenge

### Commands Used

Write the commands in the exact order you used them.

```bash
[ touch logs/sever.log]

[ echo "INFO Server started
ERROR Database unavailable
INFO Retrying connection
ERROR Connection timeout
INFO Server stopped" > logs/sever.log]

[ cat logs/sever.log]

[tail -n2 logs/sever.log]

[ grep "ERROR" logs/sever.log]

[grep -R "ERROR" logs/sever.log > sever-errors.txt]

[cat sever-errors.txt]

[ls -la | grep ".txt"]
```

---

### `server.log`

```text
[INFO Server started
ERROR Database unavailable
INFO Retrying connection
ERROR Connection timeout
INFO Server stopped]
```

### `server-errors.txt`

```text
[ERROR Database unavailable
ERROR Connection timeout]
```

---

## Final Reflection

### 1. Which command was the most useful in this assignment?

> [grep]

### 2. Explain the following workflow in your own words:

```text
command → output → pipe/redirection → another command or file
```

> [Write your explanation here...]

### 3. Complete the Mental Model

```text
head = [show first 10 lines]

tail = [show last 10 lines]

less = [display a file's contents on another page]

grep = [search]

> = [Redriect]

>> = [Append]

| = [pipe]
```