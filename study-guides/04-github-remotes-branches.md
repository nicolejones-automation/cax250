# 04: GitHub, Push, Pull & Branches

## What it is
- A **remote** is a copy of your repository hosted elsewhere (GitHub). Its nickname is usually `origin`.
- **Push** uploads your commits to GitHub. **Pull** downloads others' commits to you.
- A **branch** is a parallel timeline. You build a feature on its own branch without touching `main`.

```
 your folder ──git add──▶ staging ──git commit──▶ local repo ──git push──▶ GitHub
      ▲                                                                 │
      └────────────────────────── git pull ◀────────────────────────────┘
```

## Do it yourself

### 1. Create the repo on GitHub
github.com, then **New**, then name it, then pick Public or Private.
**Do NOT** tick "Add a README" (your local project already has commits).

### 2. Link your local repo to it
```
git remote add origin https://github.com/<your-username>/<repo-name>.git
git remote -v              # verify: shows fetch and push URLs
```

### 3. Push your main branch
```
git push -u origin main
```
`-u` remembers the link. After this, plain `git push` and `git pull` work.

### 4. Pull updates
```
git pull origin main       # or just: git pull
```
If Git reports a **conflict**: open the file, keep the right lines, delete the
`<<<<<<<`, `=======` and `>>>>>>>` markers, then `git add <file>` and `git commit`.

### 5. Work on a branch
```
git checkout -b feature/new-feature     # create the branch AND switch to it
# ...edit files, git add, git commit...
git push -u origin feature/new-feature  # share the branch on GitHub
git checkout main                       # go back to main
```
See all branches: `git branch -a` (`*` marks the one you're on).

## Check yourself
- Refresh the repo page on GitHub. Your files and commit messages are there.
- The branch dropdown on GitHub shows both `main` and `feature/new-feature`.
- `git status` says "Your branch is up to date with 'origin/main'".

## Gotchas I actually hit
1. **"the receiving end does not support this repository's hash algorithm"**
   My local repo used SHA-1 IDs, but the GitHub repo was created with SHA-256.
   They can't talk to each other. **Fix:** delete the GitHub repo and recreate it with default settings.
   To diagnose, run `git rev-parse --show-object-format` (local). Running
   `$env:GIT_TRACE_PACKET=1; git ls-remote origin` shows what GitHub reports (`object-format=...`).
2. **"src refspec main does not match any"**: you have no branch called `main` (maybe it's `master`).
   Run `git branch` to see names, and `git branch -m master main` to rename.
3. **Nothing shows up on GitHub**: you committed but never pushed. `git status` will say "ahead of 'origin/main'".
4. **Untracked files aren't pushed.** Only *committed* work goes to GitHub.
5. **GitHub Desktop says "Can't find <repo>"**: the folder it remembered was moved or deleted.
   (Mine pointed at a stray `cax250/` copy *inside* my project.) **Fix:** click **Locate...** and
   pick the real project folder, the one that contains the `.git` folder (`C:\Users\nikth\git-repository`).
   Or click **Remove** (this deletes no files), then **File → Add local repository...**.
   **Don't** click *Clone Again* inside your project. That makes a repo inside a repo.

## GitHub Desktop (the point-and-click version)
GitHub Desktop runs the same Git commands for you:

| Button / menu | Same as |
|---------------|---------|
| Checking a file + **Commit to main** | `git add` + `git commit` |
| **Push origin** | `git push` |
| **Fetch / Pull origin** | `git fetch` / `git pull` |
| **Current branch → New branch** | `git checkout -b <name>` |
| **History** tab | `git log` |

Both work on the same repository, so you can mix them freely. Learn the commands first; the app is a shortcut.
