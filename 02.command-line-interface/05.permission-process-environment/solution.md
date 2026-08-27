# 📝 Solution: Permissions, Processes, and Developer Environment

**Student Name:** [Hein Khant Lin]
**Date:** [2004-03-19]

---

## 1. Inspect File Permissions

### Commands Used

```bash
mkdir cli-assignment-05
cd cli-assignment-05
touch hello.sh
echo 'echo "Hello from the shell script"' > hello.sh
ls -l hello.sh
```

### `ls -l` Output

```text
[-rw-r--r-- 1 user user 35 Aug 20 10:00 hello.sh]
```

### (a) `r`, `w`, and `x`

* `r` = [Read permission]
* `w` = [Write permission]
* `x` = [Execute permission]

### (b) Does the File Have Execute Permission?

> [No. The file does not have execute permission because there is no x in its permission section.]

### (c) Permission Section

> [The permission section is -rw-r--r--. The first - means it is a regular file. The next three characters rw- are the owner's permissions.]

---

## 2. Add Execute Permission

### Before Adding Execute Permission

Command:

```bash
./hello.sh
```

Result:

```text
[bash: ./hello.sh: Permission denied]
```

---

### Add Permission

```bash
chmod +x hello.sh
```

### Permission After `chmod`

```bash
ls -l hello.sh
```

Output:

```text
[-rwxr-xr-x 1 user user 35 Aug 20 10:00 hello.sh]
```

---

### Execute the Script

```bash
./hello.sh
```

Output:

```text
[Hello from the shell script]
```

### (a) What Did `chmod +x` Change?

> [chmod +x added execute permission to the file, allowing the shell script to be executed as a program.]

### (b) Before vs After

> [Before chmod +x, the file had no x permission and could not be executed directly. After adding x, the file became executable and could be run using ./hello.sh.]

---

## 3. Understanding `sudo`

### (a) What Is `sudo` Used For?

> [sudo is used to run commands with administrator or superuser privileges when normal user permissions are not enough.]

### (b) Why Should It Be Used Carefully?

> [It should be used carefully because commands run with administrator privileges can modify important system files or settings and can cause serious problems if used incorrectly.]

### (c) Should Every Permission Error Be Solved with `sudo`?

> [No. Not every permission error should be solved with sudo. I should first understand the cause of the permission error and only use sudo when administrator privileges are actually required.]

---

## 4. Inspect Running Processes

Command:

```bash
ps
```

### Sample Output from My System

```text
[    PID TTY          TIME CMD
   2145 pts/0    00:00:00 bash
   2378 pts/0    00:00:00 ps]
```

### (a) What Is a Process?

> [A process is a program that is currently running and using system resources such as memory and CPU.]

### (b) What Is a PID?

> [PID stands for Process ID. It is a unique number assigned to a running process by the operating system.]

### (c) Why Does a Process Need a PID?

> [The operating system uses the PID to identify and manage individual processes. It can also be used to monitor or terminate a specific process.]

---

## 5. Start and Stop a Process

Command:

```bash
ping 127.0.0.1
```

### What Happened?

> [The ping command continuously sent packets to 127.0.0.1 and displayed responses in the terminal repeatedly.]

### Stop Command

```text
Ctrl+C
```

### After Pressing `Ctrl+C`

> [The ping process stopped and returned me to the command prompt.]

### Why Is `Ctrl+C` Useful?

> [Ctrl+C is useful for stopping a running foreground command or process from the terminal.]

---

## 6. Inspect a Running Process

### Command Started

```bash
ping 127.0.0.1
```

### Process Inspection Command

```bash
[ps | grep ping]
```

### Process Found

**Process Name:** [ping]

**PID:** [2450]

### Observation

> [I used ps to display running processes and grep ping to filter the output. The line containing ping showed the process name and its PID.]

---

## 7. Stop a Process with `kill`

### Process PID

```text
[2450]
```

### Command Used

```bash
kill [2450]
```

### Result

> [The ping process was terminated and stopped running.]

### `Ctrl+C` vs `kill`

**Ctrl+C:**

> [Ctrl+C sends an interrupt signal to the currently running foreground process in the terminal.]

**kill PID:**

> [kill PID sends a signal to a specific process using its PID. It is useful when I know the process ID and want to stop that particular process.]

---

## 8. Environment Variables

### `$HOME`

Command:

```bash
echo $HOME
```

Output:

```text
[/home/user]
```

### `$USER`

Command:

```bash
echo $USER
```

Output:

```text
[user]
```

### (a) What Is an Environment Variable?

> [An environment variable is a named value provided to programs and the shell that stores information about the current environment.]

### (b) What Does `$HOME` Represent?

> [$HOME represents the path to the current user's Home Directory.]

### (c) What Does `$USER` Represent?

> [$USER represents the username of the current user.]

---

## 9. Inspect `PATH`

Command:

```bash
echo $PATH
```

Output:

```text
[/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin]
```

### (a) What Is `PATH`?

> [PATH is an environment variable containing a list of directories where the shell searches for executable commands.]

### (b) Why Does It Contain Multiple Directories?

> [It contains multiple directories because executable programs can be installed in different locations. The shell searches these directories when I type a command.]

### (c) Directory Separator

> [The directories in PATH are separated by a colon :.]

---

## 10. How the Shell Finds Commands

### `ls`

Command:

```bash
which ls
```

Output:

```text
[/usr/bin/ls]
```

### Developer Tool

Command:

```bash
[which git]
```

Output:

```text
[/usr/bin/git]
```

### (a) What Does `which` Show?

> [which shows the location of the executable that the shell would use for a given command.]

### (b) Relationship Between `which` and `PATH`

> [which searches the directories listed in PATH to find the executable associated with a command.]

### (c) Command Not Included in `PATH`

> [If a command's executable is not located in any directory listed in PATH, the shell may display a command not found error. I may need to use its path directly or add its directory to PATH.]

---

## 11. Getting Help

### Help Method 1

Command:

```bash
[man ls]
```

Observation:

> [It opened the manual page for ls, showing information about how to use the command and its available options.]

---

### Help Method 2

Command:

```bash
[ls --help]
```

Observation:

> [It displayed a short help message containing the basic usage and available options for the ls command.]

---

### Command History

Command:

```bash
history
```

Observation:

> [It displayed a list of commands that I previously entered in the terminal, usually with command numbers.]

### (a) Why Use Help Instead of Memorizing Everything?

> [Help commands allow me to quickly look up the correct syntax and options when I forget how a command works. I do not need to memorize every option.]

### (b) Purpose of `man`

> [man displays detailed manual pages and documentation for Linux commands.]

### (c) Purpose of `history`

> [history displays commands that I previously entered in the terminal.]

---

## 12. Developer CLI Check

### Git

Command:

```bash
git --version
```

Output:

```text
[git version 2.43.0]
```

---

### Java

Command:

```bash
java --version
```

Output:

```text
[openjdk 21.0.8 2026-07-15
OpenJDK Runtime Environment
OpenJDK 64-Bit Server VM]
```

---

### Java Compiler

Command:

```bash
javac --version
```

Output:

```text
[javac 21.0.8]
```

---

### curl

Command:

```bash
curl --version
```

Output:

```text
[curl 8.5.0]
```

---

### SSH

Command:

```bash
ssh -V
```

Output:

```text
[OpenSSH_9.6p1, OpenSSL 3.0.13]
```

---

### Why Do Developer Tools Provide CLI Interfaces?

> [Developer tools provide CLI interfaces because they allow developers to work quickly and efficiently from the terminal. CLI tools are useful for automation, scripting, development workflows, server management, and running commands without needing a graphical interface.]

---

## 13. Final Challenge

Write the commands in the exact order you used them.

```bash
[cd ~]

[cd cli-assignment-05]

[pwd]


[ls -l hello.sh]


[chmod +x hello.sh]


[./hello.sh]


[echo $HOME]


[echo $PATH]


[which git]

[git --version]


[history]

---

## Final Reflection

### 1. Permissions

Explain the following permission symbols in your own words:

```text
r = [read the file]
w = [write to or modify the file]
x = [execute or run the file]
```

---

### 2. Processes

Complete the mental model:

```text
Process = [ a program that is currently running]

PID = [a unique ID number assigned to a process]

Ctrl+C = [Ctrl+C = stops/interupts the current foreground process]

kill = [kill = sends a signal to a process using its PID]
```

---

### 3. Developer Environment

Complete the mental model:

```text
Environment Variable = [ a named value that stores information about the system/environment]

HOME = [the current user's Home Directory]

PATH = [a list of directories where the shell searches for executable commands]

which = [shows the path of the executable used for a command]
```

---

### 4. Final Question

Explain this flow in your own words:

```text
Type a command
↓
Shell reads the command
↓
Shell searches PATH
↓
Executable is found
↓
Program runs as a process
↓
Program produces output
```

> [When I type a command, the shell reads and interprets the command. If the command is not given with a path, the shell searches the directories listed in PATH to find the executable. Once the executable is found, the operating system starts it as a process. The process then performs its task and produces output in the terminal or another destination.]
