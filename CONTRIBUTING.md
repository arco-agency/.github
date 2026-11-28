# Contributing

## Requirements

- Node.js 20+ and Bun.
- Tests with `bun test`; types with `bun run typecheck`.

## Workflow

1. Open an issue describing the job the change does.
2. Branch; keep commits small and typed (`feat`, `fix`, `test`, `docs`, `ci`).
3. Add a failing test first for behavior, then the implementation.
4. Run `bun run check` locally.
5. Open a pull request describing what changed and why.

## Style

- TypeScript strict; avoid `any` unless a comment explains why it is unavoidable.
- No secrets, local paths or personal data in code, tests or docs.
- Keep public formats aligned with the standards we compose with.