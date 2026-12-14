# 03: Staging, Committing & Viewing History

## What it is
The course compares saving work to shopping:

| Shopping | Git | Command |
|----------|-----|---------|
| Items on the shelf | Changed files (working folder) | (just edit files) |
| Put in cart | **Stage** | `git add` |
| Check out | **Commit**: a saved snapshot | `git commit` |
| Receipt history | **Log** | `git log` |
| Return an item | Unstage / go back | `git reset` / `git checkout` |

## Do it yourself

### 1. Create a file (`index.html`)
```html
<html>
  <head>
    <title>My Project</title>
  </head>
  <body>
    <h1>Hello, world!</h1>
  </body>
</html>
```

### 2. Stage it
```
git status                 # shows index.html as "Untracked" (red)
git add index.html         # stage one file
git status                 # now "Changes to be committed" (green)
```
To stage *everything* that changed: `git add .`

### 3. Commit it
```
git commit -m "Added basic structure to index.html"
```
Write messages that say **what changed**, e.g. "Add navigation bar", not "stuff".

### 4. See the history
```
git log                    # full details (press q to quit)
git log --oneline          # one line per commit, much easier to read
```
Each commit has a **hash** (a unique ID like `3d4653f`), an author, a date and a message.

### 5. Undo things
```
git reset index.html       # UN-stage (takes it out of the cart; your edits stay)
git checkout <commit-hash> # look at an old version of the project
git checkout main          # come back to the present
```

## Check yourself
- After committing, `git status` says "nothing to commit, working tree clean".
- `git log --oneline` shows your message.

## Gotchas
- `git checkout <hash>` puts you in **"detached HEAD"**, meaning you're only *visiting* the past.
  Always `git checkout main` to return before making new commits.
- Uncommitted changes can be lost when switching versions. Commit first.
- `git add` takes a snapshot of the file *as it is right now*. If you edit again later, `git add` again.
