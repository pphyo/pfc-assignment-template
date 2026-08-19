# 📝 Solution: Files, Content, Search, and Pipelines

**Student Name:** Zay Moe Yan
**Date:** 2026-08-19

---

## 1. Practice Workspace

### Commands Used

```bash
mkdir cli-assignment-04 
cd cli-assignment-04 
mkdir logs notes backup
```

### `pwd` Output

```text
/Users/username/cli-assignment-04
```

### Directory Contents

```text
backup	logs	notes
```

---

## 2. Create and Manage Files

Write the commands in the exact order you used them.

```bash
touch notes.txt

cp notes.txt backup/notes.txt

cp notes.txt temp-notes.txt

mv temp-notes.txt notes

mv notes/temp-notes.txt notes/old-notes.txt 

touch delete-me.txt

rm delete-me.txt 
```

### Final Check

```bash
ls
ls notes
ls backup
```

### Observation

> `cp` means creating a duplicate of a file or directory at a specified destination while leaving the original item unchanged. `mv` means moving a file or directory from its current location to a new destination, removing it from the source location. It is also the standard command used to rename files and directories.

---

## 3. Writing Content with `echo`

### Commands Used

```bash
echo "Command Line Notes" > notes.txt 

echo "pwd shows the current directory" >> notes.txt 
echo "ls lists files and directories" >> notes.txt
echo "cd changes the current directory" >> notes.txt
echo "grep searches for matching lines" >> notes.txt
```

### `notes.txt` Content

```text
Command Line Notes
pwd shows the current directory
ls lists files and directories
cd changes the current directory
grep searches for matching lines
```

### (a) What Does `>` Do?

> Redirects output to a file, creating a new file or completely replacing the contents of an existing file.

### (b) What Does `>>` Do?

> Appends (adds) output to the end of a file without erasing or altering its existing content. (If the file doesn't exist, it creates it.)

### (c) What Happens When `>` Is Used on an Existing File?

> It completely overwrites (erases) all existing text in the file and replaces it with the new command output.

---

## 4. Sample Log File

### Commands Used

```bash
echo "INFO Application started" > logs/application.log 

echo "INFO Database connected" >> logs/application.log
echo "WARN Memory usage is high" >> logs/application.log
echo "ERROR Payment service unavailable" >> logs/application.log
echo "INFO Retrying payment" >> logs/application.log
echo "ERROR Payment retry failed" >> logs/application.log
echo "WARN Disk space is low" >> logs/application.log
echo "INFO Application stopped" >> logs/application.log
```

### Verification

Command:

```bash
cat logs/application.log
```

Output:

```text
INFO Application started
INFO Database connected
WARN Memory usage is high
ERROR Payment service unavailable
INFO Retrying payment
ERROR Payment retry failed
WARN Disk space is low
INFO Application stopped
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
INFO Application started
INFO Database connected
WARN Memory usage is high
```

---

### (b) Last 3 Lines

Command:

```bash
tail -n 3 logs/application.log
```

Output:

```text
ERROR Payment retry failed
WARN Disk space is low
INFO Application stopped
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

What is the advantage of using `less` instead of `cat` for a very large file?

> `less` reads the file page-by-page, allowing you to scroll up and down, search for text, and view content interactively without flooding your terminal screen. Unlike `cat`, which prints the entire file at once and can freeze our terminal or waste memory on large files, less loads only what is displayed on the screen, making it much faster and memory-efficient.

---

## 6. Searching with `grep`

### (a) ERROR Lines

Command:

```bash
grep "ERROR" logs/application.log
```

Output:

```text
ERROR Payment service unavailable
ERROR Payment retry failed
```

---

### (b) WARN Lines

Command:

```bash
grep "WARN" logs/application.log
```

Output:

```text
WARN Memory usage is high
WARN Disk space is low
```

---

### (c) ERROR Lines with Line Numbers

Command:

```bash
grep -n "ERROR" logs/application.log
```

Output:

```text
5:ERROR Payment service unavailable
7:ERROR Payment retry failed
```

---

### (d) Count INFO Lines

Command:

```bash
grep -c "INFO" logs/application.log
```

Output:

```text
4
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
ERROR Payment service unavailable
ERROR Payment retry failed
```

---

### Append WARN Lines

Command:

```bash
grep "WARN" logs/application.log >> errors.txt 
```

### Final `errors.txt`

```text
ERROR Payment service unavailable
ERROR Payment retry failed
WARN Memory usage is high
WARN Disk space is low
```

### Explanation

Why did you use `>>` instead of `>` for the WARN lines?

> `>>` (append) was used to add the WARN lines to the end of errors.txt while keeping the existing ERROR lines intact. If `>` (overwrite) had been used instead, it would have completely wiped out the ERROR lines already in the file and replaced them with only the WARN lines.

---

## 8. Pipelines

### Task A — Find `.txt` Entries

Command:

```bash
ls -la | grep ".txt" 
```

Output:

```text
-rw-r--r--   1 username  staff   110 19 Aug 15:27 errors.txt
-rw-r--r--   1 username  staff   148 19 Aug 14:08 notes.tx
```

---

### Task B — `cat` and `grep`

Command:

```bash
cat logs/application.log | grep "ERROR"
```

Output:

```text
ERROR Payment service unavailable
ERROR Payment retry failed
```

### Shorter Version

```bash
grep "ERROR" logs/application.log
```

### Why Is `cat` Not Required Here?

> `grep` is built to accept file paths directly as arguments. It can open and read logs/application.log on its own without needing `cat` to print the file contents into it through a pipe.

---

## 9. Final Challenge

### Commands Used

Write the commands in the exact order you used them.

```bash
echo "INFO Server started" > server.log 

echo "ERROR Database unavailable" >> server.log
echo "INFO Retrying connection" >> server.log
echo "ERROR Connection timeout" >> server.log
echo "INFO Server stopped" >> server.log

cat server.log

tail -n 2 server.log 

grep "ERROR" server.log 

grep "ERROR" server.log > server-errors.txt

cat server-errors.txt 

ls | grep ".txt" 
```

---

### `server.log`

```text
INFO Server started
ERROR Database unavailable
INFO Retrying connection
ERROR Connection timeout
INFO Server stopped
```

### `server-errors.txt`

```text
ERROR Database unavailable
ERROR Connection timeout
```

---

## Final Reflection

### 1. Which command was the most useful in this assignment?

>  The `grep` command was the most useful because it allowed me to quickly search and filter through log files for specific keywords like ERROR or WARN without having to manually read every single line.

### 2. Explain the following workflow in your own words:

```text
command → output → pipe/redirection → another command or file
```

> A command generates standard text output, which is then passed through a pipe (|) to serve as input for another command (to filter or transform it), or sent through redirection (> or >>) to save the final results into a file.

### 3. Complete the Mental Model

```text
head = View the beginning (first 10 lines) of a file

tail = View the end (last 10 lines) of a file

less = Interactively view and scroll through a file page-by-page

grep = Search and filter text for specific keywords or patterns

> = Write or overwrite output into a file

>> = Append output to the end of an existing file

| = Send output from one command as input to another command
```