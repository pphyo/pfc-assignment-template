# 📝 Solution: Permissions, Processes, and Developer Environment

**Student Name:** Min Aung Hla Oo
**Date:** 2026-08-17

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

Example:

```text
-rw-rw-r-- 1 user user 35 Aug 17 20:00 hello.sh
```

### (a) `r`, `w`, and `x`

- `r` = Read permission. It allows the user to read the file.
- `w` = Write permission. It allows the user to modify the file.
- `x` = Execute permission. It allows the file to be executed as a program or script.

### (b) Does the File Have Execute Permission?

No. When the file is first created with `touch`, it normally does not have execute permission.

### (c) Permission Section

The permission section is the first 10 characters of the `ls -l` output.

For example:

```text
-rw-rw-r--
```

It can be divided into:

```text
- | rw- | rw- | r--
  |     |     |
  |     |     └── Others
  |     └──────── Group
  └────────────── Owner
```

---

## 2. Add Execute Permission

### Before Adding Execute Permission

Command:

```bash
./hello.sh
```

Result:

```text
bash: ./hello.sh: Permission denied
```

The script cannot be executed because it does not have execute permission.

---

### Add Permission

```bash
chmod +x hello.sh
```

### Permission After `chmod`

```bash
ls -l hello.sh
```

Example output:

```text
-rwxrwxr-x 1 user user 35 Aug 17 20:00 hello.sh
```

---

### Execute the Script

```bash
./hello.sh
```

Output:

```text
Hello from the shell script
```

### (a) What Did `chmod +x` Change?

`chmod +x` added execute permission to the `hello.sh` file. This allows the file to be executed as a program or shell script.

### (b) Before vs After

Before:

```text
-rw-rw-r--
```

The file could be read and written, but it could not be executed directly.

After:

```text
-rwxrwxr-x
```

The execute permission `x` was added, so the script can be executed using:

```bash
./hello.sh
```

---

## 3. Understanding `sudo`

### (a) What Is `sudo` Used For?

`sudo` is used to run a command with administrator or root privileges.

For example:

```bash
sudo apt update
```

It allows a normal user to perform tasks that require higher privileges.

### (b) Why Should It Be Used Carefully?

`sudo` should be used carefully because commands executed with administrator privileges can modify or delete important system files. A wrong command can damage the operating system or cause security problems.

### (c) Should Every Permission Error Be Solved with `sudo`?

No. We should not use `sudo` for every permission error.

First, we should understand why the permission error happened. For example, if a script only needs execute permission, we can use:

```bash
chmod +x hello.sh
```

Using `sudo` unnecessarily can create security and ownership problems.

---

## 4. Inspect Running Processes

Command:

```bash
ps
```

### Sample Output from My System

Example:

```text
    PID TTY          TIME CMD
   5231 pts/0    00:00:00 bash
   8412 pts/0    00:00:00 ps
```

The exact output depends on the processes currently running in the terminal.

### (a) What Is a Process?

A process is a running instance of a program. When we start a command or application, the operating system creates a process to run it.

### (b) What Is a PID?

PID stands for **Process ID**. It is a unique number assigned by the operating system to a running process.

### (c) Why Does a Process Need a PID?

A PID allows the operating system and users to identify and manage a specific process. For example, we can use its PID to inspect or stop the process.

---

## 5. Start and Stop a Process

Command:

```bash
ping 127.0.0.1
```

### What Happened?

The `ping` command continuously sent packets to the local computer at `127.0.0.1`.

Example output:

```text
PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
64 bytes from 127.0.0.1: icmp_seq=1 ttl=64 time=0.028 ms
64 bytes from 127.0.0.1: icmp_seq=2 ttl=64 time=0.031 ms
64 bytes from 127.0.0.1: icmp_seq=3 ttl=64 time=0.030 ms
```

The command continued running until it was stopped.

### Stop Command

```text
Ctrl+C
```

### After Pressing `Ctrl+C`

The `ping` process stopped and returned to the shell prompt.

Example:

```text
^C
--- 127.0.0.1 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss
```

### Why Is `Ctrl+C` Useful?

`Ctrl+C` sends an interrupt signal to the foreground process. It is useful for stopping commands that are continuously running, such as `ping`, development servers, or other terminal programs.

---

## 6. Inspect a Running Process

### Command Started

```bash
ping 127.0.0.1
```

### Process Inspection Command

```bash
ps
```

Or:

```bash
ps -ef | grep ping
```

### Process Found

**Process Name:** ping

**PID:** `[use the PID shown on your system]`

### Observation

I identified the `ping` process by using `ps` while the command was running. The process list showed `ping` as a running process together with its PID.

For example:

```text
min       12345  12300  0 20:10 pts/0    00:00:00 ping 127.0.0.1
```

Here, `12345` is the PID of the `ping` process.

---

## 7. Stop a Process with `kill`

### Process PID

```text
[Use the actual PID from your terminal]
```

### Command Used

```bash
kill [actual PID]
```

For example:

```bash
kill 12345
```

### Result

The `kill` command sent a signal to the process identified by the PID. The `ping` process stopped, and the terminal returned to the shell.

### `Ctrl+C` vs `kill`

**Ctrl+C:**

`Ctrl+C` sends an interrupt signal to the process currently running in the foreground terminal. It is convenient when I am directly using the process.

**kill PID:**

`kill PID` sends a signal to a specific process identified by its PID. It is useful when I know the PID of a process and want to manage or stop it.

---

## 8. Environment Variables

### `$HOME`

Command:

```bash
echo $HOME
```

Output:

```text
/home/[your-username]
```

### `$USER`

Command:

```bash
echo $USER
```

Output:

```text
[your-username]
```

### (a) What Is an Environment Variable?

An environment variable is a variable provided by the operating system or shell that stores information used by programs and commands.

### (b) What Does `$HOME` Represent?

`$HOME` represents the path to the current user's home directory.

For example:

```text
/home/min
```

### (c) What Does `$USER` Represent?

`$USER` represents the username of the current logged-in user.

---

## 9. Inspect `PATH`

Command:

```bash
echo $PATH
```

Output:

```text
[Paste the actual PATH output from your terminal here]
```

Example:

```text
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

### (a) What Is `PATH`?

`PATH` is an environment variable containing a list of directories where the shell searches for executable programs.

### (b) Why Does It Contain Multiple Directories?

It contains multiple directories because executable programs can be installed in different locations on the system. The shell searches these directories when a command is entered.

### (c) Directory Separator

On Linux, directories in the `PATH` variable are separated by a colon:

```text
:
```

For example:

```text
/usr/bin:/usr/local/bin:/snap/bin
```

---

## 10. How the Shell Finds Commands

### `ls`

Command:

```bash
which ls
```

Output:

```text
/usr/bin/ls
```

### Developer Tool

Command:

```bash
which git
```

Output:

```text
/usr/bin/git
```

Or:

```bash
which java
```

Example:

```text
/usr/bin/java
```

### (a) What Does `which` Show?

`which` shows the path of the executable file that the shell would use when a command is entered.

### (b) Relationship Between `which` and `PATH`

`which` searches the directories listed in the `PATH` environment variable to find the executable corresponding to the command.

For example, when I run:

```bash
which git
```

the shell searches the directories in `$PATH` and may find:

```text
/usr/bin/git
```

### (c) Command Not Included in `PATH`

If a command is not found in any directory listed in `PATH`, the shell may display:

```text
command not found
```

The program may still exist on the computer, but its directory may not be included in `$PATH`.

---

## 11. Getting Help

### Help Method 1

Command:

```bash
ls --help
```

Observation:

It displays information about the `ls` command, including available options and how they can be used.

---

### Help Method 2

Command:

```bash
man ls
```

Observation:

It opens the manual page for `ls`. It provides detailed information about the command, options, and usage.

---

### Command History

Command:

```bash
history
```

Observation:

It displayed previously executed commands in the current shell history, usually with command numbers.

Example:

```text
101  mkdir cli-assignment-05
102  cd cli-assignment-05
103  touch hello.sh
104  ls -l hello.sh
105  chmod +x hello.sh
106  ./hello.sh
```

### (a) Why Use Help Instead of Memorizing Everything?

There are many Linux commands and options, so it is not necessary to memorize everything. Help tools allow us to quickly check the correct syntax and available options.

### (b) Purpose of `man`

`man` displays detailed manual pages for Linux commands and other system documentation.

### (c) Purpose of `history`

`history` displays previously executed commands. It is useful for reviewing commands and repeating commands that were used earlier.

---

## 12. Developer CLI Check

### Git

Command:

```bash
git --version
```

Output:

```text
git version [your installed version]
```

Example:

```text
git version 2.43.0
```

---

### Java

Command:

```bash
java --version
```

Output:

```text
openjdk [your installed version]
```

Example:

```text
openjdk 26.0.1 2026-04-21
OpenJDK Runtime Environment ...
OpenJDK 64-Bit Server VM ...
```

---

### Java Compiler

Command:

```bash
javac --version
```

Output:

```text
javac 26.0.1
```

---

### curl

Command:

```bash
curl --version
```

Output:

```text
curl [your installed version]
```

Example:

```text
curl 8.x.x
```

---

### SSH

Command:

```bash
ssh -V
```

Output:

```text
OpenSSH_[your installed version]
```

---

### Why Do Developer Tools Provide CLI Interfaces?

Developer tools provide CLI interfaces because the command line is fast, scriptable, and easy to automate. Developers can use CLI commands to build projects, manage source code, install packages, connect to servers, run tests, and perform DevOps tasks efficiently.

---

## 13. Final Challenge

Write the commands in the exact order you used them.

```bash
cd ~

cd cli-assignment-05

pwd

ls -l hello.sh

chmod +x hello.sh

./hello.sh

echo $HOME

echo $PATH

which git

git --version

history
```

---

# Final Reflection

## 1. Permissions

Explain the following permission symbols in your own words:

```text
r = read permission; allows a file to be read.

w = write permission; allows a file to be modified.

x = execute permission; allows a file or script to be executed.
```

---

## 2. Processes

Complete the mental model:

```text
Process = A running instance of a program

PID = A unique Process ID assigned to a process

Ctrl+C = Sends an interrupt signal to the foreground process

kill = Sends a signal to a process using its PID
```

---

## 3. Developer Environment

Complete the mental model:

```text
Environment Variable = A variable containing information used by the shell and programs

HOME = The current user's home directory

PATH = A list of directories where the shell searches for executable commands

which = Shows the path of an executable command found through PATH
```

---

## 4. Final Question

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

When I type a command in the terminal, the shell first reads and interprets the command. If the command is not a built-in shell command, the shell searches the directories listed in the `PATH` environment variable. When it finds the executable file, it starts the program as a process. The operating system assigns the process a PID and manages it while it is running. Finally, the program performs its task and produces output in the terminal.

---
