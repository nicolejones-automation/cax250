# 01: Command Line Basics

## What it is
The command line (CLI) lets you control the computer by typing commands instead of clicking.
On Windows you have three options:

| Tool | Open it with | Notes |
|------|--------------|-------|
| Command Prompt | Win + R, then `cmd` | Old, limited |
| PowerShell | Start menu, then "PowerShell" | Good; most basic commands work |
| Git Bash | Start menu, then "Git Bash" | Unix-style, same as Mac/Linux. Best for Git tutorials |

Every terminal has the same parts: **prompt**, then **the command you type**, then **the computer's response**, then a new prompt.

## The 5 core commands

| Command | Meaning | Example |
|---------|---------|---------|
| `pwd` | Print Working Directory: where am I? | `pwd` |
| `ls` | List what's in this folder | `ls` |
| `cd` | Change Directory: move into a folder | `cd git-repository` |
| `mkdir` | Make a new folder | `mkdir practice` |
| `rm` | Remove a file (no recycle bin!) | `rm old.txt` |

Handy extras:
- `cd ..` goes **up** one folder
- `cd ~` goes to your home folder (`C:\Users\nikth`)
- `ls -Force` (PowerShell) or `ls -a` (Git Bash) also shows **hidden** files such as `.git`
- Press **Tab** to auto-complete names. Press **↑** to repeat earlier commands.

## Do it yourself (5-minute drill)
```
cd ~
pwd
mkdir cli-practice
cd cli-practice
pwd
ni hello.txt          # PowerShell: make an empty file (Git Bash: touch hello.txt)
ls
rm hello.txt
cd ..
rm -r cli-practice    # remove the folder (and everything inside it)
```

## Check yourself
- Can you say which folder you're in without looking at File Explorer? (`pwd`)
- Can you get from your home folder to `git-repository` and back by typing?

## Gotchas
- `rm` is permanent: files skip the Recycle Bin. Run `ls` before you `rm`.
- Paths with spaces need quotes: `cd "My Folder"`.
- Practice game from the course: **Terminus** (Activity 1).
