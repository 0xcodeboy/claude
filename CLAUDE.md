# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository. Update it as the project evolves.

## Repository Overview

- **Repository**: `0xcodeboy/claude`
- **Status**: Newly initialized — no source files committed yet.
- **Primary Branch**: `main` (or `master`)
- **Development Branch Convention**: Feature work is done on `claude/<description>-<session-id>` branches.

---

## Git Workflow

### Branch Naming

| Purpose | Pattern | Example |
|---|---|---|
| AI-assisted feature | `claude/<topic>-<session-id>` | `claude/auth-fix-abc123` |
| Human feature | `feat/<short-description>` | `feat/user-login` |
| Bug fix | `fix/<short-description>` | `fix/null-pointer` |
| Chore / infra | `chore/<short-description>` | `chore/update-deps` |

### Standard Workflow

```bash
# 1. Create and switch to a feature branch
git checkout -b feat/my-feature

# 2. Stage specific files (avoid git add -A to prevent accidentally committing secrets)
git add src/file1.ts src/file2.ts

# 3. Commit with a descriptive message
git commit -m "feat: add user authentication module"

# 4. Push and set upstream
git push -u origin feat/my-feature
```

### Commit Message Format

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<optional scope>): <short summary>

<optional body>

<optional footer>
```

**Types**: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`, `perf`

Examples:
```
feat(auth): add JWT token refresh logic
fix(api): handle null response from upstream
docs: update CLAUDE.md with build instructions
chore: upgrade eslint to v9
```

### Pull Requests

- Keep PRs focused — one logical change per PR.
- Write a clear PR description summarizing _what_ changed and _why_.
- Link to any relevant issues.
- AI-assisted PRs should note this in the description.

---

## Project Setup

> **Note**: This repository is currently empty. Update this section once the project stack is chosen.

### Prerequisites

List prerequisites here as they are established, for example:
- Node.js >= 20 / Python >= 3.11 / Go >= 1.22
- Package manager (npm, yarn, pnpm, pip, uv, etc.)
- Any required CLI tools

### Installing Dependencies

```bash
# Example — replace with actual commands once the stack is set
npm install        # Node.js
# or
pip install -e .  # Python
```

### Environment Variables

Copy the example env file and populate values:
```bash
cp .env.example .env
```

Document required variables in `.env.example`. **Never commit secrets or `.env` to the repository.**

---

## Development Workflow

### Running the Application

```bash
# Add start/dev commands here once defined
# e.g.: npm run dev  |  python -m myapp  |  go run ./cmd/server
```

### Running Tests

```bash
# Add test commands here once defined
# e.g.: npm test  |  pytest  |  go test ./...
```

Run tests before every commit. All tests must pass before pushing.

### Linting & Formatting

```bash
# Add lint/format commands here once defined
# e.g.: npm run lint  |  ruff check .  |  golangci-lint run
```

Fix all linting errors before committing. Do not disable linting rules without a documented justification.

### Building for Production

```bash
# Add build commands here once defined
# e.g.: npm run build  |  python -m build  |  go build ./...
```

---

## Code Conventions

### General Principles

- **Clarity over cleverness** — write code that is easy to read and understand.
- **Minimal changes** — only modify what is necessary for the task at hand.
- **No over-engineering** — avoid abstractions, helpers, or features not required by the current task.
- **Delete unused code** — do not leave dead code or commented-out blocks.
- **Validate at boundaries** — validate user input and external API responses; trust internal interfaces.

### Security

- Never commit credentials, API keys, tokens, or other secrets.
- Use environment variables for all configuration that varies between environments.
- Sanitize user input before use in queries, shell commands, or HTML output.
- Follow OWASP top-10 guidance for web applications.

### Error Handling

- Handle errors explicitly; do not silently swallow them.
- Provide meaningful error messages that aid debugging without leaking sensitive data.
- Log errors at the appropriate severity level.

### Testing

- Write tests for all new features and bug fixes.
- Tests should be fast, isolated, and deterministic.
- Prefer unit tests; use integration tests for critical flows only.
- Do not mock internal implementation details — test behavior, not structure.

---

## File & Directory Structure

> Update this section once the project structure is established.

```
.
├── CLAUDE.md          # This file — AI assistant guidance
├── README.md          # Human-facing project documentation
├── .env.example       # Template for required environment variables
├── src/               # Application source code
├── tests/             # Test files (mirror src/ structure)
├── docs/              # Additional documentation
└── ...
```

---

## CI/CD

> Update this section once CI/CD pipelines are configured.

Describe:
- What CI checks run on every PR (lint, test, build)
- Deployment process and environments (staging, production)
- Any required status checks before merging

---

## AI Assistant Guidelines

When working in this repository, AI assistants (including Claude) should:

1. **Read before editing** — always read a file in full before making changes.
2. **Follow existing conventions** — match the style, patterns, and naming used in the codebase.
3. **Use the todo list** — for multi-step tasks, use a task list to track progress.
4. **Commit frequently** — commit logical, self-contained units of work with descriptive messages.
5. **Push to the correct branch** — use the branch specified in the task; never push to `main`/`master` without explicit instruction.
6. **No time estimates** — focus on what needs to be done, not how long it will take.
7. **Ask when uncertain** — if requirements are ambiguous, ask before implementing.
8. **Update CLAUDE.md** — keep this file current as the project structure and conventions evolve.
