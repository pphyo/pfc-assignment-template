# 📝 Solution: Command Line Introduction

**Student Name:** [Hein Khant Lin]  
**Date:** [2004-03-19]

---

## 1. GUI vs CLI

### (a) What is a GUI?

**Answer:**

> [GUI (Graphical User Interface) is a type of interface that allows users to interact with a computer using graphical elements such as icons, menus, windows, and buttons. Users typically perform actions by clicking, dragging, and dropping with a mouse.]

### (b) What is a CLI?

**Answer:**

> [CLI (Command Line Interface) is a text-based interface where users control a computer by typing commands.]

### (c) A Task That Can Be Done with Both

**Selected Task:** [Creating a new folder]

**Using GUI:**

> [Open File Explorer or Finder, go to the desired location, right-click, and select New Folder to create a new folder.]

**Using CLI:**

> [Open a terminal and type mkdir projects to create a new folder called projects.]

### (d) Why Should Developers Learn the CLI?

**Answer:**

> [Developers should learn the CLI because many developer tools, such as Git, build systems, containers, and cloud tools, use the command line. In addition, many server environments do not have a graphical interface, so developers need to use commands to manage and operate them.]

---

## 2. Terminal and Shell

### Terminal

> [A Terminal is an application or interface where users can type commands and see the resulting output or error messages.]

### Shell

> [A Shell is a program that receives commands entered by the user and interprets them so the operating system can execute them.]

### Example Shell

> [Bash]

---

## 3. What Happens When a Command Runs?

Command:

```bash
ls
```

### Correct Order

1. [The user types the ls command into the Terminal.]
2. [The Terminal sends the command to the Shell.]
3. [The Shell interprets the command and asks the operating system to execute it.]
4. [The operating system runs the command, and the output is displayed in the Terminal.]

### Explanation

> [When a user types ls into the Terminal, the command is passed to the Shell. The Shell interprets the command and requests the operating system to execute it. The ls command lists the files and directories in the current location, and the result is displayed back in the Terminal.]

---

## 4. Anatomy of a Command

Given:

```bash
ls -la projects
```

| Part      | Answer   | Purpose   |
|-----------|----------|-----------|
| Command   | [ls] | [Lists files and directories] |
| Option(s) | [-la] | [Displays a detailed list, including hidden files] |
| Argument  | [projects] | [Specifies the target directory to list] |

---

## 5. Course Environment

### (a) Main Command-Line Style

> [This course mainly uses the Linux command-line style and Unix-like commands.]

### (b) Linux and macOS

> [Most commands in this module work on both Linux and macOS because both systems are Unix or Unix-like and share many common command-line tools and concepts.]

### (c) Windows Environment

> [Windows users need to install WSL (Windows Subsystem for Linux) to use a Linux command-line environment. WSL allows users to run Linux commands and tools on Windows.]