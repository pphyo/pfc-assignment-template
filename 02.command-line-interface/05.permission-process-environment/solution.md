# 📝 Solution: Permissions, Processes, and Developer Environment

**Student Name:** Zay Moe Yan
**Date:** 2026-08-19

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
-rw-r--r--  1 username  staff  35 19 Aug 16:32 hello.sh
```

### (a) `r`, `w`, and `x`

* `r` = [read]
* `w` = [write]
* `x` = [execute]

### (b) Does the File Have Execute Permission?

> No, the File does not have Execute Permission.

### (c) Permission Section

> Characters 2–4(rw-): Owner Permissions, Characters 5–7(r--): Group Permissions, Characters 8–10(r--): Other Permissions
---

## 2. Add Execute Permission

### Before Adding Execute Permission

Command:

```bash
./hello.sh
```

Result:

```text
zsh: permission denied: ./hello.sh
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
-rwxr-xr-x  1 username  staff  35 19 Aug 16:32 hello.sh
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

> `chmod +x` changed the permission of Execute mode.

### (b) Before vs After

> Before changing permissions: Executing ./hello.sh failed with zsh: permission denied: ./hello.sh because the file lacked execute (x) permissions. After changing permissions: Execute permission (x) was added to the file owner (using chmod +x hello.sh), allowing the script to run successfully.

---

## 3. Understanding `sudo`

### (a) What Is `sudo` Used For?

> sudo (Superuser Do) allows an authorized user to temporarily execute commands with administrative privileges (root access) to perform system-level tasks—such as installing software, editing core system configurations, or managing system services—without logging in as the root user directly.

### (b) Why Should It Be Used Carefully?

> Because root privileges bypass standard operating system safety checks. Running a wrong or mistyped command with sudo can permanently delete critical system files, corrupt software, alter system-wide security settings, or render the system unbootable.

### (c) Should Every Permission Error Be Solved with `sudo`?

> No. Using sudo to bypass permission errors is a bad habit that often causes more problems than it solves.

---

## 4. Inspect Running Processes

Command:

```bash
ps
```

### Sample Output from My System

```text
4292 ttys001    0:00.58 /bin/zsh -il
18102 ttys002    0:00.34 -zsh
```

### (a) What Is a Process?

> A process is an active, running instance of a program currently being executed by the operating system.

### (b) What Is a PID?

> A PID (Process Identifier) is a unique numerical ID assigned by the operating system to identify a specific running process.

### (c) Why Does a Process Need a PID?

> It allows the operating system and users to track, control, and target specific processes—such as terminating a frozen program with kill <PID> without affecting other running applications.

---

## 5. Start and Stop a Process

Command:

```bash
ping 127.0.0.1
```

### What Happened?

> The command continuously printed ping responses line-by-line every second showing round-trip times to 127.0.0.1 (localhost), without stopping on its own.

### Stop Command

```text
Ctrl+C
```

### After Pressing `Ctrl+C`

> The execution stopped immediately, printed a summary of packet transmission statistics (packets sent, received, and loss percentage), and returned control back to the terminal shell prompt.

### Why Is `Ctrl+C` Useful?

> It sends an interrupt signal to instantly terminate a continuous, frozen, or runaway foreground process without needing to close the terminal window.

---

## 6. Inspect a Running Process

### Command Started

```bash
ping 127.0.0.1
```

### Process Inspection Command

```bash
ps aux | grep "ping"
```

### Process Found

**Process Name:** ping 127.0.0.1

**PID:** 19381

### Observation

> I identified the process by using ps aux to list all running system processes and piping (|) that output into grep "ping" to filter for matching lines. From the resulting line, I located ping 127.0.0.1 and read its PID (19381) directly from the second column of the ps output.
---

## 7. Stop a Process with `kill`

### Process PID

```text
[PID]
```

### Command Used

```bash
kill 19381
```

### Result

> The operating system sent a termination signal to PID 19381, instantly stopping the ping process.

### `Ctrl+C` vs `kill`

**Ctrl+C:**

> A keyboard shortcut used to interrupt and stop a process that is actively running in your current foreground terminal session.

**kill PID:**

> A command used to terminate any process by referencing its specific Process ID.

---

## 8. Environment Variables

### `$HOME`

Command:

```bash
echo $HOME
```

Output:

```text
/Users/username
```

### `$USER`

Command:

```bash
echo $USER
```

Output:

```text
username
```

### (a) What Is an Environment Variable?

> A dynamic key-value pair maintained by the operating system or shell that stores configuration settings, system paths, and user details used by running processes.

### (b) What Does `$HOME` Represent?

> The absolute path to the current user's home directory.

### (c) What Does `$USER` Represent?

> The username of the currently logged-in user.

---

## 9. Inspect `PATH`

Command:

```bash
echo $PATH
```

Output:

```text
~/.npm-global/bin:/Users/username/.antigravity-ide/antigravity-ide/bin:/Users/username/.nvm/versions/node/v24.18.0/bin:/Users/username/.local/bin:/Users/username/.antigravity/antigravity/bin:/opt/homebrew/bin:/opt/homebrew/sbin:/Library/Frameworks/Python.framework/Versions/3.12/bin:/usr/local/bin:/System/Cryptexes/App/usr/bin:/usr/bin:/bin:/usr/sbin:/sbin:/var/run/com.apple.security.cryptexd/codex.system/bootstrap/usr/local/bin:/var/run/com.apple.security.cryptexd/codex.system/bootstrap/usr/bin:/var/run/com.apple.security.cryptexd/codex.system/bootstrap/usr/appleinternal/bin:/Users/username/mongodb-macos-aarch64-8.0.5/bin:/Users/username/mongosh-2.4.2-darwin-arm64/bin
```

### (a) What Is `PATH`?

> An environment variable containing an ordered list of directories where the shell looks to find executable programs when a command is entered.

### (b) Why Does It Contain Multiple Directories?

> Executables are installed across various system locations (such as /bin, /usr/bin, and /usr/local/bin), so PATH lists them all so commands can be executed from anywhere without typing their full file path.

### (c) Directory Separator

> The colon (:) symbol.

---

## 10. How the Shell Finds Commands

### `ls`

Command:

```bash
which ls
```

Output:

```text
/bin/ls
```

### Developer Tool

Command:

```bash
which java
```

Output:

```text
/usr/bin/java
```

### (a) What Does `which` Show?

> The absolute file path of the executable file that runs when a specific command is typed into the shell.

### (b) Relationship Between `which` and `PATH`

> which searches line-by-line through the directories listed in the $PATH environment variable (from left to right) to locate the requested command's executable file.

### (c) Command Not Included in `PATH`

> The terminal displays a command not found error when we type the command name, even if the program exists on our system. To run a command not in our PATH, we must explicitly provide its full path or relative path `which` will also return no output for that command.

---

## 11. Getting Help

### Help Method 1

Command:

```bash
ls --help
```

Observation:

> The command returned an "unrecognized option" error, but it provided a quick usage summary listing the syntax and supported option flags.

---

### Help Method 2

Command:

```bash
man ls
```

Observation:

> The command opened the full, interactive manual page for ls in a scrollable view, providing comprehensive documentation including command syntax, a general description, and detailed explanations for every flag.

---

### Command History

Command:

```bash
history
```

Observation:

> A numbered list of previously executed commands in the current shell session.

### (a) Why Use Help Instead of Memorizing Everything?

> Command-line tools have hundreds of flags and options; built-in help saves time, prevents syntax errors, and allows you to look up precise arguments on demand.

### (b) Purpose of `man`

> Displays the comprehensive system manual page for a specified command, explaining its syntax, arguments, and detailed flag options.

### (c) Purpose of `history`

> Dsplays a list of previously executed shell commands so you can easily review, re-run, or audit past command activity.

---

## 12. Developer CLI Check

### Git

Command:

```bash
git --version
```

Output:

```text
git version 2.49.0
```

---

### Java

Command:

```bash
java --version
```

Output:

```text
java 25.0.3 2026-04-21 LTS
Java(TM) SE Runtime Environment (build 25.0.3+9-LTS-195)
Java HotSpot(TM) 64-Bit Server VM (build 25.0.3+9-LTS-195, mixed mode, sharing)
```

---

### Java Compiler

Command:

```bash
javac --version
```

Output:

```text
javac 25.0.3
```

---

### curl

Command:

```bash
curl --version
```

Output:

```text
curl 8.7.1 (x86_64-apple-darwin24.0) libcurl/8.7.1 (SecureTransport) LibreSSL/3.3.6 zlib/1.2.12 nghttp2/1.64.0
Release-Date: 2024-03-27
Protocols: dict file ftp ftps gopher gophers http https imap imaps ipfs ipns ldap ldaps mqtt pop3 pop3s rtsp smb smbs smtp smtps telnet tftp
Features: alt-svc AsynchDNS GSS-API HSTS HTTP2 HTTPS-proxy IPv6 Kerberos Largefile libz MultiSSL NTLM SPNEGO SSL threadsafe UnixSockets
```

---

### SSH

Command:

```bash
ssh -V
```

Output:

```text
OpenSSH_9.9p2, LibreSSL 3.3.6
```

---

### Why Do Developer Tools Provide CLI Interfaces?

> Developer tools provide CLI interfaces because they enable automation through scripts and CI/CD pipelines, run on remote/headless servers without graphical interfaces, execute faster with minimal system resources, and can be easily chained together with other tools using pipes and redirection.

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

which java

java --version

history

```

---

## Final Reflection

### 1. Permissions

Explain the following permission symbols in your own words:

```text
r = read
w = write
x = execute
```

---

### 2. Processes

Complete the mental model:

```text
Process = A process is an active, running instance of a program currently being executed by the operating system.

PID = A PID (Process Identifier) is a unique numerical ID assigned by the operating system to identify a specific running process.

Ctrl+C = A keyboard shortcut used to interrupt and stop a process that is actively running in your current foreground terminal session.

kill =  A command used to terminate any process by referencing its specific Process ID.
```

---

### 3. Developer Environment

Complete the mental model:

```text
Environment Variable = A dynamic key-value pair that stores configuration settings for the operating system and running processes.

HOME = The environment variable that stores the absolute path to the current user's home directory.

PATH = The environment variable containing an ordered list of directories where the shell searches for executable commands.

which = A command that searches through $PATH to locate and output the exact file path of an executable program.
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

> When we type a command, the shell parses our text and searches through the directories listed in our $PATH variable to locate the matching executable file. Once found, the operating system launches that file into memory as an active process, which executes its instructions and prints the final result back to our terminal screen.
