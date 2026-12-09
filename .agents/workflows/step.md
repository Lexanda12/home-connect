---
description: Build one step from the build pack. Usage: /step 07
---
1. Read AGENTS.md and the `.agents/rules/` files.
2. Open docs/PRD.md, Part 2, and find the [STEP NN] the user named.
3. Check its "Requires" line. If a required step isn't done (look at git log and docs/progress.md), stop and say which one is missing.
4. Read the PRD sections and user stories the step's Context line points to.
5. Write a short implementation plan: files to create or change, tests to add, risks. Wait for approval.
6. Do the step exactly as written. Don't add anything that isn't in the step.
7. Run `pnpm typecheck`, `pnpm lint`, `pnpm test` (and `pnpm db:test` if the database changed). Fix failures.
8. Check every line of the step's "Expected output" and report pass or fail for each.
9. Append one line to docs/progress.md: `STEP NN — done — <date> — <one-line summary>`.
10. Tell the user which workflows to run next, from the step's "After" line (for example /review then /qa).
