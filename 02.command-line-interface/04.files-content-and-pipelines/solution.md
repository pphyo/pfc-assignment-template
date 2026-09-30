# 📝 Solution: Files, Content, Search, and Pipelines

**Student Name:** Min Aung Hla Oo
**Date:** 2026-08-17

---

## 1. Practice Workspace

### Commands Used

```bash
mkdir -p practice/notes practice/backup practice/logs
cd practice
pwd
ls
ls -la
```

### `pwd` Output

```text
/home/administrator/Documents/pfc_assignment_codoverse/pfc-assignment/practice
```

### Directory Contents

```text
backup
logs
notes
```

---

## 2. Create and Manage Files

Write the commands in the exact order you used them.

```bash
touch notes.txt

cp notes.txt backup/notes.txt

cp notes.txt temp-notes.txt

mv temp-notes.txt notes/

mv notes/temp-notes.txt notes/old-notes.txt

touch delete-me.txt

rm delete-me.txt
```

### Final Check

```bash
ls
ls backup
ls notes
```

### Observation

> `cp` copies a file and keeps the original file. `mv` moves or renames a file, so the file is removed from its original location.

---

## 3. Writing Content with `echo`

### Commands Used

```bash
echo "This is my first note." > notes.txt

echo "This is the second line." >> notes.txt

echo "This is the third line." >> notes.txt
```

### `notes.txt` Content

```text
This is my first note.
This is the second line.
This is the third line.
```

### (a) What Does `>` Do?

> `>` redirects output to a file. It creates the file if it does not exist and overwrites the existing content if the file already exists.

### (b) What Does `>>` Do?

> `>>` redirects output to a file and appends the new content to the end of the existing file.

### (c) What Happens When `>` Is Used on an Existing File?

> The existing content of the file is overwritten.

---

## 4. Sample Log File

### Commands Used

```bash
echo "INFO Server started" > logs/application.log

echo "INFO Database connected" >> logs/application.log
echo "WARN High memory usage" >> logs/application.log
echo "ERROR Database connection failed" >> logs/application.log
echo "INFO Request completed" >> logs/application.log
echo "ERROR Server timeout" >> logs/application.log
```

### Verification

Command:

```bash
cat logs/application.log
```

Output:

```text
INFO Server started
INFO Database connected
WARN High memory usage
ERROR Database connection failed
INFO Request completed
ERROR Server timeout
```

---

## 5. Inspecting File Content

### (a) First 3 Lines

Command:

```bash
head -n 3 logs/application.log
```

Output:

```text
INFO Server started
INFO Database connected
WARN High memory usage
```

---

### (b) Last 3 Lines

Command:

```bash
tail -n 3 logs/application.log
```

Output:

```text
ERROR Database connection failed
INFO Request completed
ERROR Server timeout
```

---

### (c) Using `less`

Command:

```bash
less logs/application.log
```

Search expression:

```text
/ERROR
```

Next match key:

```text
n
```

Exit key:

```text
q
```

### Short Explanation

> `less` is useful for very large files because it allows me to view the file page by page and search through the content without displaying the entire file at once.

---

## 6. Searching with `grep`

### (a) ERROR Lines

Command:

```bash
grep "ERROR" logs/application.log
```

Output:

```text
ERROR Database connection failed
ERROR Server timeout
```

---

### (b) WARN Lines

Command:

```bash
grep "WARN" logs/application.log
```

Output:

```text
WARN High memory usage
```

---

### (c) ERROR Lines with Line Numbers

Command:

```bash
grep -n "ERROR" logs/application.log
```

Output:

```text
4:ERROR Database connection failed
6:ERROR Server timeout
```

---

### (d) Count INFO Lines

Command:

```bash
grep -c "INFO" logs/application.log
```

Output:

```text
3
```

---

## 7. Redirecting Search Results

### Redirect ERROR Lines

Command:

```bash
grep "ERROR" logs/application.log > errors.txt
```

### Initial `errors.txt`

```text
ERROR Database connection failed
ERROR Server timeout
```

---

### Append WARN Lines

Command:

```bash
grep "WARN" logs/application.log >> errors.txt
```

### Final `errors.txt`

```text
ERROR Database connection failed
ERROR Server timeout
WARN High memory usage
```

### Explanation

> I used `>>` instead of `>` because I wanted to keep the existing ERROR lines and add the WARN lines to the end of the file. Using `>` would overwrite the existing ERROR lines.

---

## 8. Pipelines

### Task A — Find `.txt` Entries

Command:

```bash
find . -type f -name "*.txt"
```

Output:

```text
./notes.txt
./backup/notes.txt
./notes/old-notes.txt
./errors.txt
```

---

### Task B — `cat` and `grep`

Command:

```bash
cat logs/application.log | grep "ERROR"
```

Output:

```text
ERROR Database connection failed
ERROR Server timeout
```

### Shorter Version

```bash
grep "ERROR" logs/application.log
```

### Why Is `cat` Not Required Here?

> `grep` can read the file directly, so using `cat` first is unnecessary. The shorter command is simpler and more efficient.

---

## 9. Final Challenge

### Commands Used

Write the commands in the exact order you used them.

```bash
echo "INFO Server started" > server.log

echo "INFO Client connected" >> server.log
echo "WARN High CPU usage" >> server.log
echo "ERROR Database failed" >> server.log
echo "INFO Request completed" >> server.log
echo "ERROR Connection timeout" >> server.log

cat server.log

tail -n 2 server.log

grep "ERROR" server.log

grep "ERROR" server.log > server-errors.txt

cat server-errors.txt

find . -type f -name "*.txt"
```

---

### `server.log`

```text
INFO Server started
INFO Client connected
WARN High CPU usage
ERROR Database failed
INFO Request completed
ERROR Connection timeout
```

### `server-errors.txt`

```text
ERROR Database failed
ERROR Connection timeout
```

---

## Final Reflection

### 1. Which command was the most useful in this assignment?

> `grep` was the most useful command for me because it allows me to quickly search for specific information in a file, especially ERROR or WARN messages in log files.

### 2. Explain the following workflow in your own words:

```text
command → output → pipe/redirection → another command or file
```

> A command produces output, and that output can be sent to another command using a pipe `|` or saved into a file using redirection such as `>` or `>>`. This allows multiple commands to work together and makes command-line operations more powerful.

### 3. Complete the Mental Model

```text
head = displays the beginning of a file

tail = displays the end of a file

less = views a file page by page

grep = searches for matching text

> = redirects output and overwrites the file

>> = redirects output and appends to the file

| = sends the output of one command to another command
```
