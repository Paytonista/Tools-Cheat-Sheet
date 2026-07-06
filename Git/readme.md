# Git Commands Reference

## Setup

| Command | What it does |
|---------|-------------|
| `git init` | Initialize a new Git repository |
| `git clone <url>` | Clone an existing repo |
| `git remote add origin <url>` | Link your local repo to a remote |
| `git remote -v` | View linked remotes |

## Daily workflow

| Command | What it does |
|---------|-------------|
| `git status` | See what files are changed/untracked |
| `git add <file>` | Stage a specific file |
| `git add .` | Stage all changes |
| `git commit -m "message"` | Commit staged changes |
| `git push` | Push commits to remote |
| `git push -u origin <branch>` | Push and set upstream (first time) |
| `git pull` | Pull latest from remote |
| `git pull --rebase` | Pull and rebase (cleaner history) |

## Branches

| Command | What it does |
|---------|-------------|
| `git branch` | List local branches |
| `git branch -a` | List all branches (local + remote) |
| `git branch -m <old> <new>` | Rename a branch |
| `git branch -m <new>` | Rename current branch |
| `git checkout -b <name>` | Create and switch to a new branch |
| `git checkout <name>` | Switch to an existing branch |
| `git merge <branch>` | Merge a branch into the current one |
| `git branch -d <name>` | Delete a local branch |

## Undo / Fix

| Command | What it does |
|---------|-------------|
| `git restore <file>` | Discard unstaged changes in a file |
| `git restore --staged <file>` | Unstage a file (keep changes) |
| `git reset --soft HEAD~1` | Undo last commit, keep changes staged |
| `git reset --hard HEAD~1` | Undo last commit, discard changes |
| `git commit --amend -m "new message"` | Change last commit message |
| `git stash` | Save uncommitted changes temporarily |
| `git stash pop` | Restore stashed changes |

## Log & diff

| Command | What it does |
|---------|-------------|
| `git log --oneline -10` | Show last 10 commits (compact) |
| `git log --oneline --graph --all` | Visual branch history |
| `git diff` | Show unstaged changes |
| `git diff --staged` | Show staged changes |
| `git show <commit>` | Show details of a specific commit |

## Ignore files

| Command | What it does |
|---------|-------------|
| `echo "node_modules" >> .gitignore` | Add a pattern to .gitignore |
| `git rm -r --cached node_modules` | Stop tracking a file (keep on disk) |

## Common workflow

```powershell
git status                          # check what's changed
git add .                           # stage everything
git commit -m "your message"        # commit
git push                            # push to remote