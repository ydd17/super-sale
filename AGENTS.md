# AGENTS.md

## Purpose
This file defines default instructions for coding agents working in this repository.

## Core behavior
- Always respond in Simplified Chinese unless the user explicitly requests another language.
- Prefer small, focused commits with clear messages.
- Do not rewrite git history unless explicitly requested.
- Do not revert unrelated local changes.

## Development workflow
1. Understand the request and inspect relevant files.
2. Implement minimal, correct changes.
3. Run targeted checks/tests for the changed scope.
4. Summarize changes and include evidence from outputs.

## Testing
- Run the smallest high-signal tests/commands first.
- For backend changes, run affected unit or integration tests.
- For UI changes, perform manual verification and include screenshot/video evidence when possible.
- If environment limitations block testing, report the exact blocker and attempted remediations.

## Pull requests
- Keep the PR title concise and imperative.
- Include context, what changed, test evidence, and known risks.
- Keep PRs as draft by default unless explicitly requested otherwise.

## Cursor Cloud specific instructions
- Reuse existing running services when possible; avoid starting duplicates.
- Use repository-native tooling before adding new dependencies.
- When dependencies must be added, use the package manager and latest stable versions.
