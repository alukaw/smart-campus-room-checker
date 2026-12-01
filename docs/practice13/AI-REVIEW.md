# Task 07 – Simulated AI-agent review of PR #3

- **PR:** [#3 Clearer feedback for durations over 120 minutes](https://github.com/alukaw/smart-campus-room-checker/pull/3) (`fix/duration-feedback` → `main`, commit `e68fe42`, 2 files, +23 / −5)
- **AI tool:** Claude Opus 5.5 (Anthropic), used through Claude in Chrome and the session workspace
- **Mode:** read-only. The AI read the diff and the surrounding files, ran checks in a separate local clone and did **not** push, comment, approve or merge anything for this review.
- **Date:** 1 Dec 2026
- **Roles:** three simulated reviewers (security, performance, tests). No paid background agent was used.

## Prompt

> Review the diff of PR #3 in read-only mode. Act as three separate reviewers: (1) security – permissions, secrets, input handling; (2) performance – unnecessary work, regressions; (3) tests – missing cases, weak assertions. For every finding give the file and line, a severity (high / medium / low / info) and the evidence. Do not change any files. Do not treat a claim as true until it is checked against the code or a reproducible test.

## How the findings were checked

Each claim was checked against the code (file and line on the PR branch) or by running a command in a clean clone of `e68fe42`:

- `npx vitest run` → 6 files, 80 / 80 passed; `npm run typecheck`, `npm run lint`, `npm run build` → exit 0.
- Extra input probe with `checkContract()` / `validateContractInput()` (output saved in the report evidence):

| Duration input | Reason code | Message |
|---|---|---|
| `1e3`, ` 121 `, `121.0`, `0121` | INVALID_DURATION (`tooLong: true`) | new too-long message |
| `23:30` + `121` | INVALID_DURATION (`tooLong: true`) | new too-long message (duration is checked before the day end, as before) |
| `-5`, `1.5`, empty, `abc`, `<b>121</b>` | INVALID_DURATION | old general message |

- `git grep 120 src` to find every place where the limit is written.

Classification: **confirmed** = proven by code or a test run; **unverified** = plausible, not proven in this session; **unsupported** = checked and found to be false.

## Findings

| ID | Reviewer | File : line | Finding | Severity | Status |
|---|---|---|---|---|---|
| AI-1 | Tests | `src/components/ContractChecker.test.tsx` (whole file) | The form tests cover duration `0` (T4) but not `121`. The new message is only protected at the function level (T5 in `src/contract.test.ts:45`), not through the UI. | Medium | **Confirmed** – already tracked as Issue #2 |
| AI-2 | Tests | `src/contract.test.ts:112-116` | The test for `''`, `abc`, `1.5`, `-5` asserts only `reasonCode`, not the message. If these inputs ever got the too-long text by mistake, no test would fail. | Low | **Confirmed** – covered by the boundary test suggested for Issue #2 (`TEAMMATE-GUIDE-RU.md`, step 2) |
| AI-3 | Tests | `src/contract.test.ts:127-135` | The ordered-checks test for `validateContractInput()` does not cover the new `tooLong` flag (only `.code`). | Low | **Confirmed** |
| AI-4 | Maintainability | `src/contract.ts:36`, `:50`, `:86`; `src/components/ContractChecker.tsx:91`; `src/availability.ts:63` | The limit `120` is written in five places (two messages, the check, the input `max`, the core rule). A future change of the limit could leave one of them behind. | Low | **Confirmed** – not changed in this PR to keep the diff focused |
| AI-5 | Consistency / UX | `src/availability.ts:64` vs `src/contract.ts:50` | The Room finder tab says `Booking cannot exceed 120 minutes.`, the A101 checker now says `…longer than the 120-minute maximum…`. Same rule, two wordings. | Low | **Confirmed** – out of scope of Issue #1 (A101 checker only) |
| AI-6 | Security | `src/contract.ts:49-50`, `:119-124` | The new message is a constant; no user input is put into it, and React renders it as text. No new XSS path. `<b>121</b>` is rejected as INVALID_DURATION with the old message. | Info | **Confirmed** (no issue) |
| AI-7 | Security | PR diff (2 files) | No secrets, no new dependencies, no change to `package.json`, CI or permissions; fixtures in `src/data.ts` untouched. | Info | **Confirmed** (no issue) |
| AI-8 | Security | `src/contract.ts:76-88` | Claim: "scientific notation such as `1e3` could bypass the 120-minute limit". | – | **Unsupported** – `1e3` = 1000 is a whole number above 120 and gets INVALID_DURATION with `tooLong: true` (probe above). |
| AI-9 | Performance | `src/contract.ts:86-88`, `:119-125` | One extra integer comparison and one extra `if` per check; O(1), no loops, no new renders. No measurable performance impact. | Info | **Confirmed** (no issue) |
| AI-10 | Performance / correctness | `src/contract.ts` | Claim: "the new branch could mutate booking data". | – | **Unsupported** – the code path returns before bookings are read; T8 deep-equals bookings and rooms before/after, and the probe script showed 6 bookings / 6 rooms unchanged. |
| AI-11 | Accessibility | `src/components/ContractChecker.tsx:120` | The result box has `role="status"`, so screen readers should announce the new message. | Info | **Unverified** – not tested with a real screen reader |

## Summary

- No high or medium security or performance problems. The change is small and does not touch booking logic.
- The main gap is **test coverage through the UI** (AI-1) and weak message assertions for other invalid durations (AI-2). Both belong to Issue #2, not to PR #3, so they do not block this PR.
- Two AI claims (AI-8, AI-10) sounded reasonable but were **wrong** when checked. This is the reason the AI review is only advice: every finding must be verified, and the merge decision belongs to the human reviewer.
- The AI review was done after the PR was opened and is kept here, not posted into the PR conversation, so that the human reviewer (Task 06) reviews independently first.
