# AGENTS.md

Guidance for coding agents working in this repository.

## Core Principles

When generating or modifying code, always follow:

- **Minimize new dependencies**
- **Use descriptive naming** for functions, variables, and classes
- Language:
  - Write commit messages, code, code comments and code-level documentation in **B1-level English**.
  - Pull request titles and descriptions, and project documentation (README, CONTRIBUTING, SECURITY), are written in **Dutch**.
- Prefer **clarity, consistency, and minimal complexity**
- Follow existing patterns unless explicitly instructed otherwise

## Install, Build, Lint & Test Commands

Use the commands documented in [README.md](README.md) and [CONTRIBUTING.md](CONTRIBUTING.md). If a command is not documented yet, check the project configuration files (for example `package.json`, `pyproject.toml`, or `Makefile`) before running anything.

## Verification Workflow

- Run the linter and formatter for every changed area.
- Run the smallest test suite that covers the change, and escalate to the full suite only when needed.
- If a change affects generated files or shared types, regenerate them and verify the result.
- Check that the project still builds when the change touches build-relevant code.

## Guidelines

### Code Practices

- Use **guard clauses / early returns**.
- Raise clear, specific errors and do not swallow errors.
- Do not introduce unnecessary abstractions.
- Prefer built-in functionality of the language or framework over custom implementations.

### Testing

- Add tests for behaviour that a change introduces or fixes.
- Prefer focused tests that fail without the change and cover edge cases.
- Put tests in the existing test locations of the project.

### Types

- Add type annotations where the language supports them, incrementally where needed.

## Do

- Make **small, focused changes**.
- Follow **[CONTRIBUTING.md](CONTRIBUTING.md) rules strictly**, including the commit message format (Conventional Commits) and the GitHub Flow.
- Match **existing patterns first**, then improve where safe.
- Follow the naming and formatting conventions already used in nearby files.
- Use explicit imports (no wildcards).
- Add or update documentation that is directly related to the change.
- Check the impact on the rest of the project before changing shared code.
- When opening a pull request, fill in the template in [pull_request_template.md](.github/pull_request_template.md).

## Don't

- Add new dependencies without strong justification.
- Introduce new architectural patterns unnecessarily.
- Rewrite large files without reason.
- Reformat unrelated code or files.
- Commit secrets or credentials.

## Project-Specific Guidance

<!-- Vul hier de stack, de install-, build- en testcommando's en de projectspecifieke conventies in. -->
