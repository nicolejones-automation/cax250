# 06: Lab 1: Branching, Merging & Handling Conflicts (on my own computer)

## What it is
The same branch-then-merge idea as Lesson 5, but done entirely **on my computer** with Git commands
(no pull requests). Each feature gets its own branch, then the branches are merged into `main` one at a time.

```
            ┌── feature/navigation-bar ──┐
main ───────┤                            ├── merge ── merge (CONFLICT, resolve) ── main
            └── feature/footer ──────────┘
```

## Do it yourself

### Part 1: New repo (outside any other repo!)
```
cd C:\Users\nikth
mkdir website-project
cd website-project
git init -b main          # -b main so the branch is called main, not master
```
Create `index.html` **in VS Code** (not PowerShell, which can add a hidden byte-order mark):
```html
<html>
  <head>
    <title>Website</title>
  </head>
  <body>
    <h1>Welcome to Our Website</h1>
  </body>
</html>
```
```
git add index.html
git commit -m "Initial commit with basic HTML structure"
```

### Part 2: Feature branch 1
```
git checkout -b feature/navigation-bar
# add <nav>...</nav> on a NEW line under <h1>, above </body>
git add index.html
git commit -m "Added navigation bar"
git checkout main         # ← go back to main before starting the next feature!
```

### Part 3: Feature branch 2 (start from main)
```
git checkout -b feature/footer
# add <footer>...</footer> on a NEW line under <h1>, above </body>
git add index.html
git commit -m "Added footer section"
git checkout main
```

### Part 4: Merge both
```
git merge feature/navigation-bar      # clean, no conflict
git merge feature/footer              # CONFLICT in index.html
```
Fix the file (keep **both** nav and footer, delete only the marker lines), then:
```
git diff --staged                     # look before you commit!
git add index.html
git commit -m "Resolved merge conflict and combined navigation bar and footer"
```

## Check yourself
```
git log --oneline --graph --all
```
You should see two lines split off and **join back together** at your merge commit.
Open `index.html`: one `<h1>`, one `<nav>`, one `<footer>`, every tag closed, no `<<<<<<<`.

## Gotchas I actually hit
1. **Pasting over the closing tags.** My nav paste replaced `</body></html>`. Paste on a *new line*
   above `</body>`, and check the end of the file before committing.
2. **The resolved file lost both features.** While resolving, I deleted the code *between* the markers,
   not just the markers. **Rule:** the `<<<<<<<`, `=======`, `>>>>>>>` lines always go. The code
   between them is what you're choosing to keep. In VS Code, **Accept Both Changes** is usually right.
3. **The fix then lost the top of the file** (`<html><head><title>`). My paste replaced the whole file.
   Run `git diff --staged` before committing. Red `-` lines are things you're deleting.
4. **Mistakes after a commit get fixed with a new commit**, e.g. "Add missing closing body and html tags".
   That's normal and honest history.
5. **Extra spaces count as changes.** Re-indenting a line (like `<h1>`) makes Git treat it as edited,
   which drags it into conflicts. Change only what you mean to change.
6. **Mid-merge escape hatch:** `git merge --abort` cancels an unfinished merge and puts things back.
7. **Always branch from `main`.** If I'd created `feature/footer` while still on the nav branch, the footer
   branch would already contain the nav, and there'd be no conflict to practice on.
