# 📝 Solution: Filesystem Tree and Your Current Location

**Student Name:** [Hein Khant Lin]  
**Date:** [2004-03-19]

---

## 1. Understanding the Filesystem Tree

### (a) What does `/` represent?

> [/ represents the Root Directory, which is the top-level directory of the Linux/Unix filesystem. All other directories and files are organized under it.]

### (b) Parent Directory of `student`

> [The parent directory of student is the directory directly above it in the filesystem tree. For example, if the path is /home/student, then the parent directory is /home.]

### (c) Absolute Path to `projects`

> [/home/student/projects]

### (d) Documents, Downloads, and projects

> [Documents and Downloads are directories located inside the student directory. The projects directory is also located inside student. They are considered sibling directories because they share the same parent directory.]

---

## 2. Current Working Directory

Command used:

```bash
pwd
```

### My Output

```text
[/home/student]
```

### What Does `pwd` Mean?

> [pwd stands for Print Working Directory.]

### What Does the Output Represent?

> [The output represents the full path of the directory where the user is currently working in the terminal.]

### Path Type

> [This is an absolute path because it starts from the Root Directory (/) and shows the complete location of the directory.]

---

## 3. Inspecting the Current Directory

Command used:

```bash
ls
```

### Entries from My Directory

1. [Documents]
2. [Downloads]
3. [projects]

---

Command used:

```bash
ls -l
```

### What Changed?

> [The ls -l command displays the files and directories in a detailed list format instead of showing only their names.]

### Additional Information I Observed

> [Additional information includes file permissions, the number of links, the owner, the group, the file size, and the last modification date and time.]

---

## 4. Hidden Files

Command used:

```bash
ls -a
```

### (a) Did Additional Entries Appear?

> [Yes. Additional entries appeared because ls -a displays hidden files and directories that are normally not shown by the regular ls command.]

### (b) Dot-Prefixed Names

> [Names beginning with a dot (.) are usually hidden files or directories in Linux and Unix-like operating systems. They often contain configuration or system settings.]

### (c) Examples from My Terminal

1. [.bashrc]
2. [.profile]

---

## 5. Final Observation

### Filesystem

> [A filesystem is the overall structure used by an operating system to organize, store, and manage files and directories. In Linux, everything is organized in a tree-like structure starting from the Root Directory (/).]

### Directory

> [A directory is a container used to organize and store files and other directories. It is also commonly called a folder.]

### Working Directory

> [A working directory is the directory where the user is currently located and performing commands in the terminal.]