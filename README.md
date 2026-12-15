# Gitto
To learn git!
# Git & GitHub Cheat Sheet

My notes for learning Git and GitHub.

## 1. Setup (once)

```
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global core.editor notepad
```

## 2. Basic workflow

```
git init                  # start a repo in current folder
git clone <url>           # copy a repo from GitHub
git status                # see what changed
git add .                 # stage all changes
git commit -m "message"   # save a snapshot
git log --oneline         # view history
```

## 3. Branches

```
git branch                # list branches
git branch <name>         # create branch
git switch <name>         # move to branch
git switch -c <name>      # create and move
git merge <name>          # merge branch into current one
git branch -d <name>      # delete merged branch
git branch -D <name>      # force delete
```

## 4. GitHub (remote)

```
git remote -v                         # show remotes
git remote add origin <url>           # link a GitHub repo
git push -u origin main               # first push
git push                              # later pushes
git pull                              # download + merge remote changes
git fetch                             # download only
```

## 5. Undo things

```
git restore <file>             # discard unstaged changes
git restore --staged <file>    # unstage a file
git commit --amend             # edit last commit message
git revert <commit>            # safe undo (new commit)
git reset --hard <commit>      # DANGEROUS: wipes changes
```

## 6. SSH key for GitHub

```
ssh-keygen -t ed25519 -C "you@example.com"
Get-Content ~/.ssh/id_ed25519.pub | clip    # PowerShell
ssh -T git@github.com                       # test
```

Add the key at GitHub -> Settings -> SSH and GPG keys.

## 7. Common errors

| Error | Fix |
|---|---|
| `rejected (fetch first)` | `git pull origin main`, then push |
| `unrelated histories` | `git pull origin main --allow-unrelated-histories` |
| Stuck in Vim | `Esc`, then `:wq`, Enter |
| `nothing to commit` | No changes made; edit a file first |
| `destination path already exists` | Folder exists; `cd` into it or delete it |

## 8. Ignore files

Create `.gitignore`:

```
__pycache__/
*.pyc
.env
.venv/
```

## 9. Good habits

- Commit small and often, with clear messages
- Pull before you push
- Never commit passwords or API keys
- Work on a branch, merge into `main` when it works

## 10. Practice ideas

- Create a repo, add 3 commits, view `git log`
- Make a branch, edit a file, merge it
- Create a merge conflict on purpose and resolve it
- Fork a repo, make a change, open a Pull Request
