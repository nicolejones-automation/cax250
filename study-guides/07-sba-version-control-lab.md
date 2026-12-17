# 07: SBA Version Control Lab (graded assessment)

Repo: `version-control-simulation-nicolejones` (cloned to `C:\Users\nikth\version-control-simulation-nicolejones`)

## What it is
The module's final assessment. It combines everything from guides 02–06: create a repo, clone it,
use branches, cause and resolve a merge conflict, push, open a pull request, and review a peer's PR.
**Deliverables:** repo link, a ~300-word reflection, and evidence of a peer review.

## `git init` vs `git clone`
| | `git init` | `git clone <url>` |
|---|---|---|
| Starts from | an empty folder on my computer | a repo that already exists on GitHub |
| Makes the folder? | no, `mkdir` it first | yes, named after the repo |
| Remote (`origin`) set up? | no, I `git remote add origin ...` | yes, automatically |
| Used in | Lab 1 (guide 06) | this lab |

## Part 1: Set up the repository (done ✅)

### 1. Create the repo on github.com
**New** repository named `version-control-simulation-<yourname>`. **Don't** add a README, .gitignore or license.
Copy the URL from the green **Code** button.

### 2. Clone it, from the terminal (PowerShell or VS Code's terminal)
```
cd C:\Users\nikth                 # home folder, NOT inside another repo
git clone https://github.com/<username>/version-control-simulation-<yourname>.git
cd version-control-simulation-<yourname>
git status                        # "On branch main", "No commits yet"
code .                            # open it in VS Code
```
"You appear to have cloned an empty repository" is a normal warning.

### 3. Give `main` a first commit (the lab skips this!)
An empty repo's `main` doesn't really exist until it has a commit, so the lab's later
`git checkout main` would fail. Fix:
```
git commit --allow-empty -m "Initial commit"   # a commit with no files
git push -u origin main
```

## Check yourself
- `git remote -v` shows the GitHub URL twice (fetch and push).
- `git status -sb` shows `## main...origin/main` (linked and in sync).
- GitHub shows 1 commit on `main`.

## Gotchas
- **Never clone inside another repo** (repo-inside-a-repo, see guide 02).
- **Don't create the folder first.** `git clone` makes it. Cloning into a folder you made gives you a folder inside a folder.
- The lab's Part 4 PR direction ("from main to review/main") is unusual. Normally a PR goes **from a feature branch into main**.
  `review/main` must exist on GitHub before the PR can target it.

## Parts 2–3: Branches and a merge conflict (done ✅)

### The plan
```
                ┌─ feature/header: add header+footer ── change footer text ─┐
main (Initial) ─┤                                                           ├─ merge = CONFLICT
                └─ feature/footer: add footer ──── (merged first) ──────────┘
```

### Commands, in order
```
git checkout main
git checkout -b feature/header
# create index.html with <header> AND <footer>; Ctrl+S!
git add index.html
git commit -m "Added header section to index.html"

git checkout feature/footer            # (or: git checkout main; git checkout -b feature/footer)
# index.html disappears here (this branch never had it). Create it with just a <footer>.
git add index.html
git commit -m "Added footer section to index.html"

git checkout feature/header            # back to header; its index.html reappears
# change ONLY the footer line
git diff                               # one red -, one green +
git commit -am "Updated footer text with contact info"

git checkout main
git merge feature/footer               # Fast-forward
git merge feature/header               # CONFLICT (add/add): both added index.html
# fix the file, then:
git add index.html                     # marks the conflict as resolved
git status                             # "All conflicts fixed but you are still merging"
git commit -m "Resolved merge conflict: kept header and combined both footer versions"
```

### What the conflict was and how I resolved it
- Git reported **"both added: index.html"**, because each branch *created* the file separately with different contents.
- The two versions differed in the footer: "Nicole Jones. All rights reserved." vs "My Website | Contact: info@mywebsite.com".
- **Resolution:** keep the `<header>` from `feature/header` and **one** footer that combines both texts,
  so neither teammate's change was lost.

### Problems I hit (useful for the reflection)
1. **"index.html already exists"**: VS Code had a *different* project folder open. Fix: **File → Open Folder**, then pick the lab folder
   (or `cd` into it, then run `code .`). Check the folder name at the top of the Explorer.
2. **Committed an empty file**: the HTML wasn't saved before `git add`. A white dot on the VS Code tab means unsaved.
   Fixed with a new commit ("Add header and footer content to index.html").
3. **Half-deleted conflict markers**: pieces like `<HEAD` and `feature/header` were left behind, plus two footers.
   Rule: delete each *whole* marker line (`<<<<<<< HEAD`, `=======`, `>>>>>>> feature/header`).
4. **Missing closing tags** (`</head>`, `</header>`) after editing. Check that every `<tag>` has a `</tag>` before `git add`.
5. **Searching for markers:** use `Select-String -Path index.html -CaseSensitive -Pattern '^(<<<<<<<|=======|>>>>>>>)'`.
   Without `-CaseSensitive` and `^`, it wrongly matches `<head>` and `<header>`.
6. **`git commit` with no `-m`** opens a text editor. Add `-m "message"` to skip it.

*(Part 4 and the deliverables are added as I complete them.)*
