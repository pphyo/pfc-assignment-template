# 📝 Solution: Files, Content, Search, and Pipelines

**Student Name:** [Linn Thant Soe]
**Date:** [2026-08-22]

---

## 1. Practice Workspace

### Commands Used

```bash
[ mkdir cli-assigiment-04]
[cd cli-assigiment-04]
[mkdir logs notes backup]
[pwd]
[ls]
```

### `pwd` Output

```text
[/mnt/host/d/cli-assigiment-04]
```

### Directory Contents

```text
[backup  logs    notes]
```

---

## 2. Create and Manage Files

Write the commands in the exact order you used them.

```bash
[create notes.txt]

[copy notes.txt to backup/notes.txt]

[copy notes.txt to temp-notes.txt]

[move temp-notes.txt into notes/]

[rename it to old-notes.txt]

[create delete-me.txt]

[delete delete-me.txt]
```

### Final Check

```bash
[touch notes.txt

cp notes.txt backup/notes.txt

cp notes.txt temp-notes.txt

mv temp-notes.txt notes/

mv notes/temp-notes.txt notes/old-notes.txt

touch delete-me.txt

rm delete-me.txt]
```

### Observation

> [the difference between 'cp' and 'mv' is cp is copy and that is copy from original file and don't remove the original make a clone like that original  and mv is move and that is change position and don't clone two.]

---

## 3. Writing Content with `echo`

### Commands Used

```bash
[echo "Command Lines Notes" > notes.txt]

[echo "Command Line Notes" >> notes.txt]
```

### `notes.txt` Content

```text
[Command Lines Notes]
```

### (a) What Does `>` Do?

> [> that make create a file but overwrite.]

### (b) What Does `>>` Do?

> [that make append the file ]

### (c) What Happens When `>` Is Used on an Existing File?

> [That can casuse overwrite and u will never see the first output what you write!]

---

## 4. Sample Log File

### Commands Used

```bash
[echo "That is logs" >logs/appkication.log]

[echo "That can make error !" >> logs/application.log]
```

### Verification

Command:

```bash
cat logs/application.log
```

Output:

```text
[That can make a error !
WARN Disk space is low
INFO Application stopped
here is one]
```

---

## 5. Inspecting File Content

### (a) First 3 Lines

Command:

```bash
[head -n 3 logs/application.log]
```

Output:

```text
[That can make a error !
WARN Disk space is low
INFO Application stopped]
```

---

### (b) Last 3 Lines

Command:

```bash
[tail -n 3 logs/application.log]
```

Output:

```text
[WARN Disk space is low
INFO Application stopped
here is one]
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
[n]
```

Exit key:

```text
[q]
```

### Short Explanation

What is the advantage of using `less` instead of `cat` for a very large file?

> [Write your answer here...]

---

## 6. Searching with `grep`

### (a) ERROR Lines

Command:

```bash
[grep "ERROR" logs/application.log ]
```

Output:

```text
[ERROR are here !]
```

---

### (b) WARN Lines

Command:

```bash
[grep "WARN" logs/application.log]
```

Output:

```text
[WARN Disk space is low]
```

---

### (c) ERROR Lines with Line Numbers

Command:

```bash
[grep -n "ERROR" logs/application.log]
```

Output:

```text
[6:ERROR are here !]
```

---

### (d) Count INFO Lines

Command:

```bash
[ grep -c "INFO" logs/application.log]
```

Output:

```text
[1]
```

---

## 7. Redirecting Search Results

### Redirect ERROR Lines

Command:

```bash
[grep "ERROR" logs/application.log > errors.txt]
```

### Initial `errors.txt`

```text
[ERROR are here !]
```

---

### Append WARN Lines

Command:

```bash
[grep "WARN" logs/application.log >> errors.txt]
```

### Final `errors.txt`

```text
[ERROR are here !
WARN Disk space is low]
```

### Explanation

Why did you use `>>` instead of `>` for the WARN lines?

> [becuase i don't want to lose the Error earlier i  grep comand output .]

---

## 8. Pipelines

### Task A — Find `.txt` Entries

Command:

```bash
[ls -la | grep ".txt"]
```

Output:

```text
[-rw-r--r--    1 root     root            26 Aug 22 15:48 error.txt
-rw-r--r--    1 root     root            40 Aug 22 16:04 errors.txt
-rw-r--r--    1 root     root            20 Aug 22 09:31 notes.txt
-rw-r--r--    1 root     root            17 Aug 22 16:01 test.txt]
```

---

### Task B — `cat` and `grep`

Command:

```bash
[cat logs/application.log | grep "ERROR"]
```

Output:

```text
[ERROR are here !]
```

### Shorter Version

```bash
[grep "ERROR" logs/application.log]
```

### Why Is `cat` Not Required Here?

> [because grep can read file directly ]

---

## 9. Final Challenge

### Commands Used

Write the commands in the exact order you used them.

```bash
[create server.log]

[append the remaining lines]

[display the file]

[display the last 2 lines]

[search ERROR lines]

[redirect ERROR lines]

[display server-errors.txt]

[pipeline for .txt entries]
```

---

### `server.log`

```text
[cat server.log
tail -n 2 server.log
grep "ERROR" server.log
grep "ERROR" server.log > server-errors.txt
cat server-errors.txt
ls -la |grep .txt]
```

### `server-errors.txt`

```text
[echo "INFO Server started" > server.log
echo "ERROR Database unavailable" >> server.log
echo "INFO Retrying connection" >> server.log
echo "ERROR Connection timeout" >> server.log
echo "INFO Server stopped" >> server.log]
```

---

## Final Reflection

### 1. Which command was the most useful in this assignment?

> [grep . because that is most useful command not only in this assignment but also in linux]

### 2. Explain the following workflow in your own words:

```text
command → output → pipe/redirection → another command or file
```

> [write command and that give output and we want to move that output to other file or command !]

### 3. Complete the Mental Model

```text
head = [show the first line]

tail = [show the last line]

less = [read the file or display the file ]

grep = [find the word or search the words]

> = [overwrite]

>> = [append]

| = [linking command]
```