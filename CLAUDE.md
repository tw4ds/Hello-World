# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## Repository Overview

**tw4ds/Hello-World** is a minimal test repository. It currently contains only a `README.md` with placeholder content. There is no application code, build system, test suite, or CI configuration.

## Repository Structure

```
Hello-World/
├── README.md      # Project title and placeholder content
└── CLAUDE.md      # This file
```

## Branches

| Branch | Purpose |
|--------|---------|
| `master` | Default/main branch |
| `claude/*` | Feature branches created by Claude for automated tasks |

## Development Conventions

Since this repository has no established code or tooling yet, follow these baseline conventions when adding content:

- **Commit messages**: Use clear, imperative-style messages (e.g., `Add feature X`, `Fix bug in Y`).
- **Branch naming**: Use descriptive branch names with a prefix indicating purpose (e.g., `feature/`, `fix/`, `docs/`, `claude/`).
- **File organization**: Keep the root tidy; place source code in appropriate subdirectories as the project grows.
- **README**: Update `README.md` to reflect any meaningful changes to the project.

## Git Workflow

1. Create a feature branch from `master`.
2. Make changes with focused, atomic commits.
3. Push the branch with `git push -u origin <branch-name>`.
4. Open a pull request targeting `master` when changes are ready for review.

## Notes for AI Assistants

- This repository has no build commands, test runner, or linter configured — do not assume any exist.
- When adding new files or tooling, document the setup in `README.md` and update this file accordingly.
- Always develop on the designated feature branch and push when done; do not push directly to `master`.
