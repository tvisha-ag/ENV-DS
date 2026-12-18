# Git & GitHub Commands Cheat Sheet - 1
Commands to run in **Git Bash** (or any terminal). Based on the W3Schools Git tutorial structure: https://www.w3schools.com/git/

Lines starting with `#` are comments. Replace `<placeholders>` with your own values.

---

## Table of Contents

1. [Install check & Config](#1-install-check--config)
2. [Get Started](#2-get-started)
3. [Staging & Commit](#3-staging--commit)
4. [Remove & Move](#4-remove--move)
5. [Tagging](#5-tagging)
6. [Stash](#6-stash)
7. [History, Diff, Blame, Help](#7-history-diff-blame-help)
8. [Branch & Merge](#8-branch--merge)
9. [Git + GitHub (Remote)](#9-git--github-remote)
10. [Contribute (Fork & Clone)](#10-contribute-fork--clone)
11. [Undo (Revert, Reset, Clean, Amend, Rebase, Reflog)](#11-undo)
12. [Advanced](#12-advanced)
13. [Quick Workflow: Push a New Project to GitHub](#13-quick-workflow-push-a-new-project-to-github)

---

## 1. Install check & Config

```bash
git --version                                   # check Git is installed

git config --global user.name "Your Name"       # set your name
git config --global user.email "you@example.com" # set your email

git config --global --list                      # view global settings
git config --list                               # view all settings
git config --global core.editor "code --wait"   # (optional) set editor
git config --global init.defaultBranch main     # (optional) default branch name
```

---

## 2. Get Started

```bash
mkdir myproject                 # create a folder
cd myproject                    # go into it
git init                        # initialize a Git repository
ls -la                          # see the hidden .git folder
git status                      # check repo status
```

### Create new files

```bash
echo "Hello World" > index.html   # create a file (or use any editor)
touch README.md                   # create an empty file
git status                        # file shows as "untracked"
```

---

## 3. Staging & Commit

```bash
git add index.html              # stage one file
git add file1.txt file2.txt     # stage several files
git add --all                   # stage everything (new, modified, deleted)
git add -A                      # same as --all
git add .                       # stage everything in current directory
git status                      # see staged files
git status --short              # short status
git status -s                   # same as --short
```

```bash
git commit -m "Your message"            # commit staged changes
git commit -a -m "Your message"         # stage tracked files + commit (skip git add)
git commit --all -m "Your message"      # same as -a
git commit                              # opens editor for a longer message
```

---

## 4. Remove & Move

```bash
git rm file.txt                 # delete file and stage the deletion
git rm --cached file.txt        # stop tracking, but keep file on disk
git rm -r folder/               # remove a folder
git mv old.txt new.txt          # rename a file
git mv file.txt folder/         # move a file
git commit -m "Removed/moved files"
```

---

## 5. Tagging

```bash
git tag                                   # list tags
git tag v1.0                              # lightweight tag
git tag -a v1.0 -m "Version 1.0"          # annotated tag
git tag -a v0.9 <commit-hash> -m "msg"    # tag an older commit
git show v1.0                             # show tag details
git tag -d v1.0                           # delete a local tag
git push origin v1.0                      # push one tag to GitHub
git push origin --tags                    # push all tags
git push origin --delete v1.0             # delete a remote tag
git checkout v1.0                         # checkout a tag
```

---

## 6. Stash

```bash
git stash                         # save uncommitted changes temporarily
git stash -u                      # include untracked files
git stash save "message"          # stash with a message
git stash list                    # list stashes
git stash show                    # summary of latest stash
git stash show -p stash@{0}       # full diff of a stash
git stash apply                   # re-apply latest stash (keeps it)
git stash pop                     # re-apply and delete the stash
git stash apply stash@{1}         # apply a specific stash
git stash drop stash@{0}          # delete a specific stash
git stash clear                   # delete all stashes
git stash branch new-branch       # create a branch from a stash
```

---

## 7. History, Diff, Blame, Help

### History

```bash
git log                           # full commit history
git log --oneline                 # one line per commit
git log --graph --oneline --all   # branch graph
git log -n 5                      # last 5 commits
git log --author="Name"           # filter by author
git log --since="2 weeks ago"     # filter by date
git log --stat                    # show changed files per commit
git log -p                        # show patch (changes) per commit
git log file.txt                  # history of one file
git log --follow file.txt         # history of a file across renames
git show <commit-hash>            # show one commit
```

### Diff

```bash
git diff                          # unstaged changes
git diff --staged                 # staged changes
git diff --cached                 # same as --staged
git diff HEAD                     # all changes since last commit
git diff <commit1> <commit2>      # compare two commits
git diff branch1..branch2         # compare two branches
git diff --name-only              # only file names
git diff --stat                   # summary of changes
```

### Blame

```bash
git blame file.txt                # who changed each line
git blame -L 10,20 file.txt       # only lines 10-20
```

### Help

```bash
git help                          # general help
git help --all                    # list all commands
git help <command>                # help for a command, e.g. git help commit
git <command> -h                  # short help, e.g. git commit -h
git <command> --help              # full manual page
```

---

## 8. Branch & Merge

### Branch

```bash
git branch                        # list local branches
git branch -a                     # list local + remote branches
git branch -r                     # list remote branches
git branch new-feature            # create a branch
git checkout new-feature          # switch to a branch
git checkout -b new-feature       # create + switch
git switch new-feature            # switch (newer syntax)
git switch -c new-feature         # create + switch (newer syntax)
git branch -m old-name new-name   # rename a branch
git branch -d new-feature         # delete a merged branch
git branch -D new-feature         # force delete
```

### Merge

```bash
git checkout main                 # go to the branch you want to merge INTO
git merge new-feature             # merge new-feature into main
git merge --abort                 # cancel a merge in progress
git merge --no-ff new-feature     # always create a merge commit
git branch -d new-feature         # delete branch after merging
```

### Merge conflicts

```bash
git status                        # shows conflicted files
# open the file, fix the <<<<<<< ======= >>>>>>> markers manually
git add <fixed-file>              # mark as resolved
git commit -m "Resolve merge conflict"
git merge --abort                 # or give up on the merge
git mergetool                     # open a merge tool
```

---

## 9. Git + GitHub (Remote)

### Set up SSH (Git Bash)

```bash
ls -al ~/.ssh                                  # check existing keys
ssh-keygen -t ed25519 -C "you@example.com"     # generate a new key (press Enter for defaults)
eval "$(ssh-agent -s)"                         # start the ssh-agent
ssh-add ~/.ssh/id_ed25519                      # add key to the agent
cat ~/.ssh/id_ed25519.pub                      # copy this into GitHub > Settings > SSH and GPG keys
ssh -T git@github.com                          # test the connection
```

### Connect local repo to GitHub

```bash
git remote -v                                                 # list remotes
git remote add origin https://github.com/<user>/<repo>.git    # add remote (HTTPS)
git remote add origin git@github.com:<user>/<repo>.git        # add remote (SSH)
git remote set-url origin <new-url>                           # change remote URL
git remote rename origin upstream                             # rename a remote
git remote remove origin                                      # remove a remote
git remote show origin                                        # details about a remote
```

### Push, Pull, Fetch

```bash
git push origin main              # push main to GitHub
git push -u origin main           # push and set upstream (later just: git push)
git push                          # push current branch (after -u)

git pull origin main              # fetch + merge from GitHub
git pull                          # pull current branch
git pull --rebase                 # fetch + rebase instead of merge

git fetch origin                  # download changes without merging
git fetch --all                   # fetch from all remotes
git merge origin/main             # merge fetched changes
```

### Branches on GitHub

```bash
git checkout -b new-feature                 # create branch locally
git push -u origin new-feature              # push branch to GitHub
git push origin --delete new-feature        # delete remote branch

git fetch origin                            # get remote branches
git checkout new-feature                    # switch to remote branch (creates local tracking branch)
git branch -u origin/new-feature            # set upstream for current branch
git pull origin new-feature                 # pull a branch
```

### GitHub Flow (typical)

```bash
git checkout -b my-feature        # 1. create a branch
git add . && git commit -m "Add my feature"   # 2. commit changes
git push -u origin my-feature     # 3. push branch
# 4. open a Pull Request on GitHub, get review, merge it
git checkout main                 # 5. back to main
git pull origin main              # 6. update local main
git branch -d my-feature          # 7. delete local branch
```

### GitHub Pages

```bash
git checkout -b gh-pages          # (if using the gh-pages branch method)
git push -u origin gh-pages
# or: GitHub repo > Settings > Pages > choose branch and folder
```

---

## 10. Contribute (Fork & Clone)

```bash
git clone https://github.com/<user>/<repo>.git          # clone a repo
git clone git@github.com:<user>/<repo>.git              # clone via SSH
git clone https://github.com/<user>/<repo>.git my-dir   # clone into a named folder
git clone -b <branch> <url>                             # clone a specific branch
git clone --depth 1 <url>                               # shallow clone (latest commit only)

# Fork workflow (fork the repo on GitHub first)
git clone https://github.com/<your-user>/<repo>.git
cd <repo>
git remote add upstream https://github.com/<original-owner>/<repo>.git
git fetch upstream                      # get updates from the original repo
git merge upstream/main                 # merge them into your local main
git push origin main                    # update your fork
# then open a Pull Request on GitHub
```

---

## 11. Undo

### Discard changes

```bash
git restore file.txt                  # discard unstaged changes in a file
git restore --staged file.txt         # unstage a file
git checkout -- file.txt              # older syntax to discard changes
git checkout <commit-hash> -- file.txt  # restore a file from a commit
```

### Revert (safe: creates a new commit)

```bash
git revert HEAD                   # undo the last commit
git revert <commit-hash>          # undo a specific commit
git revert HEAD~2..HEAD           # revert a range
git revert --no-commit <hash>     # revert but don't commit yet
git revert --abort                # cancel a revert
```

### Reset (rewrites history, use with care)

```bash
git reset --soft HEAD~1           # undo commit, keep changes staged
git reset --mixed HEAD~1          # undo commit, keep changes unstaged (default)
git reset --hard HEAD~1           # undo commit AND delete changes
git reset --hard <commit-hash>    # go back to a specific commit
git reset HEAD file.txt           # unstage a file
git push --force-with-lease       # push rewritten history (safer than --force)
```

### Clean (remove untracked files)

```bash
git clean -n                      # dry run: show what would be deleted
git clean -f                      # delete untracked files
git clean -fd                     # delete untracked files and folders
git clean -fx                     # also delete ignored files
git clean -i                      # interactive mode
```

### Amend

```bash
git commit --amend -m "New message"     # change the last commit message
git add forgotten.txt
git commit --amend --no-edit            # add a file to the last commit, keep message
```

### Rebase

```bash
git rebase main                         # replay current branch on top of main
git rebase -i HEAD~3                    # interactive rebase of last 3 commits
git rebase --continue                   # continue after fixing conflicts
git rebase --abort                      # cancel the rebase
git rebase --skip                       # skip a problematic commit
git pull --rebase origin main           # pull using rebase
```

### Reflog & Recovery

```bash
git reflog                              # history of where HEAD has been
git reflog show <branch>                # reflog for a branch
git reset --hard HEAD@{2}               # go back to a reflog entry
git checkout <commit-hash>              # inspect a lost commit
git branch recovered <commit-hash>      # save a lost commit to a new branch
git checkout -b recovered <commit-hash> # same, and switch to it
git fsck --lost-found                   # find dangling/lost objects
```

---

## 12. Advanced

### .gitignore

```bash
echo "node_modules/" >> .gitignore      # ignore a folder
echo "*.log" >> .gitignore              # ignore a pattern
echo ".env" >> .gitignore               # ignore a file
git rm -r --cached .                    # untrack files that are now ignored
git add .
git commit -m "Apply .gitignore"
git check-ignore -v file.txt            # why is this file ignored?
git add -f file.txt                     # force-add an ignored file
```

### .gitattributes

```bash
echo "* text=auto" > .gitattributes             # normalize line endings
echo "*.sh text eol=lf" >> .gitattributes
echo "*.png binary" >> .gitattributes
git add --renormalize .                         # re-apply attributes to existing files
```

### Git LFS (Large File Storage)

```bash
git lfs install                         # set up LFS (once per machine)
git lfs track "*.psd"                   # track large file types
git add .gitattributes
git add file.psd
git commit -m "Add large file"
git lfs ls-files                        # list LFS-tracked files
git lfs status
```

### Signing commits & tags

```bash
gpg --full-generate-key                          # create a GPG key
gpg --list-secret-keys --keyid-format=long       # find your key ID
git config --global user.signingkey <KEY_ID>
git config --global commit.gpgsign true          # sign all commits
git commit -S -m "Signed commit"                 # sign one commit
git tag -s v1.0 -m "Signed tag"                  # sign a tag
git log --show-signature                         # verify signatures
git verify-commit <hash>
git verify-tag v1.0
```

### Cherry-pick & Patch

```bash
git cherry-pick <commit-hash>              # copy one commit onto current branch
git cherry-pick <hash1> <hash2>            # copy several commits
git cherry-pick <start>^..<end>            # copy a range
git cherry-pick --no-commit <hash>         # apply without committing
git cherry-pick --continue                 # after resolving conflicts
git cherry-pick --abort

git format-patch -1 HEAD                   # create a patch file for the last commit
git format-patch main                      # patches for all commits since main
git apply file.patch                       # apply a patch to the working tree
git am < file.patch                        # apply a patch as a commit
git diff > changes.patch                   # save current changes as a patch
```

### Bisect (find the commit that introduced a bug)

```bash
git bisect start
git bisect bad                    # current commit is bad
git bisect good <commit-hash>     # known good commit
# Git checks out a middle commit; test it, then run one of:
git bisect good
git bisect bad
git bisect reset                  # finish and return to original branch
git bisect run ./test.sh          # automate with a test script
```

### Hooks

```bash
ls .git/hooks                             # sample hooks
cp .git/hooks/pre-commit.sample .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit            # make the hook executable
git commit --no-verify -m "Skip hooks"    # bypass hooks once
```

### Submodules

```bash
git submodule add https://github.com/<user>/<repo>.git libs/repo   # add a submodule
git submodule status
git submodule init
git submodule update                         # fetch submodule contents
git submodule update --init --recursive      # init + update all
git clone --recurse-submodules <url>         # clone including submodules
git submodule update --remote                # pull latest from submodule remotes
git submodule deinit libs/repo               # remove a submodule (step 1)
git rm libs/repo                             # (step 2)
```

### Worktree

```bash
git worktree list                              # list worktrees
git worktree add ../hotfix hotfix-branch       # check out a branch in another folder
git worktree add -b new-branch ../new-dir      # new branch in a new folder
git worktree remove ../hotfix                  # remove a worktree
git worktree prune                             # clean up stale entries
```

### Remote (advanced)

```bash
git remote add backup https://github.com/<user>/<backup-repo>.git
git push backup main                       # push to a second remote
git remote set-url --add --push origin <another-url>   # push to multiple remotes at once
git fetch --prune                          # remove stale remote-tracking branches
git remote prune origin
git ls-remote origin                       # list refs on the remote
git branch -vv                             # show tracking info for branches
```

### Git GUI clients (optional)

```bash
git gui          # built-in Git GUI
gitk             # built-in history viewer
```

---

## 13. Quick Workflow: Push a New Project to GitHub

```bash
# 1. Create an empty repo on github.com (no README), then in Git Bash:
cd path/to/your/project
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<user>/<repo>.git
git push -u origin main
```

### Push THIS cheat sheet

```bash
mkdir git-cheatsheet && cd git-cheatsheet
cp /path/to/git-commands.md .
git init
git add git-commands.md
git commit -m "Add Git and GitHub commands cheat sheet"
git branch -M main
git remote add origin https://github.com/<user>/git-cheatsheet.git
git push -u origin main
```

---

*Tip: use `git status` constantly. It tells you what state you're in and often what to do next.*
