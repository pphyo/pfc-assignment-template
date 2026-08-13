# 📝 Solution: Filesystem Tree and Your Current Location

**Student Name:** May Mon Nwe Myo Hla 
**Date:** 2026-08-13

---

## 1. Understanding the Filesystem Tree

### (a) What does `/` represent?

> The root directory, which is the starting point or top level of the entire file system hierarchy.

### (b) Parent Directory of `student`

> /home

### (c) Absolute Path to `projects`

> /home/student/projects

### (d) Documents, Downloads, and projects

> These are subdirectories located inside the /home/student directory.

---

## 2. Current Working Directory

Command used:

```bash
pwd
```

### My Output

```text
/home/student
```

### What Does `pwd` Mean?

> Print Working Directory

### What Does the Output Represent?

> It shows the absolute path of the directory you are currently working in.

### Path Type

> Absolute Path, because it starts from the root directory(/).

---

## 3. Inspecting the Current Directory

Command used:

```bash
ls
```

### Entries from My Directory

1. Documents
2. Downloads
3. projects

---

Command used:

```bash
ls -l
```

### What Changed?

> It displays the directory contents in a long format, showing extra details such as file permissions, owner, file size and modification date.

### Additional Information I Observed

> I observed file permissions like drwxr-xr-x, number of links, owner name, group name, file size in bytes and the date/time of last modification.

---

## 4. Hidden Files

Command used:

```bash
ls -a
```

### (a) Did Additional Entries Appear?

> Yes, additional entries appeared because -a displays all files, including hidden files that start with a dot (.).

### (b) Dot-Prefixed Names

> Names beginning with a dot represent hidden files and directories. A single dot refers to the current directory, while double dots refer to the parent directory.

### (c) Examples from My Terminal

1. .bashrc
2. .git

---

## 5. Final Observation

### Filesystem

> A filesystem is the overall structure and system used by an operating system to organize, store and manage files on a storage device.

### Directory

> A directory or folder is a container used to store and organize files and other subdirectories.

### Working Directory

> The working directory is the specific directory in which the user or terminal is currently operating.