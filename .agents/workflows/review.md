---
description: Code review of the latest changes before moving on.
---
1. Run `git diff` against the last commit on main (or the last reviewed commit) and read every changed file.
2. Check: matches the step and the PRD; follows `.agents/rules/`; Zod on inputs; errors handled; no secrets; no service-role key outside cron and webhooks; no child data sent to AI; tests cover the new behaviour; naming and structure clear.
3. List findings as BLOCKER / SHOULD FIX / NIT, each with file:line and a concrete fix.
4. Fix the BLOCKER and SHOULD FIX items after approval, re-run tests, then commit with a clear message.
