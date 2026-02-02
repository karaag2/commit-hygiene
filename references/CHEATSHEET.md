# Git Commands Cheat Sheet

Quick reference for common Git operations.

## Configuration
- `git config --global user.name "Your Name"`: Set commit author name.
- `git config --global user.email "you@example.com"`: Set commit author email.
- `git config --global color.ui auto`: Enable colorized output.

## Day-To-Day Work
- `git status`: Show status of working directory and staging area.
- `git add [file]`: Add file to staging area.
- `git diff`: Show changes in working directory (not yet staged).
- `git diff --staged`: Show changes in staging area.
- `git commit -m "message"`: Create a new commit.
- `git commit --amend`: Modify the last commit (before push).
- `git stash`: Save changes in a temporary area.
- `git stash pop`: Apply and remove the last stashed changes.

## Branching & Merging
- `git branch`: List local branches.
- `git branch [name]`: Create a new branch.
- `git checkout [name]`: Switch to a branch.
- `git checkout -b [name]`: Create and switch to a new branch.
- `git merge [name]`: Join a branch into the current one.
- `git rebase [name]`: Apply current branch commits on top of another.

## Inspecting History
- `git log`: Show commit history.
- `git log --oneline --graph --decorate`: Concise history with graph.
- `git show [commit]`: Show details of a specific commit.

## Reverting Changes
- `git reset [file]`: Unstage a file.
- `git reset --hard [hash]`: Reset worktree and index to a specific commit (**destructive**).
- `git revert [hash]`: Create a new commit that undoes changes from a specific commit.
