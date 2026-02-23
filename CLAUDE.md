# CLAUDE.md — Project Guide for AI Assistants

## Project Overview

**Repository**: Sam
**Owner**: SameepDixit
**Status**: New project — initial setup

This repository is in its early stages. This file serves as the canonical reference for AI assistants working on this codebase.

## Repository Structure

```
Sam/
├── CLAUDE.md          # This file — AI assistant guide
└── (project files to be added)
```

> **Note**: Update this section as the project grows. Keep it current with the actual directory layout.

## Development Workflow

### Branch Conventions

- **Main branch**: `main` (default)
- **Feature branches**: Use descriptive names like `feature/<description>` or `fix/<description>`
- Always create pull requests for merging into `main`

### Commit Messages

- Use clear, imperative-mood messages (e.g., "Add user authentication module")
- Keep the subject line under 72 characters
- Add a body for non-trivial changes explaining the *why*

### Getting Started

```bash
git clone <repository-url>
cd Sam
# Follow setup instructions once dependencies are established
```

## Code Conventions

> These should be updated as the project adopts specific languages, frameworks, and tooling.

- Prefer clarity over cleverness
- Keep functions small and focused
- Write tests for new functionality
- Document public APIs

## Testing

No testing framework has been configured yet. When one is added, document:

- How to run tests: `<command>`
- Test file naming conventions
- Coverage requirements

## Linting & Formatting

No linters or formatters have been configured yet. When added, document:

- How to lint: `<command>`
- How to format: `<command>`
- Configuration file locations

## CI/CD

No CI/CD pipeline has been configured yet. When added, document:

- Pipeline triggers and stages
- Required checks before merging

## Key Guidelines for AI Assistants

1. **Read before writing** — Always read existing code before proposing changes
2. **Minimal changes** — Only change what is necessary to fulfill the request
3. **No over-engineering** — Avoid adding abstractions, features, or configuration beyond what is asked
4. **Run checks** — Run any configured linters, formatters, and tests before committing
5. **Keep this file updated** — When adding new tools, dependencies, or conventions, update this file accordingly
