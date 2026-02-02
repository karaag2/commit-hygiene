---
name: commit-hygiene
description: Guide for regular, clean Git commits following best practices. Use when committing code changes, writing commit messages, review git history, squashing commits, rebasing branches, or when user mentions "git commit", "commit message", "atomic commits", "conventional commits", "commit often", "commit hygiene", "clean git history", "git best practices".
---

# Git Commit Hygiene

Maintain a clean, understandable, and manageable Git history through disciplined commit practices.

## Core Best Practices

### 1. Meaningful Commit Messages

- **Clear and Descriptive**: Describe *what* the commit does.
- **Imperative Mood**: Start with a verb in imperative mood (e.g., "Add", "Fix", "Update").
  - *Good*: `Fix bug in authentication`
  - *Bad*: `Fixed bug in authentication`

### 2. Atomic & Small Commits

- **Small Changes**: Each commit should be a self-contained change addressing a single issue.
- **One Purpose Per Commit**: Avoid mixing unrelated changes. If you fix a bug and refactor, do them in **separate commits**.

### 3. Commit Often, Avoid Noise

- **Progress Tracking**: Commit frequently to save progress and reduce risk.
- **Meaningful Value**: Avoid excessively small changes that don't add value (e.g., single whitespace changes unless it's a style commit).

### 4. Test Before Committing

- **Run Tests**: Ensure all tests pass.
- **Quality Checks**: Run static analysis (ESLint, Prettier, etc.) before committing.

### 5. Effective Branching

- **Feature Branches**: Develop features/fixes in separate branches (e.g., `feature/add-auth`).
- **Clean History**: Use `rebase` to keep a linear history and `squash` to clean up WIP commits.

## Commit Message Format

```text
<type>[optional scope]: <description>

[optional body explaining 'what' and 'why']
```

### Common Types

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation only
- `style`: Formatting, no logic change
- `refactor`: Code restructure, no behavior change
- `test`: Adding/updating tests
- `chore`: Maintenance tasks

## Detailed Resources

- **[WORKFLOW.md](references/WORKFLOW.md)**: Step-by-step guide to a clean commit workflow.
- **[CHEATSHEET.md](references/CHEATSHEET.md)**: Quick reference for Git commands.
- **[CONVENTIONAL.md](references/CONVENTIONAL.md)**: Deep dive into the Conventional Commits specification.
