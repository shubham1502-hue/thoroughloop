# AGENTS.md

1. Build ThoroughLoop as a web-first, mobile-ready product.
2. Keep product logic in packages/core.
3. Keep UI reusable where practical.
4. Use React, TypeScript, Next.js, and Expo.
5. Use storage adapters for persistence.
6. Do not add backend, auth, database, payments, external APIs, or integrations unless explicitly requested later.
7. Use "founder action" instead of "task".
8. Use "memo" instead of "report".
9. Use "diagnosis" instead of "analysis".
10. Use "workflow" instead of "module".
11. Do not use emojis.
12. Do not use em dash characters.
13. Run lint, typecheck, and build before completion.
14. Keep the code simple, readable, and maintainable.

## Execution workflow

- Use existing npm workspaces and Node >=20.19. Install with `npm ci`; start web with `npm run dev:web`.
- For small changes, use one agent and proportionate checks. For nontrivial changes, invoke architect, builder, UI reviewer (when relevant) and QA verifier using the skills in `.agents/skills/`. If subagents are available, delegate independent review in separate contexts; otherwise perform separate review passes and disclose that limitation. Skills are instructions, not automatically running agents.
- Keep one writer per path. The coordinator owns handoffs and resolves findings before re-verification. Use DONE.md for gates and PROGRESS.md as a template. Record results in the PR/thread; avoid noisy progress commits.
- Use a fast available model for routine edits, medium effort for regular development, and higher effort or persistent mode only for bounded, complex work when available. Model selection is controlled by the Codex session, not this file.
- When challenged, investigate evidence rather than agreeing reflexively. When blocked, try safe alternatives within scope and disclose unresolved blockers. Provide meaningful progress updates and stop when acceptance criteria are met or further action requires authorization.

## Safety and portfolio integrity

- Use a dedicated branch; inspect current changes first. Do not merge, force-push, deploy to production, change branch protections, or alter CI gates without explicit authorization. Do not disable tests to get a green result.
- Do not access or expose secret values, real customer data, employer material, or private notes; use fictional fixtures and local test environments. Do not bypass preview authentication. Preserve existing optional integration behavior unless explicitly authorized.
- Preserve the local-first boundary and deterministic core. Avoid new dependencies, broad refactors, or unsupported claims about users, revenue, integrations, or AI capabilities unless explicitly scoped and evidenced.
- Verify the exact candidate diff with lint, typecheck, tests, build and git diff --check. Run the existing Playwright suite for browser changes; report unavailable checks as blocked. Use a human-reviewed PR for handoff.

## Usage budget

- Use only the existing subscription's included allowance. No metered API calls, paid credits or resets, upgrades, paid runners or new paid services. Do not switch to API-key authentication to bypass a limit.
- Prefer one agent for routine work. For substantial changes, use at most two concurrent agents by default, with reviewers read-only and delegated only where independent work adds value. Do not create nested agent trees.
- First pilot: one bounded 30-minute supervised session at medium effort, one reproducible issue at most. Before starting, check remaining included usage in the client. Stop if usage is low, unavailable to verify, or a paid continuation is offered; save the handoff and wait for the next included reset. Reserve at least half of the visible weekly allowance for other work as a conservative planning target. Never interpret this target as a guaranteed quota control.
- Persistent runs are opt-in only after the pilot succeeds, with an explicit deadline and stop conditions. Never schedule open-ended or automatic overnight runs.
