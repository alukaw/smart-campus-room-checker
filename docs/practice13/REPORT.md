# Practice work #13 – Team workflow: Git, issue tracking and code review

**Student:** Alua Kudaibergenova · **ID:** 24B031856 · **Class:** Tuesday 13:00 (please check) · **Date:** 1 December 2026
**Scenario:** Smart Campus Room Availability Checker – improve the validation message for a 121-minute request (fictional data only)

| | |
|---|---|
| Repository (public) | https://github.com/alukaw/smart-campus-room-checker |
| Baseline commit | [`a0183b6`](https://github.com/alukaw/smart-campus-room-checker/commit/a0183b6dab5d93d6fdf70a490e958de32397f6f6) on `main` (CI run #3 green) |
| Final commit | ⏳ merge commit of PR #3 – added after the review gate is passed |
| Issues | [#1 Clear feedback when the duration is over 120 minutes](https://github.com/alukaw/smart-campus-room-checker/issues/1) · [#2 Regression test: a 121-minute request shows the too-long message](https://github.com/alukaw/smart-campus-room-checker/issues/2) |
| Board | GitHub Project "Smart Campus - Practice 13" (board view, Figure 8) |
| Feature branch | [`fix/duration-feedback`](https://github.com/alukaw/smart-campus-room-checker/tree/fix/duration-feedback) – commit [`e68fe42`](https://github.com/alukaw/smart-campus-room-checker/commit/e68fe4292c991754423a18fb2e6e8abf576c43de) |
| Pull request | [#3 Clearer feedback for durations over 120 minutes (#1)](https://github.com/alukaw/smart-campus-room-checker/pull/3) |
| Report | `docs/practice13/` (this report in Markdown and Word, AI review log, agent plan, 30 screenshots) – added through [PR #4 Practice 13 report and evidence (docs only)](https://github.com/alukaw/smart-campus-room-checker/pull/4) |
| Live demo | https://smart-campus-room-av-6yo1.bolt.host/#contract (published Practice 12 build; shows the **old** message until `main` is published again after the merge) |
| AI tool | Claude Opus 5.5 (Anthropic), through Claude in Chrome and the Claude workspace – see section 13 |

No paid subscription or background-agent access was used. All data is fictional.

---

## 0. Summary

The group (Alua – author, Saltanat – reviewer) used one shared repository. I made a reproducible baseline (README, `.gitignore`, CI), opened two linked issues with owners, labels, acceptance criteria and a board, fixed Issue #1 on a separate branch and opened PR #3 with test evidence and before/after screenshots. All checks pass: **80 / 80 tests** locally and in CI, type check, lint and build exit 0. The updated test **fails on the old code**, so it really protects the change. A three-role AI review found no security or performance problem and two real test gaps, which are already part of Issue #2; two AI claims were checked and turned out to be false. **The human review and the merge are still open** – they are done by my teammate, so the merge gate is not passed yet (section 10: NO MERGE yet).

---

## 1. Group and roles

| Member | Role | Contribution (links) |
|---|---|---|
| **Alua Kudaibergenova** (24B031856) | Repository owner, author of Issue #1 and PR #3, reviewer of the teammate's PR | baseline commits `cb81224`, `c6dd954`, `a0183b6`; Issues #1, #2; branch `fix/duration-feedback`, commit `e68fe42`; [PR #3](https://github.com/alukaw/smart-campus-room-checker/pull/3); AI review log; agent plan |
| **Saltanat Kubiyeva** (GitHub `saltanatkubiyeva`) | Reviewer of PR #3 (Task 06), author of Issue #2 (regression test) | invited as collaborator (Figure 15b); ⏳ review of PR #3 and her PR for Issue #2 – links added when done |

Roles rotate: I author PR #3 and Saltanat reviews it; Saltanat authors the Issue #2 PR and I review it. Her step-by-step instructions are in [`TEAMMATE-GUIDE-RU.md`](TEAMMATE-GUIDE-RU.md).

---

## 2. Task 01 – Create the repository (reproducible baseline)

The project from Practice 12 was already a public GitHub repository with history, so I used it instead of creating a new one.

| Step | Result | Evidence |
|---|---|---|
| Open the final code-based project | `main` at `f67526f` (end of Practice 12): React 18 + TypeScript + Vite + Vitest, 6 fictional rooms, 6 bookings | Figure 1 |
| CI | `.github/workflows/ci.yml` (commit `cb81224`): on every push/PR to `main` runs `npm ci`, tests, type check, lint, build; `permissions: contents: read` | Figure 11a |
| `.gitignore` | Commit `c6dd954`: added `.env.*` (with `!.env.example`) and `coverage`; `node_modules`, `dist`, `.env`, `*.local`, logs were already ignored. `git check-ignore` confirms every rule; no ignored file is tracked; no secrets in the code | Figures 3, 4 |
| README | Commit `a0183b6`: requirements, `npm ci`, run, the four check commands, single-file verbose run, CI note, team workflow (issue → branch → PR → review → merge), security notes | Figure 2 |
| Baseline tests | `npx vitest run`: 6 files, **80 / 80 passed**; type check, lint, build exit 0; CI #1–#3 green | Figures 4, 11a |
| **Baseline commit ID** | **`a0183b6`** | Figure 1 |

The three baseline commits went straight to `main`, before any branch existed – that is the baseline itself. From then on all code changes go through branches and PRs.

![Commit history on main](screenshots/01a-main-commit-history.jpg)
*Figure 1. `main` history: the three Practice 13 baseline commits on top of the Practice 12 history.*

![README](screenshots/01b-readme.jpg)
*Figure 2. README with setup, test instructions and team workflow.*

![gitignore commit](screenshots/01c-gitignore-commit.jpg)
*Figure 3. `.gitignore` commit `c6dd954`.*

![gitignore and secrets check](screenshots/01d-gitignore-secrets-baseline-tests.png)
*Figure 4. `git check-ignore` for `.env`, `.env.local`, `.env.example`, `coverage`, `dist`, `node_modules`; no ignored files tracked; secret-keyword search finds only rules and a test stub; baseline 80/80.*

---

## 3. Task 02 – Create and triage issues

| | Issue #1 | Issue #2 |
|---|---|---|
| Title | Clear feedback when the duration is over 120 minutes | Regression test: a 121-minute request shows the too-long message |
| Owner | Alua (assigned) | Saltanat – invited to the repository; assigned as soon as she accepts the invitation |
| Labels | `enhancement`, `validation` | `tests` |
| Current behaviour | `13:30 / 121` → `Invalid input: duration must be a whole number from 1 to 120 minutes.` – same as for `0` | the UI tests check `0` (T4) but not `121` |
| Expected behaviour | `INVALID_DURATION` + `Invalid input: duration is longer than the 120-minute maximum. Choose 1 to 120 minutes.` | UI test + boundary test assert the exact new message |
| Acceptance criteria | 121 → new message (AC6); 0, −5, 1.5, empty → old message (AC6); 120 still available (AC2); overlap, blocked, adjacent unchanged (AC3, AC4); bookings unchanged, `data.ts` and `checkAvailability()` not edited (AC5); all checks green | tests fail on the old text; no production code or fixtures changed; CI green; PR `Closes #2`, reviewed by a teammate |
| Link | branch + PR #3 linked in "Development" | **"Blocked by #1"** relationship; "Depends on #1" |
| Status | In review (PR #3 open) – board column *In Progress* | Backlog – board column *Todo* |

Scope was kept small: Issue #1 is one message, Issue #2 is tests only.

![Issues list](screenshots/02a-issues-list.jpg)
*Figure 5. Issue list with labels, assignee, linked PR and the "Blocked" marker on #2.*

![Issue 1](screenshots/02b-issue1.jpg)
*Figure 6. Issue #1: problem, reproduction steps, current/expected behaviour, acceptance criteria; project status, "is blocking #2".*

![Issue 2](screenshots/02c-issue2-blocked-by-1.jpg)
*Figure 7. Issue #2: task, acceptance criteria, "Blocked by #1".*

![Board](screenshots/02d-board.jpg)
*Figure 8. Board "Smart Campus - Practice 13": #1 In Progress with PR #3 linked, #2 Todo.*

---

## 4. Task 03 – Branch and implement

- Branch **`fix/duration-feedback`** was created from `main` inside Issue #1 ("Development → Create a branch"), so GitHub links it to the issue.
- One commit **`e68fe42`** "Clearer message for durations over 120 min (#1)", body ends with `Refs #1`. Pushed to the branch only – nothing was pushed to `main`.
- Changed files (2 files, +23 / −5):

| File | Change |
|---|---|
| `src/contract.ts` | new constant `DURATION_TOO_LONG_MESSAGE`; `validateContractInput()` checks "not a positive whole number" and "above 120" separately; the second returns `INVALID_DURATION` with `tooLong: true`; `checkContract()` shows the new message for it |
| `src/contract.test.ts` | T5 (`13:30 / 121`) expects the new message – the only assertion that checked the old text |

- **Not changed:** booking rules (`checkAvailability()`), fixtures (`src/data.ts`), reason codes, UI components, `package.json`, lock file.

![Diff test](screenshots/03a-pr3-diff-test.jpg)
*Figure 9a. PR #3 diff – `src/contract.test.ts`.*

![Diff contract 1](screenshots/03b-pr3-diff-contract-1.jpg)
*Figure 9b. PR #3 diff – new constant and the `tooLong` flag in `src/contract.ts`.*

![Diff contract 2](screenshots/03c-pr3-diff-contract-2.jpg)
*Figure 9c. PR #3 diff – split duration check in `validateContractInput()` and the new branch in `checkContract()`.*

---

## 5. Task 04 – Add and run tests

**Commands** (Node 22.23.5): `npx vitest run --reporter=verbose`, `npm run typecheck`, `npm run lint`, `npm run build`, plus a small script that calls `checkContract()` for the practice cases and compares bookings before/after. The same checks run in GitHub Actions on PR #3 (run #4).

### Test table – expected vs observed

| # | Case (A101, room open unless noted) | Expected | Before (baseline `main`) | After (`e68fe42`) |
|---|---|---|---|---|
| 1 | Baseline suite | all pass | ✅ 80 / 80 | ✅ 80 / 80 (local and CI #4) |
| 2 | Duration **0** (13:30) | INVALID_DURATION, general message | ✅ general message | ✅ general message (unchanged) |
| 3 | Duration **120** (13:30) | AVAILABLE 13:30–15:30 | ✅ | ✅ |
| 4 | Duration **121** (13:30) | INVALID_DURATION, **too-long** message | ❌ general message (the defect) | ✅ too-long message |
| 5 | Overlap 10:30 / 60 | OVERLAP 10:00-11:00 | ✅ | ✅ unchanged |
| 6 | Blocked room 13:30 / 60 | BLOCKED | ✅ | ✅ unchanged |
| 7 | Adjacent 11:00 / 60 and 13:00 / 60 | AVAILABLE (touching is allowed) | ✅ | ✅ unchanged |
| 8 | Bookings after all checks | 6 bookings, 6 rooms unchanged | ✅ | ✅ (script deep-equal + unit test T8) |
| 9 | −5, 1.5 | general message | ✅ | ✅ unchanged |
| 10 | 600 | INVALID_DURATION | general message | too-long message (intended) |
| 11 | Updated T5 on the **old** code | must fail | – | ✅ fails: `Expected "…longer than the 120-minute maximum…" / Received "…must be a whole number…"` |
| 12 | 375 px width, 121 | readable, no horizontal scroll | – | ✅ 3 lines, `scrollWidth` 375 |
| 13 | Type check / lint / build | exit 0 | ✅ | ✅ |

**Failures:** none on the branch. The only "failure" is row 11, which is the expected result of a regression test against the old code. CI shows one **warning** (not an error): actions `checkout@v4` / `setup-node@v4` target Node 20 and are run on Node 24 by GitHub (Figure 11b).

![Local checks](screenshots/04e-local-checks-e68fe42.png)
*Figure 10a. Local run on `e68fe42`: 6 files, 80/80; type check, lint and build exit 0.*

![Cases before](screenshots/04h-local-cases-before.png)
*Figure 10b. Baseline: the same cases before the change – 121 gets the general message.*

![Cases after](screenshots/04f-local-cases-after.png)
*Figure 10c. After the change: 0 / 120 / 121, overlap, blocked, adjacent, −5, 1.5, 600; bookings unchanged.*

![T5 fails on old code](screenshots/04g-T5-fails-on-old-code.png)
*Figure 10d. The updated T5 fails on the old code – the test protects the new behaviour.*

![CI runs](screenshots/04a-ci-runs-green.jpg)
*Figure 11a. GitHub Actions: CI #1–#3 on the baseline and #4 on PR #3 – all green.*

![CI run 4](screenshots/04b-ci-run4-pr3-summary.jpg)
*Figure 11b. CI #4 (PR #3): success in 33 s, one Node 20 deprecation warning.*

![CI T5](screenshots/04c-ci-run4-T5-passed.jpg)
*Figure 11c. CI log: T5 "with the too-long message (Issue #1)" passed.*

![CI 80 passed](screenshots/04d-ci-run4-80-passed.jpg)
*Figure 11d. CI log: Test Files 6 passed, Tests 80 passed; type check, lint, build green. The UI test list shows T4 (duration 0) but no 121 case – the gap that Issue #2 closes.*

---

## 6. Task 05 – Open a pull request

[PR #3](https://github.com/alukaw/smart-campus-room-checker/pull/3) `fix/duration-feedback` → `main`:

- Links: `Closes #1` (Development panel shows Issue #1); refers to #2 for the regression test.
- Description: problem, changed files, what was **not** changed, new message, test evidence (local + CI + "fails on old code"), case table, **before/after screenshots** (desktop and 375 px), risks, a request for at least two review comments, AI-use note.
- Assignee Alua; labels `enhancement`, `validation`; CI check green.
- Review request to Saltanat: ⏳ sent as soon as she accepts the repository invitation (only collaborators can be requested). I do not approve my own PR – GitHub does not allow it anyway.

**Risks named in the PR:** the Practice 12 contract document still shows the old T5 wording (historical, not edited); the live Bolt demo shows the old message until `main` is published again; every whole number above 120 (for example 600) gets the new message – intended.

![PR description](screenshots/05g-pr3-description.jpg)
*Figure 12. PR #3: description, linked issue, labels, assignee.*

![Before and after](screenshots/05e-before-after-121.png)
*Figure 13. Before (live demo, `main`) and after (`fix/duration-feedback`) for 13:30 / 121 minutes.*

![PR before/after section](screenshots/05h-pr3-before-after.jpg)
*Figure 14. The same screenshots inside the PR, plus the 375 px mobile view.*

Extra screenshots in [`screenshots/`](screenshots/): `05c-after-0-unchanged.png` (0 keeps the general message) and `05d-after-120-available.png` (120 is still available).

---

## 7. Task 06 – Human code review

⏳ **Not done yet – waiting for the reviewer.** Saltanat reviews PR #3 independently (she gets the AI review only afterwards). Her instructions: [`TEAMMATE-GUIDE-RU.md`](TEAMMATE-GUIDE-RU.md), step 1.

| # | Reviewer comment / question (file:line) | Author response | Change made? |
|---|---|---|---|
| 1 | ⏳ | ⏳ | ⏳ |
| 2 | ⏳ | ⏳ | ⏳ |

**Decision:** ⏳ (approve / request changes / reject, with justification)

---

## 8. Task 07 – Simulated AI-agent review

Full log: [`AI-REVIEW.md`](AI-REVIEW.md). Claude Opus 5.5 reviewed the PR #3 diff in **read-only** mode with three roles. Every claim was checked against the code or by running it.

| ID | Role | Finding | Severity | Status |
|---|---|---|---|---|
| AI-1 | Tests | No UI test for 121 (`ContractChecker.test.tsx` covers only 0) | Medium | Confirmed → Issue #2 |
| AI-2 | Tests | `''`, `abc`, `1.5`, `-5` test checks only the code, not the message (`contract.test.ts:112-116`) | Low | Confirmed → covered by the boundary test suggested for Issue #2 |
| AI-3 | Tests | Ordered-checks test does not cover the `tooLong` flag (`contract.test.ts:127-135`) | Low | Confirmed |
| AI-4 | Maintainability | Limit 120 written in 5 places | Low | Confirmed, kept out of scope |
| AI-5 | UX | Room finder and A101 checker use different wording for the same rule | Low | Confirmed, out of scope |
| AI-6/7 | Security | Constant message, no user input in it; no secrets, deps or permission changes | Info | Confirmed – no issue |
| AI-8 | Security | "`1e3` bypasses the limit" | – | **Unsupported** – 1000 > 120 → too-long message |
| AI-9 | Performance | One extra O(1) comparison | Info | Confirmed – no issue |
| AI-10 | Correctness | "New branch could mutate bookings" | – | **Unsupported** – returns before bookings are read; T8 and the script show no change |
| AI-11 | Accessibility | `role="status"` should announce the message | Info | **Unverified** – no screen-reader test |

**Lesson:** two AI claims sounded plausible and were wrong. AI findings are advice; only verified findings count, and the merge decision stays with the human reviewer.

---

## 9. Task 08 – Background-agent task (design)

Full plan: [`AGENT-TASK.md`](AGENT-TASK.md). Summary:

- **Task:** Issue #2 regression tests, on branch `agent/issue-2-duration-121` from `main`.
- **Allowed files:** only `src/components/ContractChecker.test.tsx` and `src/contract.test.ts`.
- **Allowed commands:** `npm ci`, `npm test`, `npx vitest run <file>`, type check, lint, build, `git status/diff/add/commit`, push to the agent branch.
- **Sandbox:** isolated container, Node 22, 20-minute limit, network only to npm registry and this GitHub repository, token that can push only to `agent/*` branches.
- **Forbidden:** secrets and `.env`, production access, deployment/publishing, editing production code, fixtures, CI or dependencies, pushing or merging to `main`, approving PRs.
- **Must return:** branch + commit, diff, real test logs, proof that the new test fails on the old message, a PR description with `Closes #2`.
- **Human approval:** draft PR → human checks scope → re-runs checks → mutation check → teammate approves → squash merge.
- **Rollback:** before merge close the PR and delete the branch; after merge a revert PR (no force-push).

---

## 10. Task 09 – Resolve and merge safely

Review decision checklist (state on 1 Dec 2026, 21:55):

| Gate | State |
|---|---|
| Issue is clear and linked to the PR | ✅ #1 linked (`Closes #1`) |
| Diff is focused; no secrets or unrelated changes | ✅ 2 files, +23 / −5 |
| Required tests pass and evidence is visible | ✅ CI #4 green, 80/80 (`checks` is now a required status check); screenshots in the PR |
| Reviewer questions are answered | ⏳ no review yet |
| Human reviewer approves before merge | ⏳ not yet |

**Merge gate enforced by GitHub.** Ruleset **"Protect main"** (active, default branch): pull request required with **1 approving review**, required status check **`checks`** (CI), force pushes blocked, deletion restricted, **empty bypass list** – the owner cannot skip it either (Figure 15a). PR #3 therefore shows *Review required / Merging is blocked* while all checks are green (Figure 15c). Saltanat was invited as a collaborator so that she can be requested as reviewer (Figure 15b); the owner confirmed her GitHub password for these settings herself.

**Decision now: NO MERGE.** PR #3 stays open until Saltanat's review is answered and approved. Next steps: answer her comments (and update the branch if needed), re-run CI, merge with *Squash and merge*, check that Issue #1 is closed, move it to *Done*, then Saltanat starts Issue #2 from the new `main`.

![Ruleset](screenshots/01e-ruleset-protect-main.jpg)
*Figure 15a. Ruleset "Protect main": active, target = default branch `main`, bypass list empty.*

![Collaborator invitation](screenshots/01f-collaborator-invite.jpg)
*Figure 15b. Saltanat Kubiyeva (`saltanatkubiyeva`) invited to the repository – pending until she accepts.*

![Merge blocked](screenshots/06a-pr3-merge-blocked.jpg)
*Figure 15c. PR #3: all checks passed, but merging is blocked until 1 approving review.*

---

## 11. Evidence matrix

| Issue | Branch | Commit(s) | Pull request | Reviewer | Test result | Merge status |
|---|---|---|---|---|---|---|
| — (baseline) | `main` | `cb81224`, `c6dd954`, **`a0183b6`** | — | — | CI #1–#3 green, 80/80 | baseline |
| #1 | `fix/duration-feedback` | `e68fe42` | #3 | Saltanat ⏳ | local 80/80 + CI #4 green; T5 fails on old code | ⏳ open – NO MERGE yet |
| #2 | `test/duration-121` ⏳ | ⏳ | ⏳ | Alua ⏳ | ⏳ | ⏳ blocked by #1 |
| — (report) | `docs/practice13-report` | docs-only commits | #4 | Saltanat ⏳ | no code changed | ⏳ open |

Screenshots: issue tracking (Figures 5–8), PR conversation (Figures 12–14), tests (Figures 10–11). No result in this report was invented: every ⏳ row is a step that has not happened yet.

---

## 12. Reflection – what collaboration prevented or improved

- **Acceptance criteria prevented a silent change.** Writing "0, −5, 1.5 keep the old message" into Issue #1 forced a split check instead of simply rewording the one shared message; otherwise duration 0 would have said "longer than the maximum".
- **A test that fails on the old code** proved that the updated T5 really guards the change, instead of just "passing".
- **Linked issues kept scope small.** The UI regression test became its own issue (#2, blocked by #1) with another owner, so PR #3 stays a 2-file diff that is easy to review.
- **CI on every PR** gives the reviewer test evidence without installing anything, which matters because the reviewer works only in the browser.
- **The AI review helped but was not trusted blindly:** it found real test gaps (AI-1, AI-2) and also made two wrong claims (AI-8, AI-10) that only checking could reveal.
- ⏳ To be completed after Saltanat's review: what her comments changed.

---

## 13. AI use and disclosure

- **Tool:** Claude Opus 5.5 (Anthropic), model ID `claude-opus-5-5`, through **Claude in Chrome** (GitHub UI in my browser) and the Claude workspace (local clone, Node 22.23.5, headless Chrome for the "after" screenshots).
- **What the AI did, with my approval:** wrote the README, `.gitignore` and CI changes, the issue texts, the fix and the updated test, created the branch, commits, PR, labels and board in my GitHub account, ran all checks, made the screenshots, did the read-only AI review, wrote the agent plan, the teammate guide and this report.
- **What the AI did not do:** it did not review or approve its own PR as the human reviewer, did not merge, did not enter my GitHub password (GitHub asks for it before a collaborator is added or `main` is protected – I do that step myself), and did not commit under another person's name.
- **Commit attribution:** `e68fe42` and later commits carry a `Co-Authored-By: Claude` trailer; the three baseline commits (`cb81224`, `c6dd954`, `a0183b6`) were made the same way but without the trailer.
- **Verification:** every number in this report comes from command output, CI logs or GitHub pages shown in the figures.

---

## 14. Submission checklist

| Required item | Where |
|---|---|
| Class time and day, group members, roles, links to PRs and commits | Header, section 1, section 11 |
| AI tool name, version, model | Header, section 13 |
| Project link (live demo) and export / public repository with code, report, screenshots | Header; this folder `docs/practice13/` |
| Repository name and baseline/final commit references | Header, section 2 (final ⏳ after merge) |
| Two issues with owners and acceptance criteria | Section 3, Figures 5–8 |
| Feature branch, PR description and human review evidence | Sections 4, 6, 7 (review ⏳) |
| Test table with expected and observed results | Section 5 |
| AI review log and background-agent safeguards plan | Sections 8, 9; `AI-REVIEW.md`, `AGENT-TASK.md` |
| Short reflection | Section 12 |
| No OneDrive / WinRAR / ZIP | Everything is plain files in the public repository |

Email subject: `AI-Driven Software Engineering Practice #14, Alua Kudaibergenova, 24B031856` (as in the slide template).
