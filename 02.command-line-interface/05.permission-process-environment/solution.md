# 📝 Solution: Permissions, Processes, and Developer Environment

**Student Name:** [Linn Thant Soe]
**Date:** [2026-08-23]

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
[-rw-r--r--    1 root     root            35 Aug 23 14:56 hello.sh]
```

### (a) `r`, `w`, and `x`

* `r` = [read]
* `w` = [write]
* `x` = [excute]

### (b) Does the File Have Execute Permission?

> [no that can't execute permission because that don't have any x .]

### (c) Permission Section

> [that can read and write ]

---

## 2. Add Execute Permission

### Before Adding Execute Permission

Command:

```bash
./hello.sh
```

Result:

```text
[-sh: ./hello.sh: Permission denied]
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
[-rwxr-xr-x    1 root     root            35 Aug 23 14:56 hello.sh]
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

> [that change we can excute that  file.]

### (b) Before vs After

> [before we don't  add chmod +x we can't excute and that is permission denied and after that we can excute ]

---

## 3. Understanding `sudo`

### (a) What Is `sudo` Used For?

> [Used to run commands as superuser.]

### (b) Why Should It Be Used Carefully?

> [As a superuser commmand overusing can risk for security.]

### (c) Should Every Permission Error Be Solved with `sudo`?

> [no , every permission error should not be solved with sudo]

---

## 4. Inspect Running Processes

Command:

```bash
ps
```

### Sample Output from My System

```text
[PID   USER     TIME  COMMAND
    1 root      0:00 {init(docker-des)} /init
    5 root      0:00 {init} plan9 --control-socket 6 --log-level 4 --server-fd 7 --pipe-fd 9 --log-truncate
    8 root      0:00 {SessionLeader} /init
    9 root      0:00 {Relay(10)} /init
   10 root      0:00 -sh
   20 root      0:00 ps]
```

### (a) What Is a Process?

> [ Process shows running programs.]

### (b) What Is a PID?

> [Process ID is unique id for each process.]

### (c) Why Does a Process Need a PID?

> []

---

## 5. Start and Stop a Process

Command:

```bash
ping 127.0.0.1
```

### What Happened?

> [64 bytes from 127.0.0.1: seq=0 ttl=64 time=0.543 ms
64 bytes from 127.0.0.1: seq=1 ttl=64 time=0.319 ms
64 bytes from 127.0.0.1: seq=2 ttl=64 time=0.101 ms
64 bytes from 127.0.0.1: seq=3 ttl=64 time=0.136 ms
64 bytes from 127.0.0.1: seq=4 ttl=64 time=0.112 ms
64 bytes from 127.0.0.1: seq=5 ttl=64 time=0.099 ms]

### Stop Command

```text
Ctrl+C
```

### After Pressing `Ctrl+C`

> [--- 127.0.0.1 ping statistics ---
6 packets transmitted, 6 packets received, 0% packet loss
round-trip min/avg/max = 0.099/0.218/0.543 ms]

### Why Is `Ctrl+C` Useful?

> [that is not only for copy but also in stopping programs]

---

## 6. Inspect a Running Process

### Command Started

```bash
ping 127.0.0.1
```

### Process Inspection Command

```bash
[PID   USER     TIME  COMMAND
    1 root      0:00 {init(docker-des)} /init
    5 root      0:00 {init} plan9 --control-socket 6 --log-level 4 --server-fd 7 --pipe-fd 9 --log-truncate
    8 root      0:00 {SessionLeader} /init
    9 root      0:00 {Relay(10)} /init
   10 root      0:00 -sh
   22 root      0:00 ping 127.0.0.1
   23 root      0:00 {SessionLeader} /init
   24 root      0:00 {Relay(25)} /init
   25 root      0:00 -sh
   26 root      0:00 ps]
```

### Process Found

**Process Name:** [ping 127.0.0.1]

**PID:** [22]

### Observation

> [Explain how you identified the process...]

---

## 7. Stop a Process with `kill`

### Process PID

```text
[PID]
```

### Command Used

```bash
kill [actual PID]
```

### Result

> [that process is stopped ]

### `Ctrl+C` vs `kill`

**Ctrl+C:**

> [that can only kill current running terminal process.]

**kill PID:**

> [that can kill wihout all processing with pid]

---

## 8. Environment Variables

### `$HOME`

Command:

```bash
echo $HOME
```

Output:

```text
[/root]
```

### `$USER`

Command:

```bash
echo $USER
```

Output:

```text
[root]
```

### (a) What Is an Environment Variable?

> [that is a pair of key and value of shell ]

### (b) What Does `$HOME` Represent?

> [that represent is home directory]

### (c) What Does `$USER` Represent?

> [that represent  username ]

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

> [the list of directories searches for commands..]

### (b) Why Does It Contain Multiple Directories?

> [to find difference system location ]

### (c) Directory Separator

> [the directory separator is : ]

---

## 10. How the Shell Finds Commands

### `ls`

Command:

```bash
which ls
```

Output:

```text
[/bin/ls]
```

### Developer Tool

Command:

```bash
[Write which java, which git, or another command]
```

Output:

```text
[Paste your output here]
```

### (a) What Does `which` Show?

> [which show that location of that file or d.]

### (b) Relationship Between `which` and `PATH`

> [Explain...]

### (c) Command Not Included in `PATH`

> [that won't found .]

---

## 11. Getting Help

### Help Method 1

Command:

```bash
[ls --help ]
```

Observation:

> [ist directory contents

        -1      One column output
        -a      Include names starting with .
        -A      Like -a, but exclude . and ..
        -x      List by lines
        -d      List directory names, not contents
        -L      Follow symlinks
        -H      Follow symlinks on command line
        -R      Recurse
        -p      Append / to directory names
        -F      Append indicator (one of */=@|) to names
        -l      Long format
        -i      List inode numbers
        -n      List numeric UIDs and GIDs instead of names
        -s      List allocated blocks
        -lc     List ctime
        -lu     List atime
        --full-time     List full date/time
        -h      Human readable sizes (1K 243M 2G)
        --group-directories-first
        -S      Sort by size
        -X      Sort by extension
        -v      Sort by version
        -t      Sort by mtime
        -tc     Sort by ctime
        -tu     Sort by atime
        -r      Reverse sort order
        -w N    Format N columns wide
        --color[={always,never,auto}]]

---

### Help Method 2

Command:

```bash
[man ls]
```

Observation:

> [Not available on my system.”]

---

### Command History

Command:

```bash
history
```

Observation:

> [128 ls -l
 129 ls -a
 130 pwd
 131 ls
 132 cd ~
 133 cd /mnt/host/d/cli-assigiment-04
 134 ls
 135 ls -l
 136 mkdir logs notes backup
 137 ls
 138 echo notes.txt
 139 ls
 140 cls
 141 clear
 142 touch notes.txt
 143 ls
 144 cp backup/notes.txt
 145 ls
 146 cd backup
 147 ls
 148 cd .
 149 cd ..
 150 ls
 151 cp notes.txt backup/notes.txt
 152 cp notes.txt temp-notes.txt
 153 mv temp-notes.txt notes/temp-notes.txt
 154 cd notes
 155 ls
 156 clear
 157 touch delete-me.txt
 158 rm delete-me.txt
 159 ls
 160 cd ..
 161 echo "Command Lines Notes" > notes.txt
 162 cat notes.txt
 163 cat logs/application.log
 164 echo "That is logs" >logs/appkication.log
 165 cat logs/application.log
 166 cat logs/appkication.log
 167 echo "That can make a error !" >>logs/application.log
 168 cd logs
 169 head -n 3 application.log
 170 cd ..
 171 head -n 3 logs/application.log
 172 pwd
 173 clear
 174 head -n 3 logs/application.log
 175 cat logs/application.log
 176 echo "WARN Disk space is low" >> logs/application.log
 177 echo "INFO Application stopped" >> logs/application.log
 178 cls
 179 cat logs/application.log
 180 head -n 3 logs/application.log
 181 echo "here is one " >> logs/application.log
 182 cat logs/application.log
 183 head -n 3 logs/application.log
 184 tail -n 3 logs/application.log
 185 less logs/application.log
 186 ls
 187 touch error.txt
 188 ls
 189 echo "this is error" >> error.txt
 190 cat error.txt
 191 grep "errpr" error.txt
 192 cat error
 193 cat error.txt
 194 grep "error" >>error.txt
 195 clear
 196 grep "error" >> error.txt
 197 ls
 198 cd logs
 199 ls
 200 cat application.log
 201 cd ..
 202 grep "error" >> logs/application.log
 203 grep "ERROR" logs/application.log
 204 grep "error" logs/application.log
 205 echo "Error are here !" >>logs/application.log
 206 grep "ERROR"
 207 echo "ERROR are here !" >>logs/application.log
 208 cat logs/application.log
 209 grep "ERROR" logs/appication.log
 210 grep "ERROR" logs/application.log
 211 ERROR are here !
 212 grep "WARN" logs/application.log
 213 grep -n"ERROR" logs/application.log
 214 grep -n "ERROR" logs/application.log
 215 clear
 216 grep -c "INFO" logs/application.log
 217 grep "INFO" logs/application.log
 218 grep "ERROR" logs/application.log > errors.txt
 219 cata errors.txt
 220 cat error.txt
 221 ls
 222 cd logs
 223 ls
 224 cd ..
 225 grep "ERROR" logs/application.log > test.txt
 226 ls
 227 cat test.txt
 228 grep "ERROR" logs/application.log > errors.txt
 229 cat errors.txt
 230 grep "WARN" logs/application.log >>errors.txt
 231 cat errors.txt
 232 ls -la | grep ".txt"
 233 cat logs/application.log | grep "ERROR"
 234 ls -la | grep ".txt"
 235 cat logs/application.log | grep "ERROR"
 236 mkdir cli-assignment-05
 237 cd cli-assignment-05
 238 touch hello.sh
 239 echo 'echo "Hello from the shell script"' > hello.sh
 240 ls -l hello.sh
 241 ls
 242 ls -l
 243 ./hello.sh
 244 chmod +x hello.sh
 245 ./hello.sh
 246 ls -l hello.sh
 247 ps
 248 ping 127.0.0.1
 249 ps
 250 kill 22
 251 ps
 252 kill 27
 253 ps
 254 echo $HOME
 255 cls
 256 clear
 257 echo $HOME
 258 ls help
 259 ls --help
 260 man ls
 261 man
 262 cls
 263 clear..]

### (a) Why Use Help Instead of Memorizing Everything?

> [because they provide accurate, up-to-date documentation directly from the system. when information is much we can't memorizing.]

### (b) Purpose of `man`

> [man (manual) displays the full manual  for a command]

### (c) Purpose of `history`

> [that shows all list of our command history]

---

## 12. Developer CLI Check

### Git

Command:

```bash
git --version
```

Output:

```text
[ "Not available on my system."]
```

---

### Java

Command:

```bash
java --version
```

Output:

```text
["Not available on my system]
```

---

### Java Compiler

Command:

```bash
javac --version
```

Output:

```text
["Not available on my system."]
```

---

### curl

Command:

```bash
curl --version
```

Output:

```text
[ "Not available on my system."]
```

---

### SSH

Command:

```bash
ssh -V
```

Output:

```text
[ "Not available on my system."]
```

---

### Why Do Developer Tools Provide CLI Interfaces?

> [devloper tools provide cli interfaces because they are lightweightedand scriptable.]

---

## 13. Final Challenge

Write the commands in the exact order you used them.

```bash
[cd ~]

[cd cli-assignment-05]

[pwd]

[ls -l hello.sh ]

[chmod +x hello.sh]

[./hello.sh]

[echo $HOME]

[echo $PATH]

[which java]

[git - version]

[history]
```

---

## Final Reflection

### 1. Permissions

Explain the following permission symbols in your own words:

```text
r = [read]
w = [write]
x = [excute]
```

---

### 2. Processes

Complete the mental model:

```text
Process = [show running the program  ]

PID = [unique process id]

Ctrl+C = [exit or quit]

kill = [exit or stop]
```

---

### 3. Developer Environment

Complete the mental model:

```text
Environment Variable = [key value of shell environment]

HOME = [home directory]

PATH = [list of directory location]

which = [the location searcher in path]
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

> [Processing  or Execution ]
