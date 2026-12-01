# Smart Campus Room Availability Checker

A fictional, client-side demo built with React, TypeScript, and Vite. It shows whether campus rooms are available at a fixed fictional "now" (09:00). There are no real users and no real bookings — the audience is developers and evaluators reviewing the demo.

- Live demo: https://smart-campus-room-av-6yo1.bolt.host/ (single-room checker: `/#contract`)
- Rules and limits for contributors and AI agents: [AGENTS.md](AGENTS.md)
- Booking rules: `src/availability.ts` (`checkAvailability`) is the single source of truth; the A101 checker in `src/contract.ts` delegates to it.
- Fictional data: `src/data.ts` (6 rooms, 6 bookings). Do not edit it.

## Requirements

- Node.js 20 or newer (tested with Node 22) and npm.

## Setup

```bash
npm ci        # installs the exact versions from package-lock.json
```

## Run

```bash
npm run dev   # then open the printed local URL
```

## Tests and checks

```bash
npm test            # Vitest: unit, contract and UI tests
npm run typecheck   # TypeScript check of the app sources
npm run lint        # ESLint
npm run build       # production build into dist/
```

Run one file with verbose output, for example:

```bash
npx vitest run --reporter=verbose src/contract.test.ts
```

The same four checks run automatically on every push and pull request to `main` (GitHub Actions, `.github/workflows/ci.yml`).

## Team workflow

1. Open an issue first: problem, steps to reproduce, expected behaviour, acceptance criteria, owner, labels.
2. Create a branch from `main` for that issue (for example `fix/duration-feedback`). Never push directly to `main`.
3. Make small commits that reference the issue (`Refs #1`).
4. Open a pull request into `main`, link the issue (`Closes #1`), describe the changed files, test evidence and risks.
5. A teammate reviews the diff against the acceptance criteria. The author does not approve their own PR.
6. Merge only when the review is approved and all checks are green. If a check fails, keep the PR open and note the blocker.

AI assistants and agents may propose branches, diffs and review comments, but every change is verified with real test output and approved by a human before merge.

## Note on type-checking

A bare `npx tsc --noEmit` checks nothing in this project: the root `tsconfig.json` is solution-style (`"files": []` with project references only). Use `npm run typecheck`, which targets the app sources directly.

## Security notes

- No secrets, keys or real personal data belong in this repository. `.env` files are ignored by `.gitignore`.
- Generated folders (`node_modules/`, `dist/`, `coverage/`) are ignored and never committed.
