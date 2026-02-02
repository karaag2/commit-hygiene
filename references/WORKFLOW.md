# Git Commit Workflow

Follow this systematic workflow to maintain a clean and professional Git history.

## 1. Stage Changes
Review your changes before staging to ensure you are only committing what is intended.

```bash
# Review changes
git diff

# Stage specific files
git add [file]

# Or stage all changes
git add .
```

## 2. Commit With a Descriptive Message
Use a message that clearly describes the change in the imperative mood.

```bash
git commit -m "Add user authentication module"
```

## 3. Review Commits
Check your local history to ensure it looks correct before pushing.

```bash
git log --oneline -n 5
```

## 4. Rebase and Squash (If Necessary)
If you have multiple small "WIP" or "Fixup" commits, combine them into one meaningful commit.

```bash
# Interactively rebase the last N commits
git rebase -i HEAD~N
```
*In the editor, use `pick` for the first commit and `squash` (or `s`) for the subsequent ones.*

## 5. Push To Remote Repository
Push your clean, atomic commits to your feature branch.

```bash
git push origin feature/your-feature-name
```

---

## Pro Tips
- **Commit Early and Often**: Save your progress frequently, but squash before merging.
- **Separate Concerns**: If you find yourself fixing a bug while working on a feature, commit the bug fix separately.
- **Test Before Push**: Always run your test suite (`npm test`, `jest`, etc.) before pushing to remote.
