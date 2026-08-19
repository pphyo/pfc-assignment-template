# 📝 Solution: Command Line Introduction

**Student Name:** Zay Moe Yan
**Date:** 20260-8-19

---

## 1. GUI vs CLI

### (a) What is a GUI?

**Answer:** GUI stands for Graphical User Interface. It allows users to interact with a computer visually using icons, buttons, windows, and menus using a mouse or touch screen.

> [Write your answer here...]

### (b) What is a CLI?

**Answer:** CLI stands for Command Line Interface. It is a text-based tool where users type specific text commands to instruct the computer to perform operations.

> [Write your answer here...]

### (c) A Task That Can Be Done with Both

**Selected Task:** Opening a specific folder on the computer

**Using GUI:** Open the file browser (e.g., Finder on macOS or File Explorer on Windows). Click through folders using your mouse. Double-click the target folder to open it.

> [Explain how the task could be done using a GUI...]

**Using CLI:** Open the Terminal application. Type cd path/to/folder (Change Directory) to navigate to the folder.
Type open . (macOS) or explorer . (Windows) to open the folder window.

> [Explain how the same task could be done using a CLI...]

### (d) Why Should Developers Learn the CLI?

**Answer:** Learning the CLI is essential for developers for four main reasons which are essential developer tools, server management, automation, speed and contorl. Key tools like Git, build systems, cloud services, and containers (Docker) are built to run primarily via CLI commands. Most cloud servers operate without a graphical desktop interface, making CLI the only way to manage them remotely. Developers can combine commands into scripts to automate repetitive tasks instead of performing them manually. Typing direct commands is often much faster and gives precise control over the operating system.

> [Write your answer here...]

---

## 2. Terminal and Shell

### Terminal

> The terminal is the interface application where users type commands and view text outputs.

### Shell

> The shell is the underlying program that interprets the user's text commands and asks the operating system to execute them.

### Example Shell

> Zsh (or Bash / PowerShell)

---

## 3. What Happens When a Command Runs?

Command:

```bash
ls
```

### Correct Order

1. The user types a command.
2. The shell interprets the command.
3. The program is executed.
4. The program produces output.

### Explanation

> When the user types a command called 'ls', the shell, the undeerlying program, interprests the the user's command and instructs the operating system to execute it. Finally, the program products output.

---

## 4. Anatomy of a Command

Given:

```bash
ls -la projects
```

| Part      | Answer   | Purpose   |
|-----------|----------|-----------|
| Command   | [ls]     | [Specifies the action/program to run (lists directory contents).] |
| Option(s) | [-la]    | [Modifies command behavior: -l shows detailed/long format and -a includes hidden files.] |
| Argument  | [projects] | [Specifies the target folder that the command will act upon.] |

---

## 5. Course Environment

### (a) Main Command-Line Style

> A Unix-style (Linux / POSIX) command-line environment (typically running a shell like Bash or Zsh).

### (b) Linux and macOS

> macOS is built on a Unix-based foundation (Darwin / BSD). Because both Linux and macOS share standard Unix roots, they use the same underlying syntax, standard shell utilities, and core terminal commands.

### (c) Windows Environment

> To follow the Linux-style command examples in this course, students can use WSL(Window Subsystem for Linux) which allows users to run a real Linux distribution like Ubuntu, directly inside Windows without using a traditional virtual machine. It provides full compatibility with standard Linux commands and terminal tools. Git Bash which is a Bash terminal with popular Unix utilities, is also a good choice to test the Linux-style commands.