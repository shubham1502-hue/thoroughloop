# Acceptance gates

This is a reusable checklist, not evidence that a sprint has passed. Record per-sprint results in the PR description or an untracked local progress log.

- [ ] Scope and user-facing acceptance criteria agreed; relevant baseline recorded.
- [ ] Product behavior and vocabulary preserved unless explicitly in scope.
- [ ] New or changed behavior has targeted regression tests.
- [ ] `npm run lint`
- [ ] `npm run typecheck`
- [ ] `npm run test`
- [ ] `npm run build`
- [ ] `git diff --check`
- [ ] `npm run test:e2e` when browser behavior changes; otherwise document applicability.
- [ ] For UI changes, verify relevant paths at desktop (1440x900) and mobile (390x844) sizes using local Chromium. Check overflow, keyboard navigation, visible errors, and browser console. Record actual evidence; never substitute a screenshot for a functional test.
- [ ] QA independently checks the exact proposed head, including scope, public-safe claims, and unresolved failures.
- [ ] Human review before merge or production changes.

Every gate must be reported as PASS, FAIL, BLOCKED, or N/A, with a command, evidence, or reason. Never claim a blocked gate passed. No release or merge when required gates are unresolved.

## First pilot: verification before expansion

- Outcome: confirm skill discovery in a fresh Codex session and reproduce the existing browser smoke flow using fictional inputs; address at most one evidenced issue if time permits.
- Acceptance: record discovered skills, exact baseline, test outcomes and evidence from desktop and mobile; check horizontal overflow and unexpected console/page errors. If no defect is found, deliver a verification-only handoff.
- Out of scope: new features, broad cleanup, dependency upgrades, new paid services, production deployments, and merge operations.
- Stop after 30 minutes, when the scoped gates pass, when remaining included usage is low, or when an authorization or environment blocker remains. Do not claim unexecuted checks passed.
