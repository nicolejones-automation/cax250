# 02: Git Setup & Your First Repository

## What it is
- **Version control** is a time machine for your project. It records every saved version
  (a *commit*), so you can go back, see who changed what, and work in parallel *branches*.
- **Git** is the version control tool on your computer.
- **GitHub** is a website that stores copies of Git projects online (like Google Drive for code).

## Do it yourself

### 1. Check that Git is installed
```
git --version
```
If you get an error, install it from git-scm.com.

### 2. Tell Git who you are (one time per computer)
```
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```
Use the same email as your GitHub account. Check it with:
```
git config --global user.name
git config --global user.email
```

### 3. Turn a folder into a Git repository
```
mkdir my-project
cd my-project
git init
git status
```
`git init` creates a hidden `.git` folder. **That folder is the repository.** Delete it and the history is gone.

## Check yourself
- `ls -Force` shows a `.git` folder.
- `git status` says `On branch ...` and doesn't say "not a git repository".

## Gotchas
- **Run `git init` once, in the project's top folder.** Never run `git init` or `git clone`
  *inside* a folder that is already a repo. You get a "repo inside a repo" (this happened
  with the `cax250/` folder). If `git status` lists a folder you didn't create, check for a stray `.git` inside it.
- Modern default branch name is `main`. Older Git may create `master`. Rename it with:
  ```
  git branch -m master main
  ```
  Or set the default for all future repos:
  ```
  git config --global init.defaultBranch main
  ```
