# Task 08 – Background-agent task for Issue #2 (hypothetical)

This is a **design only**. No background agent was started; no paid agent access was used. Issue #2 itself is done by a human teammate (Saltanat). The plan shows how the same work could be given to an asynchronous coding agent safely.

## 1. Task prompt for the agent

> Read the root `AGENTS.md` first and follow it.
>
> **Goal:** Issue #2 in `alukaw/smart-campus-room-checker` – add regression tests proving that a 121-minute request in the A101 single-room checker shows `Invalid input: duration is longer than the 120-minute maximum. Choose 1 to 120 minutes.` with reason code `INVALID_DURATION`.
>
> **Start point:** a new branch `agent/issue-2-duration-121` created from the current `main` (after PR #3 is merged). Never commit to `main`.
>
> **Allowed edits (only these two files):**
> - `src/components/ContractChecker.test.tsx` – one UI test: type `13:30` and `121`, click **Check A101**, expect the exact message and `INVALID_DURATION`.
> - `src/contract.test.ts` – one boundary test: `120` → AVAILABLE, `121` → too-long message, `0`, `-5`, `1.5` → the general message.
>
> **Allowed commands:** `npm ci`, `npm test`, `npx vitest run <file>`, `npm run typecheck`, `npm run lint`, `npm run build`, `git status`, `git diff`, `git add`, `git commit`, `git push origin agent/issue-2-duration-121`.
>
> **Forbidden:** editing production code (`src/*.ts` without `.test`, components), fixtures (`src/data.ts`), `package.json`, the lock file, CI files or `AGENTS.md`; adding dependencies; deleting or weakening tests; any network call except the npm registry and GitHub for this repository; reading or creating secrets or `.env` files; deploying or publishing; merging, force-pushing or pushing to `main`; approving any PR.
>
> **Use fictional data only** (the existing A101 fixtures).
>
> **Return:** (1) the branch name and commit ID, (2) the full diff, (3) the real output of `npx vitest run --reporter=verbose`, type check, lint and build, (4) proof that the new UI test **fails** when run against the old message, (5) a draft pull-request description that links `Closes #2`, lists changed files, test evidence and risks. Do not claim a result you did not see in command output. Stop and report if any instruction conflicts with `AGENTS.md`.

## 2. Sandbox and runtime boundaries

| Boundary | Setting |
|---|---|
| Environment | Isolated cloud sandbox (container) with a fresh clone; nothing from the developer's machine |
| Runtime | Node 22 LTS, npm; 20 minutes wall-clock limit, max 3 test runs per attempt |
| Repository access | One repository; a token that can push **only** to branches matching `agent/*` and open a PR; no admin, no settings, no secrets scope |
| Network | npm registry and github.com for this repository only; everything else blocked |
| Files | Write access only to the two test files listed above; any other change makes the run fail review automatically |
| Data | Fictional fixtures only; no production data, no real names, no credentials |
| Not allowed at all | Production access, deployment, publishing the Bolt site, merging, branch-protection or settings changes |

## 3. Safeguards already in the repository

- `main` protection rule: changes only through a pull request with **1 approving human review**, no bypass for anyone, including the owner. ⏳ Being enabled – GitHub asks the owner to confirm her password first (see REPORT.md, section 10).
- CI (`.github/workflows/ci.yml`) runs tests, type check, lint and build on every PR with `permissions: contents: read`.
- `AGENTS.md` lists allowed commands, files and forbidden actions; the prompt repeats the important ones because Bolt and other agents do not always load it.

## 4. Human approval steps

1. The agent's PR is opened as **draft**; a human (the issue owner) reads the whole diff.
2. Check the scope: only the two test files changed; no production code, fixtures, dependencies or CI.
3. Re-run the checks independently (CI result + one local `npm test`). Do not accept the agent's summary on trust.
4. Confirm that the new test fails on the old message (mutation check: temporarily change the message locally, run the test, revert).
5. A teammate who did not write the task reviews and approves; the author never approves their own PR.
6. Merge with **squash**, then close Issue #2 and record the commit ID.

## 5. Rollback

- Before merge: close the PR and delete the `agent/issue-2-duration-121` branch – `main` is not affected.
- After merge: open a revert PR (`git revert <merge-commit>` → new branch → PR → review → merge). No force-push and no history rewriting on `main`.
- Tests only, so a revert cannot change user-visible behaviour; the Bolt site is not redeployed by the agent.
- If the agent ever touched something outside its allowed files: reject the PR, revoke the agent token, and note the incident in the issue.
