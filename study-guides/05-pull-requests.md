# 05: Pull Requests, Code Review & Merge Conflicts

## What it is
- A **pull request (PR)** is a request on GitHub that says *"please review my branch and merge it into `main`."*
  It's the team's quality check: nothing reaches `main` until someone has looked at it.
- **Code review** means a teammate reads the **diff** (the changed lines), leaves comments,
  and then **Approves** or **Requests changes**.
- A **merge conflict** happens when two branches change the *same lines*. Git can't guess
  which to keep, so a person has to decide.

```
feature/navigation-bar ──push──▶ PR ──review──▶ approve ──merge──▶ main
feature/footer ─────────push──▶ PR ──(conflict!)──resolve──merge──▶ main
```

## Do it yourself

### 1. Make a feature branch and push it
```
git checkout main
git pull
git checkout -b feature/navigation-bar
# edit index.html: add a <nav> under the <h1>
git add index.html
git commit -m "Add navigation bar to homepage"
git push -u origin feature/navigation-bar
```

### 2. Open the pull request (on github.com)
1. Open your repo. A yellow banner says **"feature/navigation-bar had recent pushes"**. Click **Compare & pull request**.
   (No banner? Go to the **Pull requests** tab, then **New pull request**.)
2. Check the arrows: **base: `main`** ← **compare: `feature/navigation-bar`**.
3. **Title:** what it does, e.g. "Add navigation bar to homepage".
4. **Description:** *what* changed, *why*, and *how to check it*.
5. Click **Create pull request**.

### 3. Review a pull request
1. **Pull requests** tab, then open the PR.
2. Click **Files changed** to see the diff (green = added, red = removed).
3. Hover over a line and click the blue **+** to leave a comment on that line.
4. Click **Review changes**, choose **Comment**, **Approve** or **Request changes**, then **Submit review**.

Good feedback is **specific and kind**: say what to change and why.
"Can we add an `aria-label` to the nav for screen readers?" is better than "fix accessibility".
(GitHub doesn't let you approve your *own* PR, so you need a classmate for this part.)

### 4. Merge
On the PR's **Conversation** tab, click **Merge pull request**, then **Confirm merge**.
Then **Delete branch** (optional, keeps things tidy). Update your computer:
```
git checkout main
git pull
```

### 5. Resolve a merge conflict on GitHub
If GitHub says **"This branch has conflicts that must be resolved"**:
1. Click **Resolve conflicts**. You'll see:
   ```
   <<<<<<< feature/footer
       <footer> ... </footer>
   =======
       <nav> ... </nav>
   >>>>>>> main
   ```
   The top part is one branch's version, the bottom part is the other's.
2. Edit it to keep what you want (here: **both**, nav first, then footer) and
   **delete the three marker lines** (`<<<<<<<`, `=======`, `>>>>>>>`).
3. Click **Mark as resolved**, then **Commit merge**.
4. Back on the PR, click **Merge pull request**.

### Same thing on your computer (alternative)
```
git checkout feature/footer
git pull
git merge main            # CONFLICT shows up here
# open index.html, fix it, delete the markers
git add index.html
git commit                # finishes the merge
git push
```

## What I actually did (my Lesson 5 walkthrough)
This is how my two PRs went, start to finish.

**1. Two branches changed the same spot.** Both `feature/navigation-bar` and `feature/footer`
started from the same `main` and added new lines right under `<h1>Hello, world!</h1>`.
That guaranteed a conflict. I previewed it before merging with:
```
git merge-tree --write-tree feature/navigation-bar feature/footer
```

**2. Opened PR #1 and PR #2 on GitHub** and gave each a clear title, a description, and line comments
(line 7: suggest an `aria-label`; line 11: the `#` links are placeholders).
I mixed up the descriptions at first (nav text on the footer PR and vice versa).
**Lesson: the description should match the title.**

**3. Merged PR #1.** No conflict, because `main` hadn't changed those lines yet.
```
git checkout main
git merge --no-ff feature/navigation-bar   # --no-ff keeps a "merge commit", like GitHub's button
git push
```
GitHub saw PR #1's commits arrive on `main` and marked it **Merged** automatically.

**4. PR #2 now conflicted.** `main` had the nav and the footer branch didn't know about it. To fix it,
I brought `main` *into* the footer branch (this is what GitHub's **Resolve conflicts** button does):
```
git checkout feature/footer
git merge main                 # CONFLICT (content): Merge conflict in index.html
```
The file looked like this:
```
<<<<<<< HEAD            ← the footer branch's version (where I am)
    <footer>...</footer>
=======
    <nav>...</nav>
>>>>>>> main            ← the incoming version
```
I kept **both** (nav, then footer), deleted the three marker lines, checked none were left, then:
```
git add index.html
git commit -m "Merge main into feature/footer; resolve conflict by keeping nav and footer"
git push
```

**5. Merged PR #2.** Clean this time, because the conflict was already settled on the branch.
```
git checkout main
git merge --no-ff feature/footer
git push
```

**6. Fixed the swapped descriptions** on GitHub (**…**, then **Edit**, then **Update comment**). Descriptions can be edited even after merging.

**Result:** both PRs **Merged**, and `main` has the heading, nav and footer. See it as a picture with:
```
git log --oneline --graph -8
```

### Two ways to do the same thing
| On github.com | On my computer |
|---------------|----------------|
| **Merge pull request** button | `git checkout main` then `git merge --no-ff <branch>` then `git push` |
| **Resolve conflicts** button | `git checkout <branch>` then `git merge main`, fix the file, `git add`, `git commit`, `git push` |
| PR shows "Merged" | Happens automatically once the branch's commits are on `main` |

## Check yourself
- The **Pull requests** tab shows the PR as **Merged** (purple).
- `main` on GitHub has both the nav and the footer.
- `index.html` has **no** leftover `<<<<<<<` / `=======` / `>>>>>>>` lines.

## Gotchas
- **Always branch from an up-to-date `main`** (`git checkout main` then `git pull`, *then* `git checkout -b ...`). This avoids many conflicts.
- **Keep PRs small**, one feature per PR. Small PRs are easier to review and conflict less.
- **Forgetting to delete conflict markers** breaks the page. Search the file for `<<<<<<<` before committing.
- **PowerShell `Set-Content -Encoding utf8` adds a hidden byte-order mark** to the top of the file,
  so the diff shows line 1 as changed even though it looks identical. Edit files in VS Code instead
  (it saves without one by default).
- After merging on GitHub, your computer doesn't know yet. Run `git pull` on `main`.
- **Description vs. comment:** the description is the *first* box under the PR title. The box at the
  bottom of the page adds a new *comment*. Edit the description with **…**, then **Edit**.
- **The blue + for line comments** appears only when you hover over a *line of code* inside the
  **Files changed** tab, not over the tab itself. You can also click the line number.
- **You can't approve your own PR.** "Approve" is grayed out on your own work, so you need a teammate.
