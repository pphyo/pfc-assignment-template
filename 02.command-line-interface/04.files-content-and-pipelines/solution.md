# 📝 Solution: Files, Content, Search, and Pipelines

**Student Name:** [Hein Khant Lin]
**Date:** [2004-03-19]

---

## 1. Practice Workspace

### Commands Used

```bash
[mkdir -p practice/notes practice/backup practice/logs]
[cd practice]
[pwd]
[ls]
[ls -la]
```

### `pwd` Output

```text
[/home/user/practice]
```

### Directory Contents

```text
[backup  logs  notes]
```

---

## 2. Create and Manage Files

Write the commands in the exact order you used them.

```bash
[touch notes.txt]

[cp notes.txt backup/notes.txt]

[cp notes.txt temp-notes.txt]

[mv temp-notes.txt notes/]

[mv notes/temp-notes.txt notes/old-notes.txt]

[touch delete-me.txt]

[rm delete-me.txt]
```

### Final Check

```bash
[ls
ls backup
ls notes]
```

### Observation

> [cp copies a file while keeping the original file in its original location. mv moves a file to another location or can be used to rename a file.]

---

## 3. Writing Content with `echo`

### Commands Used

```bash
[echo "Hello Linux" > notes.txt
echo "I am learning Linux commands." >> notes.txt
echo "I can use files and directories." >> notes.txt]

[Write the append commands here]
```

### `notes.txt` Content

```text
[Hello Linux
I am learning Linux commands.
I can use files and directories.]
```

### (a) What Does `>` Do?

> [> redirects output into a file and creates the file if it does not exist. If the file already contains data, it overwrites the existing content.]

### (b) What Does `>>` Do?

> [>> appends new content to the end of an existing file without deleting the previous content.]

### (c) What Happens When `>` Is Used on an Existing File?

> [The existing content is overwritten and replaced by the new content.]

---

## 4. Sample Log File

### Commands Used

```bash
[echo "INFO: Application started" > logs/application.log
]

[cho "INFO: User logged in" >> logs/application.log
echo "WARN: High memory usage" >> logs/application.log
echo "ERROR: Database connection failed" >> logs/application.log
echo "INFO: Application recovered" >> logs/application.log
echo "ERROR: Request timeout" >> logs/application.log]
```

### Verification

Command:

```bash
cat logs/application.log
```

Output:

```text
[INFO: Application started
INFO: User logged in
WARN: High memory usage
ERROR: Database connection failed
INFO: Application recovered
ERROR: Request timeout]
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
[INFO: Application started
INFO: User logged in
WARN: High memory usage]
```

---

### (b) Last 3 Lines

Command:

```bash
[tail -n 3 logs/application.log]
```

Output:

```text
[ERROR: Database connection failed
INFO: Application recovered
ERROR: Request timeout]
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

> [less is better than cat for very large files because it displays the file one screen at a time. I can scroll through the file and search for specific text without printing the entire file to the terminal.]

---

## 6. Searching with `grep`

### (a) ERROR Lines

Command:

```bash
[grep "ERROR" logs/application.log]
```

Output:

```text
[ERROR: Database connection failed
ERROR: Request timeout]
```

---

### (b) WARN Lines

Command:

```bash
[grep "WARN" logs/application.log]
```

Output:

```text
[WARN: High memory usage]
```

---

### (c) ERROR Lines with Line Numbers

Command:

```bash
[grep -n "ERROR" logs/application.log]
```

Output:

```text
[4:ERROR: Database connection failed
6:ERROR: Request timeout]
```

---

### (d) Count INFO Lines

Command:

```bash
[grep -c "INFO" logs/application.log]
```

Output:

```text
[3]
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
[ERROR: Database connection failed
ERROR: Request timeout]
```

---

### Append WARN Lines

Command:

```bash
[grep "WARN" logs/application.log >> errors.txt]
```

### Final `errors.txt`

```text
[ERROR: Database connection failed
ERROR: Request timeout
WARN: High memory usage]
```

### Explanation

Why did you use `>>` instead of `>` for the WARN lines?

> [I used >> instead of > because I wanted to keep the existing ERROR lines and add the WARN lines after them. If I used >, the existing ERROR lines would be overwritten.]

---

## 8. Pipelines

### Task A — Find `.txt` Entries

Command:

```bash
[ls | grep "\.txt"]
```

Output:

```text
[errors.txt
notes.txt]
```

---

### Task B — `cat` and `grep`

Command:

```bash
[cat logs/application.log | grep "ERROR"]
```

Output:

```text
[ERROR: Database connection failed
ERROR: Request timeout]
```

### Shorter Version

```bash
[grep "ERROR" logs/application.log]
```

### Why Is `cat` Not Required Here?

> [grep can read the file directly, so cat is unnecessary. The shorter command is simpler because grep can search the file without first sending its contents through cat.]

---

## 9. Final Challenge

### Commands Used

Write the commands in the exact order you used them.

```bash
[echo "INFO: Server started" > server.log]

[echo "INFO: Client connected" >> server.log
echo "WARN: High CPU usage" >> server.log
echo "ERROR: Connection failed" >> server.log
echo "INFO: Server running" >> server.log
echo "ERROR: Server timeout" >> server.log]

[cat server.log]

[tail -n 2 server.log]

[grep "ERROR" server.log]

[grep "ERROR" server.log > server-errors.txt]

[cat server-errors.txt]

[ls | grep "\.txt"]
```

---

### `server.log`

```text
[INFO: Server started
INFO: Client connected
WARN: High CPU usage
ERROR: Connection failed
INFO: Server running
ERROR: Server timeout]
```

### `server-errors.txt`

```text
[ERROR: Connection failed
ERROR: Server timeout]
```

---

## Final Reflection

### 1. Which command was the most useful in this assignment?

> [The most useful command was grep because it allows me to quickly search for specific information inside a file without having to read the entire file.]

### 2. Explain the following workflow in your own words:

```text
command → output → pipe/redirection → another command or file
```

> [A command produces an output, and that output can either be sent to another command using a pipe | or saved into a file using redirection such as > or >>. This allows commands to work together and makes it easier to process and manage information.]

### 3. Complete the Mental Model

```text
head = [displays the beginning of a file]

tail = [displays the end of a file]

less = [views a file one screen at a time]

grep = [searches for specific text or patterns]

> = [redirects output and overwrites the file]

>> = [redirects output and appends to the file
]

| = [sends the output of one command to another command]
```