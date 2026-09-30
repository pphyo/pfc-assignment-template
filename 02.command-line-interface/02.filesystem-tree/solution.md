# 📝 Solution: Filesystem Tree and Your Current Location

**Student Name:** Min Aung Hla Oo
**Date:** 2026-08-12

---

## 1. Understanding the Filesystem Tree

### (a) What does `/` represent?

> `/` represents the root directory of a Linux filesystem. It is the top-level directory from which all other files and directories are organized.

### (b) Parent Directory of `student`

> The parent directory of `student` is the directory that directly contains the `student` directory. For example, if the path is `/home/student`, then `/home` is the parent directory of `student`.

### (c) Absolute Path to `projects`

> An absolute path starts from the root directory `/`. For example, if `projects` is inside `student`, its absolute path can be `/home/student/projects`.

### (d) Documents, Downloads, and projects

> `Documents`, `Downloads`, and `projects` are directories. They can be located inside a user's home directory and can contain files and other directories. They are siblings if they are all located directly inside the same parent directory.

---

## 2. Current Working Directory

Command used:

```bash
pwd
```

### My Output

```text
/home/administrator/Documents/pfc_assignment_codoverse/pfc-assignment
```

### What Does `pwd` Mean?

> `pwd` means "Print Working Directory". It displays the full path of the directory I am currently working in.

### What Does the Output Represent?

> The output represents the exact location of my current working directory in the Linux filesystem.

### Path Type

> The output is an **absolute path** because it starts with `/` and shows the complete path from the root directory.

---

## 3. Inspecting the Current Directory

Command used:

```bash
ls
```

### Entries from My Directory

1. `01.computer-science`
2. `02.command-line-interface`
3. `README.md`

---

Command used:

```bash
ls -l
```

### What Changed?

> `ls -l` displays more detailed information about each file and directory than the normal `ls` command.

### Additional Information I Observed

> I can see information such as file permissions, number of links, owner, group, file size, modification date, and file or directory name.

---

## 4. Hidden Files

Command used:

```bash
ls -a
```

### (a) Did Additional Entries Appear?

> Yes. Additional entries appeared because `ls -a` shows hidden files and directories as well as normal entries.

### (b) Dot-Prefixed Names

> Names beginning with `.` are normally hidden files or directories in Linux. They are not displayed by the normal `ls` command.

### (c) Examples from My Terminal

1. `.`
2. `..`

> `.` represents the current directory, while `..` represents the parent directory.

---

## 5. Final Observation

### Filesystem

> A filesystem is the structure used by an operating system to organize and store files and directories. Linux organizes its filesystem as a tree that starts from the root directory `/`.

### Directory

> A directory is a container used to organize files and other directories. It is similar to a folder in a graphical file manager.

### Working Directory

> The working directory is the directory in which I am currently working. Commands such as `ls`, `pwd`, and other file-related commands operate relative to the current working directory unless another path is specified.
