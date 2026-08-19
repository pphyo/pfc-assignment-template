# 📝 Solution: Filesystem Tree and Your Current Location

**Student Name:** Zay Moe Yan
**Date:** 2026-08-19

---

## 1. Understanding the Filesystem Tree

### (a) What does `/` represent?

> `/` represents Root Directory.

### (b) Parent Directory of `student`

> Home Directory is the Parent Directory of `student`.

### (c) Absolute Path to `projects`

> /home/student/projects

### (d) Documents, Downloads, and projects

> Documents, Downloads, and projects are directories in this example.

---

## 2. Current Working Directory

Command used:

```bash
pwd
```

### My Output

```text
/Users/zaymoeyan
```

### What Does `pwd` Mean?

> Print the current working directory

### What Does the Output Represent?

> The output represents the current working directory.

### Path Type

> The returned path is an absolute path.

---

## 3. Inspecting the Current Directory

Command used:

```bash
ls
```

### Entries from My Directory

1. Applications
2. Desktop
3. Documents

---

Command used:

```bash
ls -l
```

### What Changed?

> The output is showing directories with permissions, size, and modification date.

### Additional Information I Observed

> I Observed files in a long format showing permissions, size, and modification date.

---

## 4. Hidden Files

Command used:

```bash
ls -a
```

### (a) Did Additional Entries Appear?

> Yes. Running ls -a displays additional files and directories that were not visible when using plain ls.

### (b) Dot-Prefixed Names

> On Unix-style systems, any file or directory whose name starts with a dot (.) is a hidden file (or hidden directory).

### (c) Examples from My Terminal

1. .vscode
2. .m2		

---

## 5. Final Observation

### Filesystem

> Filesystem is the overall storage structure that the operating system usues to organize and manage all the files and folders stored on the driver.

### Directory

> Directory is just the technical word for a folder. It is a named container used to hold files and other directories.

### Working Directory

> Working Directory is the specific directory our terminal is currently looking at.