# HubLaunch Lessons Learned

This file persists context across agent sessions. Update it as you work.

## Current Status
- Phase: COMPLETE
- Last action: Committed README marker line as 442a2dd ("docs: append hula-e2e smoke marker to README") on branch e2e-8c3bce8-smoke
- Blockers: None. (The live Slack send in `npm run test:contact` can't run in this sandbox because `SLACK_URL` isn't set; see below.)

## Key Discoveries
- The plan is a disposable E2E smoke test with one step: append a marker line to README.md. Close the PR unmerged.
- README.md already ended with a trailing newline, so `printf '%s\n' '<marker>' >> README.md` gives a clean one-line diff.
- `ralph.md` was already modified (M) before this session. It is NOT part of this plan, so don't stage or commit it.
- This lessons file is untracked and must stay out of the commit (the checklist requires `git log -1 --stat` to show only README.md).
- The repo has no CONTRIBUTING.md or PR template, and no DCO sign-off is required.
- Check commands: `npm run typecheck` (passes), `npm run build` (passes).
- `npm run test:contact` exits 1 at its first line when `SLACK_URL` is unset ("FAIL: SLACK_URL not set"), before it reaches the no-network validation test. There is no `.env` in the sandbox.

## Solutions That Worked
- To run the no-network validation test (Test 2) without SLACK_URL and without editing the repo: copy it into `/tmp/<dir>/check.mts` that imports from `/workspace/scripts/contact.ts`, then run it with `/workspace/node_modules/.bin/tsx`. Result: "PASS (validation): rejected 4 invalid fields".

## Things to Avoid
- Don't use a `.ts` extension for ad-hoc scripts outside the repo. With no `"type": "module"` package.json nearby, tsx compiles to CJS and fails on the top-level await in `scripts/contact.ts:117`. Use `.mts`.
- Don't `git add -A`, because it would pick up ralph.md and this lessons file.

## Files Modified
- README.md (appended one marker line), committed in 442a2dd

## Open Questions
- None.

## Next Steps
- None. The plan is fully implemented and verified. The PR should be opened and then closed unmerged, per the plan.
