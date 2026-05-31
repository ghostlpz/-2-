# CLAUDE.md

This file provides guidance for AI assistants (Claude Code and similar tools) working in this repository.

## Repository Status

This is a freshly initialized Git repository with no application source code yet. The only tracked file is this `CLAUDE.md`. Documentation was first added on `claude/add-claude-documentation-TgaaH`, and is maintained on subsequent `claude/*` documentation branches (currently `claude/claude-md-docs-uBh6K`).

Until application code lands, the **"When the Project Gets Code"** section at the bottom is the to-do list for filling this file out.

## Git Conventions

- **Active development branch**: `claude/claude-md-docs-uBh6K` (current feature branch for documentation updates)
- **Branch naming**: Feature work uses `claude/<short-description>-<suffix>` branches; open a pull request rather than committing to `main`/`master`
- **Remote**: `ghostlpz/-2-` via local proxy
- **Commit signing**: Enabled via SSH key — do not skip hooks or bypass signing
- **Commit messages**: Use short imperative subject lines (e.g., "Add user authentication", not "Added user authentication")
- **Never force-push** without explicit user confirmation
- **Never push to main/master** without explicit user instruction

## Development Workflow

Since no build system, test runner, or package manager has been set up yet, there are no standard commands to run. Once the project is initialized:

1. Check for a `package.json`, `Makefile`, `pyproject.toml`, `go.mod`, or equivalent
2. Look for `README.md` for project-specific setup instructions
3. Run tests before committing when a test suite exists

## General Conventions for AI Assistants

### Code Changes
- Read files before editing them
- Prefer editing existing files over creating new ones
- Do not add features, refactor, or make improvements beyond what is asked
- Do not add comments or docstrings to code you didn't change
- Match the existing code style of whatever language/framework is adopted

### File Creation
- Only create files that are strictly necessary for the task
- Never create `*.md` documentation files unless explicitly requested (this file is an exception)

### Risky Actions — Always Confirm First
- Deleting files or directories
- Force-pushing (`git push --force`)
- Resetting working tree (`git reset --hard`, `git restore .`)
- Dropping database tables or destructive migrations
- Publishing to external services (npm, PyPI, Docker Hub, etc.)
- Sending messages or posting to external systems

### Security
- Never commit secrets, credentials, `.env` files, or API keys
- Avoid introducing OWASP Top 10 vulnerabilities (SQL injection, XSS, command injection, etc.)
- Validate at system boundaries (user input, external APIs) but trust internal code

## When the Project Gets Code

Update this file to reflect:
- **Technology stack** (language, framework, runtime versions)
- **Setup commands** (install dependencies, environment setup)
- **Development commands** (start dev server, build, lint, format)
- **Test commands** (unit, integration, e2e)
- **Key architectural decisions** and module structure
- **Environment variables** required (names only, never values)
- **CI/CD pipeline** overview if applicable
