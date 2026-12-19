# Git & GitHub Workshop Notes (GDSC)
 
Notes from the hands-on session, written up from my terminal history (Git Bash on Windows).
 
---
 
## 1. One-time setup
 
Tell Git who you are and set the default branch name. These are global, so you only do them once per machine.
 
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
 
# Check everything was saved (and which file it came from)
git config --global --list --show-origin
```
 
Settings are stored in `~/.gitconfig`.
 
---
 
## 2. Cloning an existing repo
 
```bash
git clone https://github.com/azhar-jalil/study-planner.git student-copy
cd student-copy
```
 
- `git clone <url> <folder>` downloads the full repo and its history into a new folder.
- The last argument (`student-copy`) is just the folder name.
 
Inspecting history:
 
```bash
git log -2           # last 2 commits (full detail)
git log --oneline    # compact: short hash + message
```
 
Reading the output:
 
```
bb52c60 (HEAD -> main, origin/main, origin/HEAD) Add done command to mark tasks as finished
```
 
| Label | Meaning |
|---|---|
| `HEAD -> main` | The commit I'm currently on, on branch `main` |
| `origin/main` | Where `main` is on the remote (GitHub) |
| `bb52c60` | Short commit hash |
 
---
 
## 3. Creating a new repo from scratch
 
```bash
mkdir demo
cd demo
git init          # creates the hidden .git folder
ls -a             # shows .git/
git status        # "No commits yet"
```
 
---
 
## 4. The basic workflow: edit, stage, commit
 
Git has three areas:
 
```
Working directory  --git add-->  Staging area  --git commit-->  Repository
```
 
### First commit
 
```bash
echo "# Demo Project" > README.md   # > creates/overwrites the file
git status                          # README.md is "untracked"
git add .                           # stage everything
git commit -m "Add README"
```
 
### Second commit (modify a tracked file)
 
```bash
echo "A practice repo for the workshop." >> README.md   # >> appends
git status        # "modified", not staged
git diff          # shows unstaged changes
git add .
git diff          # now empty, since the changes are staged
git diff --staged # shows what will go into the next commit
git commit -m "Describe Project"
git log --oneline
```
 
### `git diff` cheat sheet
 
| Command | Compares |
|---|---|
| `git diff` | Working directory vs staging area (unstaged changes) |
| `git diff --staged` | Staging area vs last commit (what you're about to commit) |
 
---
 
## 5. `.gitignore`
 
For files that should never be tracked (logs, secrets, build output).
 
```bash
echo "temporary note and important data" > debug.log
git status                 # debug.log shows as untracked
 
echo "*.log" > .gitignore  # ignore every .log file
git status                 # debug.log is gone from the list, .gitignore appears
```
 
Gotcha: creating `.gitignore` does not commit it. It is itself a new untracked file.
 
My first attempt:
 
```bash
git commit -m "Ignore log files"
# "nothing added to commit but untracked files present"
```
 
I forgot to stage it. The fix:
 
```bash
git add .
git commit -m "Ignore log files"
```
 
Note: `.gitignore` only affects untracked files. If a file was already committed, ignoring it later does nothing.
 
---
 
## 6. Undoing changes
 
### Unstage a file (keep the edit)
 
```bash
git add README.md
git status                       # "Changes to be committed"
git restore --staged README.md   # back to "Changes not staged"
```
 
### Discard changes in the working directory (destructive)
 
```bash
git restore README.md
cat README.md                    # the extra "aaaa..." line is gone
```
 
> Warning: `git restore <file>` throws away uncommitted edits permanently. There is no undo.
 
| Goal | Command |
|---|---|
| Unstage, keep my edits | `git restore --staged <file>` |
| Discard my edits | `git restore <file>` |
 
---
 
## 7. Connecting to GitHub and pushing
 
1. Create an empty repo on GitHub first (here: `GitHub_WorkshopGDSC`).
2. Link it locally:
 
```bash
git remote add origin https://github.com/HaziqMikail/GitHub_WorkshopGDSC.git
git remote -v            # verify fetch/push URLs
git branch -M main       # rename current branch to main (safe if already main)
git push -u origin main  # first push
```
 
- `origin` is the conventional name for the main remote.
- `-u` sets the upstream, so later you can just type `git push` or `git pull`.
 
### Later pushes
 
```bash
echo "Extra line here" >> README.md
git add .
git commit -m "add line"
git push                 # no extra arguments needed thanks to -u
```
 
Output shows `0236707..89a065a  main -> main`, meaning the remote moved from the old commit to the new one.

### Checking for remote updates (`git fetch`)

```bash
git fetch                # download remote changes without modifying local files
git status               # check if local branch is behind/ahead of origin/main
```

- When `origin/main` has new commits, `git status` reports:
  `Your branch is behind 'origin/main' by 1 commit, and can be fast-forwarded.`
- `git fetch` only updates your view of `origin/main`; it does not merge into your local `main` yet (use `git pull` to fetch and merge/fast-forward).
- `git log --oneline` shows your local commits (e.g., `0c1d786 (HEAD -> main) docs: add note`).

---
 
## 8. Branching, merging, and pushing branches

Branches let you work on features in isolation without affecting `main`.

### Creating and switching branches

```bash
git branch newfeature_1        # create a new branch from current commit
git checkout newfeature_1      # switch to it
git add .
git commit -m "file1 doc in newfeature_1 branch"
```

### Viewing branch history (`--graph`)

```bash
git log --all --graph --oneline --decorate
```

- `--all` shows commits across all branches, `--graph` draws the branch/merge lines, and `--decorate` shows branch labels (`HEAD -> ...`, `origin/main`).
- If `git log --all --graph` opens a pager showing `(END)`, press `q` to exit (or pipe with `| cat`).

### Merging a branch into `main`

Switch back to `main`, then merge the feature branch:

```bash
git checkout main
git merge newfeature_2
```

When `main` has not moved ahead since you branched off, Git performs a **fast-forward** merge:

```
Updating 7425066..2591fc1
Fast-forward (no commit created; -m option ignored)
```

Git simply moves the `main` pointer forward to `newfeature_2`'s commit instead of creating a separate merge commit (so any `-m` flag is ignored).

### Squash merging (`git merge --squash`)

```bash
git checkout main
git merge --squash newfeature_3   # stages all changes from newfeature_3 without committing
git commit -m "squash merge"      # creates one clean commit on main
```

- `Squash commit -- not updating HEAD` means Git staged the branch's changes on `main`, but waited for you to run `git commit`.
- Useful when a feature branch has messy/multiple commits and you want a single commit on `main`.

### Merge conflicts

When two branches edit the same lines in the same file, Git pauses the merge and adds conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) to the file:

1. Open the conflicted file and choose which version to keep (current, incoming, or both), removing the marker lines.
2. Stage the resolved file: `git add <file>`
3. Complete the merge: `git commit -m "..."` (or run `git merge --abort` to cancel).

### Pushing a feature branch to GitHub

```bash
git checkout newfeature_1
git push origin newfeature_1
```

- Pushes `newfeature_1` to the remote (`* [new branch] newfeature_1 -> newfeature_1`).
- GitHub prints a direct URL to open a Pull Request for that branch.

---
 
## 9. Mistakes and warnings I hit
 
| What happened | Explanation |
|---|---|
| `warning: LF will be replaced by CRLF` | Windows line-ending conversion (`core.autocrlf`). Harmless here. |
| Typed a stray `"` and got a `>` prompt | Bash was waiting for a closing quote. Press `Ctrl+C` to cancel. |
| `nothing added to commit` | Committed without `git add` first. |
| `error: pathspec 'master' did not match` / `src refspec master does not match any` | Tried to checkout/push `master`, but this repo's default branch is `main`. |
| `git log --all --graph` stuck on `(END)` | Output opened in a pager. Press `q` to quit, or use `--oneline --decorate \| cat`. |
 
---
 
## 10. Command quick reference
 
| Command | Purpose |
|---|---|
| `git config --global ...` | Set user/name/defaults |
| `git clone <url>` | Copy a remote repo locally |
| `git init` | Start a new repo |
| `git status` | See what's changed/staged |
| `git add <file>` / `git add .` | Stage changes |
| `git commit -m "msg"` | Save a snapshot |
| `git diff` / `git diff --staged` | View changes |
| `git log --oneline` | Compact history |
| `git log --all --graph --oneline --decorate` | Visual branch history |
| `git branch <name>` | Create a new branch |
| `git checkout <name>` | Switch to a branch |
| `git merge <branch>` | Merge a branch into current branch |
| `git merge --squash <branch>` | Stage all changes from `<branch>` as a single pending commit |
| `git merge --abort` | Cancel an in-progress conflicted merge |
| `git restore [--staged] <file>` | Undo changes |
| `git remote add origin <url>` | Link to GitHub |
| `git push -u origin main` | First push, set upstream |
| `git push` | Later pushes |
| `git push origin <branch>` | Push a specific branch to GitHub |
| `git fetch` | Download remote updates without merging |
| `git pull` | Fetch and merge remote updates |
 
## Typical loop
 
```
edit files -> git status -> git add . -> git commit -m "..." -> git push
```