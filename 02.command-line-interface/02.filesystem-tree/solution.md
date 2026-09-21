# 📝 Solution: Filesystem Tree and Your Current Location

**Student Name:** [Linn Thant Soe]  
**Date:** [2026-8-18]

---

## 1. Understanding the Filesystem Tree

### (a) What does `/` represent?

> [That represents the root directory  of the filesystem path.]

### (b) Parent Directory of `student`

> [/home is the parent directory of student!]

### (c) Absolute Path to `projects`

> [/home/student/projects]

### (d) Documents, Downloads, and projects

> [They all are the directorys and because they don't have specific file like .txt or .java]

---

## 2. Current Working Directory

Command used:

```bash
pwd
```

### My Output

```text
[/mnt/host/c/Users/USER]
```

### What Does `pwd` Mean?

> [pwd means print working directory]

### What Does the Output Represent?

> [That output show my current location of file]

### Path Type

> [That is absoulte path because that show full path and start with /]

---

## 3. Inspecting the Current Directory

Command used:

```bash
ls
```

### Entries from My Directory

1. [new-app]
2. [Pictures]
3. [Music]

---

Command used:

```bash
ls -l
```

### What Changed?

> [When i used command ls -l and that show more details and specific file path and long format]

### Additional Information I Observed

> [I observed that  (eg.drwxrwxrwx    1 root     root          4096 Aug  8  2025 AppData) in that  we have to see many part like the last one is AppData which is our file name or foldername and before that last we see the time when that is last modified and 4096 that is file size with bytes and  before that file size we see group and owner and 1 is link count  and the first one is start with d so that is directory  r is read , w is write and x is excute] 

---

## 4. Hidden Files

Command used:

```bash
ls -a
```

### (a) Did Additional Entries Appear?

> [yes i can see the additional entries .]

### (b) Dot-Prefixed Names

> [Files which is starting with . are hidden file]

### (c) Examples from My Terminal

1. [.eclipse]
2. [.docker]

---

## 5. Final Observation

### Filesystem

> [Filesystem is the structure of file path and thier location.]

### Directory

> [Directory is a folder that can stored files like .txt and .java]

### Working Directory

> [the core directory folder we currently in terminal or shell]