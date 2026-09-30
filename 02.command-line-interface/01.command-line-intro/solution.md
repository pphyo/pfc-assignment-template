# 📝 Solution: Command Line Introduction

**Student Name:** Bhone Myat Paing  
**Date:** 2026-8-16

---

## 1. GUI vs CLI

### (a) What is a GUI?

**Answer:**

> Graphic User Interface,user can use icon or buttom to do work 

### (b) What is a CLI?

**Answer:**

> Command Line Interface,uer use cmd to do work by typing

### (c) A Task That Can Be Done with Both

**Selected Task:** Creating a new directory or folder

**Using GUI:** 

> right click and new folder

**Using CLI:**

> mkdir folder

### (d) Why Should Developers Learn the CLI?

**Answer:**

> Headless Servers: Servers run without GUI; CLI is required for remote access and management.  
 Automation: Commands can be easily chained into repeatable scripts for tasks 
 Direct Control & Tooling: Modern developer tools (Git, build tools, containers) are designed natively for CLI and offer faster, precise OS control 

---

## 2. Terminal and Shell

### Terminal

> the gui app box show user input output

### Shell

> interprets

### Example Shell

> bash

---

## 3. What Happens When a Command Runs?

Command:

```bash
ls
```

### Correct Order

1. The user types a command.
2. The shell interprets the command
3. The program is executed.
4. The program produces output.

### Explanation

> the user type a command in terminal,shell interpret it and finds the executable program, requests the operating system to execute it, and finally displays the resulting output back to the terminal.

---

## 4. Anatomy of a Command

Given:

```bash
ls -la projects
```

| Part      | Answer   | Purpose   |
|-----------|----------|-----------|
| Command   | ls | The action or program to be executed |
| Option(s) | -la | Modifies the default behavior of the command.   |
| Argument  | projects | The target (e.g., file or directory) |

---

## 5. Course Environment

### (a) Main Command-Line Style

> Linux and macos (Unix Style)
### (b) Linux and macOS

> macOS is a Unix-based operating system

### (c) Windows Environment

> WSL