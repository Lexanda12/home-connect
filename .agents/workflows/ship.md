---
description: Prepare a clean, tested pull request.
---
1. Make sure the branch is up to date with main.
2. Run typecheck, lint, unit tests, RLS tests and the Playwright suite. All must pass.
3. Remove debug code, stray TODOs for this step, and unused files.
4. Write the PR description: what changed, why, which user stories, screenshots, how to test, any migration and how to roll it back.
5. Push and open the PR. Check the Vercel preview loads and the CI checks pass.
