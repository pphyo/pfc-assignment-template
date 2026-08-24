# 📝 Solution: Permissions, Processes, and Developer Environment

**Student Name:** [KYAW ZAW LIN]
**Date:** [2026/08/23]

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
[-rw-r--r-- 1 kyawg kyawg 36 Aug 23 16:39 hello.sh]
```

### (a) `r`, `w`, and `x`

* `r` = [read]
* `w` = [write]
* `x` = [execute]

### (b) Does the File Have Execute Permission?

> [No]

### (c) Permission Section

> [-rw-r--r--]

---

## 2. Add Execute Permission

### Before Adding Execute Permission

Command:

```bash
./hello.sh
```

Result:

```text
[-bash: ./hello.sh: Permission denied]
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
[-rwxr-xr-x 1 kyawg kyawg 36 Aug 23 16:39 hello.sh]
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

> [execute permission]

### (b) Before vs After

> [befor -rw-r--r-- and after -rwxr-xr-x ]

---

## 3. Understanding `sudo`

### (a) What Is `sudo` Used For?

> [run a command with administrator]

### (b) Why Should It Be Used Carefully?

> [careless command run with sudo can break the system]

### (c) Should Every Permission Error Be Solved with `sudo`?

> [No]

---

## 4. Inspect Running Processes

Command:

```bash
ps
```

### Sample Output from My System

```text
[   PID TTY          TIME CMD
    323 pts/0    00:00:00 bash
   4586 pts/0    00:00:00 ps
k]
```

### (a) What Is a Process?

> [Running instance of a program]

### (b) What Is a PID?

> [ProcessID]

### (c) Why Does a Process Need a PID?

> [uniquely identify and manage each process]

---

## 5. Start and Stop a Process

Command:

```bash
ping 127.0.0.1
```

### What Happened?

> [continuously and it dosen't stop its own]

### Stop Command

```text
Ctrl+C
```

### After Pressing `Ctrl+C`

> [running process is stop]

### Why Is `Ctrl+C` Useful?

> [can stop process immediately]

---

## 6. Inspect a Running Process

### Command Started

```bash
ping 127.0.0.1
```

### Process Inspection Command

```bash
[ps]
```

### Process Found

**Process Name:** [ ping]

**PID:** [ 5174]

### Observation

> [Explain how you identified the process...]

---

## 7. Stop a Process with `kill`

### Process PID

```text
[5174]
```

### Command Used

```bash
kill [actual 5174]
```

### Result

> [stopped ping process]

### `Ctrl+C` vs `kill`

**Ctrl+C:**

> [stop immediately]

**kill PID:**

> [force kill]

---

## 8. Environment Variables

### `$HOME`

Command:

```bash
echo $HOME
```

Output:

```text
[/home/kyawg]
```

### `$USER`

Command:

```bash
echo $USER
```

Output:

```text
[kyawg]
```

### (a) What Is an Environment Variable?

> [a named value stored by the operating system]

### (b) What Does `$HOME` Represent?

> [path of current user's home directory]

### (c) What Does `$USER` Represent?

> [username of currently logged in user]

---

## 9. Inspect `PATH`

Command:

```bash
echo $PATH
```

Output:

```text
[/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/usr/lib/wsl/lib:/mnt/c/Program Files/WindowsApps/MicrosoftCorporationII.WindowsSubsystemForLinux_2.6.1.0_x64__8wekyb3d8bbwe:/mnt/c/Program Files/Eclipse Adoptium/jdk-25.0.3.9-hotspot/bin:/mnt/c/Windows/system32:/mnt/c/Windows:/mnt/c/Windows/System32/Wbem:/mnt/c/Windows/System32/WindowsPowerShell/v1.0/:/mnt/c/Windows/System32/OpenSSH/:/mnt/c/Program Files/Git/cmd:/mnt/c/Program Files/dotnet/:/mnt/c/Program Files/nodejs/:/mnt/c/ProgramData/chocolatey/bin:/mnt/c/Users/kyawg/AppData/Local/Microsoft/WindowsApps:/mnt/c/Users/kyawg/AppData/Local/Programs/Microsoft VS Code/bin:/mnt/c/Users/kyawg/AppData/Roaming/npm:/mnt/c/Users/kyawg/.lmstudio/bin:/snap/bin
kyawg@KYAW]
```

### (a) What Is `PATH`?

> [is a list of directories]

### (b) Why Does It Contain Multiple Directories?

> [different programs are installed in different locations]

### (c) Directory Separator

> [:]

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
[Write which java, which git, or another command]
```

Output:

```text
[/usr/bin/java]
```

### (a) What Does `which` Show?

> [full file path of the executable program]

### (b) Relationship Between `which` and `PATH`

> [Explain...]

### (c) Command Not Included in `PATH`

> [Explain what may happen...]

---

## 11. Getting Help

### Help Method 1

Command:

```bash
[ls --help]
```

Observation:

> [quick reference]

---

### Help Method 2

Command:

```bash
[man ls]
```

Observation:

> [full manual page]

---

### Command History

Command:

```bash
history
```

Observation:

> [show previously typed commands]

### (a) Why Use Help Instead of Memorizing Everything?

> [Write your answer here...]

### (b) Purpose of `man`

> [full detailed]

### (c) Purpose of `history`

> [previously executed commands]

---

## 12. Developer CLI Check

### Git

Command:

```bash
git --version
```

Output:

```text
[git version 2.53.0]
```

---

### Java

Command:

```bash
java --version
```

Output:

```text
[openjdk 25.0.3 2026-04-21
OpenJDK Runtime Environment (build 25.0.3+9-2-26.04.2-Ubuntu)
OpenJDK 64-Bit Server VM (build 25.0.3+9-2-26.04.2-Ubuntu, mixed mode, sharing)]
```

---

### Java Compiler

Command:

```bash
javac --version
```

Output:

```text
[javac 25.0.3]
```

---

### curl

Command:

```bash
curl --version
```

Output:

```text
[curl 8.18.0 (x86_64-pc-linux-gnu) libcurl/8.18.0 OpenSSL/3.5.5 zlib/1.3.1 brotli/1.2.0 zstd/1.5.7 libidn2/2.3.8 libpsl/0.21.2 libssh2/1.11.1 nghttp2/1.68.0 librtmp/2.3 mit-krb5/1.22.1 OpenLDAP/2.6.10
Release-Date: 2026-01-07, security patched: 8.18.0-1ubuntu2.4
Protocols: dict file ftp ftps gopher gophers http https imap imaps ipfs ipns ldap ldaps mqtt pop3 pop3s rtmp rtsp scp sftp smb smbs smtp smtps telnet tftp ws wss
Features: alt-svc AsynchDNS brotli GSS-API HSTS HTTP2 HTTPS-proxy IDN IPv6 Kerberos Largefile libz NTLM PSL SPNEGO SSL threadsafe TLS-SRP UnixSockets zstd]
```

---

### SSH

Command:

```bash
ssh -V
```

Output:

```text
[OpenSSH_10.2p1 Ubuntu-2ubuntu3.5, OpenSSL 3.5.5 27 Jan 2026]
```

---

### Why Do Developer Tools Provide CLI Interfaces?

> [for speed and efficiency ...]

---

## 13. Final Challenge

Write the commands in the exact order you used them.

```bash
[cd ~]

[cd Documents/cli-assignment-05]

[pwd]

[ls -l hello.sh]

[chmod +x hello.sh]

[./hello.sh]

[echo $HOME]

[echo $PATH]

[which java]

[java --version]

[history]
```

---

## Final Reflection

### 1. Permissions

Explain the following permission symbols in your own words:

```text
r = [read]
w = [write]
x = [execute]
```

---

### 2. Processes

Complete the mental model:

```text
Process = []

PID = [process ID]

Ctrl+C = [immediately stop]

kill = [force stop]
```

---

### 3. Developer Environment

Complete the mental model:

```text
Environment Variable = [name value stored by operatory system]

HOME = [current user's directory]

PATH = [list of directores]

which = [show  full path of directory  ]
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

> [Write your explanation here...]
