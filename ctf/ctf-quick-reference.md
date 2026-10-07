This Quick Reference is based on CyLab Security Academy easy to medium challenges.
Refer to [CTF-Resources](ctf-resources) for online tools.

**Navigation**
CTF challenges hide flags in nested, hidden, or oddly named directories. Know where you are and move fast with these commands.

| Command | Does | Example |
|---|---|---|
| `ls` / `ls -la` | List files; `-la` shows hidden files and permissions | `ls -la ~/challenge` |
| `cd` | Enter dir, go up (`..`), root (`/`), home (`~`) | `cd /home/kali/Documents` |
| `pwd` | Show current location | `pwd` → `/home/kali/Downloads` |
| **Tab** | Autocomplete; press twice to list options | `cd Add` + Tab → `cd Addadshashanammu/` |
| **↑ / ↓** | Scroll through previous commands to rerun or edit | ↑ → recalls `nc jupiter.challenges.picoctf.org 14291` |

**Files**
Challenge files rarely are what they claim: extensions lie, archives nest, scripts need fixing. Download, verify the real type, then open, extract, or edit.

| Command | Does | Example |
|---|---|---|
| `wget` | Download a file from a URL | `wget https://example.com/flag` |
| `cat` | Print a file in Terminal | `cat flag.txt` |
| `file` | Identify a file's real type, regardless of extension | `file mystery.jpeg` → `mystery: ZIP archive data` |
| `unzip` | Extract an archive | `unzip vacation.zip` |
| `nano` | Edit text (Ctrl+O save, Ctrl+X exit) | `nano calc.py` |

**Running programs**
A **binary** is a compiled program stored as machine code, not readable text; `cat` shows nonsense-looking garbage, `strings` pulls out the readable parts. An **executable** is any file, binary or script, that Linux has permission to run: the execute (`x`) permission decides, not the file extension. Many challenges hand you a program that reveals the flag only when run correctly: grant permission, read the help, then run it with the right options.

| Command | Does | Example |
|---|---|---|
| `chmod +x` | Grant execute permission for a binary | `chmod +x myExecutable` |
| `./` | Run a program in the current folder | `./myExecutable` |
| `python3` | Run a Python script (with or without options) | `python3 ende.py` |
| `-h` | Show help/options | `./warm -h`, `./calc.py -vO` |

**Searching**
Flags hide in huge files, deep directory trees, and compiled binaries. Search instead of reading: filter thousands of lines down to the one that matters.

| Command | Does | Example |
|---|---|---|
| `grep` | Find specific text in a file | `grep "London" file` |
| `grep -r` | -r Recursive searches every file in every directory below current | `grep -r academy` |
| `find` | Locate files by name | `find . -name "*flag*"` |
| `strings` | Extract readable text from a binary | `strings program` |
| `\|` | Pipe takes the output of one command and plugs it into another command | `strings program \| grep academy` |

**Remote connections**
Many flags live on a remote server, not your machine. `nc` talks directly to a service on a port; `ssh` logs you into a user account in the remote machine's shell, where you navigate and search as you would locally.

| Command | Does | Example |
|---|---|---|
| `nc` | Connect to a remote service, such as a program | `nc jupiter.challenges.academy.org 14291` |
| `ssh` | Log into a remote shell through a specific port | `ssh -p 5218 ctf-player@venus.academy.net` |

**Options**
Options (flags) change a command's behavior. Run `-h` first on any unfamiliar command or program; the same letter can mean different things in different commands.

| Option | Does | Example |
|---|---|---|
| `-h` / `--help` | Show help and available options; start here | `./warm -h`, `unzip -h` |
| `-r` | Recursive: include every directory below current | `grep -r "picoCTF" .` |
| `-a` | All: include hidden files (names starting with `.`) | `ls -a` |
| `-p` | Port (in `ssh`) | `ssh ctf-player@venus.picoctf.net -p 52218` |

