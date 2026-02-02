# Conventional Commits Guide

The Conventional Commits specification is a lightweight convention on top of commit messages. It provides an easy set of rules for creating an explicit commit history.

## Structure
```text
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

## Commit Types
- **feat**: A new feature (correlates with `MINOR` in Semantic Versioning).
- **fix**: A bug fix (correlates with `PATCH` in Semantic Versioning).
- **docs**: Documentation only changes.
- **style**: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc).
- **refactor**: A code change that neither fixes a bug nor adds a feature.
- **perf**: A code change that improves performance.
- **test**: Adding missing tests or correcting existing tests.
- **build**: Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm).
- **ci**: Changes to our CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs).
- **chore**: Other changes that don't modify src or test files.
- **revert**: Reverts a previous commit.

## Breaking Changes
A breaking change can be indicated by an optional `!` after the type/scope, or by adding `BREAKING CHANGE:` to the footer.

**Example with !:**
```text
feat(api)!: send an untyped error codes
```

**Example with Footer:**
```text
feat(api): send an untyped error codes

BREAKING CHANGE: The error codes are now strings instead of integers.
```

## Benefits
- Automatically generating CHANGELOGs.
- Automatically determining a semantic version bump (based on the types of commits landed).
- Communicating the nature of changes to teammates, the public, and other stakeholders.
- Triggering build and deploy processes.
- Making it easier for people to contribute to your projects, by allowing them to explore a more structured commit history.
